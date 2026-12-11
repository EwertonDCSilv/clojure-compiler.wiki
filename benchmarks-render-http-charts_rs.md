# `benchmarks/render-http-charts.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [render-http-charts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs) · **Language:** Rust · **Lines:** 719 · **Functions:** 21 (20 documented)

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
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L84) | fn | `main` | *undocumented* |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L92) | fn | `run` | Reads `CSV` and writes the three SVG files and `data.js` into `DIRECTORY`. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L132) | fn | `parse_rounds` | Parses the round CSV, keeping only valid rounds. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L172) | fn | `parse_round` | Parses one CSV row through the column `indices` of `parse_rounds`; returns `None` for a round marked invalid. |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L207) | fn | `series` | The median of `metric` per concurrency for both runtimes, in ascending concurrency; a concurrency missing either runtime is skipped. |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L222) | fn | `median_of` | The median of `metric` over the rounds of `runtime` at `concurrency`. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L237) | fn | `median` | The median of `values`, or `None` when empty. |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L252) | fn | `efficiency_rows` | The rows of `efficiency.svg` from the paired rounds at `PAIRED_CONCURRENCY`. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L308) | fn | `winner_color` | The colour of a native-to-JVM comparison: green when native is better. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L322) | fn | `format_value` | Formats `value` compactly: zero as `0`, thousands as `34.4k`, otherwise up to one decimal (two below 10). |
| [338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L338) | fn | `nice_ceiling` | The smallest of 1, 2 or 5 times a power of ten that is at least `value`, used as the top of a linear axis. |
| [352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L352) | fn | `svg_open` | Opens an SVG document of `height` with the shared styles, background and accessible title/description. |
| [386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L386) | fn | `push_legend` | Writes the CLJN/JVM legend at (`x`, `y`). |
| [418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L418) | fn | `render_bars` | Renders a grouped vertical bar chart: one native and one JVM bar per concurrency, on a linear axis from zero. |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L485) | fn | `push_bar_axis` | Draws the horizontal grid lines and tick labels of a bar chart whose plot area is (`top`, `bottom`, `left`, `right`). |
| [505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L505) | fn | `push_bar` | Draws one 52-unit-wide bar of `bar_height` standing on `bottom` at `x`, labelled with `value`. |
| [522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L522) | fn | `render_efficiency` | Renders `efficiency.svg`: per metric, native and JVM bars scaled to the larger of the two, with the JVM/CLJN ratio coloured by the better runtime. |
| [550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L550) | fn | `push_efficiency_row` | Draws one metric of `efficiency.svg` starting at `top`. |
| [603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L603) | fn | `render_page_data` | Renders `data.js`: `window.httpBenchmarkData` maps each row key to its `[native, jvm]` medians, rounded to two decimals. |
| [620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L620) | fn | `xml_escape` | Escapes the XML special characters of `value`. |
| [629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L629) | fn | `write_file` | Writes `contents` to `path`, failing with a Portuguese diagnostic. |
| [647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L647) | test | `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` | *test; its name states the checked behavior* |
| [657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L657) | test | `efficiency_uses_the_paired_concurrency` | *test; its name states the checked behavior* |
| [665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L665) | test | `malformed_input_is_rejected` | *test; its name states the checked behavior* |
| [677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L677) | test | `winner_colour_follows_the_metric_direction` | *test; its name states the checked behavior* |
| [683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L683) | test | `helpers_format_and_bound_values` | *test; its name states the checked behavior* |
| [697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L697) | test | `charts_are_complete_svg_documents` | *test; its name states the checked behavior* |
| [713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L713) | test | `page_data_lists_every_metric_as_a_native_jvm_pair` | *test; its name states the checked behavior* |

## Items

### `main`

**fn** · `private` · [lines 84–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L84-L89)

```rust
fn main()
```

*undocumented.*

### `run`

**fn** · `private` · [lines 92–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L92-L128)

```rust
fn run() -> Result<(), String>
```

Reads `CSV` and writes the three SVG files and `data.js` into `DIRECTORY`.

**Calls** (8): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_bars`](benchmarks-render-http-charts_rs), [`render_efficiency`](benchmarks-render-http-charts_rs), [`render_page_data`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs), [`write_file`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_rounds`

**fn** · `private` · [lines 132–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L132-L168)

```rust
fn parse_rounds(csv: &str) -> Result<Vec<Round>, String>
```

Parses the round CSV, keeping only valid rounds. Columns are located by
header name, so their order may change.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L99))  
**Calls** (3): [`parse_round`](benchmarks-render-http-charts_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (5): `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L648)), `efficiency_uses_the_paired_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L658)), `malformed_input_is_rejected` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L666)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L698)), `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L714))  

### `parse_round`

**fn** · `private` · [lines 172–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L172-L203)

```rust
fn parse_round(fields: &[&str], indices: &[usize]) -> Result<Option<Round>, String>
```

Parses one CSV row through the column `indices` of `parse_rounds`;
returns `None` for a round marked invalid.

**Used by** (1): `parse_rounds` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L160))  

### `series`

**fn** · `private` · [lines 207–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L207-L219)

```rust
fn series(rounds: &[Round], metric: fn(&Round) -> f64) -> Vec<(u32, f64, f64)>
```

The median of `metric` per concurrency for both runtimes, in ascending
concurrency; a concurrency missing either runtime is skipped.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L103))  
**Calls** (3): [`median_of`](benchmarks-render-http-charts_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `invalid_rounds_are_dropped_and_medians_pair_by_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L651)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L699))  

### `median_of`

**fn** · `private` · [lines 222–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L222-L234)

```rust
fn median_of(
    rounds: &[Round],
    runtime: Runtime,
    concurrency: u32,
    metric: fn(&Round) -> f64,
) -> Option<f64>
```

The median of `metric` over the rounds of `runtime` at `concurrency`.

**Used by** (2): `series` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L214)), `efficiency_rows` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L254))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `median`

**fn** · `private` · [lines 237–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L237-L248)

```rust
fn median(mut values: Vec<f64>) -> Option<f64>
```

The median of `values`, or `None` when empty.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `efficiency_rows`

**fn** · `private` · [lines 252–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L252-L305)

```rust
fn efficiency_rows(rounds: &[Round]) -> Result<Vec<EfficiencyRow>, String>
```

The rows of `efficiency.svg` from the paired rounds at
`PAIRED_CONCURRENCY`.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L123))  
**Calls** (1): [`median_of`](benchmarks-render-http-charts_rs)  
**Exercised by tests** (3): `efficiency_uses_the_paired_concurrency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L658)), `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L708](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L708)), `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L714))  

### `winner_color`

**fn** · `private` · [lines 308–318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L308-L318)

```rust
fn winner_color(native: f64, jvm: f64, better: Better) -> &'static str
```

The colour of a native-to-JVM comparison: green when native is better.

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L466)), `push_efficiency_row` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L591))  
**Exercised by tests** (1): `winner_colour_follows_the_metric_direction` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L678))  

### `format_value`

**fn** · `private` · [lines 322–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L322-L334)

```rust
fn format_value(value: f64) -> String
```

Formats `value` compactly: zero as `0`, thousands as `34.4k`, otherwise up
to one decimal (two below 10).

**Used by** (3): `push_bar_axis` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L498)), `push_bar` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L516)), `push_efficiency_row` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L587))  
**Exercised by tests** (1): `helpers_format_and_bound_values` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L684))  

### `nice_ceiling`

**fn** · `private` · [lines 338–348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L338-L348)

```rust
fn nice_ceiling(value: f64) -> f64
```

The smallest of 1, 2 or 5 times a power of ten that is at least `value`,
used as the top of a linear axis.

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L426))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `helpers_format_and_bound_values` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L689))  

### `svg_open`

**fn** · `private` · [lines 352–383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L352-L383)

```rust
fn svg_open(height: f64, title: &str, description: &str) -> String
```

Opens an SVG document of `height` with the shared styles, background and
accessible title/description.

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L432)), `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L525))  

### `push_legend`

**fn** · `private` · [lines 386–414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L386-L414)

```rust
fn push_legend(svg: &mut String, x: f64, y: f64)
```

Writes the CLJN/JVM legend at (`x`, `y`).

**Used by** (2): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L451)), `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L541))  

### `render_bars`

**fn** · `private` · [lines 418–481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L418-L481)

```rust
fn render_bars(chart: &BarChart) -> String
```

Renders a grouped vertical bar chart: one native and one JVM bar per
concurrency, on a linear axis from zero.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L107))  
**Calls** (9): [`nice_ceiling`](benchmarks-render-http-charts_rs), [`push_bar`](benchmarks-render-http-charts_rs), [`push_bar_axis`](benchmarks-render-http-charts_rs), [`push_legend`](benchmarks-render-http-charts_rs), [`svg_open`](benchmarks-render-http-charts_rs), [`winner_color`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L700))  

### `push_bar_axis`

**fn** · `private` · [lines 485–501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L485-L501)

```rust
fn push_bar_axis(svg: &mut String, ceiling: f64, (top, bottom, left, right): (f64, f64, f64, f64))
```

Draws the horizontal grid lines and tick labels of a bar chart whose
plot area is (`top`, `bottom`, `left`, `right`).

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L452))  
**Calls** (1): [`format_value`](benchmarks-render-http-charts_rs)  

### `push_bar`

**fn** · `private` · [lines 505–518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L505-L518)

```rust
fn push_bar(svg: &mut String, x: f64, bottom: f64, bar_height: f64, value: f64, color: &str)
```

Draws one 52-unit-wide bar of `bar_height` standing on `bottom` at `x`,
labelled with `value`.

**Used by** (1): `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L457))  
**Calls** (1): [`format_value`](benchmarks-render-http-charts_rs)  

### `render_efficiency`

**fn** · `private` · [lines 522–547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L522-L547)

```rust
fn render_efficiency(rows: &[EfficiencyRow]) -> String
```

Renders `efficiency.svg`: per metric, native and JVM bars scaled to the
larger of the two, with the JVM/CLJN ratio coloured by the better runtime.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L124))  
**Calls** (5): [`push_efficiency_row`](benchmarks-render-http-charts_rs), [`push_legend`](benchmarks-render-http-charts_rs), [`svg_open`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `charts_are_complete_svg_documents` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L708](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L708))  

### `push_efficiency_row`

**fn** · `private` · [lines 550–599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L550-L599)

```rust
fn push_efficiency_row(svg: &mut String, row: &EfficiencyRow, top: f64)
```

Draws one metric of `efficiency.svg` starting at `top`.

**Used by** (1): `render_efficiency` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L543))  
**Calls** (2): [`format_value`](benchmarks-render-http-charts_rs), [`winner_color`](benchmarks-render-http-charts_rs)  

### `render_page_data`

**fn** · `private` · [lines 603–617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L603-L617)

```rust
fn render_page_data(rows: &[EfficiencyRow]) -> String
```

Renders `data.js`: `window.httpBenchmarkData` maps each row key to its
`[native, jvm]` medians, rounded to two decimals.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L125))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `page_data_lists_every_metric_as_a_native_jvm_pair` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L714))  

### `xml_escape`

**fn** · `private` · [lines 620–626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L620-L626)

```rust
fn xml_escape(value: &str) -> String
```

Escapes the XML special characters of `value`.

### `write_file`

**fn** · `private` · [lines 629–632](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L629-L632)

```rust
fn write_file(path: &Path, contents: &str) -> Result<(), String>
```

Writes `contents` to `path`, failing with a Portuguese diagnostic.

**Used by** (1): `run` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L105))  

### `invalid_rounds_are_dropped_and_medians_pair_by_concurrency`

**test** · `private` · [lines 647–654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L647-L654)

```rust
fn invalid_rounds_are_dropped_and_medians_pair_by_concurrency()
```

*test; its name states the checked behavior.*

**Calls** (3): [`parse_rounds`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `efficiency_uses_the_paired_concurrency`

**test** · `private` · [lines 657–662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L657-L662)

```rust
fn efficiency_uses_the_paired_concurrency()
```

*test; its name states the checked behavior.*

**Calls** (2): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs)  

### `malformed_input_is_rejected`

**test** · `private` · [lines 665–674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L665-L674)

```rust
fn malformed_input_is_rejected()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_rounds`](benchmarks-render-http-charts_rs)  

### `winner_colour_follows_the_metric_direction`

**test** · `private` · [lines 677–680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L677-L680)

```rust
fn winner_colour_follows_the_metric_direction()
```

*test; its name states the checked behavior.*

**Calls** (1): [`winner_color`](benchmarks-render-http-charts_rs)  

### `helpers_format_and_bound_values`

**test** · `private` · [lines 683–694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L683-L694)

```rust
fn helpers_format_and_bound_values()
```

*test; its name states the checked behavior.*

**Calls** (2): [`format_value`](benchmarks-render-http-charts_rs), [`nice_ceiling`](benchmarks-render-http-charts_rs)  

### `charts_are_complete_svg_documents`

**test** · `private` · [lines 697–710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L697-L710)

```rust
fn charts_are_complete_svg_documents()
```

*test; its name states the checked behavior.*

**Calls** (5): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_bars`](benchmarks-render-http-charts_rs), [`render_efficiency`](benchmarks-render-http-charts_rs), [`series`](benchmarks-render-http-charts_rs)  

### `page_data_lists_every_metric_as_a_native_jvm_pair`

**test** · `private` · [lines 713–718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L713-L718)

```rust
fn page_data_lists_every_metric_as_a_native_jvm_pair()
```

*test; its name states the checked behavior.*

**Calls** (3): [`efficiency_rows`](benchmarks-render-http-charts_rs), [`parse_rounds`](benchmarks-render-http-charts_rs), [`render_page_data`](benchmarks-render-http-charts_rs)
