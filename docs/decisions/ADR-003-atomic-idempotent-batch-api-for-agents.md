# ADR-003 — Apply agent batches atomically and support replay

## Context

An agent may need to create a card, populate its checklist and post a comment as one action. If a response is lost, the caller needs to resolve whether the server committed the changes.

## Decision

Add an additive v2 contract that applies up to 100 operations to one board in input order. The service authorizes the caller and validates expected versions. It commits the changes and their replay result in one SQL transaction. An identical request can return the stored result. Reusing the key with a different payload is rejected.

## Alternatives considered

The existing v1 contract exposes individual mutations and stays available. A sequence of independent writes would require recovery after partial completion. The connector design also considered reading board state after an ambiguous failure. A read may be insufficient to establish whether the same sequence ran, so the v2 design uses explicit replay.

## Consequences

One failed operation rolls back the batch. The caller must retain the original payload and key. A stale version requires a fresh read and a new user decision. Test cases cover failures late in a batch, concurrent duplicates and version conflicts. Production end-to-end write acceptance for v2 is still open.

[Agent workflows](../ai-agents.md) · [Authorization and approval](../security.md#human-approval-and-write-safety)
