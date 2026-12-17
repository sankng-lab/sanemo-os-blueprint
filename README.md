# SANEMO-OS Blueprint

A reference architecture for a **decoupled, multi-tenant omnichannel CRM with an AI ChatOps bridge**: a web CRM and a messaging bot that run as separate services, own separate databases, and talk only through an authenticated HTTP contract.

> **Scope of this repository.** This is the public architecture blueprint: design documents, the bridge contract and configuration names. It does **not** contain the application source code, which is developed in private repositories. All names, numbers and payloads here are dummy examples.

## The gap

Small teams that support customers over chat usually end up with one of these:

| Common setup | What goes wrong |
|---|---|
| A bot script glued to a messaging library | No ticket history, no assignment, no clean handover to a human |
| A helpdesk SaaS plus a separate bot | Two sources of truth; the agent cannot see what the bot said |
| One monolith doing both | A bot crash or a session ban takes the CRM down with it |
| Cloud-only AI | Every customer message leaves your infrastructure by default |

SANEMO-OS splits the system in two and connects the halves with a small, fail-closed contract. Each side keeps working when the other is down.

## Architecture

### System topology

```mermaid
flowchart LR
    subgraph Customers
        WA[WhatsApp]
        TG[Telegram]
    end

    subgraph BOT["Bot service - Node.js ESM"]
        BL[Baileys socket]
        ROUTER[Persona router<br/>by sender identity]
        CARE[Customer Care<br/>tool loop]
        BAPI[Bridge API]
        OUTBOX[(Outbox)]
    end

    subgraph CRM["CRM - Next.js 16 + custom Node server"]
        API[REST routes]
        SVC[Services]
        REPO[Tenant-scoped repositories]
        RT[Socket.IO]
        AIR[AI router]
    end

    MYSQL[(MySQL<br/>bot state + knowledge base)]
    MSSQL[(SQL Server<br/>via Prisma 7)]
    REDIS[(Redis)]
    OLLAMA[Ollama<br/>local LLM]
    GEMINI[Gemini API]
    AGENT[Agent browser]

    WA <--> BL
    TG --> API
    BL --> ROUTER --> CARE
    CARE --> GEMINI
    CARE --- MYSQL
    CARE --> OUTBOX
    BAPI --> BL
    CARE <-- "HTTP + X-Bot-Bridge-Secret" --> API
    SVC -- "send / session status / knowledge" --> BAPI
    API --> SVC --> REPO --> MSSQL
    SVC --> REDIS
    SVC --> RT --> AGENT
    AGENT --> API
    SVC --> AIR
    AIR --> OLLAMA
    AIR -. "opt-in fallback" .-> GEMINI
```

### Bot bridge sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer
    participant B as Bot service
    participant R as CRM
    participant A as Agent

    C->>B: message
    B->>R: POST inbound (mode=bot)
    R-->>B: ticketId
    B->>C: AI reply grounded in the knowledge base
    B->>R: POST reply (record only, never re-sent)

    C->>B: "I want to talk to a person"
    B->>R: POST handover (summary, priority, sentiment)
    R->>R: handlingMode=human, assign an online agent, add internal note
    R-->>B: ref, assignedTo
    Note over B: AI stays silent for this customer

    C->>B: follow-up message
    B->>R: POST inbound (mode=human)
    R-->>A: realtime event
    A->>R: reply in the Unified Inbox
    R->>B: POST send-whatsapp (clientMessageId)
    B->>C: agent reply

    A->>R: resolve ticket
    R->>B: POST session-status (mode=bot)
```

Details: [docs/architecture.md](docs/architecture.md) and [docs/bot-bridge-contract.example.md](docs/bot-bridge-contract.example.md).

## Features

- **Unified Inbox** - conversations from several channels as tickets, with internal notes, unread state, SLA indicators, presence and typing.
- **Ticket Lifecycle** - `open -> pending -> resolved -> closed`, round-robin assignment to online agents, 7-day reopen window.
- **Content OS** - content pipeline (`IDEA -> SCRIPTED -> FILMED -> POSTED`), milestones, scripts, trash and an AI studio.
- **Bot Brain** - edit the bot's SOP, FAQ, tone and escalation rules from the CRM; changes apply to the next customer message.
- **Local-first AI** - per-tenant modes `local_strict`, `local_cloud_fallback` and `cloud_only` for the CRM's AI features. The customer-facing bot persona uses Gemini.
- **Safe by default** - outbound dispatch is dry-run until switched on, internal notes can never be sent to a customer, provider keys are encrypted at rest.

## Tech stack

| Layer | Technology |
|---|---|
| CRM web app | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui |
| CRM data | SQL Server, Prisma 7 (`@prisma/adapter-mssql`), Zod |
| Realtime and coordination | Socket.IO, Redis |
| Bot service | Node.js 20+ (ESM), Baileys, Telegram Bot API |
| Bot data | MySQL |
| AI | Ollama (local), Gemini |
| Tests | Vitest, Playwright, `node:test` |

## Configuration

Environment variable names for both services are listed in [.env.example](.env.example).

## Roadmap

Open-source roadmap for this blueprint. Items are planned, not shipped:

- [ ] Publish the bridge contract as OpenAPI + JSON Schema
- [ ] Reference stub for the bot side of the bridge (no messaging library needed)
- [ ] Contract test kit that checks fail-closed, idempotency and dry-run behaviour
- [ ] Minimal CRM-side ingest example with tenant-scoped repositories
- [ ] Channel adapter guide (official WhatsApp Cloud API, Telegram)
- [ ] Architecture decision records

Not yet verified in the private implementation: live outbound dispatch from the CRM, and the full AI escalation loop against the real model provider.

## Contributing

1. Open an issue describing the problem or the proposal before a large change.
2. Fork, create a branch, keep each pull request focused on one topic.
3. Use dummy data only: `example.com`, fictional phone numbers, no real tenant or customer information.
4. Never commit `.env` files, tokens, session folders or database dumps.
5. Contributions are accepted under the MIT License.

To report a security problem, use GitHub's private vulnerability reporting instead of a public issue.

## Disclaimer

Baileys is an unofficial WhatsApp Web library. Using it may breach WhatsApp's terms and can get a number banned; use the official WhatsApp Business Platform for production. WhatsApp, Telegram, Gemini and Ollama are trademarks of their respective owners, and this project is not affiliated with them.

## License

[MIT](LICENSE)
