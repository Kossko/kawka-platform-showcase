# Model Context Protocol connectors

## Microsoft To Do

**Status — In progress. Local tests passed.**

The Azure Functions connector exposes nine Model Context Protocol (MCP) tools for Microsoft To Do through Microsoft Graph. They cover list discovery, search, task creation and updates, checklist management, completion and deletion.

The local validation record reports 32 passing tests. Deployment in Azure and end-to-end verification with a real Microsoft To Do account remain open.

## Python MCP lab

**Status — Prototype.**

I built a small Python MCP server as a hands-on learning project while preparing for the Microsoft AI-103 exam. It is a standalone lab. The KAWKA runtime uses the [OpenClaw board connector](../ai-agents.md#cyfromir-and-crm-boards) for its CRM integration.
