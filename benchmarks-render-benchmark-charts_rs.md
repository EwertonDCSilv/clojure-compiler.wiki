# `benchmarks/render-benchmark-charts.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [render-benchmark-charts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs) · **Language:** Rust · **Lines:** 836 · **Functions:** 27 (27 documented)

## Overview

Render the SVG charts of a Native versus Clojure/JVM comparison CSV.

Writes `wall-time.svg`, `cpu-time.svg` and `memory-rss.svg`: one row per
benchmark on a log2 axis, grouped by chapter, with totals and win counts.
Every SVG is written through a temporary file and renamed into place.

## At a glance

- **Defines:** 27 fn, 6 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (10), [lib.rs](clojure-value-src-lib_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L51) | fn | `code` | Upper-case name shown in the chart title. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L59) | fn | `file_name` | Output SVG file name. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L67) | fn | `values` | The (Native, Clojure/JVM) values of this metric. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L76) | fn | `main` | Entry point: prints the error and exits with status 1 on failure. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L89) | fn | `run` | Renders the three charts from `CSV` into `DIRECTORY`, with an optional suite title. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L124) | fn | `load_benchmarks` | Reads the comparison CSV after checking the columns the charts use. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L176) | fn | `parse_benchmark` | Parses one 23-column row, converting RSS from KiB to MiB. |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L229) | fn | `parse_metric` | Column `index` as a finite, non-negative number. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L258) | fn | `parse_csv_line` | Splits a CSV line, honoring quoted fields and doubled quotes. |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L289) | fn | `write_svg` | Writes `contents` to a temporary file next to `path`, then renames it. |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L304) | fn | `temporary_svg_path` | Hidden temporary path `.<name>.tmp` next to `path`. |
| [314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L314) | fn | `render_ratio_chart` | SVG of the JVM/Native ratio of `metric` per benchmark, with totals, median and win counts. |
| [456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L456) | fn | `render_memory_chart` | SVG of the Native and JVM peak RSS per benchmark, with medians and win counts. |
| [580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L580) | fn | `push_styles` | Appends the shared CSS of the charts. |
| [595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L595) | fn | `push_ratio_axis` | Appends the ratio grid from 1/64× to 64×, labeled on even powers of two. |
| [633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L633) | fn | `push_memory_axis` | Appends the memory grid from 0.5 MiB to 2 GiB. |
| [655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L655) | fn | `push_row_background` | Appends the background and top border of one row. |
| [669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L669) | fn | `chart_height` | Chart height for `case_count` rows. |
| [675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L675) | fn | `chapter_groups` | Group number of each benchmark, increasing when the chapter (the name before `/`) changes. |
| [691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L691) | fn | `winner_counts` | Counts of (Native wins, JVM wins, ties); the lower value wins. |
| [707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L707) | fn | `median` | Median of `values`; panics when empty. |
| [718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L718) | fn | `ratio_x` | X coordinate of `ratio` on the log2 axis, clamped to 1/64× to 64×. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L724) | fn | `memory_x` | X coordinate of `memory_mib` on the log2 axis, clamped to 0.5 MiB to 2 GiB. |
| [730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L730) | fn | `advantage_label` | Label naming the faster side and its factor; `limited` marks a lower bound. |
| [743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L743) | fn | `memory_advantage_label` | Label naming the side with less memory and its factor. |
| [754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L754) | fn | `xml_escape` | `value` with the five XML special characters escaped. |
| [774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L774) | fn | `benchmark` | A test row named `name` with fixed measurements. |
| [787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L787) | test | `parses_quoted_csv_fields` | *test; its name states the checked behavior* |
| [793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L793) | test | `rejects_unterminated_csv_quotes` | *test; its name states the checked behavior* |
| [798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L798) | test | `escapes_xml_text` | *test; its name states the checked behavior* |
| [806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L806) | test | `labels_both_sides_of_parity` | *test; its name states the checked behavior* |
| [813](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L813) | test | `renders_accessible_ratio_chart_with_case_data` | *test; its name states the checked behavior* |
| [828](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L828) | test | `renders_absolute_memory_values` | *test; its name states the checked behavior* |

## Items

### `code`

**fn** · `private` · [lines 51–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L51-L56)

```rust
fn code(self) -> &'static str
```

Upper-case name shown in the chart title.

### `file_name`

**fn** · `private` · [lines 59–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L59-L64)

```rust
fn file_name(self) -> &'static str
```

Output SVG file name.

### `values`

**fn** · `private` · [lines 67–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L67-L72)

```rust
fn values(self, benchmark: &Benchmark) -> (f64, f64)
```

The (Native, Clojure/JVM) values of this metric.

### `main`

**fn** · `private` · [lines 76–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L76-L81)

```rust
fn main()
```

Entry point: prints the error and exits with status 1 on failure.

### `run`

**fn** · `private` · [lines 89–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L89-L116)

```rust
fn run() -> Result<(), String>
```

Renders the three charts from `CSV` into `DIRECTORY`, with an optional
suite title.

#### Errors

Returns a Portuguese message for invalid arguments, input or output.

**Calls** (5): [`load_benchmarks`](benchmarks-render-benchmark-charts_rs), [`render_memory_chart`](benchmarks-render-benchmark-charts_rs), [`render_ratio_chart`](benchmarks-render-benchmark-charts_rs), [`write_svg`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `load_benchmarks`

**fn** · `private` · [lines 124–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L124-L168)

```rust
fn load_benchmarks(path: &Path) -> Result<Vec<Benchmark>, String>
```

Reads the comparison CSV after checking the columns the charts use.

#### Errors

Returns a message for an unreadable or empty file, an incompatible header
or an invalid row.

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L98))  
**Calls** (4): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`parse_benchmark`](benchmarks-render-benchmark-charts_rs), [`parse_csv_line`](benchmarks-render-benchmark-charts_rs), [`map`](clojure-span-src-lib_rs)  

### `parse_benchmark`

**fn** · `private` · [lines 176–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L176-L222)

```rust
fn parse_benchmark(
    fields: &[String],
    path: &Path,
    line_number: usize,
) -> Result<Benchmark, String>
```

Parses one 23-column row, converting RSS from KiB to MiB.

#### Errors

Returns a message for a status other than OK, diverging checksums, an
invalid metric or a non-positive RSS.

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L161))  
**Calls** (2): [`parse_metric`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_metric`

**fn** · `private` · [lines 229–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L229-L251)

```rust
fn parse_metric(
    fields: &[String],
    index: usize,
    name: &str,
    path: &Path,
    line_number: usize,
) -> Result<f64, String>
```

Column `index` as a finite, non-negative number.

#### Errors

Returns a message naming the column and line.

**Used by** (1): `parse_benchmark` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L204))  

### `parse_csv_line`

**fn** · `private` · [lines 258–282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L258-L282)

```rust
fn parse_csv_line(line: &str) -> Result<Vec<String>, String>
```

Splits a CSV line, honoring quoted fields and doubled quotes.

#### Errors

Returns a message for an unterminated quoted field.

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L131))  
**Exercised by tests** (2): `parses_quoted_csv_fields` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L788](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L788)), `rejects_unterminated_csv_quotes` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L794))  

### `write_svg`

**fn** · `private` · [lines 289–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L289-L301)

```rust
fn write_svg(path: &Path, contents: &str) -> Result<(), String>
```

Writes `contents` to a temporary file next to `path`, then renames it.

#### Errors

Returns a message when either step fails.

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L104))  
**Calls** (1): [`temporary_svg_path`](benchmarks-render-benchmark-charts_rs)  

### `temporary_svg_path`

**fn** · `private` · [lines 304–310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L304-L310)

```rust
fn temporary_svg_path(path: &Path) -> PathBuf
```

Hidden temporary path `.<name>.tmp` next to `path`.

**Used by** (1): `write_svg` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L290))  

### `render_ratio_chart`

**fn** · `private` · [lines 314–452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L314-L452)

```rust
fn render_ratio_chart(benchmarks: &[Benchmark], suite_title: &str, metric: TimeMetric) -> String
```

SVG of the JVM/Native ratio of `metric` per benchmark, with totals, median
and win counts. A native time below 0.01 s is marked as a lower bound.

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L106))  
**Calls** (11): [`advantage_label`](benchmarks-render-benchmark-charts_rs), [`chapter_groups`](benchmarks-render-benchmark-charts_rs), [`chart_height`](benchmarks-render-benchmark-charts_rs), [`push_ratio_axis`](benchmarks-render-benchmark-charts_rs), [`push_row_background`](benchmarks-render-benchmark-charts_rs), [`push_styles`](benchmarks-render-benchmark-charts_rs), [`ratio_x`](benchmarks-render-benchmark-charts_rs), [`winner_counts`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `renders_accessible_ratio_chart_with_case_data` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L814))  

### `render_memory_chart`

**fn** · `private` · [lines 456–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L456-L577)

```rust
fn render_memory_chart(benchmarks: &[Benchmark], suite_title: &str) -> String
```

SVG of the Native and JVM peak RSS per benchmark, with medians and win
counts.

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L111))  
**Calls** (11): [`chapter_groups`](benchmarks-render-benchmark-charts_rs), [`chart_height`](benchmarks-render-benchmark-charts_rs), [`memory_advantage_label`](benchmarks-render-benchmark-charts_rs), [`memory_x`](benchmarks-render-benchmark-charts_rs), [`push_memory_axis`](benchmarks-render-benchmark-charts_rs), [`push_row_background`](benchmarks-render-benchmark-charts_rs), [`push_styles`](benchmarks-render-benchmark-charts_rs), [`winner_counts`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `renders_absolute_memory_values` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L829](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L829))  

### `push_styles`

**fn** · `private` · [lines 580–592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L580-L592)

```rust
fn push_styles(svg: &mut String)
```

Appends the shared CSS of the charts.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L345)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L489))  

### `push_ratio_axis`

**fn** · `private` · [lines 595–630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L595-L630)

```rust
fn push_ratio_axis(svg: &mut String, height: i32)
```

Appends the ratio grid from 1/64× to 64×, labeled on even powers of two.

**Used by** (1): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L380))  
**Calls** (1): [`ratio_x`](benchmarks-render-benchmark-charts_rs)  

### `push_memory_axis`

**fn** · `private` · [lines 633–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L633-L652)

```rust
fn push_memory_axis(svg: &mut String, height: i32)
```

Appends the memory grid from 0.5 MiB to 2 GiB.

**Used by** (1): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L519))  
**Calls** (1): [`memory_x`](benchmarks-render-benchmark-charts_rs)  

### `push_row_background`

**fn** · `private` · [lines 655–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L655-L666)

```rust
fn push_row_background(svg: &mut String, row_top: i32, fill: &str)
```

Appends the background and top border of one row.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L407)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L536))  

### `chart_height`

**fn** · `private` · [lines 669–671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L669-L671)

```rust
fn chart_height(case_count: usize) -> i32
```

Chart height for `case_count` rows.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L315)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L457))  

### `chapter_groups`

**fn** · `private` · [lines 675–688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L675-L688)

```rust
fn chapter_groups(benchmarks: &[Benchmark]) -> Vec<usize>
```

Group number of each benchmark, increasing when the chapter (the name before
`/`) changes.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L316)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L458))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `winner_counts`

**fn** · `private` · [lines 691–704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L691-L704)

```rust
fn winner_counts(values: &[(f64, f64)]) -> (usize, usize, usize)
```

Counts of (Native wins, JVM wins, ties); the lower value wins.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L323)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L466))  
**Calls** (1): [`iter`](clojure-value-src-lib_rs)  

### `median`

**fn** · `private` · [lines 707–715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L707-L715)

```rust
fn median(values: &[f64]) -> f64
```

Median of `values`; panics when empty.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `ratio_x`

**fn** · `private` · [lines 718–721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L718-L721)

```rust
fn ratio_x(ratio: f64) -> f64
```

X coordinate of `ratio` on the log2 axis, clamped to 1/64× to 64×.

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L372)), `push_ratio_axis` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L597))  

### `memory_x`

**fn** · `private` · [lines 724–727](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L724-L727)

```rust
fn memory_x(memory_mib: f64) -> f64
```

X coordinate of `memory_mib` on the log2 axis, clamped to 0.5 MiB to 2 GiB.

**Used by** (2): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L525)), `push_memory_axis` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L636))  

### `advantage_label`

**fn** · `private` · [lines 730–740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L730-L740)

```rust
fn advantage_label(ratio: f64, limited: bool) -> String
```

Label naming the faster side and its factor; `limited` marks a lower bound.

**Used by** (1): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L405))  
**Exercised by tests** (1): `labels_both_sides_of_parity` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L807))  

### `memory_advantage_label`

**fn** · `private` · [lines 743–751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L743-L751)

```rust
fn memory_advantage_label(ratio: f64) -> String
```

Label naming the side with less memory and its factor.

**Used by** (1): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L564))  

### `xml_escape`

**fn** · `private` · [lines 754–767](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L754-L767)

```rust
fn xml_escape(value: &str) -> String
```

`value` with the five XML special characters escaped.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `benchmark`

**fn** · `private` · [lines 774–784](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L774-L784)

```rust
fn benchmark(name: &str) -> Benchmark
```

A test row named `name` with fixed measurements.

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L134))  
**Exercised by tests** (2): `renders_accessible_ratio_chart_with_case_data` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L815)), `renders_absolute_memory_values` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L829](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L829))  

### `parses_quoted_csv_fields`

**test** · `private` · [lines 787–790](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L787-L790)

```rust
fn parses_quoted_csv_fields()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_csv_line`](benchmarks-render-benchmark-charts_rs)  

### `rejects_unterminated_csv_quotes`

**test** · `private` · [lines 793–795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L793-L795)

```rust
fn rejects_unterminated_csv_quotes()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_csv_line`](benchmarks-render-benchmark-charts_rs)  

### `escapes_xml_text`

**test** · `private` · [lines 798–803](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L798-L803)

```rust
fn escapes_xml_text()
```

*test; its name states the checked behavior.*

### `labels_both_sides_of_parity`

**test** · `private` · [lines 806–810](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L806-L810)

```rust
fn labels_both_sides_of_parity()
```

*test; its name states the checked behavior.*

**Calls** (1): [`advantage_label`](benchmarks-render-benchmark-charts_rs)  

### `renders_accessible_ratio_chart_with_case_data`

**test** · `private` · [lines 813–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L813-L825)

```rust
fn renders_accessible_ratio_chart_with_case_data()
```

*test; its name states the checked behavior.*

**Calls** (2): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`render_ratio_chart`](benchmarks-render-benchmark-charts_rs)  

### `renders_absolute_memory_values`

**test** · `private` · [lines 828–835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/render-benchmark-charts.rs#L828-L835)

```rust
fn renders_absolute_memory_values()
```

*test; its name states the checked behavior.*

**Calls** (2): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`render_memory_chart`](benchmarks-render-benchmark-charts_rs)
