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

## At a glance

- **Defines:** 5 const, 1 enum, 38 fn, 2 struct
- **Used by:** [clojure_java_io.rs](clojure-test-support-examples-generate_suite-clojure_java_io_rs) (11), [clojure_pprint.rs](clojure-test-support-examples-generate_suite-clojure_pprint_rs) (6), [clojure_set.rs](clojure-test-support-examples-generate_suite-clojure_set_rs) (6), [clojure_string.rs](clojure-test-support-examples-generate_suite-clojure_string_rs) (6), [clojure_walk.rs](clojure-test-support-examples-generate_suite-clojure_walk_rs) (6), [regex.rs](clojure-test-support-examples-generate_suite-regex_rs) (3), [syntax_quote.rs](clojure-test-support-examples-generate_suite-syntax_quote_rs) (3), [reader_macros.rs](clojure-test-support-examples-generate_suite-reader_macros_rs) (2), [oracle.rs](clojure-test-support-src-oracle_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (5), [checksum.rs](clojure-test-support-src-checksum_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (7)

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

**Used by** (28): `Fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L50)), `write_fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L184)), `fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L228)), `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L304)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L334)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L380)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L405)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L456)), `build_error` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L517)), `core` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L537)), `core_invalid_arity` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L562)), `pending_stdlib` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L591)) and 16 more  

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

**Used by** (61): `write_fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L112)), `fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L229)), `with_extra_files` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L254)), `with_binary_files` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L262)), `with_run` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L269)), `with_expected_stderr` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L274)), `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L284)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L314)), `reader_expected_diff` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L343)), `reader_without_oracle` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L357)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L364)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L389)) and 49 more  
**Calls** (1): [`Expected`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (2): `PEDESTAL_PROJECT_FILES` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L90)), `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L641))  

### `PEDESTAL_PROJECT_FILES`

**const** · `pub(crate)` · [lines 81–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L81-L99)

```rust
const PEDESTAL_PROJECT_FILES: &[(&str, &str)]
```

*undocumented.*

**Used by** (1): `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L644))  
**Calls** (1): [`PEDESTAL_HELLO_SOURCE`](clojure-test-support-examples-generate_suite_rs)  

### `main`

**fn** · `pub(crate)` · [lines 101–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L101-L110)

```rust
fn main()
```

*undocumented.*

**Calls** (3): [`fixtures`](clojure-test-support-examples-generate_suite_rs), [`write_fixture`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs)  

### `write_fixture`

**fn** · `pub(crate)` · [lines 112–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L112-L210)

```rust
fn write_fixture(root: &Path, fixture: &Fixture)
```

*undocumented.*

**Used by** (1): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L105))  
**Calls** (3): [`map`](clojure-span-src-lib_rs), [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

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

**Calls** (2): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_extra_files`

**fn** · `pub(crate)` · [lines 253–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L253-L259)

```rust
fn with_extra_files(
    mut fixture: Fixture,
    extra_files: &'static [(&'static str, &'static str)],
) -> Fixture
```

*undocumented.*

**Used by** (2): `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L626)), `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2043](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2043))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_binary_files`

**fn** · `pub(crate)` · [lines 261–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L261-L267)

```rust
fn with_binary_files(
    mut fixture: Fixture,
    extra_binary_files: &'static [(&'static str, &'static [u8])],
) -> Fixture
```

*undocumented.*

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1990](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1990))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_run`

**fn** · `pub(crate)` · [lines 269–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L269-L272)

```rust
fn with_run(mut fixture: Fixture, manifest_tail: &'static str) -> Fixture
```

*undocumented.*

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1989))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_expected_stderr`

**fn** · `pub(crate)` · [lines 274–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L274-L277)

```rust
fn with_expected_stderr(mut fixture: Fixture, expected_stderr: &'static str) -> Fixture
```

*undocumented.*

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1902](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1902))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (8): `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L327)), `reader_expected_diff` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L344)), `reader_without_oracle` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L358)), `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1108)), `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1468)), `append_to` in [regex.rs](clojure-test-support-examples-generate_suite-regex_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/regex.rs#L9)), `append_to` in [syntax_quote.rs](clojure-test-support-examples-generate_suite-syntax_quote_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs#L8)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L92))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  
**Exercised by tests** (7): `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L78)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L92)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L106)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L369)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L508)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L664](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L664)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L693))  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1487))  
**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1515))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1507))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `diagnostic`

**fn** · `pub(crate)` · [lines 364–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L364-L382)

```rust
fn diagnostic(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

*undocumented.*

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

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

**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1574))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1587))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (6): `build_xfail_reason` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L469)), `build_active` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L483)), `native_build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L496)), `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1550)), `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1895)), `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1991))  
**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1628))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1903))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1942](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1942))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `build_error`

**fn** · `pub(crate)` · [lines 501–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L501-L519)

```rust
fn build_error(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

*undocumented.*

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `core`

**fn** · `pub(crate)` · [lines 521–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L521-L539)

```rust
fn core(slug: &'static str, body: &'static str, expected: &'static str) -> Fixture
```

*undocumented.*

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `core_invalid_arity`

**fn** · `pub(crate)` · [lines 541–564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L541-L564)

```rust
fn core_invalid_arity(slug: &'static str, function: &'static str) -> Fixture
```

*undocumented.*

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2098))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2152))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2385)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2599))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `pedestal_hello_world_project`

**fn** · `pub(crate)` · [lines 625–646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L625-L646)

```rust
fn pedestal_hello_world_project() -> Fixture
```

*undocumented.*

**Used by** (1): `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2604))  
**Calls** (5): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`PEDESTAL_HELLO_SOURCE`](clojure-test-support-examples-generate_suite_rs), [`PEDESTAL_PROJECT_FILES`](clojure-test-support-examples-generate_suite_rs), [`with_extra_files`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2162)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2428))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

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

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2298)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2520))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `IoApi`

**struct** · `pub(crate)` · [lines 723–730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L723-L730)

```rust
struct IoApi
```

*undocumented.*

**Used by** (2): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L743)), `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L885))  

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

**Used by** (1): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L871](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L871))  

### `SPIT_NORMAL_FILES`

**const** · `pub(crate)` · [lines 739–739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L739)

```rust
const SPIT_NORMAL_FILES: &[(&str, &str)]
```

*undocumented.*

**Used by** (1): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L874))  

### `INVALID_UTF8_FILE`

**const** · `pub(crate)` · [lines 741–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L741)

```rust
const INVALID_UTF8_FILE: &[(&str, &[u8])]
```

*undocumented.*

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2023))  

### `io_api_case`

**fn** · `pub(crate)` · [lines 743–880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L743-L880)

```rust
fn io_api_case(api: IoApi, scenario: &'static str, expression: &'static str) -> Fixture
```

*undocumented.*

**Used by** (1): `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1439))  
**Calls** (7): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`IO_CASE_FILES`](clojure-test-support-examples-generate_suite_rs), [`IoApi`](clojure-test-support-examples-generate_suite_rs), [`SPIT_NORMAL_FILES`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

### `io_api_cases`

**fn** · `pub(crate)` · [lines 882–1444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L882-L1444)

```rust
fn io_api_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2621))  
**Calls** (5): [`len`](clojure-span-src-lib_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`IoApi`](clojure-test-support-examples-generate_suite_rs), [`io_api_case`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `sanitize`

**fn** · `pub(crate)` · [lines 1446–1459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1446-L1459)

```rust
fn sanitize(value: &str) -> &'static str
```

*undocumented.*

**Used by** (3): `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L394)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L445)), `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L744))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `leak`

**fn** · `pub(crate)` · [lines 1461–1463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1461-L1463)

```rust
fn leak(value: String) -> &'static str
```

*undocumented.*

**Used by** (20): `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L289)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L319)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L369)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L394)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L445)), `build_error` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L506)), `core` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L526)), `core_invalid_arity` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L545)), `pending_stdlib` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L575)), `pending_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L606)), `higher_level_build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L667)), `higher_level_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L702)) and 8 more  

### `level_a_b_c_core_cases`

**fn** · `pub(crate)` · [lines 1465–1846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1465-L1846)

```rust
fn level_a_b_c_core_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2612))  
**Calls** (10): [`map`](clojure-span-src-lib_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_expected_diff`](clojure-test-support-examples-generate_suite_rs), [`build_gc`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`build_xfail_reason`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`reader_expected_diff`](clojure-test-support-examples-generate_suite_rs), [`reader_without_oracle`](clojure-test-support-examples-generate_suite_rs), [`reader_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_stdout_baseline_cases`

**fn** · `pub(crate)` · [lines 1848–1889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1848-L1889)

```rust
fn level_b_stdout_baseline_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2615))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_io_prerequisites_cases`

**fn** · `pub(crate)` · [lines 1891–1985](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1891-L1985)

```rust
fn level_b_io_prerequisites_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2616))  
**Calls** (6): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_active`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`native_build_xfail`](clojure-test-support-examples-generate_suite_rs), [`with_expected_stderr`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_io_followups_cases`

**fn** · `pub(crate)` · [lines 1987–2156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L1987-L2156)

```rust
fn level_b_io_followups_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2623))  
**Calls** (10): [`map`](clojure-span-src-lib_rs), [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`INVALID_UTF8_FILE`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`core_invalid_arity`](clojure-test-support-examples-generate_suite_rs), [`pending_stdlib`](clojure-test-support-examples-generate_suite_rs), [`with_binary_files`](clojure-test-support-examples-generate_suite_rs), [`with_extra_files`](clojure-test-support-examples-generate_suite_rs), [`with_run`](clojure-test-support-examples-generate_suite_rs)  

### `level_d_cases`

**fn** · `pub(crate)` · [lines 2158–2422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2158-L2422)

```rust
fn level_d_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2624))  
**Calls** (4): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`higher_level_build`](clojure-test-support-examples-generate_suite_rs), [`higher_level_xfail`](clojure-test-support-examples-generate_suite_rs), [`pending_project`](clojure-test-support-examples-generate_suite_rs)  

### `level_e_cases`

**fn** · `pub(crate)` · [lines 2424–2607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2424-L2607)

```rust
fn level_e_cases() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2625))  
**Calls** (5): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`higher_level_build`](clojure-test-support-examples-generate_suite_rs), [`higher_level_xfail`](clojure-test-support-examples-generate_suite_rs), [`pedestal_hello_world_project`](clojure-test-support-examples-generate_suite_rs), [`pending_project`](clojure-test-support-examples-generate_suite_rs)  

### `fixtures`

**fn** · `pub(crate)` · [lines 2609–2627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L2609-L2627)

```rust
fn fixtures() -> Vec<Fixture>
```

*undocumented.*

**Used by** (1): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L104))  
**Calls** (8): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`io_api_cases`](clojure-test-support-examples-generate_suite_rs), [`level_a_b_c_core_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_io_followups_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_io_prerequisites_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_stdout_baseline_cases`](clojure-test-support-examples-generate_suite_rs), [`level_d_cases`](clojure-test-support-examples-generate_suite_rs), [`level_e_cases`](clojure-test-support-examples-generate_suite_rs)
