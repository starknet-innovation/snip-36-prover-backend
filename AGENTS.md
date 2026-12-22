# AGENTS.md

## Project Overview

SNIP-36 virtual block proving tooling for Starknet. Two-phase pipeline:
1. **Execute** — Run virtual OS against RPC node → produces Cairo PIE
2. **Prove** — Feed PIE through bootloader into stwo prover → produces stwo proof

## Architecture

Rust workspace split into reusable SDK crates and example apps built on top of them.

**SDK (`crates/`) — use-case-independent infrastructure:**
- `crates/snip36-core/` — Pure library: typed config, Starknet RPC client, SNIP-36 signing, proof encoding/types
- `crates/snip36-cli/` — Unified CLI (`snip36`); owns generic subcommands (prove, submit, deploy, fund, setup, doctor, extract) and dispatches health/e2e to the apps
- `crates/snip36-server/` — Server library: generic Axum routes + `AppState` (composed by app server binaries)

**Apps (`apps/`) — example applications built on the SDK:**
- `apps/counter/` — Counter contract demo **and the reference app**: also backs the generic `snip36 health` and `snip36 e2e` commands (routes, selectors, e2e, health). The name "counter" doesn't imply those are counter-specific.
- `apps/messages/` — L2→L1 messages (selectors, e2e)
- `apps/coinflip/` — CoinFlip game (routes, state, selectors, e2e, settlement)
- `apps/playground/` — Full server binary (`snip36-playground`) composing the SDK + all apps

**Other:**
- `extractor/` — Rust crate that extracts the compiled virtual OS program (excluded from default workspace, requires `deps/sequencer/`)
- `web/frontend/` — React + TypeScript playground UI
- `web/coinflip/` — CoinFlip demo UI
- `tests/contracts/` — Cairo test contracts (Counter, Messenger, CoinFlip, CoinFlipBank) for E2E tests
- `scripts/` — Helper scripts for dependency downloads, version checks, smoke tests, virtual-OS runs, and mainnet account deployment
- `sample-input/` — Template inputs for the prover and bootloader
- `deps/` — (generated, gitignored) Cloned repos: `proving-utils`, `sequencer`

## Key Conventions

- All Rust code targets stable toolchain (workspace crates)
- The sequencer V2 runner requires `nightly-2026-11-30`. Standalone `proving-utils` uses `nightly-2026-01-15`.
- Config loaded from `.env` via `snip36_core::Config`
- Structured logging via `tracing` crate
- Error handling via `color-eyre` (CLI) and typed errors (`thiserror`) in core
- All proof output is base64-encoded (runner outputs directly as base64)
- Proofs and build artifacts go in `output/` (gitignored)

## Building

```bash
cargo build --workspace                 # Build all crates + apps
cargo build --release -p snip36-cli     # Build the CLI
cargo build --release -p snip36-playground  # Build the web backend binary

# External dependencies (stwo prover, virtual-OS runner):
snip36 setup --prebuilt              # Download pinned prebuilt deps
snip36 setup                         # Build external deps from source
```

## CLI Usage

```bash
snip36 prove virtual-os --block-number N --tx-hash 0x... --rpc-url URL
snip36 prove program --program file.json --output proof.out
snip36 prove pie --pie file.pie.zip --output proof.out
snip36 submit --proof proof.b64 --proof-facts facts.json --calldata 0x1,0x2 --contract-address 0x...
snip36 deploy account --public-key 0x...
snip36 fund --to 0x... --amount 10000000000000000000
snip36 health
snip36 health --quick
snip36 doctor               # Offline proving-stack check (no RPC/keys)
snip36 setup --prebuilt
snip36 extract
snip36 e2e
snip36 e2e --virtual-l2-gas 1110000000   # raise the virtual tx's L2 gas budget (all e2e* commands)
snip36 e2e-messages          # E2E test for L2→L1 messages (messenger contract)
snip36 e2e-coinflip          # Provable coin flip example (off-chain game)
snip36 e2e-settlement        # E2E settlement: deposit → prove → settle → payout
```

## Web Playground

```bash
# Backend (Rust):
cargo run --release -p snip36-playground

# Frontend (React):
cd web/frontend && npm install && npm exec vite

# CoinFlip frontend (alternative UI, port 3001):
cd web/coinflip && npm install && npm exec vite
```

## Verifying a change

Work down this ladder — most changes can be validated entirely at the cheap,
offline tiers. Prefer adding an offline unit test over relying on the on-chain
e2e.

**Tier 1 — fast, offline, no secrets (run these first; this is what CI gates on):**

```bash
cargo build --workspace --all-features    # --all-features builds the `cli`-gated code
cargo test  --workspace --all-features    # unit tests
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all -- --check
```

Tier 1 covers the pure logic: SNIP-36 tx-hash + signing (`snip36-core::signing`),
proof encoding / `proof_facts` parsing (`snip36-core::proof`), resource-bound
JSON (`snip36-core::types`), sncast-output parsing (`snip36-core::cli_util`,
behind the `cli` feature → needs `--all-features`), and the coin-flip outcome
math (`apps/coinflip/src/outcome.rs`). If you change any of these, add/extend a
test here.

**Tier 2 — on-chain e2e (needs secrets + external deps; NOT runnable in a sandbox):**

```bash
snip36 health          # Sepolia health check (needs RPC)
snip36 e2e             # full flow: execute → prove → sign → submit
snip36 e2e-messages    # L2→L1 messages: deploy Messenger → prove → verify raw_messages.json
snip36 e2e-coinflip    # provable coin flip: deploy CoinFlip → prove → verify settlement message
snip36 e2e-settlement  # full settlement: deposit → prove → settle → payout
```

Tier 2 requires `snip36 setup --prebuilt` (or `./scripts/download-deps.sh`,
which reads the pinned `deps-version`) or a source-built stack from
`snip36 setup`, plus a funded account and RPC + gateway in `.env`. In CI it is
**not** a per-PR gate — it runs on the daily schedule, on `workflow_dispatch`,
and on PRs labelled `run-e2e` (see `.github/workflows/daily-health.yml`).
Before using a prebuilt, daily E2E verifies that its release metadata matches
the source pins and that all platform assets exist; after proving, it checks
the virtual-OS program hash in `proof_facts` against the verifier-compatible
expected hash.
Changes to the proving/submission path ultimately need Tier 2, but extract the
verifiable part into a pure function and unit-test it at Tier 1 where you can.

## Releasing

Version is single-sourced in `[workspace.package]` (root `Cargo.toml`); members
inherit via `version.workspace = true`. Two tag schemes, both handled by
`.github/workflows/build-deps.yml`:
- `v<x.y.z>` — app release: publishes `snip36` + `snip36-playground` binaries
  and the installer, reuses the pinned prebuilt deps from `deps-version`,
  **and** publishes an
  all-in-one `snip36` CLI Docker image (CLI + proving stack, no playground) to
  `ghcr.io/.../snip-36-prover-backend:<x.y.z>` + `:latest` (see `Dockerfile`).
  Must equal the workspace version.
- `deps-v<n>` — prebuilt dependency bundle only (what `download-deps.sh` pulls);
  cut a new one when the pins or dependency artifact layout change.

Full procedure (bump → tag → what each tag publishes, and keeping the pins /
`deps-version` / `download-deps.sh` default in sync): see **`RELEASING.md`**.

## Environment

- `.env` contains secrets (RPC URL, private key) — never commit
- `.env.example` shows required variables
- Default target network: Starknet Sepolia. Mainnet is supported by setting
  `STARKNET_CHAIN_ID=SN_MAIN` and matching RPC/gateway/account settings.

## Working with Proofs

- PIE files: `.pie.zip` — Cairo Program Independent Execution artifacts
- Proof files: `.proof` — stwo proofs as base64 strings
- Proof facts: `.proof_facts` — JSON array of hex felt strings identifying the proven execution
- L2→L1 messages: `.raw_messages.json` — saved when the virtual tx emits messages (only data channel from virtual tx to real tx)
- The `proof_facts` field in INVOKE_TXN_V3 must be included in Poseidon tx hash computation (non-standard — see `crates/snip36-core/src/signing.rs`)

## Common Pitfalls

- Runner must use `--prefetch-state false` (prefetch has a bug with missing storage keys)
- Tx signing must include `proof_facts` in the hash chain — standard Starknet SDKs do NOT do this
- L2 gas for proof verification is ~75M — set max to ≥117M
- The virtual (zero-fee) tx defaults to the same 117M (`0x7000000`) L2 gas; heavier virtual txs need `--virtual-l2-gas` / `SNIP36_VIRTUAL_L2_GAS` (max 1,110,000,000). The virtual OS caps `__execute__` at `execute_max_sierra_gas` (1.11e9) and `__validate__` at `validate_max_sierra_gas` (100M) — Starknet 0.14.3/0.14.4 versioned constants. This never changes the real tx bounds (`ResourceBounds::from_prices`)
- The `extractor` crate requires `deps/sequencer/` to exist (run `snip36 setup` first)
