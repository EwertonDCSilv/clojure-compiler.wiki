# `benchmarks/analyze-ir-ab.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [analyze-ir-ab.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs) · **Language:** Rust · **Lines:** 697 · **Functions:** 21 (21 documented)

## Overview

Analyze paired native benchmark samples for ADR-0014.

The tool intentionally uses only the Rust standard library so the benchmark
gate can be reproduced with the repository's existing Rust toolchain.

## At a glance

- **Defines:** 21 fn, 4 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (14), [lib.rs](clojure-value-src-lib_rs) (6), [builder.rs](clojure-ir-src-builder_rs) (2), [model.rs](clojure-ir-src-model_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L37) | fn | `wall_ratio` | Candidate wall time over control wall time. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L42) | fn | `cpu_ratio` | Candidate CPU time over control CPU time. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L58) | fn | `main` | Entry point: prints the error and exits with status 1 on failure. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L72) | fn | `run` | Reads the raw samples, pairs control and candidate, and writes the Markdown report. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L160) | fn | `parse_string` | The non-empty value of `option`. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L172) | fn | `parse_usize` | The value of `option` as an unsigned integer. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L184) | fn | `parse_samples` | Parses the nine-column raw CSV at `path`, skipping its header. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L223) | fn | `parse_f64` | A finite, non-negative metric. |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L244) | fn | `pair_samples` | Groups the samples into control/candidate pairs per benchmark. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L304) | fn | `ratio` | `candidate / control`; 1 when both are zero, infinity when only `control` is. |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L320) | fn | `estimate` | Median, MAD and 95% interval of `values` from 10,000 bootstrap medians. |
| [350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L350) | fn | `median` | Median of `values`; panics when empty. |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L361) | fn | `percentile` | Nearest-rank `quantile` of sorted, non-empty values. |
| [367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L367) | fn | `confirmed_regression` | Whether a ratio regresses: median above 1.01 and the whole interval above 1. |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L377) | fn | `evaluate_gate` | The ADR-0014 gate: passes only for a complete run. |
| [444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L444) | fn | `aggregate_pairs` | One pair per repetition, summing every benchmark's measurements. |
| [462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L462) | fn | `chapter_pairs` | Pairs summed per chapter (the benchmark name before `/`) and repetition. |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L492) | fn | `render_report` | The Markdown report: run parameters, aggregate, chapter and benchmark estimates, memory medians and the gate verdict. |
| [599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L599) | fn | `push_estimate_row` | Appends a table row with the wall and CPU estimates of `scope`. |
| [607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L607) | fn | `median_u64` | Upper median of the values; panics when empty. |
| [614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L614) | fn | `stable_seed` | FNV-1a hash of `text` mixed with `salt`, used as a reproducible bootstrap seed. |
| [627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L627) | test | `median_and_mad_are_deterministic` | *test; its name states the checked behavior* |
| [636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L636) | test | `pairs_require_matching_checksums` | *test; its name states the checked behavior* |
| [665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L665) | test | `partial_runs_never_promote_the_profile` | *test; its name states the checked behavior* |
| [684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L684) | test | `chapter_names_are_collected_stably` | *test; its name states the checked behavior* |

## Items

### `wall_ratio`

**fn** · `private` · [lines 37–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L37-L39)

```rust
fn wall_ratio(self) -> f64
```

Candidate wall time over control wall time.

**Calls** (1): [`ratio`](benchmarks-analyze-ir-ab_rs)  

### `cpu_ratio`

**fn** · `private` · [lines 42–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L42-L44)

```rust
fn cpu_ratio(self) -> f64
```

Candidate CPU time over control CPU time.

**Calls** (1): [`ratio`](benchmarks-analyze-ir-ab_rs)  

### `main`

**fn** · `private` · [lines 58–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L58-L63)

```rust
fn main()
```

Entry point: prints the error and exits with status 1 on failure.

### `run`

**fn** · `private` · [lines 72–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L72-L153)

```rust
fn run() -> Result<(), String>
```

Reads the raw samples, pairs control and candidate, and writes the Markdown
report.

#### Errors

Returns a Portuguese message for invalid arguments, samples or I/O, and
after writing the report when the gate fails.

**Calls** (8): [`evaluate_gate`](benchmarks-analyze-ir-ab_rs), [`pair_samples`](benchmarks-analyze-ir-ab_rs), [`parse_samples`](benchmarks-analyze-ir-ab_rs), [`parse_string`](benchmarks-analyze-ir-ab_rs), [`parse_usize`](benchmarks-analyze-ir-ab_rs), [`render_report`](benchmarks-analyze-ir-ab_rs), [`none`](clojure-ir-src-model_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_string`

**fn** · `private` · [lines 160–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L160-L165)

```rust
fn parse_string(value: Option<&String>, option: &str) -> Result<String, String>
```

The non-empty value of `option`.

#### Errors

Returns a message when the value is missing or empty.

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L107))  

### `parse_usize`

**fn** · `private` · [lines 172–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L172-L177)

```rust
fn parse_usize(value: Option<&String>, option: &str) -> Result<usize, String>
```

The value of `option` as an unsigned integer.

#### Errors

Returns a message when it is missing or invalid.

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L95))  

### `parse_samples`

**fn** · `private` · [lines 184–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L184-L216)

```rust
fn parse_samples(path: &str) -> Result<Vec<Sample>, String>
```

Parses the nine-column raw CSV at `path`, skipping its header.

#### Errors

Returns a message naming the line of a malformed row or metric.

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L127))  
**Calls** (2): [`parse_f64`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_f64`

**fn** · `private` · [lines 223–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L223-L235)

```rust
fn parse_f64(value: &str, path: &str, zero_based_line: usize) -> Result<f64, String>
```

A finite, non-negative metric.

#### Errors

Returns a message naming the line otherwise.

**Used by** (1): `parse_samples` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L203))  

### `pair_samples`

**fn** · `private` · [lines 244–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L244-L301)

```rust
fn pair_samples(
    samples: &[Sample],
    expected_repetitions: usize,
    control_profile: &str,
    candidate_profile: &str,
) -> Result<BTreeMap<String, Vec<Pair>>, String>
```

Groups the samples into control/candidate pairs per benchmark.

#### Errors

Returns a message for a sample whose status is not OK, a duplicate or
missing profile, diverging checksums, or a benchmark without
`expected_repetitions` pairs.

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L128))  
**Calls** (2): [`entry`](clojure-ir-src-builder_rs), [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `pairs_require_matching_checksums` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L660))  

### `ratio`

**fn** · `private` · [lines 304–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L304-L314)

```rust
fn ratio(candidate: f64, control: f64) -> f64
```

`candidate / control`; 1 when both are zero, infinity when only `control` is.

**Used by** (2): `wall_ratio` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L38)), `cpu_ratio` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L43))  

### `estimate`

**fn** · `private` · [lines 320–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L320-L347)

```rust
fn estimate(values: &[f64], seed: u64) -> Estimate
```

Median, MAD and 95% interval of `values` from 10,000 bootstrap medians.

The resampling uses a fixed linear congruential generator seeded by `seed`, so
reports are reproducible.

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L387)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L503))  
**Calls** (4): [`percentile`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `median_and_mad_are_deterministic` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L628))  

### `median`

**fn** · `private` · [lines 350–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L350-L358)

```rust
fn median(values: &[f64]) -> f64
```

Median of `values`; panics when empty.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `percentile`

**fn** · `private` · [lines 361–364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L361-L364)

```rust
fn percentile(sorted: &[f64], quantile: f64) -> f64
```

Nearest-rank `quantile` of sorted, non-empty values.

**Used by** (1): `estimate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L344))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `confirmed_regression`

**fn** · `private` · [lines 367–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L367-L369)

```rust
fn confirmed_regression(estimate: Estimate) -> bool
```

Whether a ratio regresses: median above 1.01 and the whole interval above 1.

**Used by** (1): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L415))  

### `evaluate_gate`

**fn** · `private` · [lines 377–441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L377-L441)

```rust
fn evaluate_gate(
    pairs: &BTreeMap<String, Vec<Pair>>,
    repetitions: usize,
    scale: usize,
    partial: bool,
) -> bool
```

The ADR-0014 gate: passes only for a complete run.

A complete run has 30 benchmarks, at least seven repetitions and scale 25.
The aggregate wall median must be at most 0.97 and the CPU median at most 1;
no benchmark may exceed 1.03 or confirm a regression, and no chapter may
confirm one.

**Used by** (2): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L144)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L517))  
**Calls** (7): [`aggregate_pairs`](benchmarks-analyze-ir-ab_rs), [`chapter_pairs`](benchmarks-analyze-ir-ab_rs), [`confirmed_regression`](benchmarks-analyze-ir-ab_rs), [`estimate`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `partial_runs_never_promote_the_profile` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L680))  

### `aggregate_pairs`

**fn** · `private` · [lines 444–459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L444-L459)

```rust
fn aggregate_pairs(pairs: &BTreeMap<String, Vec<Pair>>) -> Vec<Pair>
```

One pair per repetition, summing every benchmark's measurements.

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L386)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L502))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `chapter_pairs`

**fn** · `private` · [lines 462–488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L462-L488)

```rust
fn chapter_pairs(pairs: &BTreeMap<String, Vec<Pair>>) -> BTreeMap<String, Vec<Pair>>
```

Pairs summed per chapter (the benchmark name before `/`) and repetition.

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L421)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L501))  
**Calls** (3): [`entry`](clojure-ir-src-builder_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `chapter_names_are_collected_stably` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L690))  

### `render_report`

**fn** · `private` · [lines 492–596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L492-L596)

```rust
fn render_report(
    pairs: &BTreeMap<String, Vec<Pair>>,
    repetitions: usize,
    scale: usize,
    partial: bool,
    control_label: &str,
    candidate_label: &str,
) -> String
```

The Markdown report: run parameters, aggregate, chapter and benchmark
estimates, memory medians and the gate verdict.

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L129))  
**Calls** (11): [`aggregate_pairs`](benchmarks-analyze-ir-ab_rs), [`chapter_pairs`](benchmarks-analyze-ir-ab_rs), [`estimate`](benchmarks-analyze-ir-ab_rs), [`evaluate_gate`](benchmarks-analyze-ir-ab_rs), [`median_u64`](benchmarks-analyze-ir-ab_rs), [`push_estimate_row`](benchmarks-analyze-ir-ab_rs), [`stable_seed`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `push_estimate_row`

**fn** · `private` · [lines 599–604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L599-L604)

```rust
fn push_estimate_row(output: &mut String, scope: &str, wall: Estimate, cpu: Estimate)
```

Appends a table row with the wall and CPU estimates of `scope`.

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L542))  

### `median_u64`

**fn** · `private` · [lines 607–611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L607-L611)

```rust
fn median_u64(values: impl Iterator<Item = u64>) -> u64
```

Upper median of the values; panics when empty.

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L591))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `stable_seed`

**fn** · `private` · [lines 614–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L614-L619)

```rust
fn stable_seed(text: &str, salt: u64) -> u64
```

FNV-1a hash of `text` mixed with `salt`, used as a reproducible bootstrap seed.

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L552))  

### `median_and_mad_are_deterministic`

**test** · `private` · [lines 627–633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L627-L633)

```rust
fn median_and_mad_are_deterministic()
```

*test; its name states the checked behavior.*

**Calls** (1): [`estimate`](benchmarks-analyze-ir-ab_rs)  

### `pairs_require_matching_checksums`

**test** · `private` · [lines 636–662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L636-L662)

```rust
fn pairs_require_matching_checksums()
```

*test; its name states the checked behavior.*

**Calls** (1): [`pair_samples`](benchmarks-analyze-ir-ab_rs)  

### `partial_runs_never_promote_the_profile`

**test** · `private` · [lines 665–681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L665-L681)

```rust
fn partial_runs_never_promote_the_profile()
```

*test; its name states the checked behavior.*

**Calls** (1): [`evaluate_gate`](benchmarks-analyze-ir-ab_rs)  

### `chapter_names_are_collected_stably`

**test** · `private` · [lines 684–696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/analyze-ir-ab.rs#L684-L696)

```rust
fn chapter_names_are_collected_stably()
```

*test; its name states the checked behavior.*

**Calls** (1): [`chapter_pairs`](benchmarks-analyze-ir-ab_rs)
