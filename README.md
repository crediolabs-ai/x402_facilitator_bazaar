# x402 Facilitator with Stellar Bazaar

An x402 facilitator for Stellar, and the Bazaar discovery layer that lets an agent
find, price and pay for a service it was never integrated with.

Submitted to the Stellar Community Fund #45 RFP Track, *X402 Facilitator with
Bazaar (discovery) support*. This repository currently holds the design and the
delivery plan. Implementation lands here at award.

By [CredioLabs.ai](https://crediolabs.ai/), incubated by
[Untangled Finance](https://untangled.finance/).

## Documents

| Document | Holds |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | The design. Components, mechanisms, trust boundaries |
| [`docs/plan.md`](docs/plan.md) | Sequencing, dependencies, acceptance gates, risks, cut order |

## What it builds

Stellar settles x402 payments today through the Apache-2.0 `@x402/stellar`
package. Two capabilities are absent, and this work adds both.

- **Discovery.** No endpoint lets an agent search for a Stellar-denominated paid
  service. The Bazaar catalogs a listing when a payment settles, serves
  `GET /discovery/resources` with the spec filters, and adds
  `GET /discovery/search` over a natural-language query.
- **Metered payment.** No `upto` scheme exists for Stellar. A buyer authorises a
  ceiling and pays only what was used, enforced by a Soroban contract rather
  than trusted to the agent. The Stellar scheme specification is contributed
  upstream as `scheme_upto_stellar.md`.

Settlement is consumed from `@x402/stellar`, not rewritten.

## Licence

Apache-2.0. See [LICENSE](LICENSE).

Every dependency is checked in CI against a permissive allow-list, and the build
fails on AGPL-3.0 or any strong copyleft, so the code stays usable both as a
hosted service and as something anyone can fork and self-host.
