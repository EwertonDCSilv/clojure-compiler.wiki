# `src/compiler/clojure-test-support/examples/generate_suite.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/examples](clojure-test-support-examples) · **Source:** [generate_suite.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs) · **Language:** Rust · **Lines:** 2702 · **Functions:** 38 (38 documented)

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
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L28) | enum | `Expected` | The expected-result file a fixture writes. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L42) | struct | `Fixture` | One generated conformance case: its `case.toml` fields, `input.clj`, expected file and extra fixture files. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L65) | const | `PEDESTAL_HELLO_SOURCE` | Source of the pending Pedestal hello-world project case. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L90) | const | `PEDESTAL_PROJECT_FILES` | Project files (deps.edn and resources) of the Pedestal hello-world case. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L112) | fn | `main` | Regenerates every fixture under tests/conformance, then rewrites the suite checksum file and prints its digest. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L127) | fn | `write_fixture` | Writes one fixture below its level directory. |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L229) | fn | `fixture` | A fixture with every manifest field given and no extra files. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L270) | fn | `with_extra_files` | `fixture` with extra text files, by path relative to the case. |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L279) | fn | `with_binary_files` | `fixture` with extra binary files, by path relative to the case. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L288) | fn | `with_run` | `fixture` with TOML appended to its manifest, such as a ``run`` table. |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L294) | fn | `with_expected_stderr` | `fixture` that also expects `expected_stderr` from the program. |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L301) | fn | `reader` | An active level-A reader case whose output must equal `expected` and the JVM oracle. |
| [332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L332) | fn | `reader_xfail` | A level-A reader case the native reader still rejects; `desired` is the JVM result and `tracking` the issue or spec. |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L364) | fn | `reader_expected_diff` | A reader case whose native output intentionally differs from the JVM in how metadata is shown. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L378) | fn | `reader_without_oracle` | A reader case that the JVM oracle cannot check, for the given `reason`. |
| [392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L392) | fn | `diagnostic` | A level-A case the reader must reject with diagnostic `code`. |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L414) | fn | `build` | An active level-B build-run case whose stdout must equal `expected` and the JVM oracle. |
| [440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L440) | fn | `build_gc` | A `build` case that also runs under GC stress. |
| [452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L452) | fn | `build_expected_diff` | A `build` case whose output intentionally differs from the JVM, for `reason`. |
| [468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L468) | fn | `build_xfail` | A level-B build-run case without a native execution path yet; `desired` is the JVM output and `tracking` the issue or spec. |
| [496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L496) | fn | `build_xfail_reason` | A `build_xfail` case with its own `reason`. |
| [511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L511) | fn | `build_active` | A former `build_xfail` case promoted to active, keeping its tracking link. |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L527) | fn | `native_build_xfail` | A `build_xfail` case for native I/O behavior the JVM oracle cannot check. |
| [539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L539) | fn | `build_error` | A level-B case the analyzer must reject with diagnostic `code`. |
| [561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L561) | fn | `core` | An active level-C `clojure.core` case whose stdout must equal `expected` and the JVM oracle. |
| [583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L583) | fn | `core_invalid_arity` | A level-C case calling `function` with no arguments, which must fail with the invalid-arity diagnostic E0103. |
| [610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L610) | fn | `pending_stdlib` | A pending level-C case for a documented namespace that the compiled path cannot load yet. |
| [640](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L640) | fn | `pending_project` | A pending project case at `level`, waiting for a project execution path. |
| [671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L671) | fn | `pedestal_hello_world_project` | The pending Pedestal hello-world API project case at level E. |
| [698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L698) | fn | `higher_level_build` | An active level-D or level-E build-run case, optionally under GC stress. |
| [739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L739) | fn | `higher_level_xfail` | A level-D or level-E build-run case that still fails, with its oracle mode and reason. |
| [776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L776) | struct | `IoApi` | One I/O function and the expressions of its normal, boundary and invalid scenarios. |
| [786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L786) | const | `IO_CASE_FILES` | Work directory files shared by the I/O cases. |
| [794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L794) | const | `SPIT_NORMAL_FILES` | The file `spit` must create in its normal scenario. |
| [797](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L797) | const | `INVALID_UTF8_FILE` | A stdin file that is not valid UTF-8. |
| [804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L804) | fn | `io_api_case` | The case of one I/O function scenario. |
| [944](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L944) | fn | `io_api_cases` | The normal, boundary and invalid cases of every planned I/O function. |
| [1509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1509) | fn | `sanitize` | `value` with every non-alphanumeric ASCII character replaced by `_`. |
| [1525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1525) | fn | `leak` | Leaks `value` to get a static string; the generator is a short-lived process. |
| [1531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1531) | fn | `level_a_b_c_core_cases` | Reader, diagnostic, language-semantics and `clojure.core` cases of levels A to C. |
| [1915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1915) | fn | `level_b_stdout_baseline_cases` | Level-B cases of the executable `print`/`println` baseline. |
| [1960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1960) | fn | `level_b_io_prerequisites_cases` | Level-B language and runtime prerequisites of safe I/O: redirection, exceptions, GC and abnormal exit. |
| [2058](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2058) | fn | `level_b_io_followups_cases` | Level-B follow-up I/O cases: stdin input, including CRLF and invalid UTF-8, and child processes. |
| [2230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2230) | fn | `level_d_cases` | Level-D pure-library cases. |
| [2497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2497) | fn | `level_e_cases` | Level-E application and ecosystem cases. |
| [2683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2683) | fn | `fixtures` | Every generated case, in generation order. |

## Items

### `Expected`

**enum** · `pub(crate)` · [lines 28–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L28-L37)

```rust
enum Expected
```

The expected-result file a fixture writes.

**Used by** (28): `Fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L57)), `write_fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L199)), `fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L244)), `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L326)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L358)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L408)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L435)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L490)), `build_error` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L555)), `core` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L577)), `core_invalid_arity` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L604)), `pending_stdlib` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L635)) and 16 more  

| Member | Description |
| --- | --- |
| `Edn` | `expected.edn`: the forms a reader case must produce. |
| `Stdout` | `expected.stdout`: the program's standard output. |
| `Stderr` | `expected.stderr`: diagnostic fragments a failing build must print. |
| `None` | No expected file, for pending cases. |

### `Fixture`

**struct** · `pub(crate)` · [lines 42–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L42-L62)

```rust
struct Fixture
```

One generated conformance case: its `case.toml` fields, `input.clj`, expected
file and extra fixture files.

**Used by** (61): `write_fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L127)), `fixture` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L245)), `with_extra_files` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L271)), `with_binary_files` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L280)), `with_run` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L288)), `with_expected_stderr` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L294)), `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L306)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L338)), `reader_expected_diff` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L369)), `reader_without_oracle` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L384)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L392)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L419)) and 49 more  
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

**const** · `pub(crate)` · [lines 65–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L65-L87)

```rust
const PEDESTAL_HELLO_SOURCE: &str
```

Source of the pending Pedestal hello-world project case.

**Used by** (2): `PEDESTAL_PROJECT_FILES` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L99)), `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L687))  

### `PEDESTAL_PROJECT_FILES`

**const** · `pub(crate)` · [lines 90–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L90-L108)

```rust
const PEDESTAL_PROJECT_FILES: &[(&str, &str)]
```

Project files (deps.edn and resources) of the Pedestal hello-world case.

**Used by** (1): `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L690))  
**Calls** (1): [`PEDESTAL_HELLO_SOURCE`](clojure-test-support-examples-generate_suite_rs)  

### `main`

**fn** · `pub(crate)` · [lines 112–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L112-L121)

```rust
fn main()
```

Regenerates every fixture under tests/conformance, then rewrites the suite
checksum file and prints its digest.

**Calls** (3): [`fixtures`](clojure-test-support-examples-generate_suite_rs), [`write_fixture`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs)  

### `write_fixture`

**fn** · `pub(crate)` · [lines 127–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L127-L225)

```rust
fn write_fixture(root: &Path, fixture: &Fixture)
```

Writes one fixture below its level directory.

Generated files from a previous run are removed first, so a fixture never
keeps a stale expected file. Panics on any I/O error.

**Used by** (1): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L116))  
**Calls** (3): [`map`](clojure-span-src-lib_rs), [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `fixture`

**fn** · `pub(crate)` · [lines 229–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L229-L267)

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

A fixture with every manifest field given and no extra files.

**Calls** (2): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_extra_files`

**fn** · `pub(crate)` · [lines 270–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L270-L276)

```rust
fn with_extra_files(
    mut fixture: Fixture,
    extra_files: &'static [(&'static str, &'static str)],
) -> Fixture
```

`fixture` with extra text files, by path relative to the case.

**Used by** (2): `pedestal_hello_world_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L672)), `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2114))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_binary_files`

**fn** · `pub(crate)` · [lines 279–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L279-L285)

```rust
fn with_binary_files(
    mut fixture: Fixture,
    extra_binary_files: &'static [(&'static str, &'static [u8])],
) -> Fixture
```

`fixture` with extra binary files, by path relative to the case.

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2061](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2061))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_run`

**fn** · `pub(crate)` · [lines 288–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L288-L291)

```rust
fn with_run(mut fixture: Fixture, manifest_tail: &'static str) -> Fixture
```

`fixture` with TOML appended to its manifest, such as a ``run`` table.

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2060](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2060))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `with_expected_stderr`

**fn** · `pub(crate)` · [lines 294–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L294-L297)

```rust
fn with_expected_stderr(mut fixture: Fixture, expected_stderr: &'static str) -> Fixture
```

`fixture` that also expects `expected_stderr` from the program.

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1971))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `reader`

**fn** · `pub(crate)` · [lines 301–328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L301-L328)

```rust
fn reader(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
) -> Fixture
```

An active level-A reader case whose output must equal `expected` and the JVM
oracle.

**Used by** (8): `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L351)), `reader_expected_diff` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L370)), `reader_without_oracle` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L385)), `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1170)), `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1534)), `append_to` in [regex.rs](clojure-test-support-examples-generate_suite-regex_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/regex.rs#L9)), `append_to` in [syntax_quote.rs](clojure-test-support-examples-generate_suite-syntax_quote_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite/syntax_quote.rs#L8)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L92))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  
**Exercised by tests** (7): `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L84)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L98)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L112)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L375)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L514)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L670)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L699))  

### `reader_xfail`

**fn** · `pub(crate)` · [lines 332–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L332-L360)

```rust
fn reader_xfail(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    desired: &'static str,
    tracking: &'static str,
) -> Fixture
```

A level-A reader case the native reader still rejects; `desired` is the JVM
result and `tracking` the issue or spec.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1553))  
**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `reader_expected_diff`

**fn** · `pub(crate)` · [lines 364–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L364-L375)

```rust
fn reader_expected_diff(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
) -> Fixture
```

A reader case whose native output intentionally differs from the JVM in how
metadata is shown.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1581))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `reader_without_oracle`

**fn** · `pub(crate)` · [lines 378–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L378-L389)

```rust
fn reader_without_oracle(
    area: &'static str,
    slug: &'static str,
    input: &'static str,
    expected: &'static str,
    reason: &'static str,
) -> Fixture
```

A reader case that the JVM oracle cannot check, for the given `reason`.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1573))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `diagnostic`

**fn** · `pub(crate)` · [lines 392–410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L392-L410)

```rust
fn diagnostic(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

A level-A case the reader must reject with diagnostic `code`.

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `build`

**fn** · `pub(crate)` · [lines 414–437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L414-L437)

```rust
fn build(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
) -> Fixture
```

An active level-B build-run case whose stdout must equal `expected` and the
JVM oracle.

**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

### `build_gc`

**fn** · `pub(crate)` · [lines 440–449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L440-L449)

```rust
fn build_gc(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
) -> Fixture
```

A `build` case that also runs under GC stress.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1640](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1640))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `build_expected_diff`

**fn** · `pub(crate)` · [lines 452–464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L452-L464)

```rust
fn build_expected_diff(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    expected: &'static str,
    reason: &'static str,
) -> Fixture
```

A `build` case whose output intentionally differs from the JVM, for `reason`.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1653))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `build_xfail`

**fn** · `pub(crate)` · [lines 468–492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L468-L492)

```rust
fn build_xfail(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
    tracking: &'static str,
) -> Fixture
```

A level-B build-run case without a native execution path yet; `desired` is
the JVM output and `tracking` the issue or spec.

**Used by** (6): `build_xfail_reason` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L504)), `build_active` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L519)), `native_build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L533)), `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1616)), `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1964)), `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2062))  
**Calls** (4): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

### `build_xfail_reason`

**fn** · `pub(crate)` · [lines 496–507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L496-L507)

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

A `build_xfail` case with its own `reason`.

**Used by** (1): `level_a_b_c_core_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1694))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `build_active`

**fn** · `pub(crate)` · [lines 511–524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L511-L524)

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

A former `build_xfail` case promoted to active, keeping its tracking link.

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1972))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `native_build_xfail`

**fn** · `pub(crate)` · [lines 527–536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L527-L536)

```rust
fn native_build_xfail(
    area: &'static str,
    slug: &'static str,
    body: &'static str,
    desired: &'static str,
) -> Fixture
```

A `build_xfail` case for native I/O behavior the JVM oracle cannot check.

**Used by** (1): `level_b_io_prerequisites_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2011](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2011))  
**Calls** (2): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `build_error`

**fn** · `pub(crate)` · [lines 539–557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L539-L557)

```rust
fn build_error(slug: &'static str, input: &'static str, code: &'static str) -> Fixture
```

A level-B case the analyzer must reject with diagnostic `code`.

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `core`

**fn** · `pub(crate)` · [lines 561–579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L561-L579)

```rust
fn core(slug: &'static str, body: &'static str, expected: &'static str) -> Fixture
```

An active level-C `clojure.core` case whose stdout must equal `expected` and
the JVM oracle.

**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `core_invalid_arity`

**fn** · `pub(crate)` · [lines 583–606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L583-L606)

```rust
fn core_invalid_arity(slug: &'static str, function: &'static str) -> Fixture
```

A level-C case calling `function` with no arguments, which must fail with the
invalid-arity diagnostic E0103.

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2169))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `pending_stdlib`

**fn** · `pub(crate)` · [lines 610–637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L610-L637)

```rust
fn pending_stdlib(
    namespace_directory: &'static str,
    namespace: &'static str,
    function: &'static str,
    input: &'static str,
) -> Fixture
```

A pending level-C case for a documented namespace that the compiled path
cannot load yet.

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2223))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `pending_project`

**fn** · `pub(crate)` · [lines 640–668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L640-L668)

```rust
fn pending_project(
    level: char,
    slug: &'static str,
    area: &'static str,
    reason: &'static str,
    input: &'static str,
) -> Fixture
```

A pending project case at `level`, waiting for a project execution path.

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2457)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2672))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `pedestal_hello_world_project`

**fn** · `pub(crate)` · [lines 671–692](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L671-L692)

```rust
fn pedestal_hello_world_project() -> Fixture
```

The pending Pedestal hello-world API project case at level E.

**Used by** (1): `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2677))  
**Calls** (5): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`PEDESTAL_HELLO_SOURCE`](clojure-test-support-examples-generate_suite_rs), [`PEDESTAL_PROJECT_FILES`](clojure-test-support-examples-generate_suite_rs), [`with_extra_files`](clojure-test-support-examples-generate_suite_rs)  

### `higher_level_build`

**fn** · `pub(crate)` · [lines 698–734](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L698-L734)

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

An active level-D or level-E build-run case, optionally under GC stress.

Panics for any other level.

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2234)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2501))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `higher_level_xfail`

**fn** · `pub(crate)` · [lines 739–771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L739-L771)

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

A level-D or level-E build-run case that still fails, with its oracle mode
and reason.

**Used by** (2): `level_d_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2370)), `level_e_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2593))  
**Calls** (3): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `IoApi`

**struct** · `pub(crate)` · [lines 776–783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L776-L783)

```rust
struct IoApi
```

One I/O function and the expressions of its normal, boundary and invalid
scenarios.

**Used by** (2): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L804)), `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L947](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L947))  

| Member | Description |
| --- | --- |
| `namespace` | — |
| `directory` | — |
| `function` | — |
| `normal` | — |
| `boundary` | — |
| `invalid` | — |

### `IO_CASE_FILES`

**const** · `pub(crate)` · [lines 786–791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L786-L791)

```rust
const IO_CASE_FILES: &[(&str, &str)]
```

Work directory files shared by the I/O cases.

**Used by** (1): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L932](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L932))  

### `SPIT_NORMAL_FILES`

**const** · `pub(crate)` · [lines 794–794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L794)

```rust
const SPIT_NORMAL_FILES: &[(&str, &str)]
```

The file `spit` must create in its normal scenario.

**Used by** (1): `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L935](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L935))  

### `INVALID_UTF8_FILE`

**const** · `pub(crate)` · [lines 797–797](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L797)

```rust
const INVALID_UTF8_FILE: &[(&str, &[u8])]
```

A stdin file that is not valid UTF-8.

**Used by** (1): `level_b_io_followups_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2094](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2094))  

### `io_api_case`

**fn** · `pub(crate)` · [lines 804–941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L804-L941)

```rust
fn io_api_case(api: IoApi, scenario: &'static str, expression: &'static str) -> Fixture
```

The case of one I/O function scenario.

Implemented scenarios are active, the others xfail; boundary scenarios run
under GC stress, and cases whose expression names a work file get the shared
work directory. Cases outside clojure.core and clojure.edn run on Linux only.

**Used by** (1): `io_api_cases` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L1501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1501))  
**Calls** (7): [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`IO_CASE_FILES`](clojure-test-support-examples-generate_suite_rs), [`IoApi`](clojure-test-support-examples-generate_suite_rs), [`SPIT_NORMAL_FILES`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`sanitize`](clojure-test-support-examples-generate_suite_rs)  

### `io_api_cases`

**fn** · `pub(crate)` · [lines 944–1506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L944-L1506)

```rust
fn io_api_cases() -> Vec<Fixture>
```

The normal, boundary and invalid cases of every planned I/O function.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2695))  
**Calls** (5): [`len`](clojure-span-src-lib_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`IoApi`](clojure-test-support-examples-generate_suite_rs), [`io_api_case`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs)  

### `sanitize`

**fn** · `pub(crate)` · [lines 1509–1522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1509-L1522)

```rust
fn sanitize(value: &str) -> &'static str
```

`value` with every non-alphanumeric ASCII character replaced by `_`.

**Used by** (3): `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L424)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L479)), `io_api_case` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L805](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L805))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`leak`](clojure-test-support-examples-generate_suite_rs)  

### `leak`

**fn** · `pub(crate)` · [lines 1525–1527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1525-L1527)

```rust
fn leak(value: String) -> &'static str
```

Leaks `value` to get a static string; the generator is a short-lived process.

**Used by** (20): `reader` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L311)), `reader_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L343)), `diagnostic` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L397)), `build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L424)), `build_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L479)), `build_error` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L544)), `core` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L566)), `core_invalid_arity` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L587)), `pending_stdlib` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L619)), `pending_project` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L651)), `higher_level_build` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L716)), `higher_level_xfail` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L753)) and 8 more  

### `level_a_b_c_core_cases`

**fn** · `pub(crate)` · [lines 1531–1912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1531-L1912)

```rust
fn level_a_b_c_core_cases() -> Vec<Fixture>
```

Reader, diagnostic, language-semantics and `clojure.core` cases of levels A
to C.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2686))  
**Calls** (10): [`map`](clojure-span-src-lib_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_expected_diff`](clojure-test-support-examples-generate_suite_rs), [`build_gc`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`build_xfail_reason`](clojure-test-support-examples-generate_suite_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`reader_expected_diff`](clojure-test-support-examples-generate_suite_rs), [`reader_without_oracle`](clojure-test-support-examples-generate_suite_rs), [`reader_xfail`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_stdout_baseline_cases`

**fn** · `pub(crate)` · [lines 1915–1956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1915-L1956)

```rust
fn level_b_stdout_baseline_cases() -> Vec<Fixture>
```

Level-B cases of the executable `print`/`println` baseline.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2689))  
**Calls** (1): [`Fixture`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_io_prerequisites_cases`

**fn** · `pub(crate)` · [lines 1960–2054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L1960-L2054)

```rust
fn level_b_io_prerequisites_cases() -> Vec<Fixture>
```

Level-B language and runtime prerequisites of safe I/O: redirection,
exceptions, GC and abnormal exit.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2690))  
**Calls** (6): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`build_active`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`leak`](clojure-test-support-examples-generate_suite_rs), [`native_build_xfail`](clojure-test-support-examples-generate_suite_rs), [`with_expected_stderr`](clojure-test-support-examples-generate_suite_rs)  

### `level_b_io_followups_cases`

**fn** · `pub(crate)` · [lines 2058–2227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2058-L2227)

```rust
fn level_b_io_followups_cases() -> Vec<Fixture>
```

Level-B follow-up I/O cases: stdin input, including CRLF and invalid UTF-8,
and child processes.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2697))  
**Calls** (10): [`map`](clojure-span-src-lib_rs), [`Expected`](clojure-test-support-examples-generate_suite_rs), [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`INVALID_UTF8_FILE`](clojure-test-support-examples-generate_suite_rs), [`build_xfail`](clojure-test-support-examples-generate_suite_rs), [`core_invalid_arity`](clojure-test-support-examples-generate_suite_rs), [`pending_stdlib`](clojure-test-support-examples-generate_suite_rs), [`with_binary_files`](clojure-test-support-examples-generate_suite_rs), [`with_extra_files`](clojure-test-support-examples-generate_suite_rs), [`with_run`](clojure-test-support-examples-generate_suite_rs)  

### `level_d_cases`

**fn** · `pub(crate)` · [lines 2230–2494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2230-L2494)

```rust
fn level_d_cases() -> Vec<Fixture>
```

Level-D pure-library cases.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2698))  
**Calls** (4): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`higher_level_build`](clojure-test-support-examples-generate_suite_rs), [`higher_level_xfail`](clojure-test-support-examples-generate_suite_rs), [`pending_project`](clojure-test-support-examples-generate_suite_rs)  

### `level_e_cases`

**fn** · `pub(crate)` · [lines 2497–2680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2497-L2680)

```rust
fn level_e_cases() -> Vec<Fixture>
```

Level-E application and ecosystem cases.

**Used by** (1): `fixtures` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L2699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2699))  
**Calls** (5): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`higher_level_build`](clojure-test-support-examples-generate_suite_rs), [`higher_level_xfail`](clojure-test-support-examples-generate_suite_rs), [`pedestal_hello_world_project`](clojure-test-support-examples-generate_suite_rs), [`pending_project`](clojure-test-support-examples-generate_suite_rs)  

### `fixtures`

**fn** · `pub(crate)` · [lines 2683–2701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L2683-L2701)

```rust
fn fixtures() -> Vec<Fixture>
```

Every generated case, in generation order.

**Used by** (1): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L115))  
**Calls** (8): [`Fixture`](clojure-test-support-examples-generate_suite_rs), [`io_api_cases`](clojure-test-support-examples-generate_suite_rs), [`level_a_b_c_core_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_io_followups_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_io_prerequisites_cases`](clojure-test-support-examples-generate_suite_rs), [`level_b_stdout_baseline_cases`](clojure-test-support-examples-generate_suite_rs), [`level_d_cases`](clojure-test-support-examples-generate_suite_rs), [`level_e_cases`](clojure-test-support-examples-generate_suite_rs)
