# `src/compiler/clojure-test-support/examples/generate_suite.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples](clojure-test-support-examples) · **Source:** [generate_suite.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs) · **Language:** Rust · **Lines:** 2628 · **Functions:** 38 (0 documented)

## Overview

Regenerates the tracked conformance fixture matrix.

The static table below is the source for generated manifests, programs, and
expectations. Running the example overwrites the known generated files,
removes obsolete generated payload names from those fixture directories,
and finally rewrites `checksums.sha256`. It is therefore an explicit,
deterministic maintainer command; normal verification never rewrites
fixtures or consults the network.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L27) | enum | `Expected` | *undocumented* |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L35) | struct | `Fixture` | *undocumented* |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L57) | const | `PEDESTAL_HELLO_SOURCE` | *undocumented* |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L81) | const | `PEDESTAL_PROJECT_FILES` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L101) | fn | `main` | *undocumented* |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L112) | fn | `write_fixture` | *undocumented* |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L213) | fn | `fixture` | *undocumented* |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L253) | fn | `with_extra_files` | *undocumented* |
| [261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L261) | fn | `with_binary_files` | *undocumented* |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L269) | fn | `with_run` | *undocumented* |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L274) | fn | `with_expected_stderr` | *undocumented* |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L279) | fn | `reader` | *undocumented* |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L308) | fn | `reader_xfail` | *undocumented* |
| [338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L338) | fn | `reader_expected_diff` | *undocumented* |
| [351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L351) | fn | `reader_without_oracle` | *undocumented* |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L364) | fn | `diagnostic` | *undocumented* |
| [384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L384) | fn | `build` | *undocumented* |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L409) | fn | `build_gc` | *undocumented* |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L420) | fn | `build_expected_diff` | *undocumented* |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L434) | fn | `build_xfail` | *undocumented* |
| [461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L461) | fn | `build_xfail_reason` | *undocumented* |
| [475](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L475) | fn | `build_active` | *undocumented* |
| [490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L490) | fn | `native_build_xfail` | *undocumented* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L501) | fn | `build_error` | *undocumented* |
| [521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L521) | fn | `core` | *undocumented* |
| [541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L541) | fn | `core_invalid_arity` | *undocumented* |
| [566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L566) | fn | `pending_stdlib` | *undocumented* |
| [595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L595) | fn | `pending_project` | *undocumented* |
| [625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L625) | fn | `pedestal_hello_world_project` | *undocumented* |
| [649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L649) | fn | `higher_level_build` | *undocumented* |
| [688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L688) | fn | `higher_level_xfail` | *undocumented* |
| [723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L723) | struct | `IoApi` | *undocumented* |
| [732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L732) | const | `IO_CASE_FILES` | *undocumented* |
| [739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L739) | const | `SPIT_NORMAL_FILES` | *undocumented* |
| [741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L741) | const | `INVALID_UTF8_FILE` | *undocumented* |
| [743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L743) | fn | `io_api_case` | *undocumented* |
| [882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L882) | fn | `io_api_cases` | *undocumented* |
| [1446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1446) | fn | `sanitize` | *undocumented* |
| [1461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1461) | fn | `leak` | *undocumented* |
| [1465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1465) | fn | `level_a_b_c_core_cases` | *undocumented* |
| [1848](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1848) | fn | `level_b_stdout_baseline_cases` | *undocumented* |
| [1891](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1891) | fn | `level_b_io_prerequisites_cases` | *undocumented* |
| [1987](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1987) | fn | `level_b_io_followups_cases` | *undocumented* |
| [2158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2158) | fn | `level_d_cases` | *undocumented* |
| [2424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2424) | fn | `level_e_cases` | *undocumented* |
| [2609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2609) | fn | `fixtures` | *undocumented* |

## Items

### `Expected`

**enum** · `pub(crate)` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L27-L32)

```rust
enum Expected
```

*undocumented.*

| Member | Description |
| --- | --- |
| `Edn` | — |
| `Stdout` | — |
| `Stderr` | — |
| `None` | — |

### `Fixture`

**struct** · `pub(crate)` · [lines 35–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L35-L55)

```rust
struct Fixture
```

*undocumented.*

| Member | Description |
| --- | --- |
| `level` | — |
| `area_directory` | — |
| `slug` | — |
| `id` | — |
| `area` | — |
| `status` | — |
| `class` | — |
| `target` | — |
| `oracle` | — |
| `gc_stress` | — |
| `reason` | — |
| `tracking` | — |
| `namespace` | — |
| `input` | — |
| `expected` | — |
| `expected_stderr` | — |
| `extra_files` | — |
| `extra_binary_files` | — |
| `manifest_tail` | — |

### `PEDESTAL_HELLO_SOURCE`

**const** · `pub(crate)` · [lines 57–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L57-L79)

```rust
const PEDESTAL_HELLO_SOURCE: &str
```

*undocumented.*

### `PEDESTAL_PROJECT_FILES`

**const** · `pub(crate)` · [lines 81–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L81-L99)

```rust
const PEDESTAL_PROJECT_FILES: &[(&str, &str)]
```

*undocumented.*

### `main`

**fn** · `pub(crate)` · [lines 101–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L101-L110)

```rust
fn main()
```

*undocumented.*

### `write_fixture`

**fn** · `pub(crate)` · [lines 112–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L112-L210)

```rust
fn write_fixture(root: &Path, fixture: &Fixture)
```

*undocumented.*

### `fixture`

**fn** · `pub(crate)` · [lines 213–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L213-L251)

```rust
fn fixture(
    level: char,
    area_directory: &'static str,
    slug: &'static str,
    id: &'static str,
    area: &'static str,
    status: &'static str,
    class: &'static str,
    target: &'static str,
    oracle: &'static str,
    gc_stress: bool,
    reason: &'static str,
    tracking: &'static str,
    namespace: Option<&'static str>,
    input: &'static str,
    expected: Expected,
) -> Fixture
```

*undocumented.*

### `with_extra_files`

**fn** · `pub(crate)` · [lines 253–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L253-L259)

```rust
fn with_extra_files(
    mut fixture: Fixture,
    extra_files: &'static [(&'static str, &'static str)],
) -> Fixture
```

*undocumented.*

### `with_binary_files`

**fn** · `pub(crate)` · [lines 261–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L261-L267)

```rust
fn with_binary_files(
    mut fixture: Fixture,
    extra_binary_files: &'static [(&'static str, &'static [u8])],
) -> Fixture
```

*undocumented.*

### `with_run`

**fn** · `pub(crate)` · [lines 269–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L269-L272)

```rust
fn with_run(mut fixture: Fixture, manifest_tail: &'static str) -> Fixture
```

*undocumented.*

### `with_expected_stderr`

**fn** · `pub(crate)` · [lines 274–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L274-L277)

```rust
fn with_expected_stderr(mut fixture: Fixture, expected_stderr: &'static str) -> Fixture
```

*undocumented.*

### `reader`

**fn** · `pub(crate)` · [lines 279–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L279-L306)

```rust
fn reader(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
) -> Fixture
```

*undocumented.*

### `reader_xfail`

**fn** · `pub(crate)` · [lines 308–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L308-L336)

```rust
fn reader_xfail(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    desired: &'static str,
    tracking: &'static str,
) -> Fixture
```

*undocumented.*

### `reader_expected_diff`

**fn** · `pub(crate)` · [lines 338–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L338-L349)

```rust
fn reader_expected_diff(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
) -> Fixture
```

*undocumented.*

### `reader_without_oracle`

**fn** · `pub(crate)` · [lines 351–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L351-L362)

```rust
fn reader_without_oracle(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
    reason: &'static str,
) -> Fixture
```

*undocumented.*

### `diagnostic`

**fn** · `pub(crate)` · [lines 364–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L364-L382)

```rust
fn diagnostic(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

*undocumented.*

### `build`

**fn** · `pub(crate)` · [lines 384–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L384-L407)

```rust
fn build(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
) -> Fixture
```

*undocumented.*

### `build_gc`

**fn** · `pub(crate)` · [lines 409–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L409-L418)

```rust
fn build_gc(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
) -> Fixture
```

*undocumented.*

### `build_expected_diff`

**fn** · `pub(crate)` · [lines 420–432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L420-L432)

```rust
fn build_expected_diff(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
    reason: &'static str,
) -> Fixture
```

*undocumented.*

### `build_xfail`

**fn** · `pub(crate)` · [lines 434–458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L434-L458)

```rust
fn build_xfail(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
    tracking: &'static str,
) -> Fixture
```

*undocumented.*

### `build_xfail_reason`

**fn** · `pub(crate)` · [lines 461–472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L461-L472)

```rust
fn build_xfail_reason(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
    reason: &'static str,
    tracking: &'static str,
) -> Fixture
```

*undocumented.*

### `build_active`

**fn** · `pub(crate)` · [lines 475–488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L475-L488)

```rust
fn build_active(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
    reason: &'static str,
    tracking: &'static str,
) -> Fixture
```

*undocumented.*

### `native_build_xfail`

**fn** · `pub(crate)` · [lines 490–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L490-L499)

```rust
fn native_build_xfail(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
) -> Fixture
```

*undocumented.*

### `build_error`

**fn** · `pub(crate)` · [lines 501–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L501-L519)

```rust
fn build_error(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

*undocumented.*

### `core`

**fn** · `pub(crate)` · [lines 521–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L521-L539)

```rust
fn core(slug: &'static str, body: &'static str, expected: &'static str) -> Fixture
```

*undocumented.*

### `core_invalid_arity`

**fn** · `pub(crate)` · [lines 541–564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L541-L564)

```rust
fn core_invalid_arity(slug: &'static str, function: &'static str) -> Fixture
```

*undocumented.*

### `pending_stdlib`

**fn** · `pub(crate)` · [lines 566–593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L566-L593)

```rust
fn pending_stdlib(
    namespace_directory: &'static str,
    namespace: &'static str,
    function: &'static str,
    input: &'static str,
) -> Fixture
```

*undocumented.*

### `pending_project`

**fn** · `pub(crate)` · [lines 595–623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L595-L623)

```rust
fn pending_project(
    level: char,
    slug: &'static str,
    area: &'static str,
    reason: &'static str,
    input: &'static str,
) -> Fixture
```

*undocumented.*

### `pedestal_hello_world_project`

**fn** · `pub(crate)` · [lines 625–646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L625-L646)

```rust
fn pedestal_hello_world_project() -> Fixture
```

*undocumented.*

### `higher_level_build`

**fn** · `pub(crate)` · [lines 649–685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L649-L685)

```rust
fn higher_level_build(
    level: char,
    area_directory: &'static str,
    slug: &'static str,
    area: &'static str,
    body: &'static str,
    expected: &'static str,
    gc_stress: bool,
) -> Fixture
```

*undocumented.*

### `higher_level_xfail`

**fn** · `pub(crate)` · [lines 688–720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L688-L720)

```rust
fn higher_level_xfail(
    level: char,
    area_directory: &'static str,
    slug: &'static str,
    area: &'static str,
    body: &'static str,
    desired: &'static str,
    oracle: &'static str,
    reason: &'static str,
) -> Fixture
```

*undocumented.*

### `IoApi`

**struct** · `pub(crate)` · [lines 723–730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L723-L730)

```rust
struct IoApi
```

*undocumented.*

| Member | Description |
| --- | --- |
| `namespace` | — |
| `directory` | — |
| `function` | — |
| `normal` | — |
| `boundary` | — |
| `invalid` | — |

### `IO_CASE_FILES`

**const** · `pub(crate)` · [lines 732–737](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L732-L737)

```rust
const IO_CASE_FILES: &[(&str, &str)]
```

*undocumented.*

### `SPIT_NORMAL_FILES`

**const** · `pub(crate)` · [lines 739–739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L739)

```rust
const SPIT_NORMAL_FILES: &[(&str, &str)]
```

*undocumented.*

### `INVALID_UTF8_FILE`

**const** · `pub(crate)` · [lines 741–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L741)

```rust
const INVALID_UTF8_FILE: &[(&str, &[u8])]
```

*undocumented.*

### `io_api_case`

**fn** · `pub(crate)` · [lines 743–880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L743-L880)

```rust
fn io_api_case(api: IoApi, scenario: &'static str, expression: &'static str) -> Fixture
```

*undocumented.*

### `io_api_cases`

**fn** · `pub(crate)` · [lines 882–1444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L882-L1444)

```rust
fn io_api_cases() -> Vec<Fixture>
```

*undocumented.*

### `sanitize`

**fn** · `pub(crate)` · [lines 1446–1459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1446-L1459)

```rust
fn sanitize(value: &str) -> &'static str
```

*undocumented.*

### `leak`

**fn** · `pub(crate)` · [lines 1461–1463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1461-L1463)

```rust
fn leak(value: String) -> &'static str
```

*undocumented.*

### `level_a_b_c_core_cases`

**fn** · `pub(crate)` · [lines 1465–1846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1465-L1846)

```rust
fn level_a_b_c_core_cases() -> Vec<Fixture>
```

*undocumented.*

### `level_b_stdout_baseline_cases`

**fn** · `pub(crate)` · [lines 1848–1889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1848-L1889)

```rust
fn level_b_stdout_baseline_cases() -> Vec<Fixture>
```

*undocumented.*

### `level_b_io_prerequisites_cases`

**fn** · `pub(crate)` · [lines 1891–1985](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1891-L1985)

```rust
fn level_b_io_prerequisites_cases() -> Vec<Fixture>
```

*undocumented.*

### `level_b_io_followups_cases`

**fn** · `pub(crate)` · [lines 1987–2156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1987-L2156)

```rust
fn level_b_io_followups_cases() -> Vec<Fixture>
```

*undocumented.*

### `level_d_cases`

**fn** · `pub(crate)` · [lines 2158–2422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2158-L2422)

```rust
fn level_d_cases() -> Vec<Fixture>
```

*undocumented.*

### `level_e_cases`

**fn** · `pub(crate)` · [lines 2424–2607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2424-L2607)

```rust
fn level_e_cases() -> Vec<Fixture>
```

*undocumented.*

### `fixtures`

**fn** · `pub(crate)` · [lines 2609–2627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2609-L2627)

```rust
fn fixtures() -> Vec<Fixture>
```

*undocumented.*
