# SolarEdge

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

SolarEdge Technologies provides a cloud-based Monitoring API that enables web services and third-party applications to access real-time and historical solar production data stored on the SolarEdge monitoring server. The REST API delivers site energy measurements, power flow data, inverter technical telemetry, battery storage status, equipment inventory, and environmental benefit metrics for SolarEdge-connected systems. Authentication is handled via an API key generated through the SolarEdge monitoring portal, and all requests are made over HTTPS with responses returned in JSON format. The platform supports both site-level and account-level queries, with bulk call options allowing developers to retrieve data across multiple sites in a single request. SolarEdge serves residential, commercial, and utility-scale solar installations globally, making their API central to energy management integrations, home automation platforms, and fleet monitoring solutions.

**Areas:** Solar · Energy · Monitoring · PV · Inverters · Renewable Energy · IoT · Clean Energy

## SolarEdge on APIs.io

Everything profiled for SolarEdge is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/solar-edge/](https://apis.io/providers/solar-edge/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [SolarEdge Accounts API](https://apis.io/apis/solar-edge/solar-edge-accounts-api/) — Account and sub-account management
- [SolarEdge Energy API](https://apis.io/apis/solar-edge/solar-edge-energy-api/) — Energy production measurements and time-frame energy
- [SolarEdge Environmental API](https://apis.io/apis/solar-edge/solar-edge-environmental-api/) — Environmental benefit metrics
- [SolarEdge Equipment API](https://apis.io/apis/solar-edge/solar-edge-equipment-api/) — Inverters, batteries, meters, sensors, and inventory
- [SolarEdge Power API](https://apis.io/apis/solar-edge/solar-edge-power-api/) — Power measurements and power flow
- [SolarEdge Sites API](https://apis.io/apis/solar-edge/solar-edge-sites-api/) — Site list and site-level data
- [SolarEdge Storage API](https://apis.io/apis/solar-edge/solar-edge-storage-api/) — Battery storage data
- [SolarEdge Version API](https://apis.io/apis/solar-edge/solar-edge-version-api/) — API version information
- [SolarEdge Account API](https://apis.io/apis/solar-edge/solar-edge-account-api/) — Account hierarchy.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [solaredge-monitoring](https://apis.io/servers/solar-edge/solaredge-monitoring/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SolarEdge Agentic Access](https://apis.io/agentic-access/solar-edge/solar-edge-agentic-access/)

#### JSON Schema (23)

The data models the API reads and writes.

- [AccountListResponse](https://apis.io/schemas/solar-edge/solar-edge-account-list-response/)
- [ApiVersionResponse](https://apis.io/schemas/solar-edge/solar-edge-api-version-response/)
- [ComponentsListResponse](https://apis.io/schemas/solar-edge/solar-edge-components-list-response/)
- [CurrentPowerFlowResponse](https://apis.io/schemas/solar-edge/solar-edge-current-power-flow-response/)
- [DataPeriodResponse](https://apis.io/schemas/solar-edge/solar-edge-data-period-response/)
- [SolarEdge Energy Measurement](https://apis.io/schemas/solar-edge/solar-edge-energy/)
- [EnergyDetailsResponse](https://apis.io/schemas/solar-edge/solar-edge-energy-details-response/)
- [EnergyResponse](https://apis.io/schemas/solar-edge/solar-edge-energy-response/)
- [EnvironmentalBenefitsResponse](https://apis.io/schemas/solar-edge/solar-edge-environmental-benefits-response/)
- [EquipmentChangeLogResponse](https://apis.io/schemas/solar-edge/solar-edge-equipment-change-log-response/)
- [InventoryResponse](https://apis.io/schemas/solar-edge/solar-edge-inventory-response/)
- [SolarEdge Inverter Telemetry](https://apis.io/schemas/solar-edge/solar-edge-inverter/)
- [InverterTechnicalDataResponse](https://apis.io/schemas/solar-edge/solar-edge-inverter-technical-data-response/)
- [MetersResponse](https://apis.io/schemas/solar-edge/solar-edge-meters-response/)
- [PowerDetailsResponse](https://apis.io/schemas/solar-edge/solar-edge-power-details-response/)
- [PowerResponse](https://apis.io/schemas/solar-edge/solar-edge-power-response/)
- [SensorListResponse](https://apis.io/schemas/solar-edge/solar-edge-sensor-list-response/)
- [SolarEdge Site](https://apis.io/schemas/solar-edge/solar-edge-site/)
- [SiteDetailsResponse](https://apis.io/schemas/solar-edge/solar-edge-site-details-response/)
- [SiteListResponse](https://apis.io/schemas/solar-edge/solar-edge-site-list-response/)
- [SiteOverviewResponse](https://apis.io/schemas/solar-edge/solar-edge-site-overview-response/)
- [StorageDataResponse](https://apis.io/schemas/solar-edge/solar-edge-storage-data-response/)
- [SupportedVersionsResponse](https://apis.io/schemas/solar-edge/solar-edge-supported-versions-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Solar Edge Context](https://apis.io/jsonld/solar-edge/solar-edge-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [SolarEdge Monitoring API Vocabulary](https://apis.io/vocabularies/solar-edge/solar-edge-vocabulary/)

#### Examples (5)

Example requests and responses.

- [SolarEdge Energy Example](https://apis.io/examples/solar-edge/solar-edge-energy-example/)
- [SolarEdge Env Benefits Example](https://apis.io/examples/solar-edge/solar-edge-env-benefits-example/)
- [SolarEdge Power Flow Example](https://apis.io/examples/solar-edge/solar-edge-power-flow-example/)
- [SolarEdge Site List Example](https://apis.io/examples/solar-edge/solar-edge-site-list-example/)
- [SolarEdge Site Overview Example](https://apis.io/examples/solar-edge/solar-edge-site-overview-example/)

#### Collections (9)

Postman and Open Collection request collections.

- [SolarEdge Monitoring Account API](https://apis.io/collections/solar-edge/open-solar-edge-account-api/)
- [SolarEdge Monitoring Accounts API](https://apis.io/collections/solar-edge/open-solar-edge-accounts-api/)
- [SolarEdge Monitoring Accounts Energy API](https://apis.io/collections/solar-edge/open-solar-edge-energy-api/)
- [SolarEdge Monitoring Accounts Environmental API](https://apis.io/collections/solar-edge/open-solar-edge-environmental-api/)
- [SolarEdge Monitoring Accounts Equipment API](https://apis.io/collections/solar-edge/open-solar-edge-equipment-api/)
- [SolarEdge Monitoring Accounts Power API](https://apis.io/collections/solar-edge/open-solar-edge-power-api/)
- [SolarEdge Monitoring Accounts Sites API](https://apis.io/collections/solar-edge/open-solar-edge-sites-api/)
- [SolarEdge Monitoring Accounts Storage API](https://apis.io/collections/solar-edge/open-solar-edge-storage-api/)
- [SolarEdge Monitoring Accounts Version API](https://apis.io/collections/solar-edge/open-solar-edge-version-api/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [SolarEdge Monitoring Overlay](https://apis.io/overlays/solar-edge/solar-edge-monitoring-overlay/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [SolarEdge — jsonschema rules](https://apis.io/rules/solar-edge/solar-edge-jsonschema-spectral-rules/)
- [SolarEdge API Rules](https://apis.io/rules/solar-edge/solar-edge-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [SolarEdge Authentication](https://apis.io/security/solar-edge/solar-edge-authentication/)
- [SolarEdge Domain Security](https://apis.io/security/solar-edge/solar-edge-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [SolarEdge Plans Pricing](https://apis.io/plans/solar-edge/solar-edge-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [SolarEdge Rate Limits](https://apis.io/rate-limits/solar-edge/solar-edge-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [SolarEdge Finops](https://apis.io/finops/solar-edge/solar-edge-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.solaredge.com)
- [Documentation](https://knowledge-center.solaredge.com/sites/kc/files/se_monitoring_api.pdf)
- [Getting started](https://api-docs.solaredge.com/docs/developer-platform/3dvsxljtyueo1-getting-started)
- [API reference](https://api-docs.solaredge.com/)
- [Pricing](https://www.solaredge.com/us/commercial/developer)
- [Sign up](https://monitoring.solaredge.com/solaredge-web/p/login)
- [Support](https://www.solaredge.com/us/service/support)
- [Blog](https://www.solaredge.com/us/solaredge-blog)
- [Terms of service](https://www.solaredge.com/us/legal/eula)
- [Privacy policy](https://www.solaredge.com/us/legal/privacy-policy)
- [GitHub](https://github.com/SolarEdge)

## API Evangelist rating

**Kin Score 44.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 65.8 |
| Contract governance | 14.4 |
| Operational transparency | 11.9 |
| Developer ergonomics | 45.2 |
| Access clarity | 40.4 |

**Agent readiness 34.0** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 15.6** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/solar-edge/](https://apis.io/providers/solar-edge/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SolarEdge: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/solar-edge/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
