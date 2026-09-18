## Current preview: 0.6.0-preview

[Download 0.6.0-preview](https://github.com/rmak78/phpledger/releases/tag/v0.6.0-preview) and its [matching media kit](https://github.com/rmak78/phpledger/releases/download/v0.6.0-preview/phpledger-0.6.0-preview-media-kit.zip). The release rebuilds the PHP interface with a workspace sidebar, compact server-side lists, posting/correction previews, atomic multi-item allocation and gross-profit presentation. Compiled CSS is included; no Node is needed on the host. The PHP/MeekroDB architecture and central immutable posting model remain.

This remains a development preview. Full visual/accessibility acceptance, field-level validation consistency and nested source-action returns remain unfinished. Mobile refinement and dark mode are deferred. No accounting sign-off, country certification or WCAG certification is claimed. Back up and rehearse restoration before a 0.5 upgrade; migrations 029-031 are applied in order. Use the release's INSTALL.md and UPGRADE.md. Earlier version-specific sections below are historical context.

# Core accounting and optional modules

The 0.2.1-preview package combines the existing accounting core with read API/MCP, OAuth/Connections, server-side tables and four multi-year synthetic businesses. It includes thirteen migrations. Only individually tested clients enter the verified compatibility matrix; other clients remain pending.

The core is country-neutral and useful with optional modules disabled. Regional connectors, product workflows and client interfaces reuse the same identities, company/book permissions, fixed-precision money and posting service.

## Delivery order

1. Extend the scoped read API/MCP client matrix from the versions actually verified in 0.2.1.
2. AR, then AP, with reconciled customer/vendor open items and cutover adoption.
3. Distribution packaging and updater: Softaculous, Installatron, Docker Hub, Packagist and the planned browser installer.
4. Regional tax/e-invoicing connector framework. Pakistan FBR is one planned connector alongside ZATCA, UAE Peppol PINT and Oman. Define contracts before AR/AP schemas; enable applicable reviewed rules before affected production use.
5. Purchasing/inventory and costing.
6. Shop POS, then e-commerce/storefront.
7. Controlled API/MCP commands with explicit authority and durable retry receipts.
8. Restaurant, distribution operations and specialist modules.

Urdu then Arabic/RTL with English fallback, owner/partner equity reporting and phone-friendly entry remain planned cross-cutting work. Native desktop/Android clients remain planned paid add-ons over the API/MCP contracts. Offline means queued drafts; only the server posts, controls periods and reverses.

The installer-created customer website is parked. Khata is a reserved, optional unposted-subledger concept; formalisation uses normal accounting services. No module may hide posted entries or create a second ledger. [[Licensing]] requires advance declaration of future commercial modules; none is declared by this maintenance release.

See the [detailed module roadmap](https://github.com/rmak78/phpledger/blob/master/docs/MODULE-ROADMAP.md), [installer plan](https://github.com/rmak78/phpledger/blob/master/docs/INSTALLER.md) and [[Roadmap]]. Accounting review, access isolation, exact reconciliation, installation/recovery and observed use remain acceptance gates.
