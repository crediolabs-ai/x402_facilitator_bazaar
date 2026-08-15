---
title: x402 Facilitator with Stellar Bazaar - Implementation Plan
created: 2026-08-15
description: Delivery plan for the SCF #45 RFP build. Sequencing, dependencies, acceptance gates and risks. Companion to architecture.md.
tags:
  - scf
  - x402
  - bazaar
  - plan
---

# x402 Facilitator with Stellar Bazaar - Implementation Plan

## What each document holds

| Document | Holds | Authority for |
| --- | --- | --- |
| `architecture.md` | The design. Components, mechanisms, trust boundaries | How a thing works |
| SCF submission form | The deliverable list with amounts. Not in this repository | Money and the SCF-facing commitment |
| `plan.md` | This file. Sequencing, dependencies, gates, risks | When a thing is built and what proves it done |

Deliverable identifiers `D0.1` through `D3.11` are shared with the SCF
submission form. Amounts live there only, so the two cannot drift.

---

## Part 1 - Delivery model

Ten weeks from project start, in four tranches.

| Tranche | Theme | Ends | Share |
| --- | --- | --- | --- |
| #0 | Foundations, licence gate, conformance harness | On approval | 10% |
| #1 | Facilitator live on both networks, cataloging, compliance gate | Week 3 | 20% |
| #2 | Search, MCP discovery server, federation, dashboard | Week 7 | 30% |
| #3 | `upto`, upstream spec, registry, mainnet launch | Week 10 | 40% |

### How the work is staffed

One engineer, working with three specialised agents. The engineer directs them,
reviews their output, and owns every line that ships.

| Surface | Built by |
| --- | --- |
| Facilitator, `upto` contract, settlement path | Engineer |
| Tests, conformance runs, evaluation harness | Agent, reviewed by the engineer |
| Search retrieval and ranking | Agent, reviewed by the engineer |
| Documentation, SDK helpers, dashboard | Agent, reviewed by the engineer |
| `scheme_upto_stellar.md`, upstream engagement | Standards lead |

---

## Part 2 - Tranches

### Tranche #0 - Foundations (on approval)

**Goal.** A repository that can accept code, and gates that reject the wrong code.

| ID | Deliverable | Effort | Depends on |
| --- | --- | --- | --- |
| D0.1 | Public Apache-2.0 repository, licence gate in CI | Low | Award |
| D0.2 | Conformance harness, spec-change watcher | Medium | D0.1 |
| D0.3 | Infrastructure baseline, KMS signing, status endpoint | Medium | D0.1 |

**Completion.**

- Repository public under Apache-2.0.
- A deliberately introduced AGPL dependency fails CI.
- The spec watcher opens an issue on a test commit.
- The status endpoint returns live figures.

### Tranche #1 - Facilitator and cataloging (week 3)

**Goal.** Payments settle on both networks, and paying a service lists it.

| ID | Deliverable | Effort | Depends on |
| --- | --- | --- | --- |
| D1.1 | `/verify`, `/settle`, `/supported` on both networks | High | D0.3 |
| D1.2 | Channel-account pool | Low | D1.1 |
| D1.3 | Compliance gate, tier 1 plus provider adapter | Medium | D1.1 |
| D1.4 | Automatic cataloging on settlement, seller-binding signature | High | D1.1 |
| D1.5 | `GET /discovery/resources` with the spec filters | Low | D1.4 |
| D1.6 | `POST /catalog/register`, the paid registration path | Low | D1.4 |

**Completion.**

- An unmodified canonical client completes an `exact` payment on both networks.
- A settled transaction hash is published per network.
- `/supported` matches the x402.org Stellar entry shape.
- A service that settles appears in `/discovery/resources` with no manual step.
- A listing forged under another seller's `payTo` is rejected with a reason code.
- A screened decline returns its reason without submitting a transaction.
- A seller with no prior customer registers by paying `POST /catalog/register`, and the listing is searchable.

### Tranche #2 - Discovery (week 7)

**Goal.** An agent finds a service it had never heard of, and pays it.

| ID | Deliverable | Effort | Depends on |
| --- | --- | --- | --- |
| D2.1 | `GET /discovery/search`, three-signal ranking, cursor | High | D1.5 |
| D2.2 | Search-quality evaluation harness in CI | Medium | D2.1 |
| D2.3 | MCP discovery server, `search` and `paid_call` | Medium | D2.1 |
| D2.4 | Federation, ingest and export | Medium | D1.5 |
| D2.5 | Transparency dashboard | Low | D1.4 |
| D2.6 | Seller and buyer SDK helpers | Low | D1.4 |

**Completion.**

- An agent finds a service by capability shape and pays it with no prior integration.
- The eval harness runs in CI, and a deliberately degraded ranking fails the build.
- Published scores carry corpus size and eval-set version.
- Peer listings appear labelled by source and are not re-exported.
- The dashboard is public.

### Tranche #3 - Metered payment and launch (week 10)

**Goal.** Pay for what was used, under a policy, on mainnet.

| ID | Deliverable | Effort | Depends on |
| --- | --- | --- | --- |
| D3.1 | `upto` Soroban contract | High | D1.1 |
| D3.2 | `upto` in the facilitator and `@x402/stellar` | Medium | D3.1 |
| D3.3 | `scheme_upto_stellar.md` contributed upstream | Medium | D3.1 |
| D3.4 | Spending-policy integration on a smart account | Medium | D3.2 |
| D3.5 | On-chain registry, Merkle root per epoch | Medium | D1.4 |
| D3.6 | Role-based developer documentation | Medium | D2.3 |
| D3.7 | Two end-to-end worked examples | Low | D3.4 |
| D3.8 | Test suite and full conformance run | Medium | D3.2, D2.3 |
| D3.9 | Security review support | Medium | D3.2 |
| D3.10 | Mainnet launch, v1.0 | Low | D3.9 |
| D3.11 | Twelve-month maintenance, hosting, fee float | Low | D3.10 |

**Completion.**

- An unmodified client completes an `upto` payment on `stellar:pubnet` with `actual` below `max_amount`, hash published.
- An over-draw fails closed, failing hash published.
- An agent completes discover, policy, pay and log with no human present.
- An attempt to exceed the per-transaction ceiling fails at the chain.
- `scheme_upto_stellar.md` submitted upstream, and either merged or architecturally approved by a maintainer.
- The spec states the sub-invocation departure from the `exact` rules, and why.
- A settle-time `amount` below the authorized maximum settles; one above it fails closed.
- Every Critical and High review finding remediated and re-reviewed.
- Documentation live in the Stellar Developer Docs.

---

## Part 3 - Quality gates

Each gate runs in CI and blocks a release.

| Gate | Rejects |
| --- | --- |
| Licence allow-list | AGPL-3.0 and any strong copyleft, in npm and Rust |
| Conformance suite | A wire format the unmodified canonical client cannot use |
| Spec watcher | A silent upstream change to the discovery or scheme paths |
| Search evaluation | A ranking regression against the held-out judgement set |
| Reason codes | A rejection carrying a null reason |
| Soroban simulation | An `upto` authorization that would settle outside its ceiling |

---

## Part 4 - Risk register

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Fee float drained by settlements that fail after submission | Medium | High. The hosting float pays for other people's failures | `/settle` simulates before submitting, so a payload that would fail is rejected at no cost (D1.1). Per-caller rate limiting, and a spend ceiling on the fee account (D0.3) |
| D2.1 search and D1.4 seller binding are underestimated | High | High. Both are load-bearing and neither is a solved pattern | Search runs as its own workstream from week 3. The week 5 ranking check is a go or no-go on dense embeddings |
| Review capacity bounds throughput | High | High. Agent output arrives faster than one engineer can review it | Review is scheduled work, not overhead. If a tranche slips, the cut order in Part 6 applies from the top |
| The `upto` sub-invocation departure is refused upstream | Medium | High. The spec is reworked, or `upto` ships without upstream blessing | Decided: stay buyer-funded and document the departure up front. Pre-funding was rejected because it takes custody. Nothing else in the build waits on the merge |
| Security review booked late | Medium | High. Launch waits behind it | Book at award. Scope fixed and narrow. Code freeze for the contract at week 8 |
| Upstream merge slower than 10 weeks | Medium | Low. Only D3.3 is affected | Acceptance is submitted plus architecturally approved. No other deliverable waits on it |
| `signAuthEntry` in `@crediolabs/agent-web-wallets` rejected by a live host | Medium | High. The buyer-side primitive fails | Proven on testnet before the build starts. It is byte-identical to the stellar-sdk reference but has not yet been accepted by a live Soroban host |
| Cold-start leaves the catalog thin | Medium | Medium. Search looks empty at launch | A seller can register by paying the catalog, so a listing does not require a prior customer. Worked examples seed the first entries |
| Search quality judged against a small corpus | Medium | Medium. Scores overstate quality | Publish corpus size and eval-set version with every score. Switch metrics above roughly 50 listings |
| Provider coverage of Soroban `C...` addresses stays unconfirmed | Medium | Low. Tier 2 covers less than an operator expects | Screen the controlling `G...` key, which is where sanctions attach. State the limit in the operator guide |
| Stellar protocol upgrade during the build | Low | Medium. Resource limits or XDR shift | Pin `@x402/stellar` and `@stellar/stellar-sdk` per release. Upgrade compatibility testing is in D3.11 |
| Issuer freezes a payer mid-flight | Low | Low. A settlement fails after verification | Distinct reason code, separate from a screening decline. Documented as an agent-handled case |

---

## Part 5 - Triggers and decisions

Each row is a date, a test, and the decision taken if the test fails. Deciding
these now costs nothing. Deciding them in week 9 costs the launch.

| Trigger | Decision |
| --- | --- |
| End of week 3, tranche #1 acceptance not met | Apply the cut order from the top. Report it in the monthly update |
| End of week 2, `signAuthEntry` is rejected by a live host on a smart account | Ship classic keypair signing for v1.0. Document the smart-account gap and keep it in v1.1 |
| End of week 5, ranking sits below target on the held-out set | Drop dense embeddings from v1. Ship lexical plus structural through reciprocal rank fusion, and keep the `partialResults` path |
| End of week 8, the `upto` contract is not frozen | Launch `exact` only on mainnet, and hold `upto` for the first point release |

## Part 6 - Cut order

| Order | Cut | What is lost | Required by the RFP |
| --- | --- | --- | --- |
| 1 | D3.5 on-chain registry | Proof of catalog state without the operator | No. Named a stretch in the architecture |
| 2 | D2.4 federation | Reach into other facilitators' catalogs | Interoperability is asked for. Export alone still answers it |
| 3 | D2.5 transparency dashboard | Public price, uptime and latency figures | No |
| 4 | D1.3 tier 2 screening | Transaction screening. Sanctions screening stays | No |

---

## Part 7 - References

Every link checked on 2026-08-15.

### x402 protocol

| What it answers | Link | Serves |
| --- | --- | --- |
| The specification | https://github.com/x402-foundation/x402/blob/main/specs/x402-specification-v2.md | All |
| Shared `exact` rules, including the Stellar constraints on auth entries | https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact.md | D1.1 |
| Stellar rules for `exact` | https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_stellar.md | D1.1, D3.3 |
| The `upto` scheme, and the structure ours must follow | https://github.com/x402-foundation/x402/blob/main/specs/schemes/upto/scheme_upto.md | D3.1, D3.3 |
| `upto` on EVM | https://github.com/x402-foundation/x402/blob/main/specs/schemes/upto/scheme_upto_evm.md | D3.3 |
| `upto` on SVM | https://github.com/x402-foundation/x402/blob/main/specs/schemes/upto/scheme_upto_svm.md | D3.3 |
| Discovery: both endpoints, resource shape, soft-drop, `EXTENSION-RESPONSES` | https://github.com/x402-foundation/x402/blob/main/specs/extensions/bazaar.md | D1.4, D1.5, D2.1 |
| The conformance suite to run and extend | https://github.com/x402-foundation/x402/tree/main/e2e | D0.2, D3.8 |
| `@x402/stellar`, the settlement package consumed | https://registry.npmjs.org/@x402/stellar | D1.1 |
| Network identifiers such as `stellar:pubnet` | https://namespaces.chainagnostic.org/stellar/caip2 | D1.1 |
| Coinbase CDP Bazaar. A vendor service, not the reference implementation | https://docs.cdp.coinbase.com/x402/buyer/discover-services | D2.1 |

### Stellar and Soroban

| What it answers | Link | Serves |
| --- | --- | --- |
| The authorization framework | https://developers.stellar.org/docs/learn/fundamentals/contract-development/authorization | D3.1 |
| `require_auth_for_args` and the auth entry tree | https://docs.rs/soroban-sdk/latest/soroban_sdk/auth/ | D3.1 |
| Signing auth entries rather than whole transactions | https://developers.stellar.org/docs/build/guides/freighter/sign-auth-entries | D1.1, D3.4 |
| Custom accounts and `__check_auth` | https://developers.stellar.org/docs/build/guides/auth/check-auth-tutorials | D3.4 |
| Fee-bump transactions | https://developers.stellar.org/docs/build/guides/transactions/fee-bump-transactions | D1.1 |
| Sponsored reserves, which paying a fee is not | https://developers.stellar.org/docs/build/guides/transactions/sponsored-reserves | D1.1 |
| SEP-41 token interface | https://stellarprotocol.xyz/sep/sep-0041 | D1.1 |
| CAP-73, creating a trustline from inside Soroban | https://stellarprotocol.xyz/cap/cap-0073 | D3.7 |
| State archival, TTL and entry lifetime | https://developers.stellar.org/docs/learn/fundamentals/contract-development/storage/state-archival | D3.1, D3.5 |
| Resource limits, fees and metering | https://developers.stellar.org/docs/learn/fundamentals/fees-resource-limits-metering | D3.1, D3.4 |
| `simulateTransaction`, run before every submission | https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/simulateTransaction | D1.1 |
| `sendTransaction` | https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/sendTransaction | D1.1 |
| `getLedgerEntries`, used to read config and registry state | https://developers.stellar.org/docs/data/apis/rpc/api-reference/methods/getLedgerEntries | D3.5 |
| Channel accounts for parallel submission | https://developers.stellar.org/docs/build/guides/transactions/channel-accounts | D1.2 |
| Verifying a trustline before payment | https://developers.stellar.org/docs/build/guides/basics/verify-trustlines | D1.1 |
| Clawback and freeze, the issuer controls | https://developers.stellar.org/docs/build/guides/transactions/clawbacks | D1.1 |

### Search, evaluation and agent interface

| What it answers | Link | Serves |
| --- | --- | --- |
| Reciprocal rank fusion, how the three signals combine | https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf | D2.1 |
| BM25, the lexical signal | https://en.wikipedia.org/wiki/Okapi_BM25 | D2.1 |
| nDCG, the ranking metric above roughly 50 listings | https://en.wikipedia.org/wiki/Normalized_discounted_cumulative_gain | D2.2 |
| Model Context Protocol specification | https://modelcontextprotocol.io/specification/2026-07-28 | D2.3 |

### Compliance

| What it answers | Link | Serves |
| --- | --- | --- |
| The sanctions list, human readable | https://ofac.treasury.gov/specially-designated-nationals-and-blocked-persons-list-sdn-human-readable-lists | D1.3 |
| The data files to ingest and refresh | https://ofac.treasury.gov/sanctions-list-service | D1.3 |
| OFAC guidance on virtual currency | https://ofac.treasury.gov/faqs/topic/1626 | D1.3 |

### Infrastructure and licensing

| What it answers | Link | Serves |
| --- | --- | --- |
| Workers platform | https://developers.cloudflare.com/workers/ | D0.3 |
| Workers limits | https://developers.cloudflare.com/workers/platform/limits/ | D0.3 |
| Scheduled jobs, for the spec watcher and registry epochs | https://developers.cloudflare.com/workers/configuration/cron-triggers/ | D0.2, D3.5 |
| Secrets handling | https://developers.cloudflare.com/workers/configuration/secrets/ | D0.3 |
| Postgres-compatible store | https://developers.cloudflare.com/hyperdrive/ | D0.3 |
| Apache-2.0, the licence the repository ships under | https://www.apache.org/licenses/LICENSE-2.0 | D0.1 |
| AGPL-3.0, what the gate rejects | https://www.gnu.org/licenses/agpl-3.0.en.html | D0.1 |
| SPDX identifiers, the allow-list is written against these | https://spdx.org/licenses/ | D0.1 |
| `cargo-deny`, the Rust gate | https://embarkstudios.github.io/cargo-deny/ | D0.1 |
| `license-checker`, the npm gate | https://registry.npmjs.org/license-checker | D0.1 |
