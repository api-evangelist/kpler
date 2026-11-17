# Kpler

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

Kpler is a commodities intelligence and maritime data platform that tracks cargoes, vessels, and trade flows across oil, refined products, LNG, LPG, and dry bulk markets. Kpler owns MarineTraffic and FleetMon (acquired 2023) and acquired Spire's maritime AIS business (2025), giving it one of the largest terrestrial and satellite AIS vessel tracking networks in the world. Its Direct Access REST APIs deliver trades, flows, vessels, port calls, freight metrics, and inventories per commodity platform, while MarineTraffic APIs deliver live vessel positions, port calls, voyages, and vessel particulars. API access is customer-gated behind an enterprise subscription, but the documentation, Python SDK, and endpoint surface are publicly published.

**Areas:** Vessel Tracking · Maritime · Commodities · Supply Chain · AIS · Trade Flows · Shipping · Energy

## Kpler on APIs.io

Everything profiled for Kpler is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/kpler/](https://apis.io/providers/kpler/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [MarineTraffic API](https://apis.io/apis/kpler/marinetraffic-api/) — MarineTraffic data services API (property of Kpler) for real-time and historical vessel tracking - current vessel positions and fleet positions, historical…
- [MarineTraffic Vessels API](https://apis.io/apis/kpler/marinetraffic-vessels-api/) — GraphQL API for vessel intelligence on 220,000+ vessels - technical particulars, dimensions, and capacity plus six levels of ownership (beneficial owner,…
- [Kpler AIS Data Feed](https://apis.io/apis/kpler/kpler-ais-data-feed/) — Global vessel-position data feed launched September 2025 (replacing MarineTraffic AIS and the acquired Spire Maritime feeds) combining terrestrial,…
- [Kpler Aggregations API](https://apis.io/apis/kpler/kpler-aggregations-api/) — Flows and other aggregated series.
- [Kpler Authentication API](https://apis.io/apis/kpler/kpler-authentication-api/) — The Authentication API from Kpler — 1 operation(s) for authentication.
- [Kpler Facts API](https://apis.io/apis/kpler/kpler-facts-api/) — Trades, vessels, and other observed fact data.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Kpler Webhooks](https://apis.io/asyncapis/kpler/kpler-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Kpler Agentic Access](https://apis.io/agentic-access/kpler/kpler-agentic-access/)

#### Collections (3)

Postman and Open Collection request collections.

- [Kpler Direct Access Aggregations API](https://apis.io/collections/kpler/open-kpler-aggregations-api/)
- [Kpler Direct Access Aggregations Authentication API](https://apis.io/collections/kpler/open-kpler-authentication-api/)
- [Kpler Direct Access Aggregations Facts API](https://apis.io/collections/kpler/open-kpler-facts-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Kpler API Rules](https://apis.io/rules/kpler/kpler-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Kpler Authentication](https://apis.io/security/kpler/kpler-authentication/)
- [Kpler Domain Security](https://apis.io/security/kpler/kpler-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Kpler Plans Pricing](https://apis.io/plans/kpler/kpler-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Kpler Rate Limits](https://apis.io/rate-limits/kpler/kpler-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Kpler Finops](https://apis.io/finops/kpler/kpler-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.kpler.com)
- [Documentation](https://developers.kpler.com/)
- [Getting started](https://help.kpler.com/en/collections/2042998-getting-started)
- [Pricing](https://www.kpler.com/internal/pricing-calculator)
- [Support](https://help.kpler.com/en/)
- [Blog](https://www.kpler.com/resources/blog)
- [Terms of service](https://www.kpler.com/company/terms-of-use)
- [GitHub](https://github.com/Kpler)
- [Status](https://status.kpler.com/)

## API Evangelist rating

**Kin Score 28.2** — thin · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 50.2 |
| Contract governance | 0.0 |
| Operational transparency | 7.9 |
| Developer ergonomics | 38.1 |
| Access clarity | 7.9 |

**Agent readiness 19.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |

**Regulatory alignment 9.8** — Energy & Utilities

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/kpler/](https://apis.io/providers/kpler/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Kpler: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/kpler/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
