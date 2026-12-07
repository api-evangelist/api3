# API3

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

API3 is a first-party blockchain oracle network that connects real-world APIs directly to smart contracts without intermediary nodes. Its core technology is Airnode, a serverless oracle node that API providers operate themselves, cryptographically signing data before serving it on-chain. The API3 Market enables dApp developers to subscribe to managed decentralized APIs (dAPIs) — aggregated, multi-source data feeds covering 150+ price pairs across 40+ EVM chains — without speaking to a sales rep or signing a contract. API3's OEV (Oracle Extractable Value) mechanism captures MEV that traditionally leaks to bots around oracle updates and redistributes 80% of that revenue to the dApps reading the feeds, creating a net-positive oracle revenue model. The DAO governs the network via staked API3 tokens.

**Areas:** Blockchain · Oracle · Decentralized · Data Feed · Price Feeds · Web3 · DeFi · Smart Contracts · OEV · dAPI

## API3 on APIs.io

Everything profiled for API3 is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/api3/](https://apis.io/providers/api3/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [API3 dAPI Data Feeds](https://apis.io/apis/api3/dapi-data-feeds/) — Managed decentralized API (dAPI) data feeds sourced directly from first-party oracle nodes operated by the data providers themselves. Each feed aggregates…
- [API3 OEV Rewards](https://apis.io/apis/api3/oev-rewards/) — Oracle Extractable Value (OEV) Rewards is API3's revenue-sharing mechanism for dApps that integrate OEV-enabled Api3ReaderProxyV1 proxy contracts. When…
- [API3 Airnode HTTP Gateway](https://apis.io/apis/api3/airnode-http-gateway/) — The Airnode HTTP gateway exposes a REST endpoint that allows authorized callers to query an Airnode operator's API data off-chain without sending a…
- [API3 Airnodes API](https://apis.io/apis/api3/api3-airnodes-api/) — Airnode address discovery
- [API3 Signed Data API](https://apis.io/apis/api3/api3-signed-data-api/) — Reading and writing cryptographically signed oracle data
- [API3 Status API](https://apis.io/apis/api3/api3-status-api/) — Health and deployment information

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [API3 Agentic Access](https://apis.io/agentic-access/api3/api3-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [AirnodeListResponse](https://apis.io/schemas/api3/api3-airnode-list-response/)
- [BatchInsertRequest](https://apis.io/schemas/api3/api3-batch-insert-request/)
- [BatchInsertResponse](https://apis.io/schemas/api3/api3-batch-insert-response/)
- [SignedDataResponse](https://apis.io/schemas/api3/api3-signed-data-response/)
- [StatusResponse](https://apis.io/schemas/api3/api3-status-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Api3 Context](https://apis.io/jsonld/api3/api3-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [API3 Signed Airnodes API](https://apis.io/collections/api3/open-api3-airnodes-api/)
- [API3 Signed Airnodes Signed Data API](https://apis.io/collections/api3/open-api3-signed-data-api/)
- [API3 Signed Airnodes Status API](https://apis.io/collections/api3/open-api3-status-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [API3 API Rules](https://apis.io/rules/api3/api3-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [API3 Authentication](https://apis.io/security/api3/api3-authentication/)
- [API3 Domain Security](https://apis.io/security/api3/api3-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [API3 Plans](https://apis.io/plans/api3/api3-plans/)

#### Rate limits (1)

Published request limits.

- [API3 Rate Limits](https://apis.io/rate-limits/api3/api3-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [API3 Finops](https://apis.io/finops/api3/api3-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://api3.org/)
- [Documentation](https://docs.api3.org/)
- [Getting started](https://docs.api3.org/dapps/quickstart/index.html)
- [Blog](https://blog.api3.org/)
- [Terms of service](https://api3.org/terms-and-conditions)
- [Privacy policy](https://api3.org/privacy-policy)
- [GitHub](https://github.com/api3dao)

## API Evangelist rating

**Kin Score 31.5** — thin · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 57.1 |
| Contract governance | 0.0 |
| Operational transparency | 10.5 |
| Developer ergonomics | 40.5 |
| Access clarity | 7.9 |

**Agent readiness 23.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | verified |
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
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |

**Regulatory alignment 16.7** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/api3/](https://apis.io/providers/api3/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for API3: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/api3/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
