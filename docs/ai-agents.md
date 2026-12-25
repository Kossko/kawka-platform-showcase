# AI agents and workflow orchestration

## Cyfromir and CRM boards

Cyfromir runs behind OpenClaw and uses a dedicated connector for cards, descriptions, checklists, comments and attachments. A deployed v1 contract exposes reads and individual mutations. The v2 connector adds batches of up to 100 operations on one board. The runtime was deployed and verified with live reads. Production batch writes are pending end-to-end acceptance. The backend commits the batch atomically, records its replay result and checks expected versions before applying changes.

A timeout can leave the outcome unknown. The operator or caller can replay the original payload with the same idempotency key. A stale record version requires refreshing the board state and reviewing the proposed change again. This design keeps the connector's approval flow and the backend's authorization independent. See the [batch API decision](decisions/ADR-003-atomic-idempotent-batch-api-for-agents.md).

## Multi-agent workflow controller

The controller runs on NVIDIA Jetson and coordinates eight AI roles. XState executes versioned JSON workflows with specialist sessions and operator decision points. SQLite persists run state, results and operator decisions, so the system can recover from an interruption and retain a history for review. A live monitor serves an HTTP snapshot followed by WebSocket updates. Operators can review results, reroute work or cancel a run.

A Python retrieval component searches approved, project-scoped sources. The retrieval-augmented generation (RAG) design includes local vector search so later runs can reuse earlier findings.

The CRM connector uses the CRM's versioned API. The [Microsoft To Do and Python MCP projects](modules/mcp-connectors.md) show how tool interfaces were explored separately. The [workflow monitoring decision](decisions/ADR-005-resumable-workflow-monitoring.md) covers persistence and reconnect behavior.
