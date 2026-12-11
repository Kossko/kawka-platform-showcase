# ADR-002 — Use Microsoft Entra ID for CRM identity

## Context

Web and mobile users act with association roles. Agent calls represent an application and need a separate, restricted identity.

## Decision

Use Microsoft Entra ID for user and application authentication. The CRM validates tokens and checks application-level permissions. The Expo integration uses OAuth 2.0 Authorization Code with PKCE. The board agent obtains an application token with a certificate credential.

## Alternatives

An application-owned password store could provide user authentication. A shared application credential could authenticate agent requests.

## Consequences

Credential and token issuance are centralized. The API remains responsible for authorization at the level of a board and its records. Operations need application registration, credential rotation and a device-specific redirect configuration for the mobile release.

[Security model](../security.md)
