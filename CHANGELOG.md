# Changelog

## Unreleased

- **Workspace-wide package metadata.** `version`, `edition`,
  `rust-version`, `license`, `repository` and `homepage` live in the root
  `[workspace.package]`, and `mbrotli`, `mbrotli-ffi` and `google-brotli-ffi`
  inherit them; shared dependencies (`mbrotli`, `google-brotli-ffi`,
  `fearless_simd`, `thiserror`, `borrowed-buf`, `hotpath`, `criterion`, `cc`)
  come from `[workspace.dependencies]`. `mbrotli-ffi` now shares the
  workspace version (0.2.4 becomes 0.5.23) and homepage;
  `google-brotli-ffi` keeps the vendored library's license and homepage and
  is marked `publish = false`.
- **The release workflow publishes the workspace.** `cargo publish
  --workspace` releases `mbrotli` and `mbrotli-ffi` together from one tag,
  after checking the tag against every publishable member's version.
- Update the optional `hotpath` profiling dependency to 0.32.0.

## [v0.5.23](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.23) - 2026-11-19

- Fix a decoder bit-stream desynchronization at distance block switches
  (GHSA-gf34-947h-27j2, reported by inikep through lzbench's CI). The fast
  command loop switched the distance block type with only the 40 buffered
  bits (47 for a large window) that a distance needs, but a switch reads up
  to 54: a fifteen-bit type code, a fifteen-bit count code and 24 extra bits.
  When fewer were buffered the reservoir count underflowed. Debug builds and
  builds with `overflow-checks` panicked in `Bits::take`. Release builds lost
  sync with the stream and rejected valid input; a Google Brotli quality-11
  stream of an 18 MB ELF binary failed with `DictionaryReference`. The
  distance switch now refills to 54 bits first, or pauses, like the literal
  switch already did. No memory safety impact: the crate forbids `unsafe`
  and output stays bounded by the meta-block length. A hand-built stream
  whose distance switch needs all 54 bits with 46 to 53 buffered is now
  decoded one-shot and in 7-byte chunks, and checked against C Brotli; the
  same 125-byte stream is an AFL regression seed for the `decompress` and
  `decode_streaming` targets.
  - Decoding speed is unchanged: the check runs only on the cold
    distance-switch branch. `cargo bench --bench decompress --
    'decompress/reused/.*/mbrotli/' --warm-up-time 1 --measurement-time 3`
    on Apple Silicon (Neon), 132 streams at qualities 0 to 11, before and after:
    median changes between −10% and +7.5%, centred near −1%, with
    incompressible inputs that barely enter the loop moving by ±3%, which
    is run-to-run noise.

## [v0.5.22](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.22) - 2026-11-13

- Increase ClusterFuzzLite's corpus-pruning timeout budget to 45000 seconds
  (at least 30 minutes per target for the current 25 targets), with an explicit
  six-hour job limit. The previous budget timed out merging `encoder_session`'s
  6579 inputs in run 43207937695; batch fuzzing itself succeeded.

- Fix Rust 1.100 Clippy failures by using const-compatible array swaps and
  iterating cached distances and Huffman length counts directly. Generated
  tables, probe order and Huffman validation remain unchanged.
- Speed up compression at qualities 0, 2 and 3, where lzbench had mbrotli
  within run-to-run noise of Google Brotli, by writing the common command
  with one store and without branches that depend on its shape. Profiling
  `silesia.tar` in lzbench showed the remaining cost there was not
  instructions but mispredictions: 46% of quality 2 commands carry no
  literal, 25% one and 10% two, and 86% code a distance, so the loop over a
  command's literals and the test for its distance were each mispredicted
  about once per command, in the histogram pass and again in the writer.
  - Qualities 2 and 3 (`store_meta_block_fast`, `store_meta_block_trivial`):
    a command with at most three literals has the three literal codes at its
    position and its distance code looked up unconditionally, the absent
    ones masked to zero bits, and is stored — command code and extra bits,
    literals, distance code and extra bits — in one write when that is at
    most 56 bits. `build_histograms` counts the same way, adding zero for
    absent symbols, and keeps its three totals in locals instead of
    reloading and storing them per symbol. Mispredictions per compression
    of `silesia.tar` fall from 67 to 51 million at quality 2 and from 73 to
    59 million at quality 3; instructions rise 4.6% and 3.5%.
  - Quality 0: the insert length, the copy length after a distance and the
    copy length at the last distance take their symbol and extra-bit count
    from tables built at compile time instead of an `if` chain over the
    code ranges; the distance symbol and the repeat symbol are selected
    rather than branched on; and the first four literals are packed next to
    the insert symbol. A typical command is one store where it was four, and
    a match that follows a match is one store where it was two. One
    compression of `silesia.tar` runs 2.8% fewer instructions (5216 against
    5366 million).

  Output is byte-identical at every quality: the fields are concatenated in
  the order separate writes emitted them, and differential unit tests
  compare both paths with field-by-field emission across every table
  boundary, with codes shallow enough to share a write and deep enough to
  split it. In lzbench 2.4.1 (master `a6fa8aa`, gcc 15.2, fat LTO,
  `-march=native`/`target-cpu=native`, AMD Ryzen 9 7950X VDS, one pinned
  vCPU, whole `silesia.tar`, window 22; best iteration over eight fresh
  processes per codec, the three codecs interleaved), compression speed in
  MB/s is:

  | Quality | Google Brotli 1.2.0 | before | after | after / before | after / Brotli |
  | --- | ---: | ---: | ---: | ---: | ---: |
  | 0 | 544.5 | 544.5 | 566.7 | +4.1% | 1.04 |
  | 2 | 208.2 | 215.0 | 225.5 | +4.9% | 1.08 |
  | 3 | 171.7 | 186.2 | 193.7 | +4.0% | 1.13 |

  Compressed sizes are unchanged (78,466,829, 68,070,634 and 67,392,818
  bytes) and equal to Google Brotli's. Qualities 1 and 4 to 11 run the same
  code as before (instruction counts within 0.2%). Fresh processes differ by
  up to 5% on this host, which is why each figure is a best of eight rather
  than one run.

  Measured and left out, with the numbers in the specifications: carrying
  the bit writer's partial byte in a register instead of reading it back
  (quality 1 ran 3% more instructions and slower), a look-ahead prefetch of
  the candidate's data for the quality 2 to 4 matchers (3 to 5% slower
  eight positions ahead, no faster three ahead), moving the quality 0 scan into a
  function of its own (the bounds tests stayed and a call per match was
  added) and packing an insert's first literals with its code in quality 1's
  second pass (6% fewer mispredictions, no measurable speedup).

- Reorganize the documentation website and the README for readers. The sidebar
  now has five parts in reading order (Start here, Guides, Performance and
  correctness, How it works, Contributing) and folds nested chapters: the 24
  per-quality benchmark pages and the architecture specifications open under
  their parent instead of filling the sidebar. Each section of
  `architecture/README.md` gets a generated landing page, and the index gains
  reading paths and one-line scopes.
  The catch-all user guide is split into `docs/configuration.md`,
  `docs/memory.md`, `docs/decompression.md` and `docs/streaming.md`;
  `docs/README.md` becomes the API chooser with the full entry-point table.
  Output compatibility moves into `docs/correctness.md`, and the dated AFL
  campaign records move to `docs/fuzz-campaigns.md`. The landing page leads
  with a round trip and a quality ladder drawn from the 2026-11-08 lzbench run.
  The theme has its own light and dark palette, quieter tables and a dialog that
  shows a Mermaid diagram at its natural size. The README drops from 533 to
  276 lines: quick start first, one API table, and links into the site for the
  material that lives there. The book build now also checks every README link
  into the published site, and the recipe check covers the four new guides.
  Documentation only; the crate is unchanged.

## [v0.5.21](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.21) - 2026-11-11

- Add an mdBook documentation website for GitHub Pages, publishing all guides,
  architecture specifications, Mermaid diagrams, benchmark charts and downloads
  from their canonical repository sources. Add getting started, executable
  round-trip recipes, Rayon tasks, and a framing guide covering multiple
  resources, metadata, streaming writes and indexed reads. The Pages workflow
  validates links and anchors and runs the recipes before deployment.
  Repair existing Mermaid syntax for the book renderer and add spacing above
  nested navigation lists. Include dedicated Sans I/O encoding/decoding and
  std I/O guides for raw streams, parallel output and framed resources, with
  executable examples and explicit completion/retry behavior.

- Replace the README's lzbench table with a fresh run of lzbench master
  `a6fa8aa` (2.4.1) on `silesia.tar`: mbrotli 0.5.20 against Google Brotli
  1.2.0 at qualities 0, 2, 5, 8 and 11. Compression is 41% and 54% faster at
  8 and 11 and decompression 22-31% faster at every quality; sizes match at
  0-8 and mbrotli is 0.031% larger at 11. The command, environment, raw output
  and a repeatability check are in `docs/benchmarks/lzbench-2026-11-08.md`; the
  maintainer's independent lzbench 2.4 table stays in the benchmark index.
  Documentation only; the crate is unchanged.

- Give every CI workflow that lacked a `permissions` block (`ci.yml`,
  `ci-lean.yml`, `ci-coverage.yml`, `ci-benchmarks.yml`, `ci-fuzz.yml`,
  `ci-miri.yml`, `ci-sanitizer.yml`, `ci-decompressor-heavy.yml`) a
  read-only `GITHUB_TOKEN` (`contents: read`), resolving CodeQL's
  `actions/missing-workflow-permissions` alerts. None of them pushes,
  comments or calls the API with the token; caches and artifacts use the
  runner's own credentials. The C ABI session `// SAFETY:` comments now name
  the null and alignment checks that guard each handle and count-slot
  dereference.

- Rewrite simple production loops as iterator chains across the greedy and
  HQ encoders, RFC 9841 preparation, framing, the decoder and the shared
  primitives (21 files). Only loops that map directly onto `zip`, `filter`,
  `fold`, `try_fold`, `any`, `fill`, `copy_from_slice` and similar adapters
  changed; state machines, resumable streaming loops, bit scans, SIMD
  kernels, `const fn` bodies and `MaybeUninit` paths are untouched. Hot-path
  rewrites were compared in release asm and kept only when identical or no
  worse; six were reverted, among them `compute_distance_cache`'s fallback,
  where `copy_from_slice` became a variable-length `memcpy` call. Rewrites
  that read worse than the loop (`PrefixSources::new`'s side-effecting `map`,
  `PreparedPrefix::with_shape`'s `try_fold` overflow flag and
  `encode_context_map`'s implicit truncate bound) were reverted, and
  `estimate_entropy` and `TransformLayout::parse` stay single-pass.
  Compressed output is byte-identical to the previous release for every
  Google Brotli test-corpus file at qualities 0-11. Retired user-space
  instructions for reused one-shot compression and decompression of six
  corpus files (alice29, lcet10, plrabn12, mapsdatazrh, random_org_10k,
  quickfox_repeated; `perf stat -e instructions:u`, x86-64, three runs each,
  spread under 0.001%): q1 0.00%, q5 +0.08%, q7 +0.10%, q10 -0.16%,
  q11 -0.06%. Nine interleaved wall-clock rounds on the same inputs agree
  within the host's noise (medians -0.9% to +1.4%).

## [v0.5.20](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.20) - 2026-11-01

- Fix a decoder history corruption found by ClusterFuzzLite. When a static
  dictionary reference transforms to an empty word exactly as the output
  reaches the end of a ring that is still smaller than the window, the
  command loop stored its 16-byte word chunk at ring index 0 and overwrote the
  oldest live history. A later copy then returned the wrong bytes. Streaming
  with a small output buffer from a fresh decoder could trigger it; a decoder
  whose ring had already grown could not. An empty word now writes nothing.
  The reproducer is committed as a unit test and as a `decoder_session`
  regression input.

- Keep `encoder_session` fuzz inputs within libFuzzer's 25 s timeout. Its
  flushing schedule now flushes at most 64 times, so q10/q11 no longer build a
  meta-block for every 4-byte block of a large payload. The worst case dropped
  from 31 s to 1.8 s under AddressSanitizer. The encoder's per-flush cost
  matches C's.

- Lower the daily ClusterFuzzLite batch fuzzing budget from 19800 s to 17400 s.
  With 25 targets, about 45 s of overhead per target and a 28-minute build,
  the job reached GitHub's six-hour limit and was cancelled.

## [v0.5.19](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.19) - 2026-10-30

- Fix three CI failures left by the encoder and decoder refactor. The sparse
  promotion test sizes its starter pools to exactly the dense table again
  (raising `STARTER_SLOTS` to 16 made them four times larger, so boxing the
  table shrank and could move the allocation on macOS and under ASan). The
  FFI session test passes its misaligned length slot from a `usize`-aligned
  buffer and derives every pointer from one raw pointer, so Miri can no
  longer place the slot on an aligned address and reach a Stacked Borrows
  violation in the test's own pointers. The Lean extraction is regenerated
  for `DistanceLayout::EMPTY`.

- Update the optional `hotpath` profiling dependency to 0.30.2.

- Refresh the published library comparison with the `enc-2026-10-30-amd` and
  `dec-2026-10-30-amd` sweeps of this release (AMD Ryzen 9 7950X, CPU 1, 20
  samples) and remove the 2026-10-29 results and size manifests. mbrotli's
  median encoding speed is 1.099x C (above C at all twelve quality medians);
  its median decoding speed is 2.588x C and 1.006x Burli.

- Speed up the decoder's command loop on text. Every pause and failure leaves
  through one write-back; command fields are saved only by the pause that
  leaves them pending; the meta-block end and output room are held as
  positions; rare branches call an empty `#[cold]` function so register
  allocation favours the per-command path; block switches run out of line
  with the bit reservoir passed by value; refills compute their byte count as
  `(!count >> 3) & 7`; references beyond history take two direct tests; short
  copies and static dictionary words up to 32 bytes move as fixed-size arrays;
  and contextual literals read per-context code roots set at block switches.
  In the published `dec-2026-10-30-amd` sweep, cold decoding of alice29
  against Google Brotli 1.2.0 moves from 0.85-0.94x to 0.92-1.01x of C's
  speed at every source quality except q8, which stays at 0.86x; output is
  unchanged.

- Create the decoder's compressed-meta-block workspace by copying the constant
  `Tables::EMPTY` into place instead of building it on the stack and moving
  it, build the code-length code with a counting sort, and enter the bulk
  command loop from `Stage::Command` only while a whole input word remains.
  Cold decoding of the 44-byte tiny-text corpus at quality 5 drops from
  0.93 us to 0.88 us (C: 0.70 us), and quality 3 moves ahead of C.

- Speed up the encoder at no change in output bytes: skip unused blocks of
  sixteen counts when `population_cost` looks for a histogram's first symbols,
  lay `HistogramPair` out in declaration order, keep quality 0's long match
  scan out of line, grow sparse greedy buckets from sixteen-slot starters
  instead of four, and count a sparse store range once instead of per store.
  Between the published sweeps, tiny-text q10/q11 move from 0.87/0.91x to
  0.96/1.00x of C's speed, binary-64k q7/q8/q9 from 0.66/0.65/13.6x to
  0.70/0.73/21.2x and alice29 q8 from 0.91x to 0.96x. Random 64 KiB input at
  q6-q9 is 7-20% slower, and an empty input takes 35 ns instead of 29 ns.

- Add C encoder/decoder session handles in `mbrotli-ffi`, with create, process,
  flush, finish, reinit and destroy functions. All session output supports
  uninitialized buffers; decoder failures preserve exact partial progress.
  Extend verification with lifecycle tests, Miri/ASan, fuzzing and streaming
  comparisons against Google Brotli.

## [v0.5.18](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.18) - 2026-10-29

- Show the current compression and decompression benchmarks in the README
  directly and collapse the historical lzbench 0.5.2 table.

- Refresh all 432 encoder and 384 decoder library comparisons on AMD, regenerate
  their charts and quality pages, and remove superseded local result snapshots.

- Preserve encoded dictionary copy lengths when rebuilding a command after
  an extension attempt, including negative length deltas, experimental
  absolute-length tags and attempts that absorb no input.

- Use young bucket scans for AVX2 64/128-slot hashers and AVX-512 128-slot
  wide hashers with their existing backend token. Validate history bounds,
  mask shape and the newest position once per search to skip redundant
  distance guards and masking; other entries retain the general rebased path.
  Candidate order, scoring and encoded bytes remain unchanged.

- Rebase continuation checks in greedy 64/128-slot full buckets from the
  original ring window after every accepted match, including shorter matches,
  while preserving candidate order, distance scoring and encoded bytes.

- Carry selected child counts through the shared two-queue Huffman merge,
  removing repeated node loads and bounds checks while preserving leaf-first
  ties, unsigned wrapping, child indices and encoded bytes.

- Keep literal Huffman depths and bits in local fixed arrays for greedy fast
  meta-blocks with at most 128 commands, removing two small heap allocations
  while preserving byte identity and retained dynamic-code scratch.

- Greedy vector output writes known verbatim blocks directly after the caller's
  existing prefix, removing an intermediate scratch copy. Compressed trials,
  slice destinations and flushes preserve their existing paths and byte identity.

- Select verbatim greedy meta-blocks before initializing output scratch and
  append their payload through the safe growable bit writer. This avoids
  zeroing the payload before copying it while preserving carried bits,
  distance history, streaming behavior and encoded bytes.

- Reuse command prefixes to look up insert/copy extra-bit fields, and combine
  command/distance symbols with their extras when they fit in one bit-writer
  word. Longer pairs retain two writes; encoded bytes remain unchanged.
  Updated Lean proofs verify the lookup table and the prefix/length invariant
  supplied by command constructors.

- Pack contiguous greedy literal runs two Huffman codes per bit-writer call,
  preserving code order and byte identity while reducing sequential writes.

- Fast streaming compression retains initialized output backing and tracks the
  completed prefix separately. Qualities 0 and 1 encode non-flush blocks into
  that backing directly, removing an intermediate copy without repeatedly
  zeroing storage. Streaming bytes and public APIs remain unchanged.

- Greedy encoder quick range stores explicitly hash eight positions with
  `fearless_simd`, using the search loop's selected runtime backend and ordered
  writes that preserve collisions. Bounded scalar paths handle short ranges,
  wrapping and baseline backends. Load the derived distance cache directly
  through `fearless_simd` rather than mapping an owned array. Encoded bytes
  remain unchanged.

- Prepare compact quick-matcher maps for the complete bounded input and keep
  their capacity fixed during matching, removing redundant growth checks and
  population bookkeeping from short-stream hash stores.

- Specialize deep greedy bucket searches, stores and prefetches for their
  untagged layout, eliminating redundant optional-tag handling in qualities
  7–9 while preserving candidate order and compressed bytes.

- Machine-checked Lean 4 proofs of the distance prefix codes. Charon and
  Aeneas translate `prefix_encode_copy_distance`, `DistanceParams::new`,
  `log2_floor_non_zero` and the decoder's distance layout into Lean
  (`scripts/extract_lean.py`); `verification/lean` proves that none of them
  panics or overflows on its valid inputs, that the decoder computes the RFC
  7932 section 4 formula, and that every distance the encoder emits decodes
  back to itself in standard and large-window (RFC 9841) streams, within the
  alphabet the encoder declares. The converse holds too: the encoder's pair is
  the only explicit symbol and extra field that decode to that distance, so any
  encoder writing an explicit distance code writes the same bits.
  The insert-and-copy length codes of section 5 are proved the same way
  against the RFC's own tables, transcribed in `verification/lean`: the
  length code tables and the decoder's command table equal the RFC's, the
  encoder picks the code whose range holds each length and the cell symbol for
  the pair, the decoder's entry for that symbol reads both lengths back with
  the section 7.2 distance context, and no other symbol with the same distance
  choice describes the same lengths. Commands are covered end to end: `Command::new`
  packs the copy length delta so `copy_len_code` gets it back for every delta
  from -64 to 63, reuses the last distance only for distance code 0, and
  `extra_bits` and `distance_context` give exactly the fields and context the
  decoder's table entry for the command's symbol reads. On the decoder side the
  sixteen short distance codes and the ring of last distances follow section
  4: the ring starts at `4, 11, 15, 16`, `push` and `pop` behave as the RFC's
  ring, `short` adds the listed offset to the listed past distance and rejects
  exactly the values outside `1..=2^63 - 4`, and `resolve` gives the RFC
  distance for every symbol, failing for an explicit symbol only where
  `validate_symbol` would have rejected it. `ci-lean.yml` checks that the translation
  matches the Rust source and that the proofs build. The published crate is
  unchanged.

- New opt-in `hotpath-callgrind` and `hotpath-cloud` profiling features, and
  the optional `hotpath` dependency is updated to 0.29.2. Pull requests are
  benchmarked on hotpath Cloud in merged mode: native timing and allocations
  plus Callgrind instruction counts in one report.

- The daily ClusterFuzzLite workflow's pruning and coverage jobs work. Pruning
  gets 7200 seconds instead of 600, since the budget is split among the 25
  targets and 24 seconds could not merge the first grown corpus. The coverage
  build compiles the libFuzzer package with `cargo build`, because the
  ClusterFuzzLite image turns `cargo fuzz build` into a build of the root
  crate, which has no fuzz targets, under the coverage sanitizer. The
  published crate is unchanged.

- Daily ClusterFuzzLite pruning gets 14400 seconds instead of 7200. The
  `parallel` target merges about one input per second, and when the shuffled
  order put it early its share of 333 seconds could not merge 539 inputs.

## [v0.5.17](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.17) - 2026-10-24

- The decoder now rejects a meta-block that runs out of its single-type block
  count with `InvalidDataKind::MetaBlock`. RFC 7932 sets that count to
  16777216, and C Brotli rejects the same streams with
  `BROTLI_DECODER_ERROR_FORMAT_BLOCK_SWITCH`. Earlier versions counted from
  `u64::MAX` and accepted these RFC-invalid streams.

- The `std` feature now enables `branches/std`. Without it, `branches` calls
  `core::intrinsics::abort_immediate` on any nightly compiler, so default
  builds failed on nightlies older than that intrinsic, such as the
  `nightly-2025-09-05` in the ClusterFuzzLite image. `no_std` builds on those
  nightlies still fail inside `branches`.

- Continuous fuzzing with ClusterFuzzLite. `fuzz/libfuzzer` wraps 25 of the
  AFL target bodies (19 stable, 6 experimental) as libFuzzer targets, which
  `.clusterfuzzlite/build.sh` builds with AddressSanitizer, debug assertions
  and overflow checks. Pull requests that touch code get a ten-minute run on
  the changed code (`ci-cflite-pr.yml`). A daily workflow runs 5.5 hours of
  batch fuzzing on every runner core, then corpus pruning and a coverage report
  (`ci-cflite-cron.yml`). The published crate is unchanged.

- Clarified `ParallelTaskQueue` documentation: stopped executors can leave
  blocking I/O and writer finalization waiting indefinitely; dropping queue
  handles or tasks reports closure or abandonment errors when observed. Tasks
  already held by executors must still be run or dropped.

- The Miri workflow fits in ten minutes again; the first run of the new
  checks took 66 minutes on ARM64 and timed out after almost three hours on
  x86-64. x86-64 now builds with `-Ctarget-cpu=x86-64-v3` instead of
  `native`: on runners with AVX-512, `native` reached AVX-512 intrinsics Miri
  cannot interpret. Each architecture runs in four shards with a 15-minute
  timeout. `scripts/check_simd_uninit.py` runs up to four tests per process
  (`--batch`), takes `--shard K/N`, skips tests the configuration ignores
  before running anything, and copies `RUSTFLAGS` into an unset
  `RUSTDOCFLAGS` under Miri, which the doc tests needed on x86-64. Under Miri,
  the slowest tests encode fewer streams at qualities 10 and 11, each of which
  takes Miri most of a minute, decode short goldens, encode the scalar
  reference once rather than once per backend, and stop before the block
  splitter's 2000-symbol prologue. Six slow scalar-only tests no longer run
  there, nor, on ARM64, two hasher tests that reach a Neon intrinsic Miri
  lacks. The published crate is unchanged.

- Miri and AddressSanitizer now cover every SIMD kernel and every
  uninitialized-output path. `scripts/check_simd_uninit.py` runs those tests
  one per process, fails a module that runs none, and is what `ci-miri.yml`
  and `ci-sanitizer.yml` run on x86-64 and ARM64. Miri builds with
  `-Ctarget-cpu=native`, since it reaches only the SIMD levels compiled in;
  before, it ran on x86-64 at SSE2 only and reached neither SSE4.2, AVX2 nor
  Neon. Unit tests that compared a few levels now iterate every available
  backend. A new `uninit_output` test reads back only the reported prefix of
  destinations that start uninitialized, so Miri checks that the codecs
  initialize every byte they report. The published crate is unchanged.

## [v0.5.16](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.16) - 2026-10-17

Faster compression of small inputs and at qualities 5-11, and faster decoding
of dictionary-heavy text. Output is byte-identical at every quality: each
change below was checked against the previous build on alice29.txt,
lcet10.txt, mapsdatazrh, plrabn12.txt, 64x and monkey at 100 B, 1 KiB,
16 KiB, 200 KB and 1 MB, q0-q11 (q10/q11 up to 200 KB), and the C-reference
test suites pass. Time against v0.5.15 (min of 7 interleaved runs per case,
one pinned core, i7-13700KF under WSL2; single-call compression of the
corpus prefix):

| input | change |
| --- | --- |
| alice29.txt 1 KiB, q1 / q4 / q9 | -10% / -16% / -10% |
| alice29.txt 16 KiB, q5 | -7% |
| lcet10.txt (426 KB), q5 / q6 / q7 / q9 | -5.5% / -4.6% / -3.1% / -3.2% |
| mapsdatazrh (285 KB), q1 / q4 / q5 / q7 | -11% / -2.5% / -3.3% / -2.3% |
| 3.85 MB mixed corpus, q5 / q9 | -5.0% / -8.9% |
| lcet10.txt / mapsdatazrh 64 KiB, q11 | -5.1% / -4.3% |
| decode alice29.txt 16 KiB q5 / lcet10.txt 64 KiB q11 | -7.8% / -15.9% |
| q0, q2, q3, q10, mapsdatazrh q9, decoding 1 MB | within +-1.8% (noise) |

- **Prefix codes sort their leaves by bucket.** `create_huffman_tree`, which
  builds every prefix code except the q0/q1 literal one, ordered leaves with
  the reference's shell sort. It breaks ties by descending symbol, so the
  order is total, and a bucket sort reaches it: leaves are counted per count
  (exactly below 64, per power of two above), placed by descending symbol,
  and only the power-of-two buckets are sorted afterwards. One array serves
  as each bucket's start and cursor. Fewer than 13 leaves keep the
  reference's insertion sort. The q0/q1 literal builder compares counts
  only, so its order among equal counts is the shell sort's own, and it
  keeps that sort. A test compares the bucket sort with the shell sort on
  heavily tied, sparse and full-range histograms up to the 704-symbol
  command alphabet. Alone it cut 1 KiB inputs at q4-q9 by 1.8-7.7% of
  instructions (callgrind).
- **Mask scans around the prefix-code builders.** The used-symbol passes of
  the bucket sort, `convert_bit_depths_to_symbols`, the run and trailing-zero
  scans of `write_huffman_tree` and the front passes of
  `optimize_huffman_counts_for_rle` (now one walk instead of three) compare
  sixteen entries at once and walk the bit mask (`shared::scan`). That code
  runs outside the encoders' SIMD entries, so it uses the target's baseline
  level, fixed at compile time (`shared::baseline`: SSE2, NEON or scalar
  lanes). With the bucket sort, 1 KiB inputs at q3-q9 compress 8-13% faster
  in instructions and 7-16% in time. Tests run every scan on the scalar,
  baseline and detected levels against the plain loop.
- **Quality 1 packs literals four at a time.** It accumulated literal codes
  until the next would overflow the bit writer's 56 bits, a branch per
  literal; it now writes four codes per call (at most 14 bits each) and the
  rest in one more, as quality 0 already did. Binary input, where most bytes
  are literals, compresses 10-11% faster at q1.
- **Next-position bucket prefetch at qualities 5-9.** The bucket tables
  outgrow L2 from q6 up, and the load of a bucket's newest slot was the most
  sampled instruction of the search. Each search now hints the bucket of the
  next position, and a match the one after it, with an L1 read prefetch
  through the `branches` crate (`prefetcht0` on x86-64, `prfm pldl1keep` on
  AArch64), which keeps the inline assembly out of this crate. The reference
  prefetches at the start of each search instead; that placement measured
  slower on binary input (q7 +2%). It is a hint only. Text compresses
  3-5.5% faster at q5-q9 on x86-64, the 3.85 MB corpus 5-9%.
- **Quality 11 replays repeated distance-cache probes.** 44-57% of the start
  positions `update_nodes` tries at a byte carry the same distance cache as
  an earlier one there, and such a start finds exactly the same copies. Their
  hits (code, length) are now recorded per start and replayed through the
  same pricing in the same order, skipping the probes: 6-11% fewer
  instructions and 4-6% less time at q11. Quality 10, which tries one start
  per byte, compiles the replay out.
- **Built-in dictionary words decode with fixed-size copies.** Every built-in
  prefix and suffix is at most eight bytes and a word at most 24, so the
  decoder copies them as fixed 8- and 32-byte moves into its scratch instead
  of three variable-length `memcpy` calls per reference; an out-of-line exact
  copy handles the last words of the table. Dictionary-heavy text decodes
  3-8% faster in instructions; a test checks all 121 transforms against the
  general transform.
- **The bucket prefetch also runs on AArch64.** `shared::baseline::prefetch`
  now calls `branches::prefetch_read_data` instead of `_mm_prefetch` through
  `fearless_simd::kernel!`, which only reached x86-64. It stays a read hint,
  as in the reference: the bucket is read before it is written.

## [v0.5.15](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.15) - 2026-10-14

- Parallel history no longer slows down short-period input. 0.5.14 stored
  every history position in the match finder; in zeros or a short record
  repeated over and over they all share a few keys, and each search there
  measured every one of them to the full run length. History is now stored the
  way a stream stores its own copies: inside a run that repeats a period of up
  to 1 KiB for more than four periods, only the last four periods are kept.
  Output is unchanged. With 256 KiB segments and a 22-bit window (one task,
  best of 7, Apple M5 Pro), the bytes 0-255 repeated to 1 MiB take 0.4 ms
  at q9 instead of 7.8 ms (0.1 ms without history in 0.5.13) and zeros 0.2 ms
  at q5 instead of 0.4 ms; finding the runs costs other input 1-5% (random
  1 MiB at q5: 1.3 ms instead of 0.8 ms).

## [v0.5.14](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.14) - 2026-10-14

- Parallel segments at qualities 2-9 copy from the input before them. Each
  segment's part takes the last quarter of a segment before it, within the
  window's backward limit, as history it has already emitted, the way brotli
  1.0's `BrotliEncoderSetCustomDictionary` primed an encoder: the bytes fill
  the window and match finder, nothing is written for them, and the decoder,
  which has decoded the parts before, holds them. Before, every segment started
  from nothing. Batches read the history with each segment; streams keep it
  across parts, so after a `Flush` it may come from several short ones. With
  1 MiB segments (one task, best of 7, Apple M5 Pro), alice29.txt repeated to
  4 MiB is 51,261 bytes at q6 (its segments compressed separately: 203,708);
  `seq 1 1300000` at q6 with a 22-bit window 376,734 bytes instead of 390,766;
  three copies of `/usr/share/dict/words` and mixed binary input 0.2-0.6%
  smaller. The
  hashing costs time: q9 with a 22-bit window took 11-12% longer on `seq` and
  mixed input, q6 2-9%; repetitive text got faster. Qualities 0-1 and 10-11 are
  unchanged. Parallel output at qualities 2-9 changes and still decodes with
  Google's decoder, checked on batches and on streams flushed at random points.
  Serial output is unchanged.

## [v0.5.13](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.13) - 2026-10-14

- Parallel segments at qualities 2-9 use the short distance codes again. An
  independent fragment wrote every copy distance in full, because the
  decoder's distance cache at its start is left by the fragments before it.
  It now starts with distances that never match in all four cache slots, so a
  short code only refers to a slot the fragment's own copies filled, and the
  rest of the fragment encodes distances as a serial stream does. Input with
  one repeated distance shrinks most: 9.3 MB of `seq 1 1300000` at q6 with
  1 MiB segments gives 387,467 bytes instead of 2,210,113 (serial 377,638,
  the 1 MiB segments compressed separately 392,833), and one 1 MiB segment
  as a fragment 70,714 instead of 358,630 (serial 71,446). Text without
  such repeats is within 0.1%: three copies of `/usr/share/dict/words` at q6
  give 2,295,903 bytes instead of 2,297,066. Parallel output at these
  qualities changes; it still decodes with Google's decoder, checked on
  `seq`, text, random and mixed input at q2-9 with 64 KiB and 1 MiB segments
  and windows of 16, 19 and 22 bits. Speed now matches serial compression of
  the same segments (one task, best of 7, Apple M5 Pro, lgwin 19): `seq` q6
  102 ms (serial 101 ms, before 96 ms), q9 222 ms (serial 223 ms, before
  192 ms, when the explicit distances skipped the cache work); text within
  1%. Qualities 0-1 and 10-11 keep writing explicit distances in fragments.
  Regression tests check that a q2-9 fragment stays within 5% of a serial
  stream and that a fragment repeating at the distances a fresh cache starts
  with decodes after one that left other distances in the decoder's cache.

## [v0.5.12](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.12) - 2026-10-14

- A reused quality 5 or 6 compressor takes the dense bucket table from its
  second stream on once the input reaches a sixty-fourth of the table (16 and
  32 KiB with the 14-bit shapes, 64 KiB with the 15-bit `H6` q6 shape), as
  qualities 7-9 already did; before, incompressible and binary inputs below the
  first-stream limit stayed on the slower on-demand layout however often the
  compressor was reused. Output is unchanged. Measured with a scratch harness
  (reused `Compressor`, best of 2-3 runs, one pinned core, Intel i7-13700KF,
  WSL2, C identity checked): random 64 KiB q6 115 -> 67 us (C 85-92 us), random
  32-64 KiB q6 0.54-0.73x the previous time, binary 16-24 KiB q5 0.88x;
  text, JSON and repetitive input from 4 to 128 KiB within the +-4% noise.
  Such a compressor now retains about 1-2 MiB more (q6 random 64 KiB: 1.4 ->
  3.5 MiB, what text of the same size already retained). Cold one-shot
  calls are unchanged. Reported in issue #5.
- Parallel memory staging doubles a task's buffer, capped at its staged-payload
  bound, instead of reserving each appended part exactly. Output and memory
  accounting are unchanged; a single-segment part is still handed over without
  spare capacity. A 256 MiB random input at q0 with 64 KiB segments and four
  tasks took 114-119 ms instead of 143-191 ms; with 4 MiB segments the two are
  about 4% apart. Reported in issue #5.

## [v0.5.11](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.11) - 2026-10-13

- Add Apache 2.0 license
- `ParallelEncoderSession` and `ParallelEncoderSessionOwned` have
  `process_uninit`, which delivers into `&mut [MaybeUninit<u8>]` such as
  `Vec::spare_capacity_mut` without zeroing it first. It produces the same
  bytes, counts, statuses and errors as `process`, writes nothing past
  `produced`, and may be mixed with `process` on one stream. The AFL `parallel`
  target alternates the two.
- Parallel streams have `std::io` adapters. `ParallelCompressor::writer(sink, window)`
  returns a `ParallelEncoderWriter` and `ParallelCompressor::reader(source, window)`
  a `ParallelEncoderReader`, each beside the `ParallelTaskQueue` their segment
  tasks go to, as `start` does. Both drive the parallel session and produce its
  bytes, so without a flush the output is byte-identical to `prepare_slice`
  however writes or source reads are split. Unlike `process`, they block in
  `wait` while the window is full or a part is pending, so the queue must run
  on other threads. The writer keeps `EncoderWriter`'s transactional guarantees:
  nothing is lost to short writes or sink errors, `Write::flush` is
  `Operation::Flush`, and `finish` returns the adapter inside `FinishError` for
  a retry. `reader.into_parts()` returns read-ahead source bytes as
  `EncoderReaderParts`. `ParallelEncodeError` now converts into
  `std::io::Error`, taking the kind of its root cause through `StreamFailed` and
  `BatchFailed` and never `Interrupted` or `WouldBlock`. The AFL `parallel`
  target also drives both adapters.

## [v0.5.10](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.10) - 2026-10-12

- Parallel compression accepts input incrementally. `ParallelCompressor::start(window)`
  returns a `ParallelEncoderSession` and a `ParallelTaskQueue`;
  `into_session(window)` returns the owned `ParallelEncoderSessionOwned`. Each
  full segment the session accepts becomes a task on the queue, which the
  caller's executors drain with `for task in queue { task.run() }`; finished
  parts are delivered in input order through `process`, `flush` and `finish`,
  which never block, while `wait` blocks for one completion. `window` bounds the
  segments queued, running or awaiting delivery, and so the session's memory;
  a full window reports the new `ParallelEncoderStatus::Pending`. Without a
  flush the stream is byte-identical to `prepare_slice` over the same bytes for
  any chunking, window and execution order, including the serial fallback for
  small inputs. Finishing, failing or dropping the session closes the queue, so
  executor loops end; dropping every queue handle fails the stream with the new
  `ParallelEncodeError::TaskQueueClosed` instead of hanging, and failures are
  reported as the new `ParallelEncodeError::StreamFailed` with the cause as its
  source. Batch output is unchanged; batch completions now use an unbounded
  ID channel.
- Measured with `cargo bench --bench parallel -- 'parallel/q(1|5)/text-(1|16)MiB/(tasks|stream-tasks)/'`
  (Alice cycled to 1 and 16 MiB, 256 KiB and 4 MiB segments, 64 KiB input
  calls and output buffer, Apple M5 Pro, Rayon pool of four): streaming costs
  0.2-2.9% against the batch with one inline task (q5 16 MiB 8.08 -> 8.32 ms)
  and 1.3-8.5% with four executors (q1 16 MiB 3.47 -> 3.74 ms, q5 16 MiB
  2.18 -> 2.37 ms, q5 1 MiB 1.97 -> 2.07 ms): the session copies input into its
  segments and output through the caller's buffer, where the batch reads the
  slice in place. Output sizes are identical.

## [v0.5.9](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.9) - 2026-10-11

- The four-slot quick match finders (`H4` and `H54`, quality 4) measure a
  candidate through one out-of-line call that also cuts the current window,
  instead of cutting it in front of the slot loop at every position. The
  shallow static-dictionary probe (qualities 2 and 4) copies the search result
  only when its bucket holds a word. Output is unchanged. Quality 4 runs
  1-3.5% faster on 2-170 KB web assets streamed in 32 KiB chunks, and the
  quality 4 criterion cases improve by a median of 2.3%; qualities 2 and 3 move
  by at most 3% on individual cases, with a median change below 1%.

## [v0.5.8](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.8) - 2026-10-11

- A reused `Compressor` keeps its encoder across a change of window, block
  size or size hint at qualities 0-9. A pooled compressor that serves inputs
  of different sizes declares a different window for each; that used to
  rebuild the encoder every time. Qualities 0 and 1 now only update the
  fragment limit and the stream header. Qualities 2-9 keep the ring buffer's
  allocation under the new geometry and keep the match finder as long as the
  window still resolves to the same one. Quality, mode, distance layout and
  context modeling still decide whether the encoder can be reused.
- When the size hint or window selects a different match finder at qualities
  5-9 (chain finders below a 16-bit window and bucket finders above it, H5/H6
  at the one-mebibyte hint, or quick storage for short inputs), only the
  finder is replaced. The old finder's dense bucket tables and chain slots are
  parked and handed to the next finder of the same kind without zeroing.
  Parked storage counts towards `Compressor::retained_bytes`.
  `RetentionPolicy::Bounded` drops it first and releases the workspace only
  if the compressor is still over the ceiling. A bucket finder that is still
  on its sparse layout rebuilds its index after such a switch.
- The chain match finders H40, H41 and H42 make the number of cached
  distances they check a compile-time parameter, so the probe loops have a
  fixed trip count. H40 and H41 allocate their single bank when they are
  created. The hop loop takes the bank as a fixed-length slice, rereads the
  current position's comparison bytes only when the best length changes, and
  bounds its reads by the masked window. Results are unchanged.
- Small encoder paths drop redundant work: the static-dictionary word test
  rejects most entries with one 8-byte XOR, Huffman literal emission walks a
  contiguous slice when the insert does not wrap the ring buffer, and the
  Huffman RLE count optimizer fills runs with slice writes instead of indexed
  loops.
- New differential tests against Google C cover reused small-window
  compressors, compressors reconfigured across windows, alternating short and
  long inputs, and inputs on both sides of the large-input hint. A regression
  test checks that `Bounded` trimming drops parked storage before it drops the
  encoder. The RLE optimizer is checked against a line-by-line transcription
  of the C reference on 4000 random histograms.

## [v0.5.7](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.7) - 2026-10-10

Output is byte-identical to v0.5.6 at every quality (vendored corpus plus
synthetic inputs, qualities 0-11). Instruction counts below are callgrind
totals for one compression with the default release profile; timings are in
the last item.

- Qualities 10 and 11 filter the sixteen distance-cache probes of each
  command start with one SIMD comparison instead of sixteen scalar ones. The
  two freshest cached distances nudged by up to three either way address two
  runs of seven adjacent ring bytes, so two eight-byte reads plus the third
  and fourth distances' bytes fill one `u8x16` that is compared against the
  continuation byte at once; only admitted codes run the exact scalar check,
  in the reference's order. `alice29.txt` q11 1.479G -> 1.156G instructions
  (-21.8%), q10 544M -> 511M (-6.0%).
- Qualities 7-9 filter their ten or sixteen cached-distance probes the same
  way, through the same private module. q7 -5.8 to -7.7% and q9 -8.1 to -15.5% instructions on
  `alice29.txt`, `lcet10.txt` and `mapsdatazrh`; q8 -0.9% and -4.4%, but
  +0.9% on `lcet10.txt`.
- Qualities 10 and 11 compare static-dictionary words with one `u8x32`
  comparison, case transforms included, instead of word-at-a-time and
  byte-at-a-time loops: the all-match search now enters the selected SIMD
  level once per position. q10 -5.6 to -5.8% and q11 -2.5% instructions on
  `alice29.txt` and `lcet10.txt`.
- The UTF-8 share test that picks the literal cost model and context mode at
  qualities 10 and 11 stops as soon as its answer is settled. `mapsdatazrh`
  q10 -1.3%, q11 -0.6% instructions; text unchanged.
- The greedy loops (qualities 2-9) run at the detected SIMD level, like every
  other encoder kernel, instead of always at SSE2 on x86. The candidate
  measurements kept out of line on purpose now enter the level's
  feature-enabled function directly, so their 32-byte comparisons inline into
  it rather than calling a helper per vector operation. Internally the
  encoders keep their `Backend` and dispatch it once per block instead of
  holding a boxed kernel object, and the parallel fragment kernels are a
  type-level choice, so serial-only builds do not link them. Against the
  previous tree, callgrind: q4-q9 -1.3 to -6.5% instructions except
  `alice29.txt` q4 +1.9% and random 64 KiB q4 +5.1%; q0-q3 and q10-q11 within
  ±0.8%. One idle core of an i7-13700KF, alternating
  with the previous tree, q2-q9 on Alice, 1 MiB cyclic Alice, structured
  binary and random 64 KiB: Alice q5/q6/q9 -2.1 to -2.6%, structured binary
  q6/q8 -7.9/-4.1%, random q7/q8 -7.9/-8.8%; random q4 +3.5% and q6 +4.7%,
  Alice q4/q8 +0.8/+1.2%; mean -0.9%. The compressor's machine code grows by about 2 MB
  (a one-shot harness binary's `.text` 2.36 -> 4.38 MB): the greedy loops are
  now compiled for SSE2, SSE4.2, AVX2 and AVX-512.
- Together, against v0.5.6: q10 -11.5% (`alice29.txt`), -11.0% (`lcet10.txt`),
  -7.0% (`mapsdatazrh`); q11 -23.8%, -23.3%, -19.4%.
- Measured with the implementation comparison (`benchmarks/comparison`, cold
  one-shot `compress`, eight corpora, i7-13700KF under WSL2, eight parallel
  single-core lanes, `enc-2026-10-09` against `enc-2026-10-02`): the median
  speed relative to Google C rose from 1.172x to 1.330x at q10 and from
  1.299x to 1.589x at q11; Alice at q11 1.29 -> 1.66 MiB/s (C 1.04 MiB/s),
  cyclic Alice at q10 21.7 -> 25.4 MiB/s. Output sizes are unchanged in all
  432 cases. A one-shot harness alternating this tree and v0.5.6 on one idle
  core: random 1 MiB q10 -13%, structured binary q10/q11 -4/-5%, Alice q8
  -2%, structured binary q7/q8 0.0/+0.6%. The 2026-10-09 decoder sweep
  (`dec-2026-10-09`) times unchanged decoder sources.
- Refresh the published encoder comparison at `38a3c10` (`enc-2026-10-09c`,
  432 cases, one pinned core, nothing else running); it replaces the
  eight-lane `enc-2026-10-09` and its size manifest. Median speed relative to
  Google C: q7 0.850x -> 1.039x, q5 0.960x -> 1.002x, q1 1.123x -> 1.196x;
  q0, q2-q4, q8, q9 -3.7 to +0.6%; q6, q10 and q11 -5 to -7%, because C gains
  more than mbrotli from an idle host (Alice q10: C 51.6 -> 45.0 ms, mbrotli
  37.7 -> 35.4 ms). mbrotli has the lower mean against C in 67 of 96 cases
  (was 66) and its 95% interval lies below every competitor's in 51 (was 39).
  Output sizes are unchanged in all 432 cases. The 36 cases that fell more
  than 3% in an exploratory four-lane sweep were timed against `270e6f2`
  alternating on one idle core: mean -0.19%, 33 within +-2%; the three slower
  ones execute -4.3%, -4.1% and +0.02% instructions (callgrind). The decoder
  comparison is not rerun; decoder sources are unchanged.

## [v0.5.6](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.6) - 2026-10-08

- `Decompressor::decompress_to_uninit` decodes compressed members straight
  into the destination and reads it back as history, as
  `decompress_to_slice` does, instead of decoding through the history ring
  and copying out. Safe code may read only what it initialized, so the
  destination is zeroed just ahead of the decoder, at most one meta-block and
  32 KiB at a time, through the new `borrowed-buf` 0.1.1 dependency (a stable
  port of `core::io::BorrowedBuf`, whose `append_fill` zeroes with a memset;
  `mbrotli` itself stays free of `unsafe`). Nothing past the reported length
  is written. Exact-sized destinations, i7-13700KF, one core, against v0.5.5:
  12% less time in geometric mean over text, binary, repetitive and stored
  corpora at qualities 1, 5, 9 and 11; 1 MiB text 15-20%, 152-481 KB literary
  texts 3-9%, binary 6-13%, data compressed more than 100:1 28-41%; stored
  members and 1 KiB outputs unchanged. It now trails `decompress_to_slice`
  into an initialized slice by 1.2% (was 17%).
- `Decompressor::decompress_into`, and `decompress` on a reused decoder,
  decode the first member straight into the vector's new tail as its history
  instead of through the ring with a copy, zero-filling the vector only 32 KiB
  ahead of the decoder, and append a complete stored member straight from the
  input, as `decompress` already did for a fresh vector. The reservation still
  grows per chunk, as before. Criterion `decompress/reused` (q0-q11, default
  release profile, i7-13700KF) against v0.5.5: 39% less time in geometric
  mean; 1 MiB text 18-31%, data compressed more than 100:1 35-58%, stored
  256 KiB 65% and stored 10 KiB 89-92%, literary texts 1-5%, binary 6%
  faster to 2% slower, mapsdatazrh unchanged to 3% slower. `decompress/tiny` reused 49% and
  `decompress_with_dictionary` 12% less time. A fresh decoder's `decompress`
  keeps its collect path and is unchanged.
- `mbrotli_decompress` calls `decompress_to_uninit` for every destination
  larger than 1 KiB instead of zeroing destinations up to
  `max(64 KiB, 4 x input_len)` in full for `decompress_to_slice` and decoding
  larger ones through the ring: 9% less time in geometric mean on the same
  corpora, 15-20% on 1 MiB of text, 28-41% on data compressed more than
  100:1, no case slower beyond noise. `mbrotli_compress` no longer zeroes the
  destination at qualities 0 and 1: `compress_to_uninit` measured as fast as
  in-place fragments, and zeroing cost up to 21% on repetitive input. The
  only bytes written past the result are now those of a decoding destination
  of at most 1 KiB, zeroed through `BorrowedBuf::ensure_init` instead of an
  `unsafe` cast.
- Drop zero-fills whose zeros were never read: greedy block splits and hq
  match counts are pushed in order instead of zeroed and then overwritten, hq
  reindexed histograms are pushed, the hq batch is no longer cleared twice,
  the literal context map is built by `extend` (and no longer resized before
  clustering rebuilds it), and parallel assembly allocates its 128 KiB spool
  buffer only for spooled artifacts. Output is unchanged. This is a cleanup,
  not a speedup: callgrind counts within 0.06% of before at qualities 1-11 on
  1 KB to 152 KB inputs (q11 -0.03..-0.06%).

## [v0.5.5](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.5) - 2026-10-02

- Fix redundant crate-documentation type links rejected by Rust 1.99's strict
  rustdoc checks, preserving feature-dependent destinations. CI also checks
  std experimental documentation, which all-features builds exclude.
- Infer the size hint of a stream of unknown length the way C's
  `BrotliEncoderCompressStream` does. `UpdateSizeHint` runs right before C first
  encodes — when an input block fills or a flush or finish is requested — and
  takes the buffered bytes plus the caller's remaining input; mbrotli kept the
  hint at zero for the whole stream instead. Qualities 4 to 9 choose their match
  finder (H4/H54, H5/H6) and the complex static context map from that hint, so a
  body of a mebibyte or more handed to a session in one call (what async
  adapters such as async-compression and tower-http's `CompressionLayer` do)
  compressed worse than C: on a 1 MiB JSON body, 233096 bytes instead of C's
  216281 at quality 4 (+7.8%) and +2.7-3.4% at qualities 5-9. Sessions,
  `EncoderWriter`/`EncoderReader` and framed resources of unknown length now
  emit C's bytes for every call sequence covered by `tests/size_hint.rs`,
  including an empty first flush. Storage (match-finder layout, quick-table
  variant, window capacity) is sized for the inferred total only when the first
  encode is a finish of at most 4 KiB: a flushed or block-filled stream goes on,
  and above 4 KiB storage sized for the total measured up to 24% slower on JSON
  and HTML than storage sized for an unknown total. Codec-level, a fresh
  `Compressor` per body (`Process` then `Finish`, 4 KiB output slices, one
  pinned core, best of three): 1 KiB JSON at quality 2 7.0 -> 5.3 us, quality 4
  19.6 -> 16.0 us, quality 5 34.3 -> 21.5 us, quality 6 63.3 -> 21.1 us
  (C: 4.4, 15.2, 17.6, 17.9 us); 2-50 KiB JSON and HTML at qualities 2-6 within
  3% of before except quality 3 JSON near 10 KiB (+4-5%). `InputSize::Exact`
  streams and one-shot calls are unchanged.
- Choose the quality 5 and 6 match-finder table layout from what the first
  block holds when the input size is known (one-shot calls, `InputSize::Exact`
  sessions). The dense table costs a 1-2 MiB clear and pays off with the number
  of stores, which depends on the data: text, markup, JSON and binary formats
  store at almost every position, repetitive input almost never. 256 sampled
  eight-byte windows now classify the block: ordinary data takes the dense table
  from 8 KiB at quality 5 and 16 KiB at quality 6 (was 32 and 128 KiB),
  repetitive data keeps the on-demand layout when the block covers at least
  half the input, and incompressible data keeps the old limits. Cold one-shot
  `Compressor::compress`, one core, best of five, against the previous commit:
  JSON, HTML, English text, map tiles and a binary AST at quality 5 8-16 KiB
  0.79-0.97 of the previous time, at quality 6 16-64 KiB 0.77-0.97; runs of one
  byte, `backward65536` and `quickfox_repeated` at quality 5 32-128 KiB
  0.24-0.56 and at quality 6 128 KiB 0.24-0.32 (`backward65536` cycled to
  128 KiB at quality 6: 69.4 -> 21.2 us, C 23.7 us). The sample costs 0.3-1 us
  per stream from 8 or 16 KiB, measurable only on repetitive input whose layout
  it leaves unchanged (+4-8% on 5-15 us compressions). Output is unchanged.
- Allocate the full quick (H2/H3/H4/H54) match-finder table only once the
  encoder knows its size — in the constructor for a declared size, at size
  inference for a session of unknown length — instead of in the matcher's
  constructor, so a session that swaps in the small-input matcher for a short
  body does not allocate and free a zeroed table of up to 4 MiB. The table is
  still allocated before the window, where it gets fresh zero pages.
- Bump hotpath to 0.28
- Cut the greedy encoder's per-position and per-literal work at qualities 4
  to 9, where lzbench 2.4 had mbrotli compressing up to 9% slower than Google
  Brotli. The deep, untagged bucket matchers (qualities 7 to 9) record the
  positions a match covered by hashing eight-byte windows of one slice when
  the range does not wrap the ring, instead of a bounds-checked masked read
  per position; the shallow tagged ones (qualities 5 and 6) address a bucket's
  position and tag with one flat index, as the reference does; and the greedy
  meta-block builder hands a command's literals to the block splitter as one
  slice, cut only where a block fills, and tracks the previous two bytes only
  when it models literal contexts. Built the way lzbench builds Rust codecs
  (fat LTO, one codegen unit), callgrind counts on the first 60 MB of
  `silesia.tar` 2.8% fewer instructions at quality 4, 2.2% at quality 5, 1.6%
  at quality 6, 12.9% at quality 7, 15.2% at quality 8 and 14.5% at quality 9
  (on its first 10 MB, the `dickens` text: +0.4%, -1.0%, -0.6%, -9.6%, -13.4%
  and -14.6%); qualities 0 to 3 and 10 and 11 are unchanged. Output is
  byte-identical at every quality. In lzbench 2.4 built from source on an
  i7-13700KF (WSL2, one pinned core, whole Silesia tar, window 22), quality 8
  compresses at 23.1 MB/s where the previous commit did 21.6-21.9 MB/s
  (Google Brotli from lzbench's gcc 15 release binary: 24.4 MB/s); qualities
  0, 2 and 5 move within run-to-run noise (559-563, 218 and 87.7-88.8 MB/s
  against 561-562, 215-216 and 87.9-89.2 MB/s; C: 572-574, 235-236 and
  89.8-91.2 MB/s). The quality 2 gap is in the search's lazy-match path and
  the bit writer's literal loop, both limited by register pressure; attempts
  there, including an inline scalar match length that gained 2% without LTO,
  did not survive lzbench's fat-LTO build.
- Refresh the published encoder and decoder comparisons (`enc-2026-10-01`,
  `dec-2026-10-01`; identical output and input sizes) and add a local lzbench
  rerun to the benchmark index, kept apart from the independent results. The
  comparison package's lockfile now records mbrotli 0.5.4 and its
  `fearless_simd_macros` dependency, which `--locked` builds had refused since
  0.5.4, and the chart test matches quality labels whole, so `Quality 1` no
  longer finds `Quality 11` first.
- Record a four-hour AFL campaign of every compression and decompression
  target in both builds on the changed encoder (386 million executions, 65
  workers): no crashes; five saved `encoder_session` timeouts are quality 10
  and 11 search cost on an oversubscribed host and finish cleanly standalone.
  See `docs/correctness.md`.
- Cut the decoder command loop's instructions and branches. lzbench 2.4's
  decompression gap to Google Brotli came from running 19% more instructions
  and 33% more conditional branches than C (callgrind on the whole Silesia tar
  at quality 5 with lzbench's own release binary, whose C side gcc 15 builds
  10% faster than gcc 11 does); fewer mispredictions kept mbrotli ahead on
  Intel but not on the AMD EPYC the published run used. The loop now refills
  its bit reservoir through a slice cursor, testing one length where it tested
  an index and a length; resolves the four distance-context tables once per
  distance block type instead of bounds-checking a table per distance; tries
  the 16- or 32-byte snapshot copy before testing a copy's exact extent, since
  the snapshot's own window checks already prove the copy does not wrap;
  tests a copy length once against the smaller of the meta-block's remaining
  length and the output space; and, for linear slice history, drops the
  ring-end test after every literal run and copy. On the first 40 MB of
  `silesia.tar`, `decompress_to_slice` runs 11.2% fewer instructions and
  12.9% fewer branches at quality 0, 11.0% and 11.5% fewer at quality 5 and
  9.7% and 10.0% fewer at quality 11, now fewer instructions than C at quality
  5; `alice29.txt` runs 12% fewer instructions at qualities 1, 5 and 9. Time
  on an i7-13700KF (WSL2, one pinned core) on the whole Silesia tar rises from
  553, 653, 734, 788 and 684 MB/s to 590, 692, 771, 829 and 700 MB/s at
  qualities 0, 2, 5, 8 and 11, and on `alice29.txt` by 8.6-9.0%. Output
  through the ring (`decompress`, sessions, readers and writers) runs 5% fewer
  instructions; Criterion's `cold`, `tiny` and `streaming` groups are
  unchanged within noise except `text-1MiB` cold, 5.5% faster. In lzbench
  itself on the same host (`-t0,5 -i1,3`, whole Silesia tar, through
  `mbrotli_decompress`), against the lzbench 2.4 release binary's gcc 15 C
  decoder at 512, 610, 683, 729 and 615 MB/s, mbrotli 0.5.2 decodes at 541,
  645, 707, 762 and 640 MB/s and this build at 572, 673, 749, 809 and 666 MB/s
  (qualities 0, 2, 5, 8 and 11). An AMD EPYC run is still needed to confirm
  the published gap has closed.

## [v0.5.4](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.4) - 2026-09-30

- Enter the encoder's SIMD feature contexts through `#[simd]` from the new
  `fearless_simd_macros` dependency (enabled by `compression`) instead of
  `Simd::vectorize`. The macro passes each argument to the feature-enabled
  function separately, where `vectorize` passed a closure's captures as one
  struct behind a pointer; this matters where such a function stays out of
  line, such as the per-position tree store at qualities 10 and 11. Against
  the previous commit on x86-64 AVX2, callgrind counts (geometric mean over
  six corpora per quality: generated 1 KiB and 64 KiB text, 256 KiB binary
  and incompressible data, `alice29`, `mapsdatazrh`) 1.2% fewer instructions
  at quality 10, 0.8% fewer at quality 11 and 1.4% fewer at quality 3, but
  0.9% more at quality 0 and 1.7% more at quality 1, where the scan now keeps
  one more argument in a register and spills more; qualities 2 and 4-9 are
  within 0.5%. Time does not resolve a difference: paired runs inside one
  binary give -2.2% at quality 11 and +1.4% at quality 1, while Criterion
  `reused` runs of the two builds on one core give +0.8% at qualities 10 and
  11, +1.0% at qualities 1 and 2, -0.6% at quality 0 and 0.0% at quality 3,
  with single cases disagreeing in sign by up to 8%. Output is byte-identical
  at every quality, with and without an attached prefix dictionary.
- Move the repository to the public
  [M-Compressors](https://github.com/M-Compressors) organization. The crate
  metadata, README, documentation links and changelog now point to
  <https://github.com/M-Compressors/mbrotli>.
- Document mbrotli's first independent results in lzbench 2.4 on the Silesia
  corpus in the README and the benchmark results index.
- Compile quality 10 and 11 compression without an attached prefix
  dictionary separately from compression with one, as qualities 5 to 9
  already were. Without a prefix, every prefix offset and prefix probe
  disappears from the Zopfli search. Against the previous commit, callgrind
  counts 0.1-2.6% fewer instructions at quality 10 and 0.2-2.9% fewer at
  quality 11 on alice29, mapsdatazrh, random_org_10k.bin and generated text
  and incompressible data. Single-core time is 1.4% lower at quality 10 and
  1.1% lower at quality 11 (0.5-2.8% per case), and the output is
  byte-identical.
- Compile `decompress_to_slice`'s linear decoding as its own instantiation of
  the decoder state machine instead of testing a flag inside it. The linear
  command loop no longer carries ring growth, wrapping copies or a history
  mask, which freed registers in the loop. Across 8 corpora at q1/q5/q9/q11
  (Google's `alice29`, `lcet10`, `plrabn12`, `mapsdatazrh`,
  `random_org_10k.bin`, `quickfox_repeated`, plus generated 1 MiB text and
  256 KiB incompressible data) and compared with the previous commit on
  x86-64 AVX2:
  - `decompress_to_slice`: 6.6% fewer instructions on average (callgrind),
    12.8% fewer on text. Single-core time is 0.5% lower on average: 1 MiB
    text at q5/q9/q11 decodes 3.4-6.1% faster, the vendored text files
    -2.2% to +0.7%, and `mapsdatazrh` at q1/q5/q9 2.0-2.4% slower.
  - `decompress_to_uninit`: 1.3% fewer instructions, but about 3% more time
    at q1 and q5.
  - `decompress` and streaming: +0.1% instructions, 0.2-1.3% more time.

  The timings are medians of paired runs on one otherwise idle core, and
  their resolution is about 2%: two copies of identical code built into one
  benchmark binary differ by that much on average. For that reason,
  instruction counts are the primary evidence here.

  Output is unchanged. A program that uses both the linear and the ring paths
  carries about 60 KiB more decoder code.

## [v0.5.3](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.3) - 2026-09-28

- Add output into uninitialized memory: `EncoderSession::process_uninit`,
  `EncoderSessionOwned::process_uninit`, `Compressor::compress_to_uninit`,
  `DecoderSession::process_uninit`, `DecoderSessionOwned::process_uninit` and
  `Decompressor::decompress_to_uninit` take `&mut [MaybeUninit<u8>]`, such as
  `Vec::spare_capacity_mut`, and write exactly the bytes they report, nothing
  past them. Bytes, counts, statuses and errors match `process`,
  `compress_to_slice` and `decompress_to_slice`, and the two kinds of calls may
  be mixed on one session. The crate stays free of `unsafe`: an uninitialized
  destination cannot be read back, so q0/q1 encode through scratch and copy
  each block once instead of writing it in place, and one-shot decoding
  delivers through the history ring instead of using the destination as
  history. `process`, `compress_to_slice` and `decompress_to_slice` keep their
  in-place paths. The decoder is generic over its destination rather than
  matching on it, so initialized decoding runs the code it ran before:
  against the commit before this change, `decompress` and
  `decompress_to_slice` execute within 0.4% of the instructions on Alice
  (callgrind) and the cold decoder comparison's median time ratio is 0.98 with
  Google C as control; a first version that matched on the destination inside
  the decode loop had made text and binary decoding 4-7% slower. Compression
  paths execute within 0.01%. `decompress_to_uninit` copies a complete stored
  member that fits straight from the input, as `decompress` does.
- `mbrotli-ffi` views the caller's output as `MaybeUninit<u8>` and passes it
  to `compress_to_uninit` and `decompress_to_uninit`, so an uninitialized C
  buffer is no longer viewed as `&mut [u8]` before it is initialized. Results
  are unchanged. Where zeroing the buffer costs little next to the work, the
  functions zero it and keep the in-place paths: `mbrotli_compress` at
  qualities 0 and 1, and `mbrotli_decompress` when the capacity exceeds the
  input or is at most 1 KiB, each only up to 64 KiB or four times the input.
  Bytes of `output` past the result may therefore be overwritten, as the
  header now documents. On the `one_shot` benchmark against the commit before
  this change, decompression of Alice and `mapsdatazrh` is level, a 10 KiB
  stored stream decodes in 81 ns instead of 93 ns, and q1 compression of
  Alice is level; without these paths they had been 2-7% slower, 2.3 times as
  slow and 3-5% slower.
- Fix a decoder session that failed `MemoryLimitExceeded` where
  `decompress_to_slice` into the same buffer reached the real outcome: before
  decoding a long run of literals, the fast command loop grew its history
  ring for the whole run rather than for the output the call can hold, so a
  truncated large-window stream declaring a 12 MiB insert reserved 16 MiB for
  a 768-byte destination. Found by the `decompress` AFL target; the minimized
  input is a regression test and a committed regression input.
- Refresh the published encoder and decoder comparisons (2026-09-28), which
  ran as parallel corpus shards, and document sharded runs in the benchmark
  guide. The September 26 records and size manifests are replaced.
- Add the `encoder_session` and `decoder_session` AFL targets, which own
  session coverage for both codecs: borrowed and owned sessions with `process`
  and `process_uninit` mixed call by call, the `flush` and `finish`
  shorthands, idempotence after `Finished`, no writes past `produced`, `reinit`
  from every state an owned session can be in, and the codec an owned session
  hands back. `streaming_equivalence`, `output_capacity` and `decompress` check
  `compress_to_uninit` and `decompress_to_uninit`. Both targets run in the
  `CI Fuzz` matrix and their regression corpora in `ci.yml`.
- `EncoderConfig::new()`, `DecoderConfig::new()`, and, behind `experimental`,
  `FramedEncodeConfig::new()` and `FramedDecodeConfig::new()` return the
  default configuration as a `const fn`, so configurations can be built in
  `const` and `static` items. `Default` for each delegates to them.
- Buffers are sized instead of rebuilt or re-zeroed, several index loops are
  iterators, and tables that never change length are fixed-size. Output is
  byte-identical (320 compression, streaming-reader, reuse and decompression
  cases compared by hash, q0-q11 on `alice29.txt`, `mapsdatazrh`,
  `plrabn12.txt`, 1/4/16 KiB text and 64 KiB random bytes).
  - q10/q11: the cost model's histograms and literal price table are
    `Box<[T; N]>`; the per-byte price spread and carried sum iterate the price
    slice. The block splitter's per-batch scratch is inline `[u32; 64]`,
    insertion costs are built row by row, block lengths come from `chunk_by`,
    block histograms from `add_vector`, and its per-split buffers are resized
    without a preceding `clear()` (the switch bitmap was zeroed twice).
    Clustering and refinement no longer clone a histogram to read it: pair
    pricing uses a new one-pass `Histogram::set_sum`, merges borrow through
    `split_at_mut`.
  - q2/q3: the command writer narrows the literal code tables to 256 entries
    once per meta-block, removing the per-literal bounds checks.
  - `EncoderReader` keeps its 64 KiB read buffer sized and tracks the valid
    range, instead of clearing and zero-filling it before every read.
  - Encoder output storage and the q0/q1 hash table grow through a new
    `shared::fixed::grow_zeroed`: the first allocation stays a zeroed
    allocation, later growth uses `Vec::resize` (which a custom allocator can
    do in place). The quick matchers' small-input map zeroes and extends its
    vector on reset. `fixed_table` moved to `shared::fixed`.
  - Decoder: a context map with several trees reserves and appends its
    entries instead of being zeroed twice after `reset` cleared it; the
    distance table and prefix-crossing history are refilled without a zero
    fill; a simple prefix-code description no longer clears the symbol lists
    and code lengths it never reads.

  Instructions per call (callgrind, cold `Compressor::new` + `compress`, this
  host): q10 -1.2% on `alice29.txt`, -2.3% on 1 KiB text; q11 -0.7% on
  `alice29.txt`, -1.1% on 64 KiB random; q2 -3.3% on `mapsdatazrh`, -0.2% on
  text; q3/q4/q5 -0.2..-0.3% on text; `EncoderReader` -2.1..-2.8% at q0/q1 and
  -0.7% at q5. q0/q1 one-shot unchanged. Decoding 1 KiB is 1.3-1.5% faster in
  wall-clock (alternating binaries, min of 9); larger decodes are unchanged
  within noise. `mapsdatazrh` q5 shows +0.1% instructions where libc `memset`
  moved inline into `store_meta_block` (callgrind counts `rep stosb` per byte);
  a reused encoder growing its buffers at q1 shows +6.4% instructions for the
  same reason but runs 6.7% faster.
  Rewrites measured and dropped: loops in the Huffman tree writer, the RLE
  count optimizer and the block-split and context-map writers moved
  `store_meta_block` by +0.6% to -0.4% depending on the corpus; `H10`'s bucket
  table as `Box<[u32; N]>` would need an `Option` check costing as much as the
  bounds check it removes.
- The literal-cost estimator used by qualities 10 and 11 reads the logarithms
  of its sliding-window counts from a precomputed table instead of a
  one-entry cache in front of the library `log2`. Counts below 256 use the
  existing table; the 3745 counts from 256 to the window's 4000-byte limit
  are computed once per encoder, the first time it prices a block of at least
  256 bytes, by the library `log2` that `fast_log2` falls back to (now a
  shared `log2` helper). The values are the ones `log2` returns, so output is
  unchanged. Building the table takes about 6 us; a new q10/q11 compression
  of a 256 B-1 KiB input is 2-5% slower for it, and 16 B inputs are
  unaffected.
  The estimator is 9-16% faster (hotpath, release, Apple M5 Pro, 10 runs of
  q10 and q11 on `alice29.txt` 662 -> 555 us, `mapsdatazrh` 661 -> 562 us,
  `plrabn12.txt` 901 -> 818 us per call). It is about 1% of a q10/q11
  compression, so end-to-end time changes by less than the noise. Each
  q10/q11 encoder that prices a block of at least 256 bytes retains 29 KiB
  more.

## [v0.5.2](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.2) - 2026-09-26

- Add a manually dispatched `release.yml` workflow that publishes `mbrotli`
  from a `v*` tag through crates.io trusted publishing. It refuses branches
  and tags that do not match the package version, and stores no API token.

- Add the `mbrotli-ffi` workspace crate, a C ABI over the one-shot codecs.
  It builds `libmbrotli_ffi` as a static and a shared library and ships
  `include/mbrotli.h` with `mbrotli_compress`, `mbrotli_decompress`,
  `mbrotli_compress_bound` and the `mbrotli_result` status codes. Compression
  is byte-identical to Google's `BrotliEncoderCompress` with the same quality
  and window, including its one-byte empty stream and its fallback to an
  uncompressed stream, and `mbrotli_compress_bound` equals
  `BrotliEncoderMaxCompressedSize`. Null, oversized and overlapping arguments
  are rejected with `MBROTLI_INVALID_PARAMETER` before any memory is touched,
  and panics never unwind into C. `mbrotli_decompress` stops at the first
  failure it meets, so a stream corrupt only past the point where the output
  fills up returns `MBROTLI_OUTPUT_TOO_SMALL`, and `MBROTLI_ERROR` with a
  larger buffer. A new `c_abi` AFL target checks the ABI
  against Google's one-shot encoder and streaming decoder, and
  `mbrotli-ffi/benches/one_shot.rs` compares both one-shot APIs.

- Refresh the encoder comparison (`enc-2026-09-26b`, 432 cases, same corpus,
  sampling and competitors) for the encoder changes below, and regenerate the
  quality pages and charts. Output sizes are identical to the previous sweep.
  mbrotli's median speed / C moved to 0.984x at q4 (was 0.955x), 0.984x at q5
  (0.942x) and 1.145x at q3 (1.076x); the decoder comparison is unchanged.
  Retire superseded benchmark snapshots from `docs/benchmarks/`: the
  2026-09-25 size manifests, the competitor-path, implementation-comparison
  and 2026-09-14 encoder-optimization reports, the decoder before/after and
  owned-output pairs, and the q11 review sweep. Git history keeps them; the
  plot test now builds its own paired-run fixture.

- `Compressor::compress` and `compress_into` reserve less up front at
  qualities 2-11: the reference's maximum stream size (the input plus four
  bytes per 16 KiB and six bytes of framing) instead of twice the input.
  Those qualities append each finished meta-block, so a longer stream only
  grows the vector; qualities 0 and 1 keep the full bound their bit writer
  fills directly. Output is unchanged; the returned vector's capacity is
  smaller. Halving the destination kept a cold 1 MiB call's peak footprint
  under glibc's adaptive trim threshold, which it used to exceed, so the heap
  was handed back and faulted in again on every call. With the system
  allocator at default settings (i7-13700KF, CPU 2, minimum of 3 runs), cold
  quality 4 on Alice repeated to 1 MiB went from 3125 to 1519 us (1746 to
  111 page faults per call; C 1812 us) and quality 2 from 1471 to 1016 us.
  1 MiB of random bytes still exceeds the threshold: 2332 us against C's
  950 us, which keeps its heap because its full-window ring-buffer
  allocation raises glibc's threshold.

- Faster compression at qualities 2-4, with byte-identical output. The quick
  matchers (`H2`, `H3`, `H4`, `H54`) keep the match-length scan past the first
  word out of line, so its setup is no longer hoisted in front of the slot
  loop and paid at every position; the searched and candidate windows are cut
  with 32-bit arithmetic, which leaves one bounds compare. A shallow
  static-dictionary probe answers an empty bucket inline instead of calling
  the probe (the lookup is still counted, so the give-up point is unchanged),
  and the shallow/deep choice is now a const parameter. The ring buffer
  appends each prefix write instead of zero-extending the buffer and copying
  over the zeros, and reserves the one-shot size hint on its first growth
  instead of reallocating at every doubling. Per call, quality 4 now runs
  23.8M instructions on Alice (was 26.1M; C 20.6M) and 18.3M on 1 MiB of
  random bytes (was 21.3M; C 19.1M). Cold one-shot quality 4 on the
  comparison corpora, i7-13700KF pinned to CPU 2 with raised glibc
  trim/mmap thresholds, minimum of 7 runs: Alice 1582 -> 1522 us (C 1513),
  structured 64 KiB binary 56.0 -> 54.5 us (C 54.8), random 64 KiB
  44.6 -> 42.8 us (C 43.3), random 1 MiB 1032 -> 965 us (C 947), 44-byte text
  4.7 -> 4.5 us (C 4.3). Quality 3 on random 1 MiB is 8% faster; qualities
  5-9 run 0.4-2.5% fewer instructions.

## [v0.5.1](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.1) - 2026-09-26

- Stop the Miri workflow's `compressor::core::stream::tests` step from also
  running the nine `decompressor::core::stream::tests`. libtest filters match
  substrings, so the step ran the decoder's golden and ring-boundary tests
  under the interpreter, which took hours. It now passes
  `--skip decompressor::core::stream` and runs only its one intended test.

- Skip `a_deep_shape_takes_the_dense_table_once_it_is_reused` in the Miri
  workflow. It checks the sparse-to-dense layout policy rather than memory
  safety, and filling its 8 MiB dense table twice took about 11 minutes
  under Miri, twice as long as the other 46 hasher tests together.

- Faster decompression, with identical output, progress and errors. The
  whole-word bit refill ORs the input word in unmasked and keeps at least 56
  bits instead of 57; the bits above the buffered count are the input bytes
  that follow, and the decoder clears them before a call returns and before
  raw or metadata bytes bypass the reservoir. This takes a mask off the serial
  decoding chain: Alice q0-q11 and 1 MiB text decode 3-6% faster, structured
  binary about 2%. Literals within eight bytes of the input end, which is all
  of them in small streams, decode as one byte-exact run that settles the block,
  context mode and output room once instead of per symbol. The code-length
  code of each complex prefix-code description is now a 32-entry table held
  in the builder instead of a separately allocated 256-entry table, so a first
  decode allocates one buffer less. Together these take 5-7% off cold and
  8-10% off warm decoding of a 44-byte text at qualities 3 and 5-9.

- `decompress_to_slice` and `decompress_with_dictionary_to_slice` decode the
  first member straight into the destination slice and use it as the
  member's history, instead of decoding into the decoder's window and copying
  out of it. On a reused decoder this takes 60% off 1 MiB incompressible and
  repetitive payloads, 48% off 64 KiB incompressible, 13% off structured
  binary and 3-9% off text; it no longer grows the retained window for such
  calls. Results, progress and errors are unchanged, and a successful decode
  still leaves the unused suffix of the slice untouched. After an error other
  than `OutputTooSmall`, bytes past the decoded prefix may now hold part of the
  failing meta-block. Sessions and later concatenated members still decode
  through the window. The `decompress` AFL target now checks that one-shot
  slices match session delivery.

- Refresh the published library comparisons (`enc-2026-09-26`,
  `dec-2026-09-26`) with Burli 0.3.3, and record the 2026-09-26 six-hour AFL
  campaign over every target in both feature builds (631 million executions,
  no crashes) in `docs/correctness.md`.

## [v0.5.0](https://github.com/M-Compressors/mbrotli/releases/tag/v0.5.0) - 2026-09-25

- Add `EncoderSessionOwned` and `DecoderSessionOwned`: incremental sessions
  that take ownership of their `Compressor` or `Decompressor` instead of
  borrowing it. They have no lifetime parameter. Create them with
  `Compressor::into_session` or `Decompressor::into_session`; the
  `into_session_with_dictionary` variants take an owned dictionary
  (`D: AsRef<PreparedDictionary> + 'static` for the encoder,
  `D: AsRef<DecodeDictionary> + 'static` for the decoder, for example an
  `Arc`). `into_compressor` and `into_decompressor` hand the codec back, ready
  for reuse. Owned sessions run the same state machines as the borrowed ones,
  so their bytes, progress and errors are identical. The decoder's
  per-operation state moved into a private `core::session::OperationState`,
  which both session types share. `PreparedDictionary` and `DecodeDictionary`
  now implement `AsRef<Self>`. Existing APIs and output are unchanged.

- Add `FramedEncoderSessionOwned` and `FramedDecoderSessionOwned`
  (experimental): framed sessions that own their `FramedCompressor` or
  `FramedDecompressor`. Create them with `FramedCompressor::into_session`,
  `FramedDecompressor::into_session` or
  `FramedDecompressor::into_session_with_dictionaries`, which takes an owned
  `R: DictionaryResolver + 'static`. `into_framed_compressor` and
  `into_framed_decompressor` cancel the operation, as dropping a borrowed
  session does, and return the owner. Resources still open through
  `FramedResourceSession`, and events are still lent until their last use.
  Borrowed and owned sessions share one start path, the same engine calls and
  one event mapping. `DictionaryResolver` is now implemented for `&T`,
  `Box<T>` and `Arc<T>`, and the new `NoDictionaries` is the default resolver
  type. Wire bytes, events and errors are unchanged.

- Add input-free `flush(output)` and `finish(output)` to every incremental
  session, borrowed and owned, and to `FramedResourceSession`. Each calls that
  session's own `process` with empty input. On encoders they are `Flush` and
  `Finish`. On the framed container they drain queued output (`Process`) and
  finish it (`Finish`). On decoders, `flush` drains output for input already
  accepted without declaring EOF, and `finish` declares EOF with no input
  left.

- Add `reinit` to all four owned sessions. It ends the current operation the
  way the owner-returning methods do, then starts an independent new one in
  place through the same start path as `start`/`into_session`. It keeps the
  owner, its retained storage and the session's dictionary or resolver. It
  works after finished, incomplete, backpressured and failed operations. If
  the new start is rejected, the session stays failed until a later `reinit`
  succeeds.

- Update `fearless_simd` 0.7 → 1.0 and `hotpath` 0.25 → 0.26. Follow the
  `fearless_simd` 1.0 renames: the lane-count constant `SimdBase::N` is now
  `SimdBase::LEN`, and `as_array` now borrows, so the HQ block splitter reads
  its lane minima through `to_array`. Encoded bytes are unchanged.

- Use the `fearless_simd` 1.0 reductions in the HQ block splitter's forward
  assignment pass. The per-symbol minimum and its smallest tied histogram id
  now come from two `f64x8::reduce_min` calls (ids ride in exact f64 lanes,
  since `u64` minima are lane-by-lane before AVX-512), replacing an 8-way
  branchy scalar tie-break. `find_blocks` also pads its cost rows to whole
  vectors with NaN-cost lanes, which never win or switch, so the 100-literal
  and 50-command histogram rows no longer end in a scalar tail. Output is
  byte-identical. Scratch harness, min of 9 × 400 ms rounds, one pinned core
  (i7-13700KF, AVX2): q11 `mapsdatazrh` 205.8 → 190.8 ms (−7.3%), q11
  `alice29.txt` 102.1 → 97.2 ms (−4.8%), q11 `plrabn12.txt` −2.5%, q10
  `alice29.txt`/`lcet10.txt`/`mapsdatazrh` −1.2%/−0.2%/−2.2%; callgrind Ir
  q11 `alice29.txt` 3125.6M → 3054.7M, q10 `mapsdatazrh` 2530.3M → 2480.9M.
  `match_len` was evaluated with a `reduce_min` mismatch locator and left
  unchanged: on AVX2 its loop already lowers to `vpxor`/`vptest` and exits
  through one `vpmovmskb` + `tzcnt`, and the reduction added 0.03–0.15% Ir with
  no measurable time change.

- Refresh the implementation comparison: Burli 0.3.1 → 0.3.2 and Rust brotli's
  decoder (`brotli-decompressor`) 6.0.0 → 6.0.1; Rust brotli 9.0.0 and
  simd-brotli 10.0.1 are already the latest releases. Re-measure all 432
  encoder and 384 decoder cases on 2026-09-25 and regenerate the quality
  pages, charts, reports and environment records; archive both size manifests.

- Speed up cold greedy compression at qualities 5–8 without changing the
  encoded bytes. Quality 5 now takes the dense bucket table from 32 KiB of
  input (was 64 KiB). A sparse bucket table now switches to the dense layout
  mid-stream when the store rate measured every 16 KiB predicts that the
  rest of the stream repays clearing the table. The search loop hands
  control back at these checkpoints at no per-position cost. Cold time
  against the previous code (alternating runs, minimum of three): q5 text
  and incompressible 32–48 KiB 25–29% faster, q6 text 96 KiB 14%, q7 text
  and map data 150–430 KiB 5–11%, q7 incompressible 384 KiB 14%, q8
  incompressible 1 MiB 30%. Inputs of at most 16 KiB are unchanged; q8 on
  the 152 KB alice29 text is about 3% slower, since it switches late in the
  stream and pays the 16 MiB clear.

- Reuse the greedy compact key map allocation during growth and reset. Rehash
  wrapping probe clusters in place after resizing, preserving keys and values.

- Store fixed-size greedy dense and chain matcher tables in boxed arrays with compile-time lengths;
  preserve sparse-pool migration and retain vectors for growable storage.
  Inline separate helpers for fresh table allocation and existing-vector conversion.
  Return dense run views directly and forward optional tags without a redundant
  outer option check.

- Give each greedy bucket layout exclusive ownership of its storage. Reuse
  compatible buffers when promoting compact to sparse and sparse to dense,
  release obsolete pools, and retain prepared tables for later tiny streams.
  Preserve match order and encoded bytes.

- Optimize greedy match measurement and sparse-pool growth, and HQ command
  pricing and sorted start insertion, using safe Rust and preserving encoded
  bytes. Add differential coverage and 1 MiB random/repeated Criterion cases.
  The per-workload speed, size, memory and competitor measurements were
  published as `docs/benchmarks/encoder-optimization-2026-09-14.md`, since
  retired from the tree with the other superseded benchmark snapshots; git
  history keeps them.
- Refresh all 111 encoder benchmark charts, quality tables and run provenance
  from the final 432-case September 14 sweep.

## [v0.4.1](https://github.com/M-Compressors/mbrotli/releases/tag/v0.4.1) - 2026-09-12

- Add `ParallelCompressor::reconfigure(EncoderConfig)` for subsequent batches.
  Validate before mutation, preserve workers for identical settings, and release
  idle workers when settings change while preserving parallel policy and backend.

## [v0.4.0](https://github.com/M-Compressors/mbrotli/releases/tag/v0.4.0) - 2026-09-12

- Add experimental std `FramedSeekReader` over `Read + Seek`, directory-derived
  `ResourceInfo`, lazy resource/footer metadata and streaming `ResourceReader`.
  Resolve partial/KeepDecoder chains and internal/external dictionaries on demand;
  validate used original headers against directory copies. Support arbitrary and
  repeated access and cancellation without I/O, under existing decode budgets and
  workspace retention. Opening performs structural indexing without decompressing
  resource payload. Add wire/lifecycle/limit tests, AFL oracles and Criterion cases.
  Include runnable examples for every seek-reader public method, including lazy
  metadata, external dictionaries, streaming reads and cancellation/reopening.

- Document framed decoding in README and crate docs, with a one-shot example,
  event-reader semantics, feature availability and decoder configuration.
  Link structured framing APIs in crate docs, with feature-selection fallbacks
  when the corresponding APIs are disabled.

- Add an independent experimental `FramedCompressor` with retained raw/framing
  workspaces, alloc-backed structured one-shot input and native sessions, lazy
  encoded reader and retryable writer over one I/O-independent framing engine.
  Preserve legacy wire fixtures, partial raw streams, dictionaries and metadata.
  Add typed progress, input-size contracts, rollback, lifecycle/memory checks,
  runnable API examples, feature probes and native AFL schedules.
- Move the experimental writer factory off raw `Compressor`:
  before: `Compressor::new(encoder_config)?.framed_writer(sink, framing_config)`;
  after: construct `FramedCompressor::new(FramedEncodeConfig::default()
  .with_encoder_config(encoder_config).with_framing_config(framing_config))?`,
  then call `owner.framed_writer(sink, FramedEncodeStreamConfig::default())`.
  Stable raw codec APIs are unchanged.

- Correct framing documentation to describe the implemented framed decoder,
  its alloc-only support, and container validation alongside the std writer.

## [v0.3.1](https://github.com/M-Compressors/mbrotli/releases/tag/v0.3.1) - 2026-09-12

- Add experimental structured framed decoding with strict/Auto detection,
  reusable owners, incremental borrowed events, owned/Vec/slice results, and a
  lending `BufRead` adapter. Validate metadata, continuation, dictionaries,
  directory/header identity and footer under aggregate budgets. Preserve raw
  decoder contracts and writer import paths through codec-neutral framing types.
  Add independent wire, allocation-failure and reader-fault tests, experimental
  AFL targets, feature probes and framing/raw-regression benchmarks. Dictionary
  entry points accept `impl Into<DictionaryResolverRef>` and public methods
  include runnable documentation examples.
  Run both framed decoder AFL targets in CI with committed seeds, parser mutation
  tokens and explicit per-input timeouts.

- Unify benchmark documentation under `encoder-comparison` / `decoder-comparison`
  reports and `encoders/` / `decoders/` quality pages, with matching chart paths
  and updated generators and links.

- Shorten user and architecture documentation, remove historical optimization
  narratives, and consolidate navigation around usage, current mechanics and
  reproducible validation. Preserve the README structure and a concise record
  of the eight-hour AFL campaign. Correct stale links and feature-check instructions.

## [v0.3.0](https://github.com/M-Compressors/mbrotli/releases/tag/v0.3.0) - 2026-09-11

- Regenerate benchmark charts from the recorded compression and decompression
  CSVs. Refresh the decoder overview, all twelve quality charts and their
  tables; confirm the compressor charts already match the recorded data.

- Stop materialising the high-quality match forest. Qualities ten and eleven
  size the binary-tree forest by the window whenever a stream is not one final
  block, as the C reference does, but the forest was grown with `Vec::resize`,
  which writes every link: a payload one byte over a pinned sixteen-bit block
  with a thirty-bit window made all 8 GiB of that reservation resident, about
  10.5 million page faults and 15.5 s of kernel time to compress 64 KiB, where
  the reference leaves the pages untouched. The forest now comes from the
  allocator's zeroing path, so the same case takes 8 ms and 6 MiB. Output bytes
  are unchanged. Found by an eight-hour AFL campaign in `large_window`, which
  also explains the same target's hangs in the earlier six-hour campaign;
  covered by `tests/hq_forest_allocation.rs`.

- Cover `decompressor::core::distance::standard_table`, which is evaluated at
  compile time to build `STANDARD_TABLE` and so never ran under test. The new
  unit test pins that constant to the layout it copies and restores the 100%
  function-coverage gate under the default feature set.

- Cut cold decoder allocation and memory traffic further. The block-switch
  state, context maps, prefix-code groups, distance layout and dictionary
  scratch a compressed meta-block needs now live in a workspace created on the
  first compressed meta-block, so an empty, stored or metadata-only stream never
  allocates or initializes it and `Decompressor::new` copies a small state.
  Huffman table building sizes its second-level storage to the exact number of
  entries a code appends instead of a worst-case bound, so a cold build
  zero-fills only slots it overwrites. The common standard-window distance
  layout uses a shared constant split table, so a fresh decoder neither fills
  nor allocates it. A unit-distance run that grows the history ring now fills
  the new region with the repeated byte in one pass rather than zeroing it and
  overwriting it. Constructors are inlinable so the returned decoder is built in
  place. Empty and stored-member decodes reach parity with Burli and small
  compressed and repeated streams narrow the gap; text, binary, dictionary and
  large inputs stay ahead of Burli and several times faster than Google C.


- Fix a decoder panic on a legal stream: a built-in dictionary word whose
  transform consumes the whole word decodes to nothing, and RFC 7932 only
  rejects that below distance code 121. As a member's first command it left the
  ring buffer unallocated, and the ring write derived its mask as `len() - 1`
  before noticing it had nothing to store. Found by AFL in `decompress`,
  `decode_dictionary` and `decode_io_limits`; covered by a hand-built wire
  fixture and three committed regression inputs.

- Fuzz the decoder surface on its own schedule: `fuzz/afl/decoder-campaign.sh`
  runs one worker per decoder target in both feature builds, and
  `fuzz/afl/prepare-decoder-seeds.sh` materialises `seeds/decoder` from the
  committed regressions and Google Brotli's compressed fixtures.

- Batch context-free decoder literals three at a time and recognize the common
  three-byte stored header directly, retaining bounded scalar tails and full
  parser fallback. Publish direct median ratios to Burli on the original eight
  equally weighted inputs at q0–q11, including empty and tiny data.

- Refresh all 384 decoder comparison measurements after the owned-output
  optimization, including q0–q11 quality pages, SVG charts, raw CSV and source
  provenance. Preserve the previous CSV and environment as historical evidence.

- Reduce cold decoder allocation and memory traffic: recognize complete stored
  members, transfer fresh non-wrapping history into owned results, and initialize
  raw/repeated growth with final bytes. Window-sized collection falls back to
  ordinary streaming before wrap; retained workspaces and appends keep reuse.
  Preserve limits, dictionary and concatenation behavior. Return speculative
  bytes at output pauses so a pending copy cannot strand a following member.
  Add differential boundary tests and bounded AFL replay of the default owned
  path. See `architecture/decoder-owned-output.md` for Burli comparison evidence.

- Add an isolated four-decoder Criterion comparison for mbrotli, Google C,
  Rust brotli and Burli on identical C streams at q0–q11. Validate all 384
  cases before timing, export timings and shared stream sizes separately,
  and publish decoder overview/quality charts, raw results and run provenance.
  SIMD Brotli is omitted because it shares Rust brotli’s decoder.

- Specialize decoder command loops for the configured CPU backend and use safe
  `fearless_simd` snapshots for 16- and 32-byte history copies. Dispatch stays
  outside command loops; headers and raw blocks share scalar code. Add
  differential fallback/host-SIMD tests at ring boundaries and hotpath anchors
  for command execution, overlapping copies, and Huffman table construction.
  See `architecture/decoder-simd.md` for measured results and limitations.

- Bring decoder throughput to at least 95% of the reference C decoder for
  every quality and benchmark corpus, measured warm against C's create/destroy
  slice shape (see the compatibility specification for the table). The command
  fast path now keeps every hot quantity in a local and writes state back only
  when it pauses: the bit reservoir, an input cursor over the precomputed
  acceptable prefix, the ring position, the remaining meta-block length, the
  recent-distance cache and the resumable command fields. Decoded bytes are
  delivered when the ring wraps or the loop pauses rather than after every
  command, the output space is a running count, and the ring grows once per
  call to what the call can still produce. A padded 1024-entry command table
  yields both length bases, extra widths, the implicit flag and the distance
  context in one masked lookup; a per-meta-block distance symbol table (reused
  when the layout repeats) resolves a distance with one lookup and no `u128`;
  the recent-distance cache is a push-indexed ring so an implicit or code-0
  distance costs one slot write and no branch; and literal, command and
  distance tables plus the literal context slice and its trivial-context flag
  are refreshed at block switches instead of per command. Literal runs are
  bounded once by every loop-invariant limit so the run checks only the
  reservoir, a run that paused on output resumes in the same loop, and short
  copies are 16- or 32-byte word moves. Huffman table entries are padding-free
  words holding absolute second-level offsets; each group keeps its roots and
  its second-level tables in one vector whose length is a grow-only high-water
  mark, so warm meta-blocks write no fill and a cold decode zero-fills once as
  a memory set. The description reader keeps an intrusive linked list per code
  length, so building a table walks only coded symbols, counts canonical codes
  upward and reverses them through a byte table, and reads code lengths,
  context maps and block switches with whole-word refills. Accounted workspace
  buffers grow geometrically, and the `Vec` decoding shapes parse up to the
  first output byte before reserving what the meta-block declares, so large
  outputs get one reservation instead of a chain of copies. No `unsafe` was
  added. The cold shape on payloads of a kilobyte and below remains
  allocation-bound (see the compatibility specification). Fixes a latent
  fast-path bug found by the vendored `zerosukkanooa` fixture during this
  work: a copy paused on a full output window resumed without the
  distance-cache push, and a regression test now covers it.

- Expand public API documentation with runnable decoder, dictionary, parallel
  source, and framing examples. Clarify partial output, final-input retries,
  resource limits, reader read-ahead, writer finalization, and dictionary
  transform boundary behavior; codec behavior and public signatures are unchanged.

- Move the vendored Google Brotli reference from the v1.2.0 tag (`028fb5a`) to
  upstream `master` at `4508218e` (2026-09-01, 153 commits, library version
  still 1.2.0). The bindings gain the `BLOCK_SWITCH` decoder error code, the
  `BROTLI_PARAM_BASE64_MODE`, `BROTLI_PARAM_MAX_BASE64_REGIONS` and
  `BROTLI_PARAM_SIMD_HASHER` encoder parameters with their enums, and
  `SHARED_BROTLI_MAX_RAW_DICT_SIZE`; the test shim follows the new
  `BrotliBuildMetaBlock` signature. Every new parameter defaults to the
  previous behaviour, and the byte-identity, round-trip and AFL regression
  suites pass unchanged against the new reference.

- Rebuild the decompressor benchmark on the compressor benchmark's inputs. The
  corpora move to a shared `benches/support/corpora.rs` module, so both
  benchmarks measure identical bytes: the deterministic text, binary,
  compressible and incompressible inputs plus the six vendored Google Brotli
  test files. Every corpus is encoded by the C one-shot encoder at all twelve
  qualities and validated on both decoders before timing, and the groups
  mirror the compressor's `cold`, `reused`, `presized`, `tiny`, `streaming`
  and `universal` shapes under a `decompress/` prefix, plus `small-chunks`,
  `dictionary` and `metadata` groups for the decoder's own boundary cases.

- Optimize the decoder. Replace the per-bit `u128` reservoir with a whole-word
  refill, canonical per-bit Huffman lookup with two-level lookup tables stored in
  flat per-kind groups, and per-byte regeneration with a power-of-two history
  ring and bulk copies. A command fast path decodes whole commands while a
  whole-word refill and output room allow, and raw blocks, copies, prefix runs
  and metadata skip regenerate in bulk while the byte-exact resumable stages back
  every chunking and limit case. Standard-window distances resolve in `u64`, the
  built-in dictionary stringlet lookup is `O(1)`, and Huffman roots index a
  fixed-size array. Behavior and byte identity are unchanged; no public API or
  `unsafe` was added. Warm decoding is faster than the reference C
  create/destroy shape on copy-heavy, tiny and metadata inputs and reaches
  roughly parity across the vendored test corpus overall; high-entropy text
  decoded at roughly 0.6x of C at that point, a gap the entry above closes.

- Add an AFL C-encoder-to-Rust-decoder round-trip target with one-shot and
  streaming checks, shared encoder seeds, Q0–Q11 regression coverage, and
  base/experimental campaigns. Extend small parameter seed headers to Q5–Q11
  and add arbitrary-byte decoder seeds with panic/progress regression checks.

- Align the crate-level API guide with the README, covering both codecs, memory
  reuse, reader/writer adapters, parallel compression, decoder limits, and features.

- Add independent `compression` and `decompression` features, both enabled by
  default. Disabling either removes its public API and implementation while
  retaining common configuration and dictionary types needed by the other codec.

- Run AFL fuzzing, Miri and AddressSanitizer workflows on every pushed version tag,
  while retaining manual dispatch.
- Add native Brotli decompression: reusable Vec/slice APIs, incremental sessions,
  concatenated members, exact-size validation, explicit resource budgets, and
  retryable synchronous reader/writer adapters.
- Support standard and extended windows, metadata, built-in transforms and RAW
  dictionaries in std and alloc-only profiles. Add decode-only external
  dictionary loading; serialized/custom mappings remain experimental.
- Move private common codec primitives from `compressor::core::shared` to root
  `shared`; share dictionary transform application across both codecs.
- Add independent C and RFC fixtures, decoder fuzz targets, allocation checks,
  benchmarks, feature-gate consumers and heavy history/counter verification.

- Only enable `libm` and `fearless_simd/libm` with `no_std`, removing `libm`
  from ordinary std builds.

- Add the opt-in `no_std` feature for alloc-backed compression, incremental
  sessions, and dictionaries. It disables I/O adapters, parallel compression,
  experimental framing, and profiling instrumentation, and uses compile-time
  SIMD selection and portable logarithms. Disable default features for a fully
  std-free dependency tree; ordinary builds retain their existing behavior.

## [v0.2.0](https://github.com/M-Compressors/mbrotli/releases/tag/v0.2.0) - 2026-09-08

- Stop forcing the scalar SIMD fallback into production builds. Keep `Backend`
  public, make `Backend::SCALAR` private to unit tests, and retain the portable
  fallback automatically on targets without supported SIMD.

## [v0.1.5](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.5) - 2026-09-08

- Add a runnable parallel compression example to the crate-level documentation.

## [v0.1.4](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.4) - 2026-09-08

- Add parallel compression examples using scoped threads and Rayon, plus a quick-start example in the README.
- Fix parallel compression documentation examples so they compile and run with default features.

[Full diff](https://github.com/M-Compressors/mbrotli/compare/v0.1.3...v0.1.4)

## [v0.1.3](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.3) - 2026-09-08

- Add `BatchConfig::auto` to size in-memory staging for parallel compression automatically while respecting configured memory limits.
- Add a complete staging-memory estimate to help callers choose explicit memory budgets.

[Full diff](https://github.com/M-Compressors/mbrotli/compare/v0.1.2...v0.1.3)

## [v0.1.2](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.2) - 2026-09-08

- Improve compression performance for small inputs, high-quality encoding, and repeated use of a compressor while preserving output bytes.
- Add benchmark comparisons with other Brotli encoders and a guide to compatibility, memory-safety, and fuzzing checks.

[Full diff](https://github.com/M-Compressors/mbrotli/compare/v0.1.1...v0.1.2)

## [v0.1.1](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.1) - 2026-09-07

- Speed up compression through more efficient matching, SIMD processing, and buffer reuse while preserving output bytes.
- Add automated API compatibility checks and separate fuzzing coverage for stable and experimental features.

[Full diff](https://github.com/M-Compressors/mbrotli/compare/v0.1.0...v0.1.1)

## [v0.1.0](https://github.com/M-Compressors/mbrotli/releases/tag/v0.1.0) - 2026-09-05

- Initial release: Brotli compression in safe Rust at quality levels 0–11, requiring Rust 1.89 or later.
- Support reusable compressors, streaming readers and writers, and caller-scheduled parallel compression with memory or disk staging.
- Support Large Window Brotli and prepared prefix dictionaries, with serialized dictionaries, stream continuations, and Shared Brotli framing behind the `experimental` feature.
