## Current package: 1.1.0

**1.1.0**, published 19 September 2026, installs like WordPress: upload the `phpledger` folder into any web folder and open its address, and the installer starts by itself. It adds MariaDB 10.4+, a chosen username, an optional logo, and the first signed update metadata. [Download 1.1.0](https://github.com/phpledger/phpledger/releases/tag/v1.1.0) and its [matching media kit](https://github.com/phpledger/phpledger/releases/download/v1.1.0/phpledger-1.1.0-media-kit.zip). [[Release notes|Release-1.1.0]]. **1.0.0**, published 18 September 2026, was the first stable release.

# The path after 1.0.0

With 1.1.0 published (WordPress-style installation, MariaDB, username and logo, first signed update metadata), next is **1.1.x** fixes, **1.2** reviewed Urdu/RTL plus distribution channels (container image, Packagist, app catalogues, Softaculous/Installatron) and **1.3** reviewed Arabic/RTL and demand-led reporting refinements. Next is **1.1.1**, a patch with the corrected demo labels, the owner's demo and installer feedback, and the first packaging step described below.

**Sample companies and plugins become separate packages (owner decision, 19 September 2026).** The core package will carry the accounting application and its bundled modules only. Sample companies and plugins are built, versioned and downloaded separately from a package directory on phpledger.com, the way WordPress serves themes and plugins, or uploaded by the owner. A sample package is data only and can declare the plugins it needs, so a restaurant, pharmacy, exporter or freelancer sample arrives together with the plugin that renders it. Only the small core-accounting sample stays bundled for first-run onboarding. Restaurant POS, pharmacy POS, exporter and freelancer invoicing are planned as the first directory plugins, each with a paired sample; core, AR, AP, Inventory and Purchasing stay bundled. Design, manifest and sequence: [package directory](https://github.com/phpledger/phpledger/blob/master/docs/strategy/PLATFORM-ROADMAP.md#package-directory-plugins-and-sample-companies) and [decisions B18 and B19](https://github.com/phpledger/phpledger/blob/master/docs/strategy/DECISION-REGISTER.md#g-decisions-taken-by-the-owner-19-september-2026). The rest of the platform work (table prefix, MeekroORM, a Users module) is in the same [platform roadmap](https://github.com/phpledger/phpledger/blob/master/docs/strategy/PLATFORM-ROADMAP.md).

The direction confirmed on 15 September 2026 is **complete accounting core first, optional business modules next**, with a business API and MCP access over the same services. 1.0.0 completes the required core and read API/MCP access; it does not complete the independent-review, pilot or release-candidate gates described in [Validation](https://github.com/phpledger/phpledger/blob/master/docs/VALIDATION.md) and [Release 1.0.0](https://github.com/phpledger/phpledger/wiki/Release-1.0.0).

1.0.0 completes the bounded core implementation, required AR/AP, optional Purchasing/Inventory and bundled module lifecycle technical checks, along with browser installation and signed automatic updates. API/MCP writes are the next implementation milestone. Qualified reviews and observed pilot use remain separate, open gates.

The [[module roadmap|Module-Roadmap]] gives the detailed delivery order. [[First package|First-Package]] points to the 1.0.0 scope and remaining acceptance work.

| Stage | What it delivers | Completion gate |
|---|---|---|
| **1. Discovery and restart** | Preserved history, product scope, accounting examples, architecture, licence review and priorities | Owner/accountant decisions and source research support the scope. |
| **2. Experience and stack proof** | Selected design, onboarding/entry/report prototypes, authentication and transactions | Runtime checks and observed journeys support the design. |
| **3. Complete product slice** | Business setup, accounts, receipt/expense, journal, trial balance and reversal | Results reconcile and representative users complete the journey. |
| **4. Website and validation** | Website, isolated demo, documentation, contributor paths and pilot interest | Accurate claims and working public journeys, with reviewers and prospective pilots. |
| **5. Milestone funding** | A costed next release and verified receiving route | Licence, eligibility, budget and delivery capacity are established. |
| **6. Complete accounting core and pilots** | Statements, chart, general journals, opening/cutover, periods, cash/bank reconciliation, reports/exports and recovery | A supported core-only business completes a period; accounting review and observed usability pass. |
| **7. Extension and integration foundation** | Module/dependency contracts, company capability gates, shared master data, business API and MCP | Scoped clients, consistent results, retained history and idempotent audited commands. |
| **8. Optional business modules** | AR, AP, purchasing/inventory, tax, shop and restaurant POS, distribution and specialists | Each module passes its own accounting and operational gates. |
| **9. Further regional and multi-book support** | Reviewed profiles/adapters, approved alternative-book model, translations and multicurrency | Defined entity/period support; every book and difference reconciles. |

## Required accounting progression

Account statements, chart management, general journals, opening conversion, bank reconciliation and required AR/AP with manually configured tax are shipped in 1.0.0's core. Historical import still needs preview of mappings, errors and totals before confirmation for cases not already covered.

AR/AP open-item records, ageing and control-account reconciliation are part of the 1.0.0 core; stock valuation belongs to the optional Inventory module, also shipped. An account statement alone does not provide ageing or stock reports on its own — use AR/AP and Inventory for those.

Financial reporting uses explicit, reviewed regional entity/period profiles over a country-neutral core. Pakistan FBR is one planned connector; the product is not defined by one country. Tax research runs alongside it, covers eight countries and seven industries, and remains disabled and unreviewed. [[Tax research|Tax-Research]] explains that separate boundary.

## Optional business expansion

- **Purchasing and Inventory (shipped, optional):** products, receiving/returns, one stock location, moving weighted-average valuation and reviewed adjustments.
- **Tax (research only):** reviewed jurisdiction adapters, effective rules and immutable calculation snapshots; required before applicable production use. 1.0.0 ships only manually configured core tax codes and rates.
- **Shop POS (bundled module):** shared checkout, shop entry, returns and settlement controls. The bundled cash POS is an illustrative demonstration, not this production module.
- **Restaurant, distribution and specialists (directory plugins):** table/order/kitchen operations; route/van stock and collections; pharmacy batch/expiry; exporter documents; freelancer invoicing; jewelry pricing; membership dues; workshop jobs/parts/labour. Each ships from the package directory with a paired sample company rather than inside the core package.

The bundled core/POS lifecycle and required AR/AP are implemented. Controlled API/MCP write access remains the next implementation milestone. Optional software does not make legal obligations optional.

## Later investigations

Reviewed translations/RTL and number/date preferences must preserve stored amounts and business dates. Multicurrency needs immutable rate snapshots and reviewed rounding/revaluation. Alternative books require an approved meaning and reconciliation rules.

One **Scan document** action is planned to suggest editable fields from receipts, invoices and cheques for review before the normal save/post flow. It has no current extraction capability or next-sprint promise.

Offline synchronization, durable background events and native wrappers follow demonstrated need, with duplicate protection, recovery and authoritative posting.

Each release is scoped separately. Roadmap entries are not delivery dates, funding commitments or regulatory support claims.

[[Module roadmap|Module-Roadmap]] · [[First package|First-Package]] · [[Contributing and support|Contributing-and-Support]]

## Combined 0.2.1 preview

The owner approved combining read API/MCP, OAuth/Connections and server-side tables with four reconciled businesses, 2024–2025 history, open 2026 practice and reporting guides. The prior staged sequence is superseded. Existing accounting and POS capabilities remain included.

Each named client's compatibility requires its own executed connection and report checks. The verified-client preview can ship with unavailable clients explicitly pending. Protocol support or an OpenAPI fallback does not close those gates. The product remains country-neutral; Pakistan FBR is one planned regional connector. Next: AR, AP, distribution/updater tooling, reviewed regional connectors, inventory, shop POS, e-commerce and controlled commands.
