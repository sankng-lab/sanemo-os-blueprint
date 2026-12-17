# Bot bridge contract (example)

A sanitized version of the HTTP contract between the CRM and the bot service. All values are dummies.

## Transport and authentication

- JSON over HTTP, in both directions.
- Header on every request (except `health`): `X-Bot-Bridge-Secret: <BOT_BRIDGE_SECRET>`
- Secret missing or under 32 characters on the receiver: `503`. Wrong or missing header: `401`.
- Phone numbers: digits only, E.164 without `+`.
- Timeouts: CRM to bot 4 s (20 s for draft replies), bot to CRM 5 s.

Success and error envelopes:

```json
{ "ok": true }
```

```json
{ "ok": false, "error": "invalid_request" }
```

## A. CRM endpoints: `/api/integrations/bot/*`

| Endpoint | Purpose |
|---|---|
| `POST inbound` | Mirror a customer message into a ticket |
| `POST reply` | Record a bot reply (never dispatched again) |
| `POST handover` | Escalate to a human |
| `GET ticket-status?phone=` | Status of the caller's own tickets |
| `POST profile` | Update the contact's name or email |
| `GET briefing?scope=today\|all` | Queue summary for the owner persona |
| `POST content-idea` | Drop an idea into Content OS |

### POST inbound

```json
{
  "phone": "15550100123",
  "customerName": "Jane Example",
  "text": "Hi, is my order on the way?",
  "externalMessageId": "demo-msg-0001",
  "timestamp": "2026-01-15T09:30:00Z",
  "botSessionId": "demo-session-01",
  "mode": "bot"
}
```

```json
{ "ok": true, "ticketId": "00000000-0000-0000-0000-000000000001", "messageId": "00000000-0000-0000-0000-000000000002", "deduped": false }
```

`mode` defaults to `human`. A `human` ticket is never downgraded by a `bot` call. Duplicates of `externalMessageId` return `deduped: true` with status 200.

### POST reply

Call `inbound` first so the ticket exists. Returns `409 conflict` if the contact has no open or pending ticket.

```json
{
  "phone": "15550100123",
  "text": "Let me check that for you.",
  "externalMessageId": "demo-msg-0002",
  "timestamp": "2026-01-15T09:30:04+00:00",
  "botSessionId": "demo-session-01"
}
```

### POST handover

```json
{
  "phone": "15550100123",
  "customerName": "Jane Example",
  "summary": "Customer reports a delayed order and asks for a person.",
  "priority": "normal",
  "category": "delivery",
  "sentiment": "negative",
  "botSessionId": "demo-session-01"
}
```

```json
{
  "ok": true,
  "ticketId": "00000000-0000-0000-0000-000000000001",
  "ref": "DEMO-1",
  "created": false,
  "assignedTo": { "id": "00000000-0000-0000-0000-00000000000a", "name": "Demo Agent" },
  "noteId": "00000000-0000-0000-0000-000000000003",
  "priority": "high"
}
```

Negative sentiment raises priority to at least `high`; `high` plus negative becomes `urgent`. Priority is never lowered. `assignedTo` is `null` when no agent is online.

### POST profile

```json
{ "phone": "15550100123", "name": "Jane Example", "email": "jane@example.com" }
```

### POST content-idea

```json
{ "title": "Unboxing walkthrough", "platform": "shorts", "clientRef": "demo-idea-01" }
```

## B. Bot endpoints: `/api/bridge/*`

| Endpoint | Purpose |
|---|---|
| `GET health` | Liveness, no secret, no data |
| `POST send-whatsapp` | Deliver an agent reply |
| `POST session-status` | Switch a conversation between bot and human |
| `GET conversations?phone=&limit=` | Transcript, oldest first (limit up to 100) |
| `POST draft-reply` | AI draft for the agent to review |
| `GET knowledge` / `PUT knowledge` | Read or edit SOP, FAQ, tone, escalation rules |

### GET health

```json
{ "ok": true, "service": "bot", "whatsapp": "connected" }
```

### POST send-whatsapp

```json
{
  "phone": "15550100123",
  "text": "Your parcel left our warehouse this morning.",
  "isInternal": false,
  "clientMessageId": "00000000-0000-0000-0000-0000000000cc"
}
```

- `isInternal: true` returns `400 internal_not_sendable`; nothing is sent.
- Messaging session down returns `503 whatsapp_unavailable`.
- With `BRIDGE_DRY_RUN` enabled, the message is recorded but not sent.

### POST session-status

```json
{ "phone": "15550100123", "mode": "human", "reason": "takeover", "ticketRef": "DEMO-1" }
```

`reason`: `takeover`, `handback`, `resolved`, `closed` or `escalated`.

### POST draft-reply

```json
{
  "ticket": { "subject": "Delayed order", "priority": "high", "status": "open" },
  "messages": [{ "from": "customer", "text": "Any update?", "at": "2026-01-15T09:40:00Z" }]
}
```

```json
{ "ok": true, "draft": "Sorry for the wait. I am checking your order now." }
```

Internal notes are never included in `messages`.

### PUT knowledge

```json
{ "faq": "Q: What are your support hours?\nA: Weekdays, 09:00 to 17:00." }
```

## Degraded behaviour

| Failure | Behaviour |
|---|---|
| CRM unreachable | Bot keeps answering; mirrors are queued in the outbox and retried |
| Bot unreachable | CRM actions still succeed; response carries `botSync: "offline"` and the sync is retried |
| Repeated failures | CRM circuit breaker skips calls for a short period |
