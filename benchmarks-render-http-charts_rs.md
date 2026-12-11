# `benchmarks/render-http-charts.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [render-http-charts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs) · **Language:** Rust · **Lines:** 720 · **Functions:** 21 (21 documented)

## Overview

SVG charts for the HTTP server benchmark (Native × JVM, issue #353).

Reads the per-round CSV written for `benchmarks/http/protobuf-ui/results` and
renders three self-contained SVG files in the palette of
`render-benchmark-charts.rs` (CLJN sky circle, JVM violet diamond):

- `throughput.svg`: requests per second by concurrency;
- `latency-p99.svg`: P99 latency by concurrency;
- `efficiency.svg`: the 32-connection paired medians (CPU per request, peak
  memory, startup, throughput, P99) with the JVM/CLJN ratio of each;
- `data.js`: the same 32-connection medians as `window.httpBenchmarkData`,
  read by the project page's summary tiles (as `docs/assets/benchmarks/data.js`
  is for the Cormen/Cracking/Exercism dashboard).

Each value is the median of the valid rounds of one runtime at one
concurrency. Labels are language-neutral (`CLJN`, `JVM`, units, `.` decimals);
the project page translates the captions. Build and run with
`make benchmarks-http-charts`; test with `make test-http-charts`.

## At a glance

- **Defines:** 21 fn, 7 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (11), [lib.rs](clojure-value-src-lib_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L85) | fn | `main` | Entry point: prints the error and exits with status 1 on failure. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L93) | fn | `run` | Reads `CSV` and writes the three SVG files and `data.js` into `DIRECTORY`. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L133) | fn | `parse_rounds` | Parses the round CSV, keeping only valid rounds. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L173) | fn | `parse_round` | Parses one CSV row through the column `indices` of `parse_rounds`; returns `None` for a round marked invalid. |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L208) | fn | `series` | The median of `metric` per concurrency for both runtimes, in ascending concurrency; a concurrency missing either runtime is skipped. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L223) | fn | `median_of` | The median of `metric` over the rounds of `runtime` at `concurrency`. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L238) | fn | `median` | The median of `values`, or `None` when empty. |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L253) | fn | `efficiency_rows` | The rows of `efficiency.svg` from the paired rounds at `PAIRED_CONCURRENCY`. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L309) | fn | `winner_color` | The colour of a native-to-JVM comparison: green when native is better. |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L323) | fn | `format_value` | Formats `value` compactly: zero as `0`, thousands as `34.4k`, otherwise up to one decimal (two below 10). |
| [339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L339) | fn | `nice_ceiling` | The smallest of 1, 2 or 5 times a power of ten that is at least `value`, used as the top of a linear axis. |
| [353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L353) | fn | `svg_open` | Opens an SVG document of `height` with the shared styles, background and accessible title/description. |
| [387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L387) | fn | `push_legend` | Writes the CLJN/JVM legend at (`x`, `y`). |
| [419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L419) | fn | `render_bars` | Renders a grouped vertical bar chart: one native and one JVM bar per concurrency, on a linear axis from zero. |
| [486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L486) | fn | `push_bar_axis` | Draws the horizontal grid lines and tick labels of a bar chart whose plot area is (`top`, `bottom`, `left`, `right`). |
| [506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L506) | fn | `push_bar` | Draws one 52-unit-wide bar of `bar_height` standing on `bottom` at `x`, labelled with `value`. |
| [523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L523) | fn | `render_efficiency` | Renders `efficiency.svg`: per metric, native and JVM bars scaled to the larger of the two, with the JVM/CLJN ratio coloured by the better runtime. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L551) | fn | `push_efficiency_row` | Draws one metric of `efficiency.svg` starting at `top`. |
| [604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L604) | fn | `render_page_data` | Renders `data.js`: `window.httpBenchmarkData` maps each row key to its `[native, jvm]` medians, rounded to two decimals. |
| [621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L621) | fn | `xml_escape` | Escapes the XML special characters of `value`. |
| [630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L630) | fn | `write_file` | Writes `contents` to `path`, failing with a Portuguese diagnostic. |
| [648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L648) | test | `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` | *test; its name states the checked behavior* |
| [658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L658) | test | `efficiency_uses_the_paired_concurrency` | *test; its name states the checked behavior* |
| [666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L666) | test | `malformed_input_is_rejected` | *test; its name states the checked behavior* |
| [678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L678) | test | `winner_colour_follows_the_metric_direction` | *test; its name states the checked behavior* |
| [684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L684) | test | `helpers_format_and_bound_values` | *test; its name states the checked behavior* |
| [698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L698) | test | `charts_are_complete_svg_documents` | *test; its name states the checked behavior* |
| [714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L714) | test | `page_data_lists_every_metric_as_a_native_jvm_pair` | *test; its name states the checked behavior* |

## Items

### `main`

**fn** · `private` · [lines 85–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L85-L90)

```rust
fn main()
```

Entry point: prints the error and exits with status 1 on failure.

### `run`

**fn** · `private` · [lines 93–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L93-L129)

```rust
fn run() -> Result<(), String>
```

Reads `CSV` and writes the three SVG files and `data.js` into `DIRECTORY`.

**Calls** (8): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_bars`](benchmarks-render-http-charts_rs), [`render_efficiency`](benchmarks-render-http-charts_rs), [`render_page_data`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs), [`write_file`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_rounds`

**fn** · `private` · [lines 133–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L133-L169)

```rust
fn parse_rounds(csv: &str) -> Result<Vec<Round>, String>
```

Parses the round CSV, keeping only valid rounds. Columns are located by
header name, so their order may change.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L100))  
**Calls** (3): [`parse_round`](benchmarks-render-http-charts_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (5): `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L649)), `efficiency_uses_the_paired_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L659)), `malformed_input_is_rejected` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L667)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L699)), `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L715))  

### `parse_round`

**fn** · `private` · [lines 173–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L173-L204)

```rust
fn parse_round(fields: &[&str], indices: &[usize]) -> Result<Option<Round>, String>
```

Parses one CSV row through the column `indices` of `parse_rounds`;
returns `None` for a round marked invalid.

**Used by** (1): `parse_rounds` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L161))  

### `series`

**fn** · `private` · [lines 208–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L208-L220)

```rust
fn series(rounds: &[Round], metric: fn(&Round) -> f64) -> Vec<(u32, f64, f64)>
```

The median of `metric` per concurrency for both runtimes, in ascending
concurrency; a concurrency missing either runtime is skipped.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L104))  
**Calls** (3): [`median_of`](benchmarks-render-http-charts_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L652)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L700))  

### `median_of`

**fn** · `private` · [lines 223–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L223-L235)

```rust
fn median_of(
    rounds: &[Round],
    runtime: Runtime,
    concurrency: u32,
    metric: fn(&Round) -> f64,
) -> Option<f64>
```

The median of `metric` over the rounds of `runtime` at `concurrency`.

**Used by** (2): `series` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L215)), `efficiency_rows` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L255))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `median`

**fn** · `private` · [lines 238–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L238-L249)

```rust
fn median(mut values: Vec<f64>) -> Option<f64>
```

The median of `values`, or `None` when empty.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `efficiency_rows`

**fn** · `private` · [lines 253–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L253-L306)

```rust
fn efficiency_rows(rounds: &[Round]) -> Result<Vec<EfficiencyRow>, String>
```

The rows of `efficiency.svg` from the paired rounds at
`PAIRED_CONCURRENCY`.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L124))  
**Calls** (1): [`median_of`](benchmarks-render-http-charts_rs)  
**Exercised by tests** (3): `efficiency_uses_the_paired_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L659)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L709)), `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L715))  

### `winner_color`

**fn** · `private` · [lines 309–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L309-L319)

```rust
fn winner_color(native: f64, jvm: f64, better: Better) -> &'static str
```

The colour of a native-to-JVM comparison: green when native is better.

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L467)), `push_efficiency_row` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L592))  
**Exercised by tests** (1): `winner_colour_follows_the_metric_direction` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L679))  

### `format_value`

**fn** · `private` · [lines 323–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L323-L335)

```rust
fn format_value(value: f64) -> String
```

Formats `value` compactly: zero as `0`, thousands as `34.4k`, otherwise up
to one decimal (two below 10).

**Used by** (3): `push_bar_axis` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L499)), `push_bar` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L517)), `push_efficiency_row` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L588))  
**Exercised by tests** (1): `helpers_format_and_bound_values` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L685))  

### `nice_ceiling`

**fn** · `private` · [lines 339–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L339-L349)

```rust
fn nice_ceiling(value: f64) -> f64
```

The smallest of 1, 2 or 5 times a power of ten that is at least `value`,
used as the top of a linear axis.

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L427))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `helpers_format_and_bound_values` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L690))  

### `svg_open`

**fn** · `private` · [lines 353–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L353-L384)

```rust
fn svg_open(height: f64, title: &str, description: &str) -> String
```

Opens an SVG document of `height` with the shared styles, background and
accessible title/description.

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L433)), `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L526))  

### `push_legend`

**fn** · `private` · [lines 387–415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L387-L415)

```rust
fn push_legend(svg: &mut String, x: f64, y: f64)
```

Writes the CLJN/JVM legend at (`x`, `y`).

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L452)), `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L542))  

### `render_bars`

**fn** · `private` · [lines 419–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L419-L482)

```rust
fn render_bars(chart: &BarChart) -> String
```

Renders a grouped vertical bar chart: one native and one JVM bar per
concurrency, on a linear axis from zero.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L108))  
**Calls** (9): [`nice_ceiling`](benchmarks-render-http-charts_rs), [`push_bar`](benchmarks-render-http-charts_rs), [`push_bar_axis`](benchmarks-render-http-charts_rs), [`push_legend`](benchmarks-render-http-charts_rs), [`svg_open`](benchmarks-render-http-charts_rs), [`winner_color`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L701))  

### `push_bar_axis`

**fn** · `private` · [lines 486–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L486-L502)

```rust
fn push_bar_axis(svg: &mut String, ceiling: f64, (top, bottom, left, right): (f64, f64, f64, f64))
```

Draws the horizontal grid lines and tick labels of a bar chart whose
plot area is (`top`, `bottom`, `left`, `right`).

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L453))  
**Calls** (1): [`format_value`](benchmarks-render-http-charts_rs)  

### `push_bar`

**fn** · `private` · [lines 506–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L506-L519)

```rust
fn push_bar(svg: &mut String, x: f64, bottom: f64, bar_height: f64, value: f64, color: &str)
```

Draws one 52-unit-wide bar of `bar_height` standing on `bottom` at `x`,
labelled with `value`.

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L458))  
**Calls** (1): [`format_value`](benchmarks-render-http-charts_rs)  

### `render_efficiency`

**fn** · `private` · [lines 523–548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L523-L548)

```rust
fn render_efficiency(rows: &[EfficiencyRow]) -> String
```

Renders `efficiency.svg`: per metric, native and JVM bars scaled to the
larger of the two, with the JVM/CLJN ratio coloured by the better runtime.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L125))  
**Calls** (5): [`push_efficiency_row`](benchmarks-render-http-charts_rs), [`push_legend`](benchmarks-render-http-charts_rs), [`svg_open`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L709))  

### `push_efficiency_row`

**fn** · `private` · [lines 551–600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L551-L600)

```rust
fn push_efficiency_row(svg: &mut String, row: &EfficiencyRow, top: f64)
```

Draws one metric of `efficiency.svg` starting at `top`.

**Used by** (1): `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L544))  
**Calls** (2): [`format_value`](benchmarks-render-http-charts_rs), [`winner_color`](benchmarks-render-http-charts_rs)  

### `render_page_data`

**fn** · `private` · [lines 604–618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L604-L618)

```rust
fn render_page_data(rows: &[EfficiencyRow]) -> String
```

Renders `data.js`: `window.httpBenchmarkData` maps each row key to its
`[native, jvm]` medians, rounded to two decimals.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L126))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L715))  

### `xml_escape`

**fn** · `private` · [lines 621–627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L621-L627)

```rust
fn xml_escape(value: &str) -> String
```

Escapes the XML special characters of `value`.

### `write_file`

**fn** · `private` · [lines 630–633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L630-L633)

```rust
fn write_file(path: &Path, contents: &str) -> Result<(), String>
```

Writes `contents` to `path`, failing with a Portuguese diagnostic.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L106))  

### `invalid_rounds_are_dropped_and_medians_pair_by_concurrency`

**test** · `private` · [lines 648–655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L648-L655)

```rust
fn invalid_rounds_are_dropped_and_medians_pair_by_concurrency()
```

*test; its name states the checked behavior.*

**Calls** (3): [`parse_rounds`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `efficiency_uses_the_paired_concurrency`

**test** · `private` · [lines 658–663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L658-L663)

```rust
fn efficiency_uses_the_paired_concurrency()
```

*test; its name states the checked behavior.*

**Calls** (2): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs)  

### `malformed_input_is_rejected`

**test** · `private` · [lines 666–675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L666-L675)

```rust
fn malformed_input_is_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_rounds`](benchmarks-render-http-charts_rs)  

### `winner_colour_follows_the_metric_direction`

**test** · `private` · [lines 678–681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L678-L681)

```rust
fn winner_colour_follows_the_metric_direction()
```

*test; its name states the checked behavior.*

**Calls** (1): [`winner_color`](benchmarks-render-http-charts_rs)  

### `helpers_format_and_bound_values`

**test** · `private` · [lines 684–695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L684-L695)

```rust
fn helpers_format_and_bound_values()
```

*test; its name states the checked behavior.*

**Calls** (2): [`format_value`](benchmarks-render-http-charts_rs), [`nice_ceiling`](benchmarks-render-http-charts_rs)  

### `charts_are_complete_svg_documents`

**test** · `private` · [lines 698–711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L698-L711)

```rust
fn charts_are_complete_svg_documents()
```

*test; its name states the checked behavior.*

**Calls** (5): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_bars`](benchmarks-render-http-charts_rs), [`render_efficiency`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs)  

### `page_data_lists_every_metric_as_a_native_jvm_pair`

**test** · `private` · [lines 714–719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-http-charts.rs#L714-L719)

```rust
fn page_data_lists_every_metric_as_a_native_jvm_pair()
```

*test; its name states the checked behavior.*

**Calls** (3): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_page_data`](benchmarks-render-http-charts_rs)
