# ADR-001 — Host the CRM API on Azure Functions

## Context

The Angular portal, mobile integration and board agents need a common API. Several workflows, including board batches and financial imports, cross multiple relational records.

## Decision

Host the HTTP API on Azure Functions with a .NET 8 isolated worker. Keep the relational operations and transactions in Azure SQL through Dapper, and store document bytes in Azure Blob Storage.

## Alternatives

A continuously hosted ASP.NET Core API could expose the same domain and offer tighter control of process lifetime.

## Consequences

The platform shares API contracts and permission checks across clients. Function-host lifecycle and cold starts can affect latency. Relational work stays within explicit transactions, and production releases coordinate application artifacts and database migrations.

[Architecture](../architecture.md)
