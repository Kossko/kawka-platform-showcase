# Identity, authorization and data protection

## User and application identities

The Angular portal signs users in with Microsoft Entra ID. The Expo integration uses OAuth 2.0 Authorization Code with PKCE and is in progress. The CRM API validates access tokens and applies its own role and record-level rules. For board operations, authentication is followed by a board membership and permission check. Observer access is read-only where supported.

Agent calls use a distinct Entra application identity that obtains a token with a certificate credential. The CRM checks that the token represents an approved application with the required permissions. Effective board scope is evaluated server-side for each request using configured rules and current membership. Connector capability discovery gives the client a view of its access at the time of discovery.

## Human approval and write safety

The OpenClaw connector exposes specific board tools with structured inputs. It checks user confirmation for mutations and explicit authorization for destructive changes. The connector handles the interaction with the user. The CRM separately enforces caller identity, board access and permissions.

The batch API validates changes within one board-scoped transaction. Idempotency lets a caller replay the same request after an ambiguous response, while optimistic concurrency rejects stale state. The original intent and payload have to stay the same for replay. See the [batch API decision](decisions/ADR-003-atomic-idempotent-batch-api-for-agents.md).

## Document and deployment boundaries

Azure SQL holds document metadata and financial records. Azure Blob Storage holds the uploaded files. The CRM exposes document operations through role-checked APIs. The SOR edge deployment uses a private network and keeps its SQL store external to the Jetson device. Voice recordings are handled as session artifacts, with reviewable note outputs.

The [identity decision](decisions/ADR-002-entra-id-authentication.md) covers the client and API boundary. The [edge decision](decisions/ADR-004-sor-on-edge-device.md) covers the SOR deployment.
