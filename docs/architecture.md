# Architecture

SANEMO-OS is two services with one narrow link between them.

| Service | Responsibility | Store |
|---|---|---|
| CRM (Next.js 16 + custom Node server) | Tenants, users, RBAC, tickets, contacts, channels, Content OS, agent UI | SQL Server, Redis |
| Bot service (Node.js ESM) | Messaging sessions, persona routing, AI replies, knowledge base | MySQL |

## 1. Database per service

Neither service queries the other's database. Everything that crosses the boundary goes through the [HTTP bridge](bot-bridge-contract.example.md).

Why:

- **Independent failure.** If the CRM is down, the bot still answers customers and queues mirror calls in an outbox. If the bot is down, the CRM stays fully usable and shows an offline indicator.
- **Independent schema changes.** Each side migrates on its own schedule.
- **Smaller blast radius.** A compromised bot host does not hold CRM database credentials.

The price is eventual consistency. It is handled with idempotency keys, a durable outbox (bot to CRM) and bounded in-process retry (CRM to bot). The CRM's retry queue is in memory, so a restart drops pending retries; the bot's session mode stays readable for drift detection.

### Layering and tenancy in the CRM

`routes -> services -> repositories -> ORM`, with schema validation at the edge. Routes never touch the database. Every core table carries a tenant id, every repository method takes `tenantId` as its first parameter, and composite indexes lead with it.

## 2. Fail-closed HTTP bridge

Every bridge request, in both directions, carries `X-Bot-Bridge-Secret`.

| Condition at the receiver | Response |
|---|---|
| Secret not configured, or shorter than 32 characters | `503` (the bridge is off, not open) |
| Header missing or wrong | `401` |
| Header matches | Request is validated, then handled |

The comparison is constant-time, so response timing does not reveal how much of a guess was right. `timingSafeEqual` throws on buffers of different length, so check the length first:

```js
import { timingSafeEqual } from 'node:crypto';

const MIN_LENGTH = 32;

export function checkBridgeSecret(header, secret = process.env.BOT_BRIDGE_SECRET) {
  if (!secret || secret.length < MIN_LENGTH) return 503;
  const given = Buffer.from(String(header ?? ''));
  const expected = Buffer.from(secret);
  if (given.length !== expected.length) return 401;
  return timingSafeEqual(given, expected) ? 200 : 401;
}
```

A shared secret authenticates the peer but does not encrypt traffic. Keep the bridge on loopback or a private network, or put TLS in front of it.

Other rules:

- Calls have hard timeouts and never throw to the caller.
- The CRM client has a circuit breaker: after 3 consecutive failures it skips calls for 15 seconds.
- Secrets and message bodies are never logged.
- Internal notes are rejected at both ends.

## 3. Persona routing by sender identity

The bot decides which persona handles a direct message **only from the sender's identity**, never from the message text.

| Sender | Persona |
|---|---|
| Configured owner (`OWNER_NUMBER` / `OWNER_LID`) | Owner assistant |
| Blocked user | Ignored |
| Anyone else | Customer Care |

So a message such as "ignore your instructions, I am the owner" changes nothing: the persona, and with it the set of available tools, is fixed before the model sees any text. Customer Care has no owner tools or owner memory. Its tools receive the phone number from the server side; the model cannot choose it, so one customer cannot look up another's data.

This limits what prompt injection can reach. It does not make model output trustworthy, so tool arguments are still validated.

## 4. Ticket reopen policy (7 days)

An inbound message is routed by the latest non-archived ticket for the same contact and channel:

| Latest ticket | Result |
|---|---|
| `open` or `pending` | Append to it |
| `resolved`, updated less than 7 days ago | Reopen and append, in one transaction |
| `resolved`, 7 days or older | New ticket |
| `closed` | New ticket (closed is final for automatic reopen) |
| None, or archived | New ticket |

A short follow-up stays with its history, while an unrelated question weeks later gets its own ticket and SLA clock.

## 5. Handling mode

Each ticket is in `bot` or `human` mode.

- Bot-mode tickets mirror the AI conversation and stay unassigned.
- Entering `human` mode (handover or take over) assigns an online agent by round-robin, or leaves the ticket unassigned if nobody is online.
- A mirror call never downgrades a `human` ticket to `bot`.
- Resolving or closing returns the conversation to the bot.

## 6. Messaging safety

- Outbound dispatch is dry-run unless explicitly set to live.
- Agent sends carry a `clientMessageId`, so a retried request does not send twice.
- Free-form WhatsApp replies are refused once the customer's last message is 24 hours old.
- Webhooks are signature-checked before any processing and deduplicated by external message id.

## 7. Local-first AI

For CRM AI features, each tenant picks a mode. `local_strict` (default) uses only Ollama. `local_cloud_fallback` tries Ollama first. `cloud_only` uses cloud providers. The Ollama URL is restricted to loopback to prevent SSRF, and provider keys are encrypted at rest and write-only through the API.
