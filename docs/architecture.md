---
title: x402 Facilitator with Stellar Bazaar - Technical Plan and Architecture
created: 2026-08-12
last_updated: 2026-08-15
status: draft
description: Architecture for the SCF #45 RFP-Track submission - x402 facilitator with Stellar Bazaar discovery. Companion to plan.md.
tags:
  - scf
  - x402
  - bazaar
  - architecture
---

# x402 Facilitator with Stellar Bazaar

Stellar settles x402 payments today. `@x402/stellar` (Apache-2.0) implements the
`exact` scheme on both networks.

Two capabilities are absent:

1. **Discovery.** No endpoint lets an agent search for a Stellar-denominated paid service.
2. **Metered payment.** No `upto` scheme exists for Stellar.

This grant builds both, and contributes the `upto` spec upstream. Settlement is
consumed from `@x402/stellar`, not rewritten.

- [At a glance](#at-a-glance)
- [Already shipped](#already-shipped)
- [1. Facilitator](#1-facilitator)
- [2. Bazaar](#2-bazaar)
- [3. `upto`](#3-upto)
- [4. Compliance gate](#4-compliance-gate)
- [5. Operations](#5-operations)
- [6. Conformance and licence](#6-conformance-and-licence)

Delivery phasing and estimates are tracked separately.

---

## At a glance

| Piece | Does | Runs |
| --- | --- | --- |
| `/verify` `/settle` `/supported` | The x402 surface | off chain |
| Catalog | Stores a listing when a payment settles | off chain |
| `/discovery/resources` | Filtered browsing | off chain |
| `/discovery/search` | Natural-language ranking | off chain |
| MCP server | Search and paid-call proxy for agent runtimes | off chain |
| Compliance gate | Screens the payer, and the seller at listing | off chain |
| `upto` contract | Enforces `actual <= max`, pays the named recipient | on chain |
| Registry (stretch) | Anchors a catalog commitment | on chain |
| `scheme_upto_stellar.md` | Upstream spec | x402 Foundation |

```mermaid
flowchart LR
  subgraph buyer["BUYER"]
    direction TB
    policy["Spending policy<br/>picks max_amount"]
    signer["Signer"]
    sdk["Buyer + agent helpers"]
    policy --> signer --> sdk
  end

  subgraph fac["FACILITATOR"]
    direction TB
    subgraph core["wrapper over @x402/stellar"]
      verify["POST /verify"]
      settle["POST /settle"]
      supported["GET /supported<br/>exact + upto"]
    end
    compliance["Compliance gate<br/>OFAC + KYT"]
    subgraph bazaar["Bazaar"]
      catalog[("Catalog")]
      resources["GET /discovery/resources"]
      search["GET /discovery/search"]
    end
    mcp["MCP server"]
    verify --> compliance --> settle
    settle -.->|"store listing"| catalog
    catalog --> resources
    catalog --> search --> mcp
  end

  subgraph chain["STELLAR"]
    sac["SEP-41 token"]
    upto_c["upto contract"]
    registry["registry (stretch)"]
  end

  subgraph up["UPSTREAM (x402 Foundation)"]
    pkg["@x402/stellar"]
    spec["scheme_upto_stellar.md"]
  end

  seller["SELLER"]
  peers["Peer facilitators"]

  pkg --> core
  spec -.->|"defines"| upto_c
  sdk -->|"1 search"| mcp
  seller -->|"2 HTTP 402"| sdk
  sdk -->|"3 signed authorization"| verify
  settle -->|"4a exact"| sac
  settle -->|"4b upto"| upto_c
  sac -->|"5 pay"| seller
  upto_c -->|"5 pay"| seller
  catalog -.->|"per epoch"| registry
  fac <-->|"federation"| peers
```

### Payment flow

```mermaid
sequenceDiagram
  autonumber
  participant P as Spending policy
  participant A as Agent
  participant B as Bazaar
  participant S as Seller
  participant F as Facilitator
  participant C as upto contract

  A->>B: search "Blend pool health data on Stellar"
  B-->>A: ranked listings + call shape
  A->>S: call the endpoint
  S-->>A: 402 + terms
  A->>P: request authority
  P-->>A: signed authorization<br/>recipient + asset + ceiling
  A->>S: retry with authorization
  S->>F: POST /verify
  F-->>S: valid, screened
  S->>F: POST /settle with actual usage
  F->>C: submit
  C-->>F: actual ≤ ceiling, paid the named recipient
  F-->>S: tx hash
  S-->>A: the data
  F->>B: store the listing
```

- The seller holds no keys and pays no fee.
- The buyer signs once, for one seller and one ceiling.
- The seller is listed by being paid. Registration is optional.

---

## Already shipped

| Evidence | Detail |
| --- | --- |
| SCF #44 award | OZ Accounts Policy Builder. Tranche #1 complete (verified 2026-07-27). Tranche #2 in review. Mainnet demo July 2026 |
| 4 MIT npm packages | `@crediolabs/policy-synth`, `policy-builder-mcp`, `policy-builder-cli` at 0.1.18; `agent-web-wallets` at 0.1.0 |
| MCP server on Stellar | `policy-builder-mcp`: `record_transaction`, `synthesize_policy`, `simulate_policy`, `verify_policy`, `install_policy` |
| x402 in production | OctoPos serves x402 subscription payments, authorized via Freighter. RMS API exposes an x402 flow |
| Listed by SDF | OctoPos in the Stellar Developer Docs, analytics platforms |
| Soroban audit | Veridise, Untangled Vault, May 2025. Report published, findings fixed |
| Deny-case harness | 18 dimensions against the 7 required by SCF #44 |

### What does not exist yet

Checked 2026-08-13.

| Gap | Evidence |
| --- | --- |
| No facilitator serves Stellar mainnet | x402.org carries `stellar:testnet` only. Coinbase CDP does not carry Stellar |
| `upto` has no Stellar scheme | The upstream `upto` directory holds `scheme_upto.md`, `scheme_upto_evm.md` and `scheme_upto_svm.md` |

---

## 1. Facilitator

### Surface

| Endpoint | Behaviour |
| --- | --- |
| `POST /verify` | Validates the auth entry: signature covers the declared call, asset, amount and recipient; not replayed; not expired. Runs the compliance gate |
| `POST /settle` | Verifies independently, simulates, then submits and pays the network fee |
| `GET /supported` | Advertises `kinds`, the required `signers` map of CAIP-2 pattern to signer address, and `extra: {areFeesSponsored: true}` |

Both networks, `stellar:testnet` and `stellar:pubnet`.

### Fees

**Problem.** An agent holds the payment asset, not XLM. Every Stellar
transaction costs a fee in XLM, so the agent cannot submit its own payment.

**Solution.** Consent and submission are separated. The buyer signs an
authorization entry. The facilitator wraps that entry in a transaction it
sources, and the source pays the fee.

```mermaid
sequenceDiagram
    participant B as Buyer
    participant F as Facilitator
    participant N as Stellar
    B->>B: Sign the auth entry only
    Note over B: No fee. Sequence number untouched
    B->>F: Invocation as base64 XDR
    F->>F: Rebuild the transaction, own account as source
    F->>N: Sign the envelope and submit
    Note over F,N: The source pays, so the facilitator pays
```

| Step | Handling |
| --- | --- |
| Client signs | Authorization entries, never the transaction |
| Client sends | The invocation as base64 XDR. A client-supplied source naming the facilitator is rejected |
| Facilitator rebuilds | The transaction with its own account as source, preserving operations and auth entries |
| Facilitator pays | The fee, as source of the submitted transaction. Fee-bump optional, for throughput |
| Advertised as | `extra: {areFeesSponsored: true}` |

Signing auth entries rather than the transaction admits both classic `G...`
keypairs and `C...` smart accounts. A contract account holds no sequence number,
so it cannot sign a whole transaction.

**Fees are not reserves.** Stellar uses the word sponsorship for account
reserves, which is a different mechanism.

| Cost | Who pays |
| --- | --- |
| Transaction fee | The facilitator, by sourcing the transaction |
| Account and trustline reserves | The account owner. Section 4 covers what follows |

| Property | Detail |
| --- | --- |
| Signers accepted | Classic keypairs and custom `__check_auth` accounts |
| Assets | Any SEP-41 token, USDC by default, 7-decimal handling |
| Custody | None. The facilitator is never the source of funds. Tampering fails signature verification |
| Fees | Testnet free. Mainnet takes a flat per-settlement fee, configurable, removable by a self-hoster |
| Caller controls | Authentication, metering and rate limiting, all configurable |
| Deployment | Hosted and self-hosted, including self-facilitation inside a resource server |

x402 forbids modifying payment amounts, so a percentage take rate cannot be
expressed in-protocol.

### Throughput

A pool of channel accounts issues transactions in parallel, so bursty agent
traffic does not serialise behind one sequence number.

| Property | Handling |
| --- | --- |
| Pool size | Configured. Sized to peak concurrent settlements, not to average load |
| All accounts busy | `/settle` queues briefly, then returns a retryable reason rather than blocking |
| Funding | Each account holds XLM, because it sources transactions and therefore pays fees. A low-balance alarm fires before the floor |
| Sequence numbers | Increment per transaction. They are not a depleting resource |

### Soroban resource limits

Each settlement runs inside the per-transaction read, write, instruction and
memory budgets.

| Path | On-chain work |
| --- | --- |
| `exact` | One SEP-41 transfer |
| `upto` | Auth-entry verification, nonce write, comparison, transfer |
| `upto` under a spending policy | The above, plus predicate evaluation in the same transaction |

Policy is data read by one audited interpreter, not code deployed per policy.
Evaluation cost therefore scales with the number of predicates. An oversized
policy fails at simulation, not at settlement.

---

## 2. Bazaar

### 2.1 Cataloging

```mermaid
flowchart LR
  s1["Seller adds<br/>x402 middleware"] --> s2["Seller declares<br/>discovery metadata<br/>in its 402 response"]
  s2 --> s3["First buyer pays"]
  s3 --> s4[("Listing stored")]
  s4 -.->|"EXTENSION-RESPONSES"| s5["Seller told<br/>it landed"]
```

Steps 1 and 2 are one-time seller work. Step 3 onward is automatic.

| Step | Behaviour |
| --- | --- |
| Trigger | The `PaymentPayload` carries the discovery extension |
| Validation | `info` is validated against the supplied `schema` |
| Resource types | HTTP endpoints, and MCP tools keyed on `resource.url` plus `input.toolName` |
| Dynamic routes | `routeTemplate` is the catalog key, so `/users/:userId` is one listing rather than one per value. Absent means the concrete path is the key |
| Result | Reported to the seller through the `EXTENSION-RESPONSES` header |
| Second path | Paid registration, below. Secondary |

**Shape validation.** Clients echo the `resource` block into the payload, so
metadata arrives attacker-controlled.

| Check | Rule |
| --- | --- |
| Soft-drop | Per the discovery spec |
| `routeTemplate` | Percent-decoded **before** traversal checks |
| URLs | Absolute only |
| `$ref` | Same-document only |
| `info.input.type` | Required |

**Seller binding.** The discovery extension carries no identity proof on `payTo`,
`serviceName` or `routeTemplate`. Shape validation alone therefore does not stop
one seller listing under another's `payTo`.

The catalog therefore requires a signature: the canonicalised listing body signed
by the key controlling the advertised `payTo` account, verified at ingest.
Listings failing verification are rejected with a reason code. The signing key is
one the seller already holds. The advertised `payTo` is screened at ingest, so
listing is closed to a sanctioned account as well as payment.

**Registering without a first customer.** Cataloging on settlement needs a
settlement. A service with no customers yet cannot be found, and cannot get a
customer until it is found.

**Solution.** The catalog is itself an x402 resource. A seller pays it once, and
the payment carries the listing.

```mermaid
sequenceDiagram
    participant S as Seller
    participant C as Catalog
    S->>C: POST /catalog/register
    C-->>S: 402, terms
    S->>C: Retry, signed, listing in the discovery extension
    C->>C: Verify, settle, catalog
    C-->>S: 200, EXTENSION-RESPONSES
```

| Property | Handling |
| --- | --- |
| Path reused | The discovery extension, so cataloging runs one code path, not two |
| Anti-spam | A listing costs a settled payment |
| Receipts | A separate operator account, never a facilitator operational address |
| Identity | The ingest signature above. Paying from the advertised `payTo` proves control on its own |
| Price | Free on testnet. Configurable on mainnet, and set low while the catalog is young |

Automatic cataloging stays the primary path. This one exists so a new seller is
not required to find a customer first.

### 2.2 `GET /discovery/resources`

Browses the catalog by exact-match filter. Used when an agent already knows what
it wants, for example every endpoint priced in USDC on pubnet.

| Filter | Matches |
| --- | --- |
| `type` | Resource type, `http` or `mcp` |
| `payTo` | Seller's receiving account |
| `scheme` | Payment scheme, for example `exact` |
| `network` | CAIP-2 network, for example `stellar:pubnet` |
| `extensions` | Extensions the listing declares |
| `limit` / `offset` | Page size and position |

Response carries the spec envelope and pagination. Maximum page size and the
retention window for stale listings are operator settings, documented in the
operator guide.

### 2.3 `GET /discovery/search`

Takes a natural-language query and returns ranked listings, each with the schema
needed to call it.

The Bazaar extension defines both discovery endpoints as optional. x402.org
serves neither today, so this ships Stellar search first.

```
GET /discovery/search?query=blend pool health data on stellar&limit=5
```

```json
{
  "items": [
    {
      "resourceUrl": "https://api.example.com/pools/{poolId}/balance-sheet",
      "method": "GET",
      "description": "Blend pool balance sheet: supplied, borrowed, utilisation, backstop",
      "inputSchema": { "poolId": { "type": "string", "description": "Blend pool contract id" } },
      "accepts": [
        { "scheme": "exact", "network": "stellar:pubnet", "asset": "USDC",
          "amount": "50000", "payTo": "GABC...", "maxTimeoutSeconds": 60 }
      ],
      "score": 0.81
    }
  ],
  "corpusSize": 412,
  "partialResults": false,
  "pagination": { "limit": 5, "cursor": "eyJzIjowLjgxLCJpZCI6..." }
}
```

The `inputSchema` and `accepts` block are what let an agent call and pay for the
endpoint without documentation.

**Ranking.** Three signals combined with reciprocal rank fusion. None acts as a
filter.

| Signal | Reads | Weakness it carries |
| --- | --- | --- |
| Structural | `inputSchema` and `outputSchema` by field name, type and description | Schemas are often absent early, so as a filter it would return nothing |
| Lexical (BM25) | Name, description, per-parameter descriptions | Misses paraphrase |
| Semantic | Dense embeddings over description text | Descriptions are short, seller-written and attacker-controlled |

The query is converted to a capability signature (required inputs, expected
outputs) and matched against the structural index. v1 extracts entities and types
and matches them against indexed field names, types and descriptions.

**Pagination.** Fusion produces an order, not a stable key, and new listings
arrive during paging. The cursor holds the query, the fused score, the last
listing id and the ranking parameters. The next page resumes at that score and
id, so results are neither skipped nor repeated. A page cannot be replayed under
a different weighting.

**Response states.**

| State | Response |
| --- | --- |
| Normal | Ranked items, `partialResults: false` |
| Semantic index rebuilding | Ranked on lexical signal only, `partialResults: true` |
| No match | Empty `items` with a reason code |

Every response carries `score` and `corpusSize`. A caller can then tell a strong
match in a large catalog from the best of a thin one.

**Evaluation.**

| Practice | Effect |
| --- | --- |
| Queries written by people who have not read the listings | Prevents circular tests |
| Graded judgements, held-out split excluded from tuning | Stops the score measuring the tuning |
| MRR and Success@k under ~50 listings; nDCG@10 and recall@20 above | Metric sized to the corpus |
| Eval runs per release, ranking regression fails the build | Catches drift |
| Score published with corpus size and eval-set version | A score against 40 and against 4,000 listings are different claims |
| Real queries sampled from the log, stripped, judged in batches | Set tracks live usage |
| Zero-result queries and unpaid results added deliberately | Highest-value cases |

The harness, query set and judgements ship in the public repository.

**Current state of search across live facilitators.**

| Facilitator | Networks | `/discovery/resources` | `/discovery/search` | Checked |
| --- | --- | --- | --- | --- |
| x402.org | Stellar testnet, Base, Solana, Algorand, Aptos, Hedera, XRPL | 404 | 404 | 2026-08-12 |
| GoPlausible | Base, Solana, Algorand | 200, 50 entries | 404 | 2026-08-12 |
| This build | Stellar testnet and pubnet | planned | planned | - |

### 2.4 Agent access

An agent reaches the Bazaar through the MCP server, inside its own runtime.

```mermaid
flowchart LR
  agent["Agent runtime"] -->|"natural language"| tool["MCP: search"]
  tool --> search["GET /discovery/search"]
  search -->|"listings + inputSchema + accepts"| agent
  agent -->|"chosen listing"| proxy["MCP: paid-call proxy"]
  proxy -->|"402, sign, retry"| seller["Seller endpoint"]
  proxy -->|"resource or typed failure"| agent
```

| Tool | Input | Output |
| --- | --- | --- |
| `search` | Natural-language query, optional filters | Ranked listings, `inputSchema`, `accepts`, `score`, `corpusSize` |
| `paid_call` | A listing and its arguments | The resource, or a typed failure |

`paid_call` runs the discover, pay, retry loop and re-signs against the terms
returned at call time, never a cached price. Failures are typed because the
agent's next action differs by case:

| Failure | Agent's next action |
| --- | --- |
| `no_trustline` | Onboard the trustline, then retry |
| `screening_declined` | Choose a different seller |
| `authorization_expired` | Re-sign |
| `ceiling_exceeded` | Raise the ceiling within policy, or stop |
| `settlement_failed` | Retry or escalate |

The same pattern runs in production today in `@crediolabs/policy-builder-mcp`:
natural-language input, a typed tool surface, and a human approval step before an
on-chain action.

### 2.5 Federation

**Problem.** A catalog holding only what its own operator saw is a small catalog,
and a Stellar service listed nowhere else is hard to find.

**Solution.** Listings are exchanged with peer facilitators in both directions,
with a trust boundary between what we observed and what a peer claims.

**Outbound.** Listings are exported in the discovery extension's resource shape
unmodified: `resourceUrl`, `method`, `description`, `mimeType`, and an `accepts`
array with `scheme`, `network`, `asset`, `amount`, `payTo`, `maxTimeoutSeconds`.
Stellar appears as another CAIP-2 network value, so a multi-chain catalog ingests
it through its existing path. One live peer catalog returns 50 entries in this
shape across Base, Solana and Algorand (2026-08-12).

**Inbound.** Peer catalogs are ingested on a schedule, deduplicated on canonical
`resourceUrl` plus `method`, and labelled with source and time seen.

| Property | Our listing | Federated listing |
| --- | --- | --- |
| Seller binding verified here | yes | no |
| Counts toward pricing-trust signals | yes | no |
| Re-exported to peers | yes | no |

Federated entries are not re-exported, so a listing cannot circulate the mesh and
be counted twice.

**Spec tracking.** A CI task watches the x402 specification repository under the
discovery and scheme paths and opens an issue on change. The conformance suite
runs per release and on a schedule against the canonical client and the public
baseline. Wire-format changes block a release.

### 2.6 Registry (stretch)

**Problem.** The catalog runs on one operator's infrastructure. A seller cannot
prove their listing was in it, and nobody can detect a listing being quietly
edited or dropped.

**Solution.** An optional Soroban contract that publishes a hash of catalog state
each epoch. A seller presenting an inclusion proof against that hash shows what
the catalog contained, without the operator's cooperation.

| Property | Detail |
| --- | --- |
| What is stored | A Merkle root per epoch, plus epoch number and timestamp |
| What is not stored | Listings. The off-chain index remains the source of truth |
| Read path | Discovery never reads the chain |
| Write path | One transaction per epoch. Settlement never touches the registry, so marginal on-chain cost per payment is zero |
| Rent | One fixed-size entry per epoch. The current root is extended by the job that writes it. Expired epochs do not invalidate a published proof |
| Cost borne by | The operator. Cadence is configurable; anchoring can be disabled without affecting discovery |

This gives verifiability, not permanence. Soroban state carries rent and can be
evicted, so the registry is not an archive.

---

## 3. `upto`

**Problem.** A metered service does not know the price until the work is done:
tokens consumed, rows returned, compute used. Under `exact` the seller must fix a
price in advance and overcharge, or deliver first and hope to be paid.

**Solution.** `upto` lets the buyer sign one authorization for a ceiling. The
seller then settles the actual amount, up to that ceiling.

`exact` is specified for Stellar and consumed from `@x402/stellar`. `upto` has
EVM and SVM specs and no Stellar one, so this build adds the contract, the
mechanism and the spec.

The design ships a Soroban contract because SEP-41 allowances alone cannot bind
the recipient or guarantee single settlement.

### 3.1 Mechanism

Everything known at signing time is authorized. Only `actual` is unknown when the
client signs.

| Element | Handling |
| --- | --- |
| Signed | A Soroban auth entry over `(recipient, asset, max_amount)` via `require_auth_for_args` |
| Unsigned | `actual`, supplied at execution |
| Contract check | `actual <= max_amount`; pays exactly `recipient` in exactly `asset`; otherwise fails closed |
| Replay | Soroban nonce, ephemeral entry, consumed atomically. A replay fails with `ExistingValue` |
| Rounding | Raw 7-decimal units, rounded down on payment |

Signing `max_amount` alone would leave the recipient unbound, and a substituted
recipient would still satisfy `actual <= max_amount`.

A metered call, end to end.

```mermaid
sequenceDiagram
  autonumber
  participant A as Agent
  participant S as Seller
  participant F as Facilitator
  participant C as upto contract
  S-->>A: 402, ceiling 0.05 USDC, upto contract address
  A->>A: Policy approves the ceiling
  A->>S: Auth entry signed over recipient, asset, 0.05
  Note over A,S: actual is unsigned. It does not exist yet
  S->>S: Serves the request, 0.017 USDC of usage
  S->>F: settle, amount 0.017
  F->>F: Re-verify against 0.05, then simulate
  F->>C: pay recipient, asset, max 0.05, actual 0.017
  C-->>F: within ceiling, paid the named recipient, nonce burnt
```

**Settle-time amount.** The base scheme makes `PaymentRequirements.amount`
phase-dependent, and it is how the seller reports usage.

| Phase | `amount` carries |
| --- | --- |
| Verify | The maximum the client authorized |
| Settle | The actual charge, measured by the seller |

The signature is re-verified against the authorized maximum, never against the
settle-time amount.

**What the ceiling does not do.** A seller may settle anything up to the ceiling,
and no on-chain check knows what was consumed. The ceiling bounds the loss, it
does not price the work. Advertised against settled price per seller is
published, so a seller that always charges the ceiling is visible.

**Front-running.** The signature fixes recipient, asset and ceiling, and the
nonce burns on first use. An observer who races a pending authorization cannot
redirect it, raise the amount or settle it twice. The failed submission costs a
network fee, which the facilitator sponsors. The settlement path holds no
ordering-dependent price and no shared pool.

**Expiration.** The exact scheme bounds an auth entry at `currentLedger +
ceil(maxTimeoutSeconds / estimatedLedgerSeconds)`, with a 5-second fallback.
Above that sits the ledger-level ceiling, `max_entry_ttl`, 3,110,400 ledgers on
mainnet, about 180 days.

A signed authorization is live until it expires, capped at `max_amount`. The SDK
helper defaults to the latest ledger plus 100.

**Verified against the host.** The signed authorization covers the contract
address, the function name and the args vector. Tests against `soroban-sdk`
27.0.2 show three results.

| Case | Result |
| --- | --- |
| Args vector binds `(recipient, asset, max_amount)`, attacker substitutes the recipient | Fails closed |
| Same call with the authorized recipient | Succeeds |
| Args vector binds `max_amount` alone, attacker substitutes the recipient | Succeeds, so the cap-only form is unsafe |

An entry naming one contract does not verify against another. `actual` above
`max_amount` fails closed.

**Prior art.** We run the authorize-over-a-cap pattern on Stellar mainnet today,
in a contract that enforces `amount <= cap`. That one is a self-withdrawal, so it
does not bind a third-party recipient. Binding the recipient is the new work.

### 3.2 Spending policy

**Problem.** `upto` caps one payment. It does not decide what that cap should be,
and an agent left to pick its own ceiling is not bounded by anything.

**Solution.** An OpenZeppelin smart account carries a policy that picks
`max_amount` from a budget before anything is signed, and refuses to sign outside
it.

```mermaid
flowchart LR
  budget["budget, per-seller caps,<br/>allow lists"] --> policy["policy picks max_amount"]
  policy --> account["smart account gates<br/>__check_auth"]
  account --> sig["signed authorization"]
  sig --> contract["contract checks<br/>actual ≤ max, recipient"]
  contract --> paid(["paid"])
  contract -.->|"over ceiling or<br/>wrong recipient"| denied(["fails closed"])
```

| Stage | Runs | Bypassable by a compromised agent |
| --- | --- | --- |
| Policy picks `max_amount` | Off chain, in the owner's tooling | yes |
| `__check_auth` refuses to sign outside policy | In the smart account | yes |
| Contract checks ceiling and recipient | Soroban host, at execution | **no** |

Off-chain policy bounds mistakes. On-chain enforcement bounds a compromised
agent. The guarantee holds without trusting the agent, the facilitator or any
operator.

A signed `upto` entry is a single-use credential: one recipient, one asset, one
ceiling, one expiry, consumed by the nonce. It is not standing access to a
balance.

| Limit | Detail |
| --- | --- |
| Per transaction, not aggregate | Repeated conforming payments stay within policy. Aggregate enforcement needs a cumulative accumulator in contract state, out of v1 scope |
| No recall | A signed authorization cannot be cancelled before expiry, which is why expiry is short |

The same accumulator is the primitive `batch-settlement` needs.

Scheme selection is dispatch on the `scheme` field. `/supported` advertises the
set from configuration. The `upto` contract owns its own state. A later scheme
therefore adds a handler rather than changing the settlement path.

### 3.3 `scheme_upto_stellar.md`

The Stellar spec for `upto`, following the 9-section structure of
`scheme_exact_stellar.md` and carrying over `extra: {areFeesSponsored}` and
`payload: {transaction: "<base64 XDR>"}`.

**Proposed `extra`.** A buyer signs an authorization naming the `upto` contract,
and no fixed `PaymentRequirements` field carries that address. EVM puts the
equivalent in `extra`. The shape below is a proposal, open until the spec is
reviewed.

| Field | Status | Carries |
| --- | --- | --- |
| `uptoContract` | Required | The contract the authorization names. Without it a buyer cannot sign |
| `areFeesSponsored` | Required | Carried over from `exact` |
| `validAfterLedger` | Optional | A not-before bound, which Soroban has no native equivalent for |

The base scheme requires a time bound. Stellar meets it without a `deadline`
field, because a Soroban auth entry already carries
`signatureExpirationLedger`. Single use is met by the Soroban nonce, in place of
the Permit2 nonce named in the base scheme.

**Departure from the `exact` rules.** A buyer-funded transfer requires a
sub-invocation in the signed tree, which the Stellar rules for `exact` forbid.
The spec states the departure and the reason: the sub-invocation is the payment
itself, not an added operation. Pre-funding the contract would avoid it only by
taking custody of buyer funds.

Contributed through the x402 Technical Steering Committee. SDF's Governing Board
seat is available to unblock maintainer review. Manrui Tang leads the
contribution. This is the only upstream commitment in this build.

---

## 4. Compliance gate

**Problem.** An operator serving institutions or RWA issuers has two questions
about a paying account. Is it sanctioned, and where has its money been? A
Stellar address answers neither on its own.

**Solution.** Both are asked at `/verify`, before settlement. Configurable and
removable, so an operator carrying no such obligation switches it off.

| Question | What it is called | What it compares | Answer |
| --- | --- | --- | --- |
| Is this account sanctioned | Sanctions screening, against the US Treasury Office of Foreign Assets Control list | The address against a published list | Yes or no |
| Where has this money been | Transaction screening, known as know your transaction, or KYT | The account's transaction history against theft, mixers and sanctioned counterparties | A risk score, with the path that produced it |

The first is a list lookup, so it is free and runs offline. The second traces
fund flows, so it needs a commercial provider and a live connection. That
difference sets the tiers.

| Tier | Answers | Source | Cost | Offline |
| --- | --- | --- | --- | --- |
| 1, default on | Is this account sanctioned | US Treasury OFAC SDN list, refreshed on a schedule, served locally | free | yes |
| 2, optional | Where has this money been | Provider adapter. Chainalysis announced upgraded Stellar support in February 2026 covering smart-contract assets. TRM Labs lists Stellar | operator's contract | no |

Tier 1 being free and offline is what lets a self-hoster run the service without
a commercial contract.

```mermaid
flowchart LR
  v["POST /verify"] --> g{"Screening"}
  g -->|"clear"| s["POST /settle"]
  g -->|"hit"| d["Decline with a reason code"]
  d -.-> n["Nothing submitted<br/>no fee spent"]
```

| Property | Detail |
| --- | --- |
| Position | At `/verify`, before `/settle`, so a decline costs no fee |
| Caching | Clean results cached for at least one hour. A hit is never cached |
| Flags | `compliance.enabled`, `compliance.provider`, `compliance.onHit`, `compliance.failureMode` (default `closed`) |
| Scope | The signer's `G...` key. A smart account is screened through the party controlling it, since sanctions attach to that party and not to a contract |
| Second point | The advertised `payTo` at catalog ingest, against the same tier 1 list. A sanctioned account cannot be listed |
| Declines | Return a structured reason code |

**What screening does not establish.**

| Limit | Detail |
| --- | --- |
| Not identity | Screening an account is not KYC. It does not identify the party behind an address |
| Fresh addresses | An account with no history clears both checks |
| Contract addresses | The `C...` address itself is not screened. Provider coverage of Soroban addresses is unconfirmed |

The hook sits at `/verify` from the first release, so enabling the gate later is
configuration rather than rework.

### 4.1 Two failure modes the issuer controls

Asset issuers hold controls the facilitator cannot see or override. Each produces
a distinct rejection an agent has to handle.

**Issuer freeze.** An issuer can freeze a trustline or claw back a balance. For
USDC those flags belong to Circle, and no API or event stream exposes a freeze in
advance. A payment can therefore pass `/verify` and be refused at `/settle`
because the payer was frozen in between. Simulation catches it before submission,
so the refusal costs no fee. It returns its own reason code, separate from a
screening decline.

**Absent trustline.** An account needs a trustline to a SEP-41 asset before it
can receive it. The first payment to a new seller can fail on this alone.

**CAP-73** (*"Allow SAC to create G-account balances"*, implemented in Protocol
26) adds a `trust` function so a trustline can be created from inside Soroban.

| Fact | Consequence |
| --- | --- |
| Calling `trust` needs no authorization | The trustline owner must still authorize creation via `require_auth` |
| The owner pays the base reserve | Sponsorship does not cover this reserve |

A seller cannot be onboarded silently. They authorize once and hold the reserve.

**Authline** is the awarded answer to the Trustline Onboarder RFP and is building
the ecosystem standard. Seller helpers here detect the absent trustline and
return a reason separating `no_trustline` from `settlement_failed`, then hand off
to Authline where the issuer supports it. Both worked examples start from an
account with no trustline.

---

## 5. Operations

### Decentralization

| Property | Detail |
| --- | --- |
| Licence | Permissive, self-hostable |
| Custody | None. Cannot settle more than a client authorized |
| Catalog | Federates. No single index is authoritative |
| Scheme work | Contributed upstream |
| Centralized | Catalog hosting, mitigated by federation and self-hosting |

Components are integrated rather than rebuilt, which keeps the audited surface to
one new contract: settlement is consumed, signing sits behind an interface with
three implementations, and the discovery index stays off chain.

### Infrastructure

Cloudflare Workers, monitored, with an on-call owner. Self-hosters need a Node
runtime, a Postgres-compatible database and a Stellar RPC endpoint. `@x402/stellar` and `@stellar/stellar-sdk` are pinned per release.
No third-party analytics. Only settlement-required data is retained.

**Key management.** The channel-account pool and the fee-sponsorship account hold
operational keys. Signing is KMS-backed, each pool account carries a spend
ceiling, keys rotate on a schedule, and an incident playbook covers compromise.

### Availability

Public endpoints target 99 percent or better uptime, measured by a public status
endpoint reporting verifications served, error rate and latency p50/p95.
`/verify` and discovery queries target p95 under 500 ms. `/settle` is bounded by
ledger close, about 5 seconds.

| Degraded component | Behaviour |
| --- | --- |
| Settlement (RPC or channel pool unhealthy) | `/verify` keeps answering. `/settle` fails closed with a reason. The RPC pool fails over between providers first |
| Indexing | `/discovery/resources` serves from the catalog. `/discovery/search` returns `partialResults` on lexical ranking |

OctoPos serves a public REST API in production and the RMS API runs on Cloudflare
Workers against Stellar mainnet. Neither carries an audited uptime history. The
status endpoint publishes measured figures from the first release.

### Maintenance

Conformance is maintained for 12 months after v1.0: tracking the discovery spec,
keeping the conformance suite green against the canonical client on both
networks, and shipping updates when the wire format changes. A maintainer and a
successor are named, and the handover path for `scheme_upto_stellar.md` is
documented.

Project status is published monthly in the repository, and mirrored to a Matrix
room.

### Audit

| Subject | Status |
| --- | --- |
| Untangled Vault, Stellar | Audited by Veridise, May 2025. Report published, findings fixed |
| SCF #44 synthesizer | Independent audit in progress |
| The cap-pattern contract cited in §3.1 | Deployed, not audited |
| This build | Third-party review of the settlement path, auth-entry validation, the discovery trust boundary and the `upto` contract, before the mainnet production tag |

The Veridise findings shaped later work: the authorization-bypass and
storage-key-scoping failures found there are what the SCF #44 deny-case harness
tests for by name.

### Documentation

Three role-based paths, Seller, Buyer and agent, Operator, each ending in a
runnable testnet example, contributed to the Stellar Developer Docs. Structure
follows the Algorand x402 developer hub. The acceptance test is docs to a paid,
discoverable endpoint in under an hour, timed against a developer who has not
seen them.

A recorded walkthrough covers one payment end to end, including the over-draw
case failing closed.

**Worked examples.**

1. An existing read-only Stellar data endpoint gains x402 pricing and the
   discovery extension. It appears in the catalog on first settlement, and an
   agent with no prior knowledge of it finds and pays it.
2. An agent holding only a facilitator URL finds a metered service by capability
   shape. A policy picks `max_amount`, and settlement lands at actual usage below
   the ceiling.

### Adoption

Seller helpers reduce integration to a declaration, and a gateway path makes an
existing API payable without changing the origin service.

| Signing path | Case |
| --- | --- |
| Classic keypair with `authorizeEntry` | Headless agent |
| Custom `__check_auth` smart account | Where a spending policy sits |
| Browser SDK | Agent acting for a human. `@crediolabs/agent-web-wallets`, MIT on npm |

Freighter is the first wallet integration, since OctoPos already uses it for x402
payment authorization.

**Initial catalog.** Three sources populate it before third-party adoption:
federation from peers, our own services listing themselves through the ordinary
settle path, and the two worked examples built as listings. Entries seeded from
our own services are labelled as such.

---

## 6. Conformance and licence

**Problem.** A facilitator can settle correctly and still be unusable, because a
stock x402 client fails against a non-conformant wire format. Separately, one
copyleft dependency makes the code unusable as a hosted service.

**Solution.** Each acceptance item runs as a CI job, and a licence gate fails the
build on a disallowed licence.

| Acceptance item |
| --- |
| Unmodified canonical client completes a payment on both networks |
| `/supported` emits the Stellar extra contract including `areFeesSponsored` |
| Spec `payload: {transaction}` accepted verbatim |
| x402 repo e2e suite passes on both networks |
| A settled transaction hash published per network per scheme |
| A non-null reason on every rejection |

**Licence gate.** `license-checker` for npm, `cargo-deny` for Rust, in CI. The
build fails on anything outside the allow-list.

| | |
| --- | --- |
| Allow | Apache-2.0, MIT, BSD-2-Clause, BSD-3-Clause, ISC, Unlicense, CC0-1.0 |
| Deny | AGPL-3.0 and any strong copyleft |

The OpenZeppelin Relayer x402 plugin is AGPL-3.0-or-later and is excluded, along
with its SDK. That repository is not opened.

Two dependency traps:

- Elasticsearch is excluded. The Elastic Licence is not OSI-approved. The lexical index uses an Apache-2.0 engine instead, such as OpenSearch or Tantivy.
- Embedding and reranker **weights** carry a licence separate from the inference
  code, and several popular weights are CC-BY-SA or non-commercial. Apache-2.0
  weights are required, whichever route is taken, with the weight licence
  recorded in the SBOM. The service runs on Workers, so the embedding route is a
  hosted inference API rather than in-process inference.

**Reference baseline.** `GET https://x402.org/facilitator/supported`, HTTP 200.

| Observation | Value | Checked |
| --- | --- | --- |
| Stellar entry | `{"scheme":"exact","network":"stellar:testnet","extra":{"areFeesSponsored":true}}` | 2026-08-12 |
| `upto` | Served on `eip155:84532` only | 2026-08-12 |
| `batch-settlement` | Served on `eip155:84532` only | 2026-08-12 |
| `stellar:pubnet` | No entry | 2026-08-12 |

The Stellar entry fixes the contract `/supported` must match.

---

## What each piece enforces

| Piece | Enforces | Does not enforce |
| --- | --- | --- |
| Facilitator (off chain) | Signature validity, replay, expiry, screening | The payment ceiling |
| Spending policy (off chain) | What the account will sign | Anything after the signature |
| `upto` contract (on chain) | `actual <= max_amount`, exact recipient, single use | Aggregate spend across transactions |
| Catalog (off chain) | Listing shape, seller binding on locally observed listings | Federated listings beyond their origin's claim |
| Registry (on chain, stretch) | That a catalog state existed at an epoch | Listing correctness, and permanence |
