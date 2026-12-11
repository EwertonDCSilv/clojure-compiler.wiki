# `benchmarks/analyze-ir-ab.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [analyze-ir-ab.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs) · **Language:** Rust · **Lines:** 635 · **Functions:** 21 (0 documented)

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
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L34) | fn | `wall_ratio` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L38) | fn | `cpu_ratio` | *undocumented* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L51) | fn | `main` | *undocumented* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L58) | fn | `run` | *undocumented* |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L141) | fn | `parse_string` | *undocumented* |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L148) | fn | `parse_usize` | *undocumented* |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L155) | fn | `parse_samples` | *undocumented* |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L189) | fn | `parse_f64` | *undocumented* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L203) | fn | `pair_samples` | *undocumented* |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L262) | fn | `ratio` | *undocumented* |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L274) | fn | `estimate` | *undocumented* |
| [303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L303) | fn | `median` | *undocumented* |
| [313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L313) | fn | `percentile` | *undocumented* |
| [318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L318) | fn | `confirmed_regression` | *undocumented* |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L322) | fn | `evaluate_gate` | *undocumented* |
| [388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L388) | fn | `aggregate_pairs` | *undocumented* |
| [405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L405) | fn | `chapter_pairs` | *undocumented* |
| [433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L433) | fn | `render_report` | *undocumented* |
| [539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L539) | fn | `push_estimate_row` | *undocumented* |
| [546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L546) | fn | `median_u64` | *undocumented* |
| [552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L552) | fn | `stable_seed` | *undocumented* |
| [565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L565) | test | `median_and_mad_are_deterministic` | *test; its name states the checked behavior* |
| [574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L574) | test | `pairs_require_matching_checksums` | *test; its name states the checked behavior* |
| [603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L603) | test | `partial_runs_never_promote_the_profile` | *test; its name states the checked behavior* |
| [622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L622) | test | `chapter_names_are_collected_stably` | *test; its name states the checked behavior* |

## Items

### `wall_ratio`

**fn** · `private` · [lines 34–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L34-L36)

```rust
fn wall_ratio(self) -> f64
```

*undocumented.*

**Calls** (1): [`ratio`](benchmarks-analyze-ir-ab_rs)  

### `cpu_ratio`

**fn** · `private` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L38-L40)

```rust
fn cpu_ratio(self) -> f64
```

*undocumented.*

**Calls** (1): [`ratio`](benchmarks-analyze-ir-ab_rs)  

### `main`

**fn** · `private` · [lines 51–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L51-L56)

```rust
fn main()
```

*undocumented.*

### `run`

**fn** · `private` · [lines 58–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L58-L139)

```rust
fn run() -> Result<(), String>
```

*undocumented.*

**Calls** (8): [`evaluate_gate`](benchmarks-analyze-ir-ab_rs), [`pair_samples`](benchmarks-analyze-ir-ab_rs), [`parse_samples`](benchmarks-analyze-ir-ab_rs), [`parse_string`](benchmarks-analyze-ir-ab_rs), [`parse_usize`](benchmarks-analyze-ir-ab_rs), [`render_report`](benchmarks-analyze-ir-ab_rs), [`none`](clojure-ir-src-model_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_string`

**fn** · `private` · [lines 141–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L141-L146)

```rust
fn parse_string(value: Option<&String>, option: &str) -> Result<String, String>
```

*undocumented.*

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L93))  

### `parse_usize`

**fn** · `private` · [lines 148–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L148-L153)

```rust
fn parse_usize(value: Option<&String>, option: &str) -> Result<usize, String>
```

*undocumented.*

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L81))  

### `parse_samples`

**fn** · `private` · [lines 155–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L155-L187)

```rust
fn parse_samples(path: &str) -> Result<Vec<Sample>, String>
```

*undocumented.*

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L113))  
**Calls** (2): [`parse_f64`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_f64`

**fn** · `private` · [lines 189–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L189-L201)

```rust
fn parse_f64(value: &str, path: &str, zero_based_line: usize) -> Result<f64, String>
```

*undocumented.*

**Used by** (1): `parse_samples` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L174))  

### `pair_samples`

**fn** · `private` · [lines 203–260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L203-L260)

```rust
fn pair_samples(
    samples: &[Sample],
    expected_repetitions: usize,
    control_profile: &str,
    candidate_profile: &str,
) -> Result<BTreeMap<String, Vec<Pair>>, String>
```

*undocumented.*

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L114))  
**Calls** (2): [`entry`](clojure-ir-src-builder_rs), [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `pairs_require_matching_checksums` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L598))  

### `ratio`

**fn** · `private` · [lines 262–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L262-L272)

```rust
fn ratio(candidate: f64, control: f64) -> f64
```

*undocumented.*

**Used by** (2): `wall_ratio` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L35)), `cpu_ratio` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L39))  

### `estimate`

**fn** · `private` · [lines 274–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L274-L301)

```rust
fn estimate(values: &[f64], seed: u64) -> Estimate
```

*undocumented.*

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L332)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L444))  
**Calls** (4): [`percentile`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `median_and_mad_are_deterministic` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L566))  

### `median`

**fn** · `private` · [lines 303–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L303-L311)

```rust
fn median(values: &[f64]) -> f64
```

*undocumented.*

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `percentile`

**fn** · `private` · [lines 313–316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L313-L316)

```rust
fn percentile(sorted: &[f64], quantile: f64) -> f64
```

*undocumented.*

**Used by** (1): `estimate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L298))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `confirmed_regression`

**fn** · `private` · [lines 318–320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L318-L320)

```rust
fn confirmed_regression(estimate: Estimate) -> bool
```

*undocumented.*

**Used by** (1): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L360))  

### `evaluate_gate`

**fn** · `private` · [lines 322–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L322-L386)

```rust
fn evaluate_gate(
    pairs: &BTreeMap<String, Vec<Pair>>,
    repetitions: usize,
    scale: usize,
    partial: bool,
) -> bool
```

*undocumented.*

**Used by** (2): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L130)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L458))  
**Calls** (7): [`aggregate_pairs`](benchmarks-analyze-ir-ab_rs), [`chapter_pairs`](benchmarks-analyze-ir-ab_rs), [`confirmed_regression`](benchmarks-analyze-ir-ab_rs), [`estimate`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `partial_runs_never_promote_the_profile` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L618))  

### `aggregate_pairs`

**fn** · `private` · [lines 388–403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L388-L403)

```rust
fn aggregate_pairs(pairs: &BTreeMap<String, Vec<Pair>>) -> Vec<Pair>
```

*undocumented.*

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L331)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L443))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `chapter_pairs`

**fn** · `private` · [lines 405–431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L405-L431)

```rust
fn chapter_pairs(pairs: &BTreeMap<String, Vec<Pair>>) -> BTreeMap<String, Vec<Pair>>
```

*undocumented.*

**Used by** (2): `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L366)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L442))  
**Calls** (3): [`entry`](clojure-ir-src-builder_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `chapter_names_are_collected_stably` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L628))  

### `render_report`

**fn** · `private` · [lines 433–537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L433-L537)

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

*undocumented.*

**Used by** (1): `run` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L115))  
**Calls** (11): [`aggregate_pairs`](benchmarks-analyze-ir-ab_rs), [`chapter_pairs`](benchmarks-analyze-ir-ab_rs), [`estimate`](benchmarks-analyze-ir-ab_rs), [`evaluate_gate`](benchmarks-analyze-ir-ab_rs), [`median_u64`](benchmarks-analyze-ir-ab_rs), [`push_estimate_row`](benchmarks-analyze-ir-ab_rs), [`stable_seed`](benchmarks-analyze-ir-ab_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `push_estimate_row`

**fn** · `private` · [lines 539–544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L539-L544)

```rust
fn push_estimate_row(output: &mut String, scope: &str, wall: Estimate, cpu: Estimate)
```

*undocumented.*

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L483))  

### `median_u64`

**fn** · `private` · [lines 546–550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L546-L550)

```rust
fn median_u64(values: impl Iterator<Item = u64>) -> u64
```

*undocumented.*

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L532))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `stable_seed`

**fn** · `private` · [lines 552–557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L552-L557)

```rust
fn stable_seed(text: &str, salt: u64) -> u64
```

*undocumented.*

**Used by** (1): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L493))  

### `median_and_mad_are_deterministic`

**test** · `private` · [lines 565–571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L565-L571)

```rust
fn median_and_mad_are_deterministic()
```

*test; its name states the checked behavior.*

**Calls** (1): [`estimate`](benchmarks-analyze-ir-ab_rs)  

### `pairs_require_matching_checksums`

**test** · `private` · [lines 574–600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L574-L600)

```rust
fn pairs_require_matching_checksums()
```

*test; its name states the checked behavior.*

**Calls** (1): [`pair_samples`](benchmarks-analyze-ir-ab_rs)  

### `partial_runs_never_promote_the_profile`

**test** · `private` · [lines 603–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L603-L619)

```rust
fn partial_runs_never_promote_the_profile()
```

*test; its name states the checked behavior.*

**Calls** (1): [`evaluate_gate`](benchmarks-analyze-ir-ab_rs)  

### `chapter_names_are_collected_stably`

**test** · `private` · [lines 622–634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L622-L634)

```rust
fn chapter_names_are_collected_stably()
```

*test; its name states the checked behavior.*

**Calls** (1): [`chapter_pairs`](benchmarks-analyze-ir-ab_rs)
