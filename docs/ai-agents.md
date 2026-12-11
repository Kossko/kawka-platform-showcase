# AI agents and workflow orchestration

## Cyfromir and CRM boards

Cyfromir runs behind OpenClaw and uses a dedicated connector for cards, descriptions, checklists, comments and attachments. A deployed v1 contract exposes reads and individual mutations. The v2 connector adds batches of up to 100 operations on one board. The runtime was deployed and verified with live reads. Production batch writes are pending end-to-end acceptance. The backend commits the batch atomically, records its replay result and checks expected versions before applying changes.

A timeout can leave the outcome unknown. The operator or caller can replay the original payload with the same idempotency key. A stale record version requires refreshing the board state and reviewing the proposed change again. This design keeps the connector's approval flow and the backend's authorization independent. See the [batch API decision](decisions/ADR-003-atomic-idempotent-batch-api-for-agents.md).

## Multi-agent workflow pilot

The multi-agent design defines eight roles. Versioned workflow definitions and XState coordinate specialist sessions and decision points. SQLite persists run state, results and operator decisions, so the system can recover from an interruption and retain a history for review. A live monitor serves an HTTP snapshot followed by WebSocket updates. Operators can review results, reroute work or cancel a run.

The retrieval component uses Python to search approved, project-scoped sources. The pilot design uses retrieval-augmented generation (RAG) and local vector retrieval to reuse findings from earlier runs. Rollout and retrieval validation are in progress.

The CRM connector uses the CRM's versioned API. The [Microsoft To Do and Python MCP projects](modules/mcp-connectors.md) show how tool interfaces were explored separately. The [workflow monitoring decision](decisions/ADR-005-resumable-workflow-monitoring.md) covers persistence and reconnect behavior.
