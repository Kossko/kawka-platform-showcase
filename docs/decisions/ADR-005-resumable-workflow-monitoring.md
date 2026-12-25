# ADR-005 — Persist workflow progress and stream a current view

## Context

Multi-agent workflows span several specialist sessions and human decisions. A watcher can reconnect while execution continues, and the operator needs to know which result or decision is current.

## Decision

Persist execution state and decision records in SQLite. Serve the operator a current HTTP snapshot with a monotonic position, followed by WebSocket updates. A client reconnects by taking a fresh snapshot. The controller deployment uses a single monitor process.

## Alternatives considered

The documented contract contrasts a current-state stream with notifications that trigger a new fetch. It also contrasts a fresh reconnect snapshot with replaying the complete event history to the CRM. The current view keeps reconnect independent of replaying every historical event.

## Consequences

The operator gets live updates and a recoverable current view after a disconnect. The application has to handle older messages and discard responses from a previously selected project. A multi-instance monitor would need a way to coordinate snapshot and stream positions across instances.

[Multi-agent workflow controller](../ai-agents.md#multi-agent-workflow-controller)
