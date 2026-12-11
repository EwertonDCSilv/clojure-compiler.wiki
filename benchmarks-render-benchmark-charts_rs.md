# `benchmarks/render-benchmark-charts.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks](benchmarks) · **Source:** [render-benchmark-charts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs) · **Language:** Rust · **Lines:** 761 · **Functions:** 27 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 27 fn, 6 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (10), [lib.rs](clojure-value-src-lib_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L32) | fn | `code` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L39) | fn | `file_name` | *undocumented* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L46) | fn | `values` | *undocumented* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L54) | fn | `main` | *undocumented* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L61) | fn | `run` | *undocumented* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L90) | fn | `load_benchmarks` | *undocumented* |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L136) | fn | `parse_benchmark` | *undocumented* |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L184) | fn | `parse_metric` | *undocumented* |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L208) | fn | `parse_csv_line` | *undocumented* |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L234) | fn | `write_svg` | *undocumented* |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L248) | fn | `temporary_svg_path` | *undocumented* |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L256) | fn | `render_ratio_chart` | *undocumented* |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L396) | fn | `render_memory_chart` | *undocumented* |
| [519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L519) | fn | `push_styles` | *undocumented* |
| [533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L533) | fn | `push_ratio_axis` | *undocumented* |
| [570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L570) | fn | `push_memory_axis` | *undocumented* |
| [591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L591) | fn | `push_row_background` | *undocumented* |
| [604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L604) | fn | `chart_height` | *undocumented* |
| [608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L608) | fn | `chapter_groups` | *undocumented* |
| [623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L623) | fn | `winner_counts` | *undocumented* |
| [638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L638) | fn | `median` | *undocumented* |
| [648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L648) | fn | `ratio_x` | *undocumented* |
| [653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L653) | fn | `memory_x` | *undocumented* |
| [658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L658) | fn | `advantage_label` | *undocumented* |
| [670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L670) | fn | `memory_advantage_label` | *undocumented* |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L680) | fn | `xml_escape` | *undocumented* |
| [699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L699) | fn | `benchmark` | *undocumented* |
| [712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L712) | test | `parses_quoted_csv_fields` | *test; its name states the checked behavior* |
| [718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L718) | test | `rejects_unterminated_csv_quotes` | *test; its name states the checked behavior* |
| [723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L723) | test | `escapes_xml_text` | *test; its name states the checked behavior* |
| [731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L731) | test | `labels_both_sides_of_parity` | *test; its name states the checked behavior* |
| [738](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L738) | test | `renders_accessible_ratio_chart_with_case_data` | *test; its name states the checked behavior* |
| [753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L753) | test | `renders_absolute_memory_values` | *test; its name states the checked behavior* |

## Items

### `code`

**fn** · `private` · [lines 32–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L32-L37)

```rust
fn code(self) -> &'static str
```

*undocumented.*

### `file_name`

**fn** · `private` · [lines 39–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L39-L44)

```rust
fn file_name(self) -> &'static str
```

*undocumented.*

### `values`

**fn** · `private` · [lines 46–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L46-L51)

```rust
fn values(self, benchmark: &Benchmark) -> (f64, f64)
```

*undocumented.*

### `main`

**fn** · `private` · [lines 54–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L54-L59)

```rust
fn main()
```

*undocumented.*

### `run`

**fn** · `private` · [lines 61–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L61-L88)

```rust
fn run() -> Result<(), String>
```

*undocumented.*

**Calls** (5): [`load_benchmarks`](benchmarks-render-benchmark-charts_rs), [`render_memory_chart`](benchmarks-render-benchmark-charts_rs), [`render_ratio_chart`](benchmarks-render-benchmark-charts_rs), [`write_svg`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `load_benchmarks`

**fn** · `private` · [lines 90–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L90-L134)

```rust
fn load_benchmarks(path: &Path) -> Result<Vec<Benchmark>, String>
```

*undocumented.*

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L70))  
**Calls** (4): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`parse_benchmark`](benchmarks-render-benchmark-charts_rs), [`parse_csv_line`](benchmarks-render-benchmark-charts_rs), [`map`](clojure-span-src-lib_rs)  

### `parse_benchmark`

**fn** · `private` · [lines 136–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L136-L182)

```rust
fn parse_benchmark(
    fields: &[String],
    path: &Path,
    line_number: usize,
) -> Result<Benchmark, String>
```

*undocumented.*

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L127))  
**Calls** (2): [`parse_metric`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs)  

### `parse_metric`

**fn** · `private` · [lines 184–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L184-L206)

```rust
fn parse_metric(
    fields: &[String],
    index: usize,
    name: &str,
    path: &Path,
    line_number: usize,
) -> Result<f64, String>
```

*undocumented.*

**Used by** (1): `parse_benchmark` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L164))  

### `parse_csv_line`

**fn** · `private` · [lines 208–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L208-L232)

```rust
fn parse_csv_line(line: &str) -> Result<Vec<String>, String>
```

*undocumented.*

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L97))  
**Exercised by tests** (2): `parses_quoted_csv_fields` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L713)), `rejects_unterminated_csv_quotes` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L719))  

### `write_svg`

**fn** · `private` · [lines 234–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L234-L246)

```rust
fn write_svg(path: &Path, contents: &str) -> Result<(), String>
```

*undocumented.*

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L76))  
**Calls** (1): [`temporary_svg_path`](benchmarks-render-benchmark-charts_rs)  

### `temporary_svg_path`

**fn** · `private` · [lines 248–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L248-L254)

```rust
fn temporary_svg_path(path: &Path) -> PathBuf
```

*undocumented.*

**Used by** (1): `write_svg` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L235))  

### `render_ratio_chart`

**fn** · `private` · [lines 256–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L256-L394)

```rust
fn render_ratio_chart(benchmarks: &[Benchmark], suite_title: &str, metric: TimeMetric) -> String
```

*undocumented.*

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L78))  
**Calls** (11): [`advantage_label`](benchmarks-render-benchmark-charts_rs), [`chapter_groups`](benchmarks-render-benchmark-charts_rs), [`chart_height`](benchmarks-render-benchmark-charts_rs), [`push_ratio_axis`](benchmarks-render-benchmark-charts_rs), [`push_row_background`](benchmarks-render-benchmark-charts_rs), [`push_styles`](benchmarks-render-benchmark-charts_rs), [`ratio_x`](benchmarks-render-benchmark-charts_rs), [`winner_counts`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `renders_accessible_ratio_chart_with_case_data` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L739))  

### `render_memory_chart`

**fn** · `private` · [lines 396–517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L396-L517)

```rust
fn render_memory_chart(benchmarks: &[Benchmark], suite_title: &str) -> String
```

*undocumented.*

**Used by** (1): `run` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L83))  
**Calls** (11): [`chapter_groups`](benchmarks-render-benchmark-charts_rs), [`chart_height`](benchmarks-render-benchmark-charts_rs), [`memory_advantage_label`](benchmarks-render-benchmark-charts_rs), [`memory_x`](benchmarks-render-benchmark-charts_rs), [`push_memory_axis`](benchmarks-render-benchmark-charts_rs), [`push_row_background`](benchmarks-render-benchmark-charts_rs), [`push_styles`](benchmarks-render-benchmark-charts_rs), [`winner_counts`](benchmarks-render-benchmark-charts_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `renders_absolute_memory_values` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L754))  

### `push_styles`

**fn** · `private` · [lines 519–531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L519-L531)

```rust
fn push_styles(svg: &mut String)
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L287)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L429))  

### `push_ratio_axis`

**fn** · `private` · [lines 533–568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L533-L568)

```rust
fn push_ratio_axis(svg: &mut String, height: i32)
```

*undocumented.*

**Used by** (1): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L322))  
**Calls** (1): [`ratio_x`](benchmarks-render-benchmark-charts_rs)  

### `push_memory_axis`

**fn** · `private` · [lines 570–589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L570-L589)

```rust
fn push_memory_axis(svg: &mut String, height: i32)
```

*undocumented.*

**Used by** (1): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L459))  
**Calls** (1): [`memory_x`](benchmarks-render-benchmark-charts_rs)  

### `push_row_background`

**fn** · `private` · [lines 591–602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L591-L602)

```rust
fn push_row_background(svg: &mut String, row_top: i32, fill: &str)
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L349)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L476))  

### `chart_height`

**fn** · `private` · [lines 604–606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L604-L606)

```rust
fn chart_height(case_count: usize) -> i32
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L257)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L397))  

### `chapter_groups`

**fn** · `private` · [lines 608–621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L608-L621)

```rust
fn chapter_groups(benchmarks: &[Benchmark]) -> Vec<usize>
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L258)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L398))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `winner_counts`

**fn** · `private` · [lines 623–636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L623-L636)

```rust
fn winner_counts(values: &[(f64, f64)]) -> (usize, usize, usize)
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L265)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L406))  
**Calls** (1): [`iter`](clojure-value-src-lib_rs)  

### `median`

**fn** · `private` · [lines 638–646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L638-L646)

```rust
fn median(values: &[f64]) -> f64
```

*undocumented.*

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `ratio_x`

**fn** · `private` · [lines 648–651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L648-L651)

```rust
fn ratio_x(ratio: f64) -> f64
```

*undocumented.*

**Used by** (2): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L314)), `push_ratio_axis` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L535))  

### `memory_x`

**fn** · `private` · [lines 653–656](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L653-L656)

```rust
fn memory_x(memory_mib: f64) -> f64
```

*undocumented.*

**Used by** (2): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L465)), `push_memory_axis` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L573))  

### `advantage_label`

**fn** · `private` · [lines 658–668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L658-L668)

```rust
fn advantage_label(ratio: f64, limited: bool) -> String
```

*undocumented.*

**Used by** (1): `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L347))  
**Exercised by tests** (1): `labels_both_sides_of_parity` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L732))  

### `memory_advantage_label`

**fn** · `private` · [lines 670–678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L670-L678)

```rust
fn memory_advantage_label(ratio: f64) -> String
```

*undocumented.*

**Used by** (1): `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L504))  

### `xml_escape`

**fn** · `private` · [lines 680–693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L680-L693)

```rust
fn xml_escape(value: &str) -> String
```

*undocumented.*

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `benchmark`

**fn** · `private` · [lines 699–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L699-L709)

```rust
fn benchmark(name: &str) -> Benchmark
```

*undocumented.*

**Used by** (1): `load_benchmarks` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L100))  
**Exercised by tests** (2): `renders_accessible_ratio_chart_with_case_data` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L740)), `renders_absolute_memory_values` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L754))  

### `parses_quoted_csv_fields`

**test** · `private` · [lines 712–715](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L712-L715)

```rust
fn parses_quoted_csv_fields()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_csv_line`](benchmarks-render-benchmark-charts_rs)  

### `rejects_unterminated_csv_quotes`

**test** · `private` · [lines 718–720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L718-L720)

```rust
fn rejects_unterminated_csv_quotes()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_csv_line`](benchmarks-render-benchmark-charts_rs)  

### `escapes_xml_text`

**test** · `private` · [lines 723–728](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L723-L728)

```rust
fn escapes_xml_text()
```

*test; its name states the checked behavior.*

### `labels_both_sides_of_parity`

**test** · `private` · [lines 731–735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L731-L735)

```rust
fn labels_both_sides_of_parity()
```

*test; its name states the checked behavior.*

**Calls** (1): [`advantage_label`](benchmarks-render-benchmark-charts_rs)  

### `renders_accessible_ratio_chart_with_case_data`

**test** · `private` · [lines 738–750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L738-L750)

```rust
fn renders_accessible_ratio_chart_with_case_data()
```

*test; its name states the checked behavior.*

**Calls** (2): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`render_ratio_chart`](benchmarks-render-benchmark-charts_rs)  

### `renders_absolute_memory_values`

**test** · `private` · [lines 753–760](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L753-L760)

```rust
fn renders_absolute_memory_values()
```

*test; its name states the checked behavior.*

**Calls** (2): [`benchmark`](benchmarks-render-benchmark-charts_rs), [`render_memory_chart`](benchmarks-render-benchmark-charts_rs)
