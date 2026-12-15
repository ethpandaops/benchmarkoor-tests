# benchmarkoor-tests

Configuration and orchestration repository for Ethereum execution client benchmarking. It defines the synthetic **state-actor** prestates, client configurations, test contexts, and GitHub Actions pipelines used to systematically benchmark execution-layer (EL) client implementations.

This repository coordinates with the [benchmarkoor](https://github.com/ethpandaops/benchmarkoor) runner to build prestates, fill test payloads, and execute performance tests.

## Supported Clients

- Geth
- Erigon
- Nethermind
- Besu
- Reth
- Ethrex

Nimbus runs on `state-actor/v2` only, on its own host (benchmark-ci-nimbus-1). Older contexts also define Nimbus instances that are not scheduled.

## Overview

Benchmarks run against a synthetic **state-actor** prestate — a large, deterministically-generated datadir (EOAs, contracts, storage, delegations, predeploys) rather than a snapshot of a live network. The end-to-end flow is three separate GitHub Actions workflows:

1. **Build** — construct the state-actor datadir for a client (using `state-actor` builder images), then fill [EEST](https://github.com/ethereum/execution-spec-tests) benchmark payloads against it.
2. **Release** — promote the filled payloads from a build run into a GitHub Release.
3. **Run** — replay the payloads against the client and upload results to S3.

## Configuration

All configuration lives under `configs/`:

```
configs/
├── global.yaml                             # Global benchmarkoor settings
├── resource-limits-eip-7870-fullnode.yaml  # Hardware constraints (fullnode)
├── resource-limits-eip-7870-attester.yaml  # Hardware constraints (attester)
├── s3-upload.yaml                           # S3 results upload configuration
├── datadirs/
│   └── state-actor/v1/
│       ├── global.yaml                      # State-actor-wide settings
│       ├── builder.yaml                     # Prestate spec: entities, target_size, per-client builder images
│       └── runner.yaml                      # Datadir mount method (schelk) used by runs
└── contexts/
    └── repricing/<family>/<subdir>/       # state-actor/v1, state-actor/v2, jochemnet/v1
        ├── global.yaml                      # Context-wide settings
        ├── clients.yaml                     # Per-client runner instances (image, extra args, genesis overrides)
        ├── test-source.<test-type>.builder.yaml   # How to FILL payloads (EEST ref, fork, gas values, filler images)
        └── test-source.<test-type>.runner.yaml    # Where a run FETCHES the filled payloads
```

A run is identified by the tuple `(snapshot, context, subdir, test-type, client, instance-id)`. `snapshot` is `state-actor/v1`, `state-actor/v2` or `jochemnet/v1`, and `context` is always `repricing`; the variation is in `subdir`, `test-type`, and `client`. Each workflow assembles its config by fetching the files for that tuple from this repo, pinned to the dispatched commit (`github.sha`).

### Snapshot (state-actor prestate)

`snapshot` selects a prestate version under `configs/datadirs/<snapshot>/`. `state-actor/v1` is the devnet-6/7 prestate. `state-actor/v2` adds the state the glamsterdam-devnet-8 benchmarks read: CREATE2 receivers and EIP-7702 delegations at both the 24 KiB (Osaka) and the 64 KiB (Amsterdam, EIP-7954) code size. v2 has its own `STATE_DIR` (`/schelk/state-actor/v2`), so the v1 datadirs and their releases stay valid. Each `builder.yaml` defines the prestate: the entities to generate (sequential EOAs, CREATE2 contract families, bloated storage, EIP-7702 delegations, EIP-8282 request predeploys, …), the target datadir size, and the per-client `state-actor` builder images. The datadir is materialized on build hosts and mounted into runs via schelk.

### Context & Subdir

The only **context** is `repricing` (gas-repricing / EIP-7870 scenarios). A **subdir** is a `<family>/<name>` directory under it (for example `state-actor/v1/<name>`) that groups a `clients.yaml`, `global.yaml`, and the `test-source.*` files. Subdir names track the fork / devnet variant:

| Subdir | Description |
|--------|-------------|
| `state-actor/v1/bal-devnet-7` | BAL devnet-7 variant |
| `state-actor/v1/glamsterdam-devnet-6` | Glamsterdam devnet-6 variant |
| `state-actor/v1/glamsterdam-devnet-7` | Glamsterdam devnet-7 variant (`-m repricing` subset, 100M–300M gas sweep) |
| `state-actor/v1/glamsterdam-devnet-7-full` | Glamsterdam devnet-7, full suite: no repricing marker, 200M/300M gas only, frozen `benchmarks/amsterdam` EEST ref |
| `state-actor/v2/glamsterdam-devnet-8` | Glamsterdam devnet-8 on `state-actor/v2`, full suite (no marker, 200M/300M). Same tests as `jochemnet/v1/glamsterdam-devnet-8` |
| `state-actor/v2/glamsterdam-devnet-8-repricing` | Glamsterdam devnet-8 on `state-actor/v2`, `-m repricing` over 100M–300M. Same tests as `jochemnet/v1/glamsterdam-devnet-8-repricing` |
| `state-actor/v2/glamsterdam-forks-bogota` | Amsterdam benchmarks from execution-specs `forks/bogota` (plus the genesis slot-number fix) on `state-actor/v2`, full suite (no marker, 200M/300M). Geth stateful builds on benchmark-ci-18, compute on benchmark-ci-8 |

### Test Types

| Type | Description |
|------|-------------|
| `stateful` | State-access benchmarks over the bloated state-actor prestate (bloatnet) |
| `compute` | Compute / precompile / instruction benchmarks |

Each test type has two test-source files:

- `test-source.<type>.builder.yaml` — used during a **build** to fill EEST payloads (EEST repo/ref, `fork`, `gas_benchmark_values`, `extract_opcode_count`, address stubs, and per-client filler images / extra args).
- `test-source.<type>.runner.yaml` — used during a **run** to fetch the filled payloads and replay them.

## Workflows

All workflows are `workflow_dispatch`-only and must be dispatched from the default branch. They fetch config from this repo pinned to the dispatched commit.

| Workflow | Purpose |
|----------|---------|
| `benchmarkoor-build.yaml` | Build the state-actor datadir **and** fill EEST payloads per client; upload per-client artifacts (consumed by release). |
| `benchmarkoor-build-state-actor.yaml` | Build **only** the state-actor datadir (no payload fill). Has a `force` input to rebuild over an already-populated/partial datadir. |
| `benchmarkoor-release.yaml` | Promote the filled payloads from a build run into a GitHub Release. |
| `benchmarkoor-run.yaml` | Build the datadir, replay the payloads, and upload results to S3. |
| `benchmarkoor-snapshot.yaml` | Turn a jochemnet release into a shadowfork snapshot: every client's jochemnet datadir advanced by the release's pre-run, its gas limit walked down, compacted where supported, and published as `<bucket>/jochemnet/<client>/<head>/`. See below. |

Common inputs: `clients` (JSON array), `snapshot`, `context`, `subdir`, `test-type`, and `instance-id`. `benchmarkoor-build-state-actor.yaml` takes only `snapshot` + `clients` (plus `force`), since the test context is irrelevant to a datadir-only build.

Config merge order:

- **build:** `global` → `datadirs/<snapshot>/{global,builder}` → `contexts/<context>/<subdir>/{global, test-source.<test-type>.builder}`
- **run:** `global` → resource-limits → `s3-upload` → `datadirs/<snapshot>/{global,runner}` → `contexts/<context>/<subdir>/{global, test-source.<test-type>.runner, clients}`

### Shadowfork snapshots (`benchmarkoor-snapshot.yaml`)

A devnet that shadowforks jochemnet (msf-2) boots these datadirs as they are, so it gets the
release's contracts without a pre-run of its own. Given a release tag:

1. **geth** (the pinned jochemnet geth host) replays the release's pre-run onto its snapshot and
   walks the gas limit down to `gas-limit` with empty blocks, recorded as the *tail* bundle
   (`configs/snapshots/jochemnet/v1/builder.yaml`, target `geth-ramp`). It runs with
   `--cache.gc=0`, so no block outside geth's 128 diff layers is left in the journal. A restarted
   geth must come back at the tail's head; its head block is what every client publishes.
2. **every other client** replays the release's pre-run and then the tail onto its own snapshot.
   Every payload must be VALID, so every image agrees with geth at every block.
3. **Geth and Erigon** are compacted with their own commands (`benchmarkoor db compact`).
   Compaction is skipped for the other clients; no external database tool or manual file swap
   is used. Nethermind must reopen offline at the expected head before export. Each datadir
   is then **exported** (`benchmarkoor snapshot export`).
4. `latest` is written last, once every client's archive is up.

Runs on the jochemnet hosts, whose schelk baseline is the release's base snapshot (checked against
`configs/datadirs/jochemnet/v1/global.yaml`), and `schelk recover`s the scratch afterwards.
Publishing uses the repo's `S3_ENDPOINT_URL` / `AWS_*` secrets; the first job checks they can write
the bucket. Each host needs ~55 GB free for the release's pre-run bundle (50 GB uncompressed).

## Dispatchoor

The `dispatchoor/` directory holds generated job definitions for [dispatchoor](https://github.com/ethpandaops/dispatchoor) to trigger `benchmarkoor-run.yaml`.

`dispatchoor/generate.sh` produces one file per client (`benchmarkoor.<client>.yaml`) by scanning `configs/contexts/repricing/state-actor/v1/*`. `configs/contexts/repricing/jochemnet/v1/*` and `configs/contexts/repricing/state-actor/v2/*` go to `benchmarkoor.jochemnet.<client>.yaml` and `benchmarkoor.state-actor-v2.<client>.yaml`. For each subdir it emits a dispatch entry per test type (`stateful`, `compute`) for that client's `<client>-bal-full` instance, targeting `benchmarkoor-run.yaml`. Subdirs with a `.dispatchoor_ignore` file are skipped, and a family with no entries gets no file.

Regenerate with:

```bash
make config
```
