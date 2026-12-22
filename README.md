# SNIP-36 Virtual OS Stwo Prover

Developer tooling for proving SNIP-36 virtual block execution using the stwo-cairo prover.

## Overview

[SNIP-36](https://community.starknet.io/t/snip-36-in-protocol-proof-verification/116123) introduces **virtual blocks** — off-chain execution of a single `INVOKE_FUNCTION` transaction against a reference Starknet block, proven via the stwo-cairo prover. The virtual OS is a stripped-down Starknet OS (Cairo 1 only, restricted syscalls, single transaction, no block preprocessing).

## Architecture

The project is a **Rust workspace** with a unified CLI (`snip36`) and web backend:

```
┌─────────────────────────────────────────────────────────────────┐
│                  SNIP-36 End-to-End Pipeline                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Deploy & Invoke (sncast / playground / snip36 fund)         │
│     declare → deploy → invoke → wait for inclusion              │
│                                                                 │
│  2. Prove (snip36 prove virtual-os)                             │
│     ┌──────────────┐   ┌──────────────┐   ┌─────────────────┐  │
│     │ Virtual OS   │──>│ stwo-run-    │──>│ Proof (base64)  │  │
│     │ Execution    │   │ and-prove    │   │ + proof_facts   │  │
│     │ (RPC state)  │   │ (stwo prover)│   │ + L2→L1 msgs    │  │
│     └──────────────┘   └──────────────┘   └────────┬────────┘  │
│                                                     │           │
│  3. Submit (snip36 submit)                          │           │
│     ┌──────────────┐   ┌──────────────┐   ┌────────▼────────┐  │
│     │ Compute tx   │──>│ ECDSA sign   │──>│ RPC             │  │
│     │ hash (with   │   │ (private key)│   │ addInvokeTx     │  │
│     │ proof_facts) │   │              │   │                 │  │
│     └──────────────┘   └──────────────┘   └─────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- **Rust** — stable (for workspace crates) + `nightly-2026-11-30` (only for `snip36 setup` source builds of the external proving stack)
- **Python 3.12** (not 3.13+) — for the `cairo-compile` venv
- **scarb** — `2.15.0` / Cairo `2.15.0` (the versions pinned in daily E2E)
- **sncast** (Starknet Foundry) — `0.60.0` in daily E2E; used for contract deployment and invocation
- **~10 GB disk** — for cloned repos + built binaries (source builds; prebuilt deps are much smaller)
- **Starknet RPC node** — for state reads during proving

## Supported Platforms

| Platform | Prebuilt deps (`setup --prebuilt`) | Docker image |
|----------|------------------------------------|--------------|
| macOS arm64 (Apple Silicon) | ✅ `darwin-arm64` | ✅ pulls native `linux/arm64`* |
| Linux x86_64 | ✅ `linux-x86_64` | ✅ native `linux/amd64` |
| Linux arm64 (aarch64) | ✅ `linux-arm64` | ✅ native `linux/arm64`* |

\* `v*` releases built with the current workflow publish a multi-arch image;
older image tags from before that switch may be amd64-only.

> **macOS note:** release assets downloaded with a browser (rather than
> `curl` / `download-deps.sh`) carry the Gatekeeper quarantine attribute.
> Clear it with `xattr -dr com.apple.quarantine <path>`.

## Breaking change in source builds

Use `snip36 setup` to rebuild the runner for SHARP 8.0.2 RC1
(`9ec459a7`, Cairo VM 4.0.2). The proof parameters changed. Use a matching
verifier and regenerate proofs. The standalone `proving-utils` binary still
uses `nightly-2026-01-15`. Prebuilt setup uses the previous stack in `deps-v16`
until the matching dependency bundle is published and pinned.

## v1.4.2 low-memory V2 release

[v1.4.2](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/v1.4.2)
pins [deps-v16](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/deps-v16),
including the SIMD/FFT safety fixes from [PR #153](https://github.com/starknet-innovation/snip-36-prover-backend/pull/153).
The [review report](vendor/low-memory-prover/SAFETY-REVIEW-V2-2026-11-12.md)
records proof-byte equivalence, memory measurements and source-profile Sepolia
validation. Those source tests are distinct from testing the exact published
release artifacts on-chain.

## v1.4.1 live network validation

On 2026-11-10, the published `v1.4.1` Linux x86-64 CLI, with `deps-v15`, passed the counter (`snip36 e2e`) and L2→L1 messages (`snip36 e2e-messages`) tests on both networks. The downloaded CLI archive checksum was verified, and the binary used in both runs matched the published release binary byte-for-byte.

| Network | Result / run | Counter inclusion block | Messages inclusion block |
|---------|--------------|-------------------------|--------------------------|
| Starknet Sepolia (`SN_SEPOLIA`) | [Passed](https://github.com/starknet-innovation/snip-36-prover-backend/actions/runs/42895116207) | 17945600 | 17945639 |
| Starknet Mainnet (`SN_MAIN`) | [Passed](https://github.com/starknet-innovation/snip-36-prover-backend/actions/runs/42895121399) | 17763366 | 17763417 |

Both runs verified virtual execution, proof generation, proof-bearing transaction submission and on-chain inclusion, counter state changes, and L2→L1 message output. The counter proof's virtual-OS program hash matched `0x1c7be3225dfb33359b3ba9ffbe1542b7da27879b6d89f47b967e512463fd324`.

These runs cover the counter and messages flows; CoinFlip settlement and wagering fairness are outside this live validation.

## Quick Start

### 1. Build the CLI

```bash
cargo build --release -p snip36-cli
```

Or skip the Rust toolchain entirely and install a prebuilt CLI from a `v*`
GitHub release:

```bash
curl -fsSL https://github.com/starknet-innovation/snip-36-prover-backend/releases/latest/download/install.sh | sh
```

### 2. Set up external dependencies (prover + runner)

**Fast path — prebuilt binaries (~30 seconds, recommended):**

```bash
snip36 setup --prebuilt
```

Downloads the prebuilt prover stack (stwo prover, virtual-OS runner, sierra
compiler, bootloader) from the pinned `deps-v*` GitHub release for your
platform (see [Supported Platforms](#supported-platforms)), verifies its
checksum, and creates the Python venv for `cairo-compile`.
The Sierra compiler is installed under `deps/compiler-tools` and passed to the
runner via `CARGO_TOOLS_ROOT`, so the prebuilt runner is relocatable.
`./scripts/download-deps.sh [TAG]` does the same without a built CLI.

The v1.4.2 CLI pins `deps-v16`, which includes the reviewed lower-memory V2
virtual-OS runner. Source builds also select this profile by default
(`snip36 setup`); use `snip36 setup --stock-prover` to build upstream instead.
Fixture proofs match stock V2 bytes; striped reconstruction reduces peak memory. See the [profile and reproducible checks](vendor/low-memory-prover/README.md#v2-port).

**From source (~30 minutes — contributors, or platforms without prebuilt assets):**

```bash
snip36 setup
```

This clones the sequencer and proving-utils repos, installs the nightly Rust toolchain, builds the runner and prover binaries, and creates the Python venv for `cairo-compile`.

Source setup selects the supported V1 or V2 [low-memory patch set](vendor/low-memory-prover/README.md) from the exact locked `privacy-prove` source. The V2 measurements and proof-equivalence checks are recorded separately from the older V1 results. `snip36 setup --stock-prover` explicitly selects upstream.

### 3. Configure environment

```bash
cp .env.example .env
# Edit .env with your account address, private key, and RPC URL
```

Required variables:
- `STARKNET_RPC_URL` — JSON-RPC endpoint (Alchemy, Dwellir, etc., spec v0.8+)
- `STARKNET_ACCOUNT_ADDRESS` — Sender account (hex)
- `STARKNET_PRIVATE_KEY` — Signing key (hex)

Optional:
- `STARKNET_CHAIN_ID` — `SN_SEPOLIA` (default) or `SN_MAIN`. Must match the
  network of your RPC/gateway endpoint — signatures are computed over this chain ID,
  so a mismatch produces `Account: invalid signature`.
- `STARKNET_GATEWAY_URL` — Sequencer gateway
  (`https://alpha-sepolia.starknet.io` or `https://alpha-mainnet.starknet.io`).
  Counter/messages e2e flows use this when set and otherwise fall back to RPC;
  CoinFlip settlement/playground submission paths expect it. The standalone
  `snip36 submit` command currently submits through RPC.
- `PROVER_URL` — remote prover JSON-RPC endpoint used by E2E and playground
  flows. The standalone `snip36 prove virtual-os` command takes the equivalent
  `--prover-url` option.
- `SNIP36_VIRTUAL_L2_GAS` — `l2_gas.max_amount` of the virtual (zero-fee)
  transaction built by the E2E flows and the CoinFlip playground route, decimal
  or `0x` hex (default `0x7000000` ≈ 117M). The E2E commands take the equivalent
  `--virtual-l2-gas` option. Raise it for virtual transactions that need more
  Sierra gas in `__execute__`; values above `1110000000` are rejected. The
  virtual OS caps execution at `execute_max_sierra_gas` (1.11e9) and validation
  at `validate_max_sierra_gas` (100M), from the Starknet 0.14.3/0.14.4 versioned
  constants. The bounds are part of the signed virtual-transaction hash, and the
  real proof-bearing transaction's bounds are not affected. With
  `snip36 prove virtual-os --tx-json`, set `resource_bounds.l2_gas.max_amount`
  in the JSON yourself — it is passed through unchanged.

### 4. Check the stack, then run the health check

```bash
snip36 doctor   # offline: validates binaries, bootloader, and venv
snip36 health   # on-chain: RPC, balance, full flow
```

### 5. Run the E2E test

```bash
snip36 e2e                           # counter
snip36 e2e-messages                  # L2→L1 messages
snip36 --env-file .env.mainnet e2e   # run the same flow on mainnet
```

## Networks

Latest successful on-chain test runs:

| Network | `snip36` version | Prover deps | Evidence |
|---------|------------------|-------------|----------|
| Sepolia | [`v1.2.5`](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/v1.2.5) | [`deps-v10`](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/deps-v10) | [Sepolia Health Check, 2026-08-10](https://github.com/starknet-innovation/snip-36-prover-backend/actions/runs/31389001246) passed `snip36 e2e` and `snip36 e2e-messages`, and verified program hash `0x53f6c9fcfd31d27279ff7d7e422b44623550a732b59fe193354a7316a96daa1`. |
| Mainnet | [`v1.2.5`](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/v1.2.5) | [`deps-v10`](https://github.com/starknet-innovation/snip-36-prover-backend/releases/tag/deps-v10) | [Mainnet E2E, 2026-08-10](https://github.com/starknet-innovation/snip-36-prover-backend/actions/runs/31389527344) verified `SN_MAIN`, passed `snip36 e2e` and `snip36 e2e-messages`, and verified program hash `0x53f6c9fcfd31d27279ff7d7e422b44623550a732b59fe193354a7316a96daa1`. |

The table records successful on-chain runs, not offline release smoke tests.
Update it after a newer release has passed the corresponding network run.
Both `v1.2.5` runs above were dispatched against the `v1.2.5` tag itself, so the
cited evidence is the released artifact rather than a nearby commit. `v1.2.5` is
a dependency-maintenance release that reuses the exact `deps-v10` artifacts; its
[release workflow](https://github.com/starknet-innovation/snip-36-prover-backend/actions/runs/31384372393)
smoke-tested all three platform bundles and published the multi-arch image.

If the e2e fails at gateway submission with
`VALIDATE_FAILURE ... exceed balance`, the CI account is underfunded rather than
the code being broken — `snip36` caps `max_price_per_unit` at twice the live gas
price, so the *balance* must cover the maximum resource bounds even though actual
burn per run is a small fraction of that. Top the account up well above the
current bound, since the threshold tracks L1 gas volatility.

The default CI schedule runs against sepolia; mainnet runs are opt-in via
GitHub `workflow_dispatch` (pick `mainnet` from the `network` input). The CI
reads `MAINNET_*` secret equivalents (`MAINNET_STARKNET_RPC_URL`,
`MAINNET_STARKNET_ACCOUNT_ADDRESS`, `MAINNET_STARKNET_PRIVATE_KEY`,
`MAINNET_STARKNET_GATEWAY_URL`) and sets `STARKNET_CHAIN_ID=SN_MAIN` for the
duration of the job.

For a fresh mainnet account, `scripts/deploy_mainnet_account.py` does a
counterfactual OZ-account deploy using the project's pinned class hash
(`sncast account deploy` pins a different OZ class and cannot be used).

## CLI Reference

```bash
snip36 prove virtual-os   # Run virtual OS + stwo prover for a transaction
snip36 prove program       # Prove a compiled Cairo program directly
snip36 prove pie           # Prove a Cairo PIE via bootloader
snip36 submit              # Sign and submit proof via RPC
snip36 deploy account      # Deploy an OZ account contract
snip36 fund                # Transfer STRK from master account
snip36 health              # Run CI health checks
snip36 doctor              # Validate the local proving stack (offline)
snip36 setup               # Install all external dependencies (--prebuilt: download instead of build)
snip36 e2e                 # Full end-to-end test (counter contract)
snip36 e2e-messages        # E2E test for L2→L1 messages (messenger contract)
snip36 e2e-coinflip        # Provable coin flip example (off-chain game)
snip36 e2e-settlement      # E2E settlement test (deposit → prove → settle → payout)
snip36 extract             # Extract virtual OS program
```

Global options: `--env-file <path>`, `--verbose`, `--quiet`

E2E options (`e2e`, `e2e-messages`, `e2e-coinflip`, `e2e-settlement`):
`--virtual-l2-gas <amount>` sets the virtual transaction's `l2_gas.max_amount`
(see `SNIP36_VIRTUAL_L2_GAS` above).

Example application contracts are deployed via the playground backend routes or
with `sncast` directly; the generic CLI only exposes `snip36 deploy account`.

## Web Playground

Interactive web UI for developers to explore the SNIP-36 proving pipeline:

```bash
# Backend (Rust):
cargo run --release -p snip36-playground

# Frontend (React, in another terminal):
cd web/frontend && npm install && npm exec vite
```

Open http://localhost:3000. The CoinFlip UI uses the same backend and can be
started with `cd web/coinflip && npm install && npm exec vite`; it opens on
http://localhost:3001.

## Docker

Each `v*` release publishes an all-in-one **`snip36` CLI** image (the CLI + the
prebuilt proving stack) to GHCR — no `snip36 setup` needed, proving runs
in-container. The entrypoint is `snip36`, so arguments pass straight through:

```bash
docker run --rm \
  -e STARKNET_RPC_URL=https://... \
  -e STARKNET_ACCOUNT_ADDRESS=0x... \
  -e STARKNET_PRIVATE_KEY=0x... \
  ghcr.io/starknet-innovation/snip-36-prover-backend:latest \
  prove virtual-os --tx-hash 0x... --block-number N --rpc-url https://...
```

The image bundles the stwo prover, virtual-OS runner, sierra compiler, and
bootloader as a multi-arch manifest (linux/amd64 + linux/arm64 — Docker on
Apple Silicon pulls the native arm64 image; releases before the multi-arch
switch are amd64-only). It does **not** include the playground server or
contract-dev tooling (scarb/sncast). See [RELEASING.md](RELEASING.md).

## Full Pipeline (Step by Step)

### Step 1: Prepare an account and deploy/invoke a contract

```bash
snip36 deploy account --public-key $PUBLIC_KEY
snip36 fund --to $TARGET_ADDRESS

# Example app contracts are deployed with sncast (or through the playground backend):
sncast --account myaccount declare --contract-name Counter --url $STARKNET_RPC_URL
sncast --account myaccount deploy --class-hash $CLASS_HASH --url $STARKNET_RPC_URL
sncast --account myaccount invoke --url $STARKNET_RPC_URL \
  --contract-address 0x... --function increment --calldata 0x1
```

### Step 2: Generate the proof

```bash
snip36 prove virtual-os \
  --block-number $((BLOCK_NUMBER - 1)) \
  --tx-hash $TX_HASH \
  --rpc-url $STARKNET_RPC_URL \
  --output output/e2e/e2e.proof
```

### Step 3: Sign and submit

```bash
snip36 submit \
  --proof output/e2e/e2e.proof \
  --proof-facts output/e2e/e2e.proof_facts \
  --calldata "0x1,$CONTRACT_ADDRESS,$FUNCTION_SELECTOR,0x1,0x1" \
  --contract-address $CONTRACT_ADDRESS
```

## Transaction Hash with proof_facts

SNIP-36 extends the standard Starknet v3 invoke transaction hash:

```
Standard:  poseidon(INVOKE, version, sender, tip_rb_hash, paymaster_hash,
                    chain_id, nonce, da_mode, acct_deploy_hash, calldata_hash)

SNIP-36:   poseidon(INVOKE, version, sender, tip_rb_hash, paymaster_hash,
                    chain_id, nonce, da_mode, acct_deploy_hash, calldata_hash,
                    proof_facts_hash)
```

See `crates/snip36-core/src/signing.rs` for the canonical Rust implementation.

## Output Artifacts

After proving, the pipeline generates these files alongside the proof:

| File | Description | When generated |
|------|-------------|----------------|
| `*.proof` | Base64-encoded stwo binary proof | Always |
| `*.proof_facts` | JSON array of hex field elements (proof identity) | Always |
| `*.raw_messages.json` | L2→L1 messages emitted by the virtual transaction | Only when messages exist |

### L2→L1 Messages (`raw_messages.json`)

When the virtual transaction emits L2→L1 messages (via `send_message_to_l1_syscall`), the prover returns them alongside the proof. These are saved to `raw_messages.json`:

```json
{
  "l2_to_l1_messages": [
    {
      "from_address": "0x153...",
      "payload": ["0x1", "0x2", "0x3"],
      "to_address": "0x123"
    }
  ]
}
```

This is the only channel to transfer data from the virtual transaction to the real verification transaction. The `e2e-messages` test verifies this flow end-to-end using a Messenger contract that calls `send_message_to_l1_syscall`.

## Example: Provable Coin Flip

The `CoinFlip` contract (`tests/contracts/src/lib.cairo`) demonstrates using SNIP-36 virtual blocks as a **verifiable computation oracle** for games:

```
┌─────────────────────────────────────────────────────────────┐
│  Player places bet (0=heads, 1=tails) + public seed         │
│                         │                                    │
│                         ▼                                    │
│  Virtual tx: play(seed, player, bet)                         │
│    outcome = pedersen_hash(seed, player) % 2                 │
│    won = (outcome == bet) ? 1 : 0                            │
│                         │                                    │
│                         ▼                                    │
│  L2→L1 message: [player, seed, bet, outcome, won]            │
│  (settlement receipt — proven by stwo proof)                 │
│                         │                                    │
│                         ▼                                    │
│  L1 contract can trustlessly release payout                  │
└─────────────────────────────────────────────────────────────┘
```

The game logic runs **off-chain** in a virtual block, but the stwo proof guarantees the outcome was honestly computed from the public inputs. Anyone can verify the settlement message without re-executing the game.

```bash
# Play a round (bet=0 for heads, bet=1 for tails)
snip36 e2e-coinflip --env-file .env --bet 0
snip36 e2e-coinflip --env-file .env --bet 1 --prove-only
```

The test deploys the CoinFlip contract, proves a round, and verifies the settlement message matches the expected Pedersen hash computation client-side.

This is a deterministic execution demo, not a fair-wagering protocol. Its block-number seed is predictable and deposit timing can influence outcomes. Players can withhold reveals, and the bank owner supplies the settlement seed. A proof verifies execution for the supplied inputs; it does not establish unbiased randomness or force completion. Fair wagering would require independently verifiable randomness, binding settlement to that seed, and reveal deadlines with enforceable forfeitures.

## Project Structure

```
snip-36-prover-backend/
├── Cargo.toml                       # Workspace root
├── crates/                          # SDK — use-case-independent infrastructure
│   ├── snip36-core/                 #   Pure library (config, RPC, signing, proof, types)
│   ├── snip36-cli/                  #   Unified CLI binary (generic + dispatches to apps)
│   └── snip36-server/               #   Server library (generic Axum routes + AppState)
├── apps/                            # Example applications built on the SDK
│   ├── counter/                     #   Counter contract (routes, selectors, e2e, health)
│   ├── messages/                    #   L2→L1 messages (selectors, e2e)
│   ├── coinflip/                    #   CoinFlip game (routes, state, selectors, e2e, settlement)
│   └── playground/                  #   Full server binary (composes SDK + all apps)
├── extractor/                       # Virtual OS program extractor
├── scripts/                         # Shell scripts for external binary orchestration
├── tests/
│   └── contracts/                   # Cairo test contracts (Counter, Messenger, CoinFlip, CoinFlipBank)
├── web/
│   ├── frontend/                    # React + TypeScript playground UI
│   └── coinflip/                    # CoinFlip demo UI
├── sample-input/                    # Prover/bootloader config templates
├── deps/                            # (generated) Cloned repos + built binaries
└── output/                          # (generated) Proofs and artifacts
```

## Key Dependencies

- [starkware-libs/sequencer](https://github.com/starkware-libs/sequencer) @ `main-v0.14.4` / `1e9fb7a3c` — Virtual OS transaction prover (`starknet_transaction_prover`); program hash `0x1c7be3225dfb33359b3ba9ffbe1542b7da27879b6d89f47b967e512463fd324`
- [starkware-libs/proving-utils](https://github.com/starkware-libs/proving-utils) @ `0a97f45` — stwo-run-and-prove binary
- [starkware-libs/stwo](https://github.com/starkware-libs/stwo) crate `2.2.0` @ `5ea05973` (via the pinned proving-utils lockfile) — Circle STARK prover
- [starknet-rust-crypto](https://crates.io/crates/starknet-rust-crypto) @ `0.19.1` — Poseidon hash, ECDSA signing

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT License](LICENSE-MIT) at your option.
