# Mobilna.KAWKA

**Status — Expo demo built. Native integration in progress.**

Mobilna.KAWKA targets Android and iPhone. The demo covers stall sales, stock checks, receipts, expense submission and attachments. It uses local demo data and marks exported receipts as demonstration documents.

The integration implementation uses React Native and TypeScript with Microsoft Entra ID Authorization Code with PKCE. The app supplies the user's access token to the existing CRM REST API for authorized inventory, receipt and finance operations. The mobile app uses public-client authentication.

The demo and its domain tests are present in the repository. The native integration is in local changes. Native redirect registration and an end-to-end read and write test against the CRM remain open.

[SOR](sor.md) · [Finance](finance.md) · [Entra ID decision](../decisions/ADR-002-entra-id-authentication.md)
