# KAWKA Platform Showcase

**Konrad Kossakowski | Senior .NET & Azure Engineer | AI-enabled applications**

I build software for Stowarzyszenie Słowian KAWKA, a nonprofit that promotes Slavic culture, to manage membership, finances, craft consignment sales and AI-assisted operations.

## At a glance

- **CRM and finance platform** built with C#, .NET 8 isolated Azure Functions, Angular 19, Azure SQL and Azure Blob Storage.
- **Up to 100 board changes at once.** The API applies them together and lets an agent safely retry a request without duplicating changes.
- **MT940 bank statement import** lets an operator preview entries, exclude individual transactions and confirm the selection before it is written.
- **Craft consignment on ARM64.** A Dockerized NestJS service runs on NVIDIA Jetson and generates PDFs with native Chromium.
- **Multi-agent workflow controller on NVIDIA Jetson.** XState coordinates eight AI roles. SQLite checkpoints let interrupted runs resume, and operators can review progress live.
- **About 97.5% smaller audio** with WebM/Opus in one local test on a one-minute recording. The Discord bot preserves a meeting mix and synchronized participant tracks.

## My role

I am the association's president and the lead developer of the CRM and its agent integrations. I worked across architecture, backend and frontend development, Azure DevOps pipelines, edge deployment and AI integrations. Other contributors worked on parts of the wider platform.

## System map

```mermaid
flowchart LR
    Users["Members and volunteers"] --> CRM["Angular CRM: membership, tasks, finance"]
    Users --> Mobile["Expo mobile app"]
    ID["Microsoft Entra ID"] --> CRM & Mobile & API & Agents
    CRM --> API["Azure Functions API"]
    Mobile -.-> API
    Agents["OpenClaw and workflow agents"] --> API
    API --> SQL["Azure SQL"]
    API --> Blob["Azure Blob Storage"]
    API --> SOR["SOR consignment service on Jetson"]
    Discord["Discord voice bot"] --> AI["Azure Speech and Azure OpenAI"]
```

[Architecture and data flows](docs/architecture.md) · [Identity and authorization](docs/security.md)

## Modules

| Module | What it does | Technologies | Status |
| --- | --- | --- | --- |
| [CRM](docs/modules/crm.md) | Membership, dues, permissions and task boards | Angular, Azure Functions, Entra ID | In production |
| [Finance](docs/modules/finance.md) | Income, expenses, PDF invoices, MT940 and accounting handoff | Dapper, Azure SQL, Blob Storage | Core deployed |
| [SOR](docs/modules/sor.md) | Craft consignment, stock, multi-maker receipts and settlements | NestJS, SQL Server, Docker, Chromium | Deployed on Jetson |
| [Mobile](docs/modules/mobile.md) | Stall sales, receipts and expense submission | Expo, React Native, TypeScript, Entra ID | Demo built, integration in progress |
| [AI agents](docs/ai-agents.md) | Board automation and operator-supervised workflows | OpenClaw, XState, SQLite, RAG | Board connector deployed, controller running on Jetson |
| [Meeting notes](docs/modules/meeting-notes.md) | Discord recording, transcription and Markdown/PDF notes | C#, .NET 9, Azure Speech, Azure OpenAI | Implemented |
| [MCP connectors](docs/modules/mcp-connectors.md) | Microsoft To Do tools and a separate Python lab | Model Context Protocol, Azure Functions, Microsoft Graph, Python | To Do locally tested, Python prototype |

## Engineering highlights

- **Retry safety for agents.** SQL-backed integration tests cover rollback, duplicate delivery, concurrent requests and stale versions. [Batch API decision](docs/decisions/ADR-003-atomic-idempotent-batch-api-for-agents.md)
- **Auditable financial imports.** Separate MT940 parsing and review from the operator's commit. [Finance](docs/modules/finance.md)
- **Stock and payment rules.** A receipt can contain goods from several makers. Stock and settlement rules keep physical inventory, finance records and payouts consistent. [SOR](docs/modules/sor.md)
- **Delivery and testing.** Azure DevOps pull requests and pipelines cover application builds, tests and release packaging. Docker Compose runs containerised edge services and the local CRM test stack. The production CRM API is deployed as an Azure Functions package. The codebases include backend unit and SQL integration tests, Angular specs and workflow HTTP/WebSocket and browser tests.

## Tech stack

- **Backend and data** — C#, .NET 8, Azure Functions, Dapper, REST, OpenAPI, Azure SQL, SQL Server, SQLite, Node.js, NestJS
- **Frontend** — Angular, TypeScript, Angular Material, NGXS, Tailwind CSS
- **Mobile** — Expo, React Native, OAuth 2.0 Authorization Code with PKCE
- **Cloud and DevOps** — Microsoft Entra ID, Azure Blob Storage, Azure DevOps, Docker Compose, ARM64
- **AI and integrations** — Azure OpenAI, Azure Speech, OpenClaw, AI agents, retrieval-augmented generation (RAG), Model Context Protocol (MCP), Microsoft Graph, Python

## Source code

The source code is private because it supports association operations and handles association data.

## Contact

Thanks for taking a look. If you'd like to discuss the architecture or the engineering decisions behind KAWKA, I'd be happy to walk you through the project in an interview.

[Konrad Kossakowski on LinkedIn](https://www.linkedin.com/in/konrad-kossakowski-b61205b1)
