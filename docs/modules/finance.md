# Finance and accounting

**Status — Core workflows deployed. MT940 per-transaction exclusions reached production.**

The module records income, expenses and statutory funds. An invoice PDF is stored in Azure Blob Storage, with its record and attachment metadata in Azure SQL. An accountant-facing view and monthly document packages support bookkeeping handoff.

## MT940 import

1. Parse the bank statement and show its operations in a review screen.
2. Let the operator inspect duplicate candidates and exclude selected new operations.
3. Validate the statement and commit the selected new operations. Record the exclusions in the audit trail and import confirmation.

Separating parsing, operator review and commit makes the import repeatable and gives the operator a chance to resolve ambiguities. The December 2026 production rollout confirmed per-transaction exclusion support in the deployed CRM. Additional accounting improvements are tracked individually. Deployment verification is pending for expanded matching, bulk transfers and attachment preview.

## Engineering evidence

The codebase includes parser unit tests, SQL integration scenarios and frontend specifications for the import review. Production deployment is supported by release pipelines and recorded release verification.

[CRM](crm.md) · [SOR settlements](sor.md) · [Document boundaries](../security.md#document-and-deployment-boundaries)
