# Continuous integration

## Documentation website

`pages.yml` builds the mdBook on documentation, tooling, and codec-source changes
in pull requests and pushes to `master`, and supports manual dispatch. It installs
pinned mdBook and mdbook-mermaid releases, compiles/runs the documented Rust
recipes, builds all `docs/` and `architecture/` pages, and validates local links
and anchors, including the root README's links into the published site. Only a push or manual run on `master` can deploy to GitHub Pages;
the deployment job alone receives Pages/OIDC write permissions. See
[documentation publishing](documentation.md) for source and artifact boundaries.

```mermaid
flowchart LR
    Change[Docs or codec source change] --> Recipes[Compile and run recipes]
    Recipes --> Book[Build mdBook and validate links]
    Book --> Artifact[Upload Pages artifact]
    Artifact --> Branch{master and not PR?}
    Branch -->|yes| Deploy[Deploy to GitHub Pages]
    Branch -->|no| Validated[Validation only]
```

Workflow definitions live in [`.github/workflows/`](../.github/workflows/).
Codec-test checkouts include vendored submodules. Local commands are in
[development](../docs/development.md).

## Triggers and checks

| Workflow | Trigger | Scope |
| --- | --- | --- |
| `ci.yml` | Push to master, pull request | Formatting, Clippy, docs, packaging, API compatibility, feature checks, tests and AFL replay |
| `ci-lean.yml` | Push to master, pull request | Lean translation drift check and Lean proofs with axiom audit; see [formal verification](formal-verification.md) |
| `ci-coverage.yml` | Manual | Std and no_std function coverage; 100% gate and HTML report |
| `ci-benchmarks.yml` | Manual | Criterion validation and timing on Linux x86-64 and ARM64 |
| `ci-fuzz.yml` | Every tag, manual | Bounded AFL campaigns in stable and experimental profiles |
| `ci-cflite-pr.yml` | Pull request touching code, fuzz or build files | ClusterFuzzLite libFuzzer/ASan run on the changed code |
| `ci-cflite-cron.yml` | Daily, manual | ClusterFuzzLite batch fuzzing, corpus pruning and coverage report |
| `ci-miri.yml` | Every tag, manual | SIMD and uninitialized-memory tests on x86-64 (`x86-64-v3`) and ARM64, four shards each; experimental decoder goldens |
| `ci-sanitizer.yml` | Every tag, manual | AddressSanitizer: SIMD and uninitialized-memory tests on x86-64 and ARM64, plus integration tests |
| `ci-decompressor-heavy.yml` | `v*` tag, manual | Actual 25–30-bit history and counters beyond 4 GiB in four decoder profiles |
| `release.yml` | Manual, from a `v*` tag | Publishes the workspace (`mbrotli`, `mbrotli-ffi`) to crates.io through trusted publishing |
| `pages.yml` | Documentation or codec-source changes on master and pull requests; manual | Builds mdBook, checks links/anchors, runs recipes; publishes only master |

```mermaid
flowchart TD
    Branch[master push or pull request] --> Routine[ci.yml]
    Routine --> Build[lint, docs, package and semver]
    Build --> Docs[deny rustdoc warnings: all-features and std with experimental]
    Routine --> Features[std, no_std and isolated codec consumers]
    Routine --> Tests[platform tests and AFL regression replay]
    Routine --> LibFuzzer[libFuzzer adapter fmt and Clippy]
    Branch --> Lean[ci-lean.yml: translation check and proofs]
    Branch -->|pull request touching code| CFPR[ci-cflite-pr.yml: code-change fuzzing]
    Daily[daily schedule] --> CFCron[ci-cflite-cron.yml: batch, prune, coverage]
    CFCron -. coverage report selects targets .-> CFPR
    Tag[any pushed tag] --> HeavyTools[fuzz, Miri and ASan]
    Release[v* tag] --> Decoder[ignored heavy decoder tests]
    Manual[workflow_dispatch] --> HeavyTools
    Manual --> Decoder
    Manual --> Bench[benchmarks]
    Manual --> Coverage[std tests plus no_std overrides]
    Manual --> Publish[release.yml: publish the workspace]
    Coverage --> Gate[100% function coverage and HTML artifact]
```

Routine tests cover Linux x86-64, Linux ARM64 and macOS, with an MSRV 1.89 job.
All-features builds activate `no_std`; separate std checks retain I/O, parallel
and framing coverage. Alloc-only jobs also compile `thumbv7em-none-eabi`.
Consumer scripts check available imports and imports that must fail.

Documentation builds deny warnings in both the all-features and std experimental
profiles, covering alloc-only and std-only API links. Crate-level type links use
shortcut references with feature-dependent definitions: enabled APIs resolve to
local items, while disabled APIs link to the feature-selection section. This
preserves navigation without redundant explicit link targets.

Every workflow declares its `GITHUB_TOKEN` permissions. The verification
workflows (`ci.yml`, `ci-lean.yml`, `ci-coverage.yml`, `ci-benchmarks.yml`,
`ci-fuzz.yml`, `ci-miri.yml`, `ci-sanitizer.yml` and
`ci-decompressor-heavy.yml`) set `contents: read` at workflow level: they only
check out code, use the Actions cache and upload artifacts, none of which
needs a broader token. The ClusterFuzzLite workflows are read-only too; only
`release.yml` and the hotpath workflows add more, per job (an OIDC
`id-token: write`, and `actions`/`pull-requests: read` for the relay).

The semver job compares the default `mbrotli` API with the latest published
release. Experimental APIs and the development-only C FFI crate are outside
that gate. A violation requires a sufficient package version bump.

## Release publishing

`release.yml` runs only on manual dispatch and refuses any ref that is not a
`v*` tag. Every workspace member inherits its version from the root
`[workspace.package]`; the job checks that the tag equals `v` plus the version
of each publishable member, then exchanges the job's GitHub OIDC token for a
short-lived crates.io token with `rust-lang/crates-io-auth-action` and runs
`cargo publish --workspace`, which publishes `mbrotli` and then `mbrotli-ffi`
in dependency order, building each packaged crate before uploading it. No
registry token is stored in the repository. The job runs in the `release`
environment, which must match the trusted publisher configured on crates.io
for each published crate. The differential-test oracle `google-brotli-ffi` is
`publish = false` and is skipped.

```mermaid
sequenceDiagram
    actor Maintainer
    participant GH as release.yml
    participant CIO as crates.io
    Maintainer->>GH: workflow_dispatch on a v* tag
    GH->>GH: fail unless ref is a v* tag
    GH->>GH: fail unless tag == v + version of every publishable member
    GH->>CIO: OIDC token (id-token: write)
    CIO-->>GH: short-lived publish token
    GH->>CIO: cargo publish --workspace (mbrotli, then mbrotli-ffi)
```

## Miri and AddressSanitizer

Both tools run `scripts/check_simd_uninit.py`, which owns the list of unit-test
modules (every module with a SIMD kernel, a backend dispatch or a
`MaybeUninit` destination), integration binaries and the `uninit` doc tests.
It builds once, lists each binary's tests with `--list` and its ignored ones
with `--list --ignored`, and keeps the runnable names that start with a listed
prefix. A prefix with no runnable test fails the run: `cargo test` itself
passes when a filter matches nothing, and a substring filter such as
`compressor::core::stream` would also match `decompressor::core::stream`.
`--shard K/N` deals the selected tests round-robin and keeps every N-th; shard
1 also runs the doc tests. The tests in the script's `SLOW` list, which take
Miri minutes each, are dealt first, so no shard draws two of the slowest, and
each runs in a process of its own, started first. The other tests run in
batches of up to `--batch` (4) per process, passed as `--exact` names, since
starting `cargo miri` costs seconds per process; a batch takes every n-th
test of its binary, so one module's tests spread across batches. Each
selected test must report `ok` in libtest's output. The script prints a
per-prefix summary, the five slowest processes and the slowest tests by
libtest's `--report-time` clock, which under Miri counts interpreted work
rather than wall time.

Miri reports runtime-detected CPU features as absent, so it interprets only the
SIMD levels compiled in. The x86-64 Miri jobs set
`RUSTFLAGS=-Ctarget-cpu=x86-64-v3`, which makes `Backend::available()` list
SSE2, SSE4.2 and AVX2; `native` is not used, because Miri has no shims for the
AVX-512 intrinsics and the hosted runner pool mixes AVX2 and AVX-512 machines.
On ARM64, Neon is part of the baseline. The script copies `RUSTFLAGS` into an
unset `RUSTDOCFLAGS`, since a doc test built without the library's target
features calls its kernels without them, which Miri reports as undefined
behavior. It also sets `-Zmiri-deterministic-floats`, without which Miri
perturbs `log2` and exact cost comparisons fail. Miri lacks shims for the Neon `vsliq_n_u8` and
`vminq_f64` intrinsics behind `fearless_simd`'s `mask8x32::to_bitmask` and
`f64x2::min`; tests reaching them, and three doc tests the script skips by
name, do not run under Miri on ARM64. Tests that call the C oracle, read files,
or are scalar-only and slow carry `cfg_attr(miri, ignore)`; differential SIMD
tests shrink their inputs under `cfg!(miri)` instead. Each quality 10 or 11
stream spends most of a minute in histogram clustering under Miri, so only
`hq::encoder`'s backend comparison and the hq kernel tests encode at those
qualities there. `tests/uninit_output.rs` reads back only reported prefixes of
destinations that start uninitialized, so Miri checks that every reported byte
was written. Shards are sized to finish within ten minutes, under a 15-minute
job timeout.

AddressSanitizer runs the same list natively in release mode, with real feature
detection, which reaches the Neon paths Miri cannot. Its integration list also
includes the C-oracle tests `encode_uninit` and `decode_uninit`. The older
ASan job keeps its integration-test list.

```mermaid
flowchart TD
    Tag[v* tag or manual] --> Miri[ci-miri.yml]
    Tag --> Asan[ci-sanitizer.yml]
    Miri --> MX86[4 x86-64 shards, target-cpu=x86-64-v3]
    Miri --> MArm[4 ARM64 shards, Neon baseline]
    Miri --> Exp[experimental goldens and wire tests]
    Asan --> AX86[x86-64 runner]
    Asan --> AArm[ARM64 runner]
    Asan --> Legacy[integration-test list]
    MX86 --> Script[scripts/check_simd_uninit.py]
    MArm --> Script
    AX86 --> Script
    AArm --> Script
    Script --> List[list tests and ignored tests, select runnable by prefix]
    List --> Empty{every prefix has a runnable test?}
    Empty -->|no| Fail[fail]
    Empty -->|yes| Deal[deal SLOW tests, then the rest, round-robin]
    Deal --> Shard[keep every N-th test for shard K]
    Shard --> Solo[each SLOW test in its own process, started first]
    Shard --> Batch[other tests in batches of up to 4 per process]
    Solo --> Report[per-prefix pass count, slowest processes and tests]
    Batch --> Report
```

## AFL execution and artifacts

AFL jobs cache Cargo downloads/tools but disable target caching: instrumented
builds can use CPU-specific instructions. Each job force-installs the pinned
`cargo-afl` and runs `cargo afl config --build --force` to restore its sources
and runtime for the current compiler.

Campaign runners configure direct core dumps before starting AFL. Target-specific
seed selection uses generated corpora or committed lifecycle, framing and parallel
regressions. Base decoder targets run in both feature profiles; custom targets
require `experimental`.

The experimental matrix includes `framed_decode`, `framed_roundtrip` and `framed_encode`, each
using its committed `regressions/TARGET` seeds. The arbitrary-byte framed decoder
also uses `dictionaries/framed.dict`. Campaigns run for ten minutes, with a
five-second per-input timeout for decoder targets and a one-second default for
other targets.

```mermaid
flowchart LR
    Matrix[experimental framed targets] --> Seeds[committed regression seeds]
    Seeds --> Parser[framed_decode with framing dictionary]
    Seeds --> Roundtrip[framed_roundtrip]
    Seeds --> Encode[framed_encode: native and I/O schedule agreement]
    Parser --> Campaign[ten-minute AFL campaign]
    Roundtrip --> Campaign
    Encode --> Campaign
    Campaign --> Check[fail on saved crashes or hangs]
    Campaign --> Archive[upload archived findings even on failure]
```

Saved crashes or hangs fail the job. Findings are archived as tar.gz and uploaded
when present, including after failures; this preserves AFL filenames with colons.
Regression replay does not start a campaign or require host core-dump configuration.

## ClusterFuzzLite

Both ClusterFuzzLite workflows build `.clusterfuzzlite/Dockerfile` with
`google/clusterfuzzlite/actions/build_fuzzers@v1` and run the binaries that
`build.sh` produces from `fuzz/libfuzzer` (see
[fuzzing](fuzzing.md#libfuzzer-adapters-and-clusterfuzzlite)). The actions do
their own checkout, so the workflows have no checkout step and `build.sh`
fetches the vendored Brotli submodule itself. Runs use libFuzzer with
AddressSanitizer, the only engine and sanitizer ClusterFuzzLite supports for
Rust, and the coverage job builds with the coverage sanitizer. All jobs use
read-only permissions; corpora, crashes and coverage reports are kept as
workflow artifacts, ClusterFuzzLite's default storage on GitHub.

```mermaid
sequenceDiagram
    participant PR as pull request
    participant Cron as daily schedule
    participant CF as ClusterFuzzLite actions
    participant Store as workflow artifacts
    PR->>CF: build (address), run code-change, 600 s
    Store-->>CF: latest corpus and coverage report
    CF-->>PR: job fails on a crash, with the reproducer
    Cron->>CF: batch: build (address), fuzz 17400 s on all cores
    CF->>Store: grown corpus, crashes
    Cron->>CF: prune: merge timeout budget 45000 s, job limit 6 h
    CF->>Store: pruned corpus
    Cron->>CF: coverage: build (coverage), report
    CF->>Store: coverage report
```

`ci-cflite-pr.yml` runs only when a pull request touches `src/`,
`brotli-ffi/`, `mbrotli-ffi/`, `fuzz/`, `Cargo.toml`, `.clusterfuzzlite/`,
`.dockerignore` or the workflow itself, and a newer push cancels the run in
progress. Code-change mode runs only the targets whose coverage reaches the
changed lines once a coverage report exists, and every target before that.
The 600 seconds are split among the targets it runs.

Batch fuzzing gets 17400 seconds (4 h 50 min) with `parallel-fuzzing`, which
runs one libFuzzer process per runner core for each target; the targets still
take turns, 696 seconds each. GitHub-hosted jobs stop at six hours including
the image and fuzzer builds, which the job's `timeout-minutes: 360` mirrors.
Outside its share, each target also spends about 45 seconds downloading its
corpus, reproducing any crash and uploading. With 25 targets and a 28-minute
build, the earlier 19800 seconds overran the limit by two minutes in run
41189734130, and the runs before it finished with under two minutes to spare.
17400 seconds totals about 5 h 36 min, which leaves room for a slower build
and a few more targets.

Pruning gets a 45000-second merge timeout budget and an explicit six-hour job
limit, including builds. ClusterFuzzLite visits the targets in a shuffled
order and gives each one the remaining budget divided by the targets still to
run, as the timeout of that target's corpus merge; time a fast merge leaves
unused passes to the later targets. The first timeout fails the whole job.
In run [43207937695](https://github.com/M-Compressors/mbrotli/actions/runs/43207937695),
the previous 14400-second budget gave `encoder_session` about 633 seconds for
6579 inputs. Its merge timed out, raising `TimeoutError: Merging new testcases
timed out.` Batch fuzzing and coverage succeeded; no codec crash was reported.
The larger budget gives each of the current 25 targets at least 1800 seconds,
nearly three times that failed allowance. It is a sum of timeout allowances,
not a requested execution duration: fast merges return immediately. The sum
can exceed six hours while the independent job limit bounds actual wall time.
This adds headroom; it does not guarantee completion for arbitrarily growing
corpora or target counts.

```mermaid
flowchart TD
    Budget[45000 s merge timeout budget] --> Share[remaining budget / remaining targets]
    Floor[initial budget / target count: 1800 s for 25 targets] --> Limit[max of current share and initial share]
    Share --> Limit
    Limit --> Merge[merge one corpus under ASan]
    Merge -->|completed| Upload[upload pruned corpus]
    Upload --> Next[deduct elapsed time and visit next target]
    Next --> Share
    Merge -->|timed out| Fail[fail pruning job]
    Wall[six-hour job limit including builds] -->|exceeded| Stop[cancel job]
```

In `ci-cflite-cron.yml` the jobs are chained: pruning follows batch fuzzing
(ClusterFuzzLite requires pruning whenever batch fuzzing runs), and coverage
follows pruning, so the report reflects the pruned corpus. A failed batch job
still lets pruning and coverage run.

`.dockerignore` keeps target directories, local AFL seeds and findings, and
Lean's `verification/lean/.lake` package cache out of the image, but keeps
`.git`, which the submodule fetch needs.

## Coverage and limitations

Coverage cleans workspace profiles first, then accumulates a std workspace run
with explicit experimental, diagnostics and profiling features plus a no_std
unit/API run. Both use test optimization level 1 and `CARGO_INCREMENTAL=1` to keep
coverage code generation consistent. The report enforces 100% function coverage;
HTML rendering and upload run even if tests or the gate fail.

The only scheduled workflow is `ci-cflite-cron.yml`, and publishing never
starts on its own: a pushed tag runs checks only. Each manual dispatch starts only its selected
workflow. Apart from ten minutes of ClusterFuzzLite fuzzing on pull requests
that touch code, ordinary branches do not run heavy tools; coverage and
benchmarks always require explicit dispatch. Bounded fuzz campaigns and shared-runner timings
provide limited evidence, not exhaustive verification or stable speed guarantees.
