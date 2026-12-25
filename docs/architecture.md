# Platform architecture

The platform joins the association's membership, finance and consignment workflows. Azure Functions serves the member-facing API. Consignment and workflow services have separate deployment boundaries, while the voice bot and the Microsoft To Do connector serve distinct integrations.

## System context

```mermaid
flowchart LR
    Staff["Members, volunteers and operators"] --> Platform["KAWKA platform"]
    Staff --> Voice["Discord meetings"]
    Platform --- Identity["Microsoft Entra ID"]
    Voice --> Platform
    Platform --> Speech["Azure Speech and Azure OpenAI"]
    TaskClient["MCP client"] --> ToDo["Microsoft To Do connector"]
    ToDo --> Graph["Microsoft Graph"]
```

## Containers and data stores

```mermaid
flowchart LR
    CRM["Angular web app"] --> API["C# .NET 8 isolated Azure Functions"]
    Mobile["Expo app, integration in progress"] -.-> API
    Agent["OpenClaw board connector"] --> API
    API --> SQL["Azure SQL, relational records and operations"]
    API --> Blob["Azure Blob Storage, document files"]
    API --> SOR["NestJS consignment service on ARM64"]
    SOR --> Ledger["SQL Server compatible store"]
    SOR --> PDF["Native Chromium PDF rendering"]
    Workflow["Node.js and XState workflow controller"] --> AgentRuntime["OpenClaw specialist sessions"]
    Workflow --> State["SQLite checkpoints and monitor state"]
    Workflow --> Monitor["Operator view over HTTP and WebSocket"]
    Recorder[".NET Discord bot"] --> Audio["Local recording artifacts"]
    Recorder --> Notes["Transcription and notes services"]
```

## Data flows

1. **Membership and task boards.** The web app signs a user in with Entra ID. Azure Functions authorizes the operation and persists membership, dues and board state in Azure SQL. A separate application identity is used for board automation.
2. **Finance and attachments.** Relational records describe financial documents and their attachments. Blob Storage holds PDF bytes. The MT940 workflow parses the statement and stages entries for operator review before posting.
3. **Consignment.** A signed register takes goods into stock. Sales consume available stock. A settled period produces a consignment statement, and acceptance creates a finance expense that tracks payment. The edge service uses an external SQL store.
4. **Agent workflows.** The board connector sends scoped requests to the CRM. The workflow controller runs on NVIDIA Jetson. It tracks specialist work, checkpoints and operator decisions in SQLite and publishes the current state to the operator panel.
5. **Meeting notes.** The bot captures a mix and participant tracks with a common timeline. Transcription and note generation produce reviewable Markdown and PDF artifacts.

The [security model](security.md) describes the user and agent trust boundaries. The [Azure Functions decision](decisions/ADR-001-azure-functions-backend.md) covers the API hosting choice.
