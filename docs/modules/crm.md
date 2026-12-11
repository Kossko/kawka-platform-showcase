# CRM and task boards

**Status — In production.**

The Angular portal supports membership administration, member dues, role management and task boards. Dues workflows include assessments, payment recognition and waivers. Boards support cards, checklists, assignees, comments, mentions, attachments and notifications.

The frontend uses Angular 19, Angular Material, NGXS and Tailwind CSS. The C# backend runs as Azure Functions on .NET 8 and stores relational state in Azure SQL through Dapper. Microsoft Entra ID supplies identity. Roles and board membership govern the operation the API permits.

The same board domain is available to approved agent applications through a versioned API. Its batch contract applies related changes inside one SQL transaction. Test cases cover board isolation and read-only access as well as rollback and replay.

[AI agents](../ai-agents.md) · [Identity and authorization](../security.md) · [Finance](finance.md)
