# SOR craft consignment

**Status — Deployed on an NVIDIA Jetson edge device.**

SOR tracks makers' agreements, consignment registers, stock, receipts, settlement statements and payouts. A single receipt can include items from multiple makers. The service validates available stock before recording sales.

| Event | Result |
| --- | --- |
| A consignment register is signed | Its goods are admitted into stock. |
| A sale is recorded | Stock is consumed and the sale is attributed to the appropriate makers. |
| A settlement statement is accepted | The CRM finance module records a corresponding expense. |
| The expense is paid | The payout can be recorded in the settlement workflow. |

The service uses TypeScript, NestJS and a SQL Server-compatible database. Docker Compose places the ARM64 application and PDF rendering on the edge device. The device uses native Chromium via Puppeteer and connects to an external SQL store. The service is reached over a private network.

Tests exercise business rules around stock, consignment and settlement. The [edge deployment decision](../decisions/ADR-004-sor-on-edge-device.md) describes the platform and support trade-offs.

[Finance](finance.md) · [Mobile sales](mobile.md)
