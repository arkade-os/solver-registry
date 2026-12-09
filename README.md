# Arkade Solver Registry

A community-maintained registry of solver markets for Arkade Intents, in the
spirit of [token lists](https://tokenlists.org/): a public, forkable
curation that wallets subscribe to — not a gatekeeper. Solvers publish a
small JSON card describing the pairs, fees, and limits they quote; CI
reduces each network's cards into one flat, sorted index that clients fetch
from a single URL. See
[`docs/arkade-discovery-spec.md`](docs/arkade-discovery-spec.md) for the
full protocol.

Markets span two shapes under one schema. **Spot markets** trade Arkade
balances against each other, priced from a pinned feed and filled
non-interactively from the arkd stream. **Corridor markets** trade an Arkade
balance against another rail — a Lightning payment (`bolt11`) or an L1
output (`bitcoin`): same card, same index, same `fee_bps` ranking, but the
price of a same-asset corridor is identically 1 (no feed) and trades are
negotiated per-trade over RFQ via the card's `discovery_pubkey` and
`transports`, which corridor cards must therefore carry and sign. A side's
corridor is named as part of its asset id (a CAIP-19-shaped identifier, e.g.
`arkade:bitcoin/slip44:0`), not a separate field.

## A registry, not the registry

Inclusion here is curation, not authorization. Nothing in the protocol
requires a solver to be listed anywhere: the covenant enforces every trade's
terms regardless of where the maker discovered the market, and any solver
watching the arkd stream can fill any offer. A registry only answers "which
markets should my wallet show?".

A registry is a repo layout and a workflow, not an instance — this repo is
the reference one, curated by PR review, and it is permissionlessly
forkable: the schema, reducer, and workflows carry no privileged state.
Clients are expected to treat solver registries the way wallets treat token
lists: ship with one or more defaults, let users add or remove registry
URLs, merge/deduplicate across them, and additionally let users pin
individual solver cards directly — a solver listed nowhere is still
reachable by any client that adds its card by hand or discovers it from Nostr.

## Discover solvers over Nostr

A solver can publish its complete signed card as a Nostr kind `38859` event
with `d` set to the Arkade network. A client can discover it by querying a
configured relay without an author filter. Publish and refresh the card on a
relay that the card itself advertises and that clients query. No registry PR
is needed for relay discovery.

Relay discovery is opt-in through `cardTransports`. `nostrCardTransport({ relays })`
includes an authenticated event reader. Keep the default registry
for mixed discovery or pass `registries: []` for relay-only discovery. The event
and card signatures attest to the publishing key's claims. A usable market
from a registry or pinned card takes precedence for that key. See the
[client examples](https://github.com/arkade-os/ts-sdk/tree/master/packages/solver-discovery#discovering-unlisted-authors-over-nostr).

## Add a solver to this registry

1. Run `solver card` against your `solverd` (or hand-write one) to produce a
   card matching [`schema/card.schema.json`](schema/card.schema.json).
2. Save it as `solvers/<network>/<name>.json`, where `<network>` is
   `bitcoin`, `signet`, `mutinynet`, or `regtest`, and `<name>` matches the card's
   `name` field (`^[a-z0-9-]+$`).
3. Open a PR. CI validates the card and tells you if it's malformed.

Signing (`discovery_pubkey` + `sig`) is optional for spot-only cards — a bare
card is fully valid, the PR is the authentication. A card with any corridor
market must carry `discovery_pubkey`, `transports`, and a valid `sig`: the
pubkey and transports are the RFQ rendezvous makers will actually contact, so
they must be self-authenticating. See the spec for why.

A signed card may instead be a **pointer** — `version`, `name`,
`discovery_pubkey`, `transports`, `sig`, and no `markets` — for a solver that
publishes its signed card on its transports (nostr kind 38859, `d` = the
network). Clients that resolve those cards pick up market changes without a
PR. Keep the full card here until the wallets you serve do: an older client
reads only the index.

## Consume the index

Human-readable overview: <https://arkade-os.github.io/solver-registry/>

| Network   | Index                                                        |
| --------- | ------------------------------------------------------------ |
| Bitcoin   | <https://arkade-os.github.io/solver-registry/bitcoin.json>   |
| Signet    | <https://arkade-os.github.io/solver-registry/signet.json>    |
| Mutinynet | <https://arkade-os.github.io/solver-registry/mutinynet.json> |
| Regtest   | <https://arkade-os.github.io/solver-registry/regtest.json>   |

Each index is a flat, pre-sorted (best `fee_bps` first) list of markets for
that network, stamped with `generated_at` and the source `commit`, matching
[`schema/index.schema.json`](schema/index.schema.json). Fetch one URL per
registry you follow, merge, filter by pair, price from the market's
`price_feed`, and extract the scalar using `price_feed_schema`. The root
`solvers` array lists every solver with a `discovery_pubkey` (pointers
included), whose signed cards a client may fetch from their transports.

Those URLs are also exported as `REGISTRY_INDEX_URLS` (and
`registryIndexUrl(network)`) from `@arkade-os/solver-discovery`, typed against
its `Network` union, so consumers stop hand-copying them. They are the
default source: `discover()` with no `registries` follows the published index
for the `network` the caller passes, so the URLs (or the mechanism) can change
in a library release without any client-side table. The default is a policy a
caller can still own — `registries: []` follows none, so a private deployment
can refuse the public list, and a non-empty `registries` list overrides the
default rather than merging with it. Absent and empty therefore stay
meaningfully different, and opting out is deliberate.

### Client library

[![npm](https://img.shields.io/npm/v/%40arkade-os%2Fsolver-discovery)](https://www.npmjs.com/package/@arkade-os/solver-discovery)

[`@arkade-os/solver-discovery`](https://www.npmjs.com/package/@arkade-os/solver-discovery)
is the maker-flow client package. It provides:

- `discover`, `listMarkets`, and `bestMarket` for market discovery and
  selection across registry listings, pinned cards, and card transports.
- `quoteOffer` / `planOffer` for exact `wantAmount` planning from solver feeds.
- `@arkade-os/solver-discovery/react` with `useOfferQuote` for linked
  base/quote inputs in React apps.

See the [SDK package README](https://github.com/arkade-os/ts-sdk/tree/master/packages/solver-discovery) for install, API, and release instructions.

## Repo layout

```
solvers/bitcoin/    one card per solver, PR-managed
solvers/signet/
solvers/mutinynet/
solvers/regtest/
schema/card.schema.json    what a solver PRs
schema/index.schema.json   what CI publishes
index.html                 landing page served at the Pages base URL
scripts/reduce.ts          the reducer: pnpm reduce
tests/                     golden index, rejection cases, sort/determinism
```

## Reducer

The reducer uses the published `@arkade-os/solver-discovery` package for shared
card validation, signature verification, and index projection. Its exact version
is pinned in `package.json`.

```
pnpm install
pnpm reduce             # validate, then write <network>.json at repo root
pnpm reduce --check     # validate only, no output files (used in CI on PRs)
pnpm reduce --out=dist  # write indexes into dist/ instead of repo root
pnpm test               # golden index, rejection, sort-order, determinism tests
```

Flags: `--check` (validate without writing), `--out=<dir>` (output directory),
`--commit=<sha>` (source commit stamped into the index; defaults to `git
rev-parse HEAD`), `--generated-at=<unix-seconds>` (index timestamp; defaults
to the current clock — used by tests for deterministic output).

Each network directory validates independently: a broken card fails its own
network without blocking the others from building. The reducer always prints
a per-network, per-card validation report to stdout; when the
`GITHUB_STEP_SUMMARY` environment variable is set (as in GitHub Actions), the
same report is also appended to the job summary, so PR authors see exactly
which card failed and why without digging through logs.

## CI

- `validate.yml` runs on PRs that change the cards, schemas, reducer,
  dependency manifests, or tests. It checks schema and signatures and runs the
  reducer in `--check` mode. If you require this check, scope the rule to the
  workflow's path filter. GitHub skips the workflow on other PRs.
- `publish.yml` runs on pushes to `master` that change the cards, schemas,
  reducer, dependency pins, or landing page. It validates, builds, and deploys
  `bitcoin.json` / `signet.json` / `mutinynet.json` / `regtest.json` to GitHub Pages.

## Run your own registry

Fork this repo, replace the cards under `solvers/`, enable GitHub Pages
(source: GitHub Actions), and publish your own curation policy. The index
format is identical, so clients can follow any registry built with this
reducer by adding its Pages URL.
