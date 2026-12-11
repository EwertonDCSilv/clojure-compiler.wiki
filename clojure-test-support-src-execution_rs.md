# `src/compiler/clojure-test-support/src/execution.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [execution.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs) · **Language:** Rust · **Lines:** 710 · **Functions:** 15 (3 documented)

## Overview

Case execution: process spawning, comparison dispatch, and summarization.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L23) | struct | `VerifyOptions` | Paths, concurrency, and selection settings for `verify`. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L46) | enum | `ResultKind` | Interpreted outcome of one conformance case. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L63) | struct | `CaseReport` | Machine-readable result for one case. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L84) | struct | `Summary` | Aggregate counters for a verification or oracle run. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L108) | struct | `ProcessOutput` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L116) | enum | `MatchResult` | *undocumented* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L135) | fn | `verify` | Executes selected fixtures and writes versioned JSON and text reports. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L195) | fn | `execute_case` | *undocumented* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L260) | fn | `platform_matches` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L267) | fn | `execute_target` | *undocumented* |
| [289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289) | fn | `execute_reader` | *undocumented* |
| [341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L341) | fn | `execute_build_run` | *undocumented* |
| [459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L459) | fn | `compare_stream` | *undocumented* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L501) | fn | `execute_build_error` | *undocumented* |
| [577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L577) | fn | `run_process` | *undocumented* |
| [584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L584) | fn | `run_process_with_stdin` | *undocumented* |
| [662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L662) | fn | `read_pipe` | *undocumented* |
| [668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L668) | fn | `output_text` | *undocumented* |
| [676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L676) | fn | `normalize_newlines` | Converts CRLF and lone carriage returns to line feeds. |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L680) | fn | `normalize_text` | *undocumented* |
| [690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L690) | fn | `error_category` | Extracts the stable category used in conformance reports. |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 23–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L23-L41)

```rust
pub struct VerifyOptions
```

Paths, concurrency, and selection settings for `verify`.

| Member | Description |
| --- | --- |
| `root` | Root directory containing level directories and [`crate::CHECKSUM_FILE`]. |
| `compiler` | Native compiler executable used for build targets. |
| `report_directory` | Directory that receives JSON and text reports. |
| `jobs` | Worker count in the inclusive range `1..=MAX_JOBS`. |
| `filters` | Case selectors applied before execution. |
| `ir_optimization` | Optional compiler-owned IR profile passed to build targets. |
| `ir_experiment` | Optional candidate bundle forwarded only to native build targets. |

### `ResultKind`

**enum** · `pub` · [lines 46–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L46-L59)

```rust
pub enum ResultKind
```

Interpreted outcome of one conformance case.

| Member | Description |
| --- | --- |
| `Pass` | Required behavior matched its expectation. |
| `ExpectedFailure` | An `xfail` or declared difference failed as expected. |
| `Pending` | The case is declared but not executable. |
| `Skipped` | The case does not target the current platform. |
| `Fail` | Required behavior did not match its expectation. |
| `UnexpectedPass` | An expected failure passed and should be reviewed for promotion. |

### `CaseReport`

**struct** · `pub` · [lines 63–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L63-L80)

```rust
pub struct CaseReport
```

Machine-readable result for one case.

| Member | Description |
| --- | --- |
| `id` | Stable case identifier. |
| `level` | Conformance tier copied from the manifest. |
| `area` | Feature area copied from the manifest. |
| `status` | Declared lifecycle status. |
| `result` | Outcome after applying status semantics. |
| `duration_ms` | Wall-clock case duration in milliseconds. |
| `message` | Concise comparison or execution explanation. |
| `error_category` | Stable diagnostic category when one can be extracted. |

### `Summary`

**struct** · `pub` · [lines 84–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L84-L105)

```rust
pub struct Summary
```

Aggregate counters for a verification or oracle run.

| Member | Description |
| --- | --- |
| `total` | Number of selected cases. |
| `active` | Number of selected active cases. |
| `xfail` | Number of selected expected-failure cases. |
| `pending` | Number of selected pending cases. |
| `passed` | Number of passing cases. |
| `expected_failures` | Number of failures matching an `xfail` or expected difference. |
| `skipped` | Number of cases excluded by their platform allowlist. |
| `failed` | Number of required cases that failed. |
| `unexpected_passes` | Number of expected failures that now pass. |
| `duration_ms` | Wall-clock duration of the complete run in milliseconds. |

### `ProcessOutput`

**struct** · `pub(crate)` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L108-L113)

```rust
pub(crate) struct ProcessOutput
```

*undocumented.*

| Member | Description |
| --- | --- |
| `status` | — |
| `stdout` | — |
| `stderr` | — |
| `timed_out` | — |

### `MatchResult`

**enum** · `pub(crate)` · [lines 116–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L116-L119)

```rust
pub(crate) enum MatchResult
```

*undocumented.*

| Member | Description |
| --- | --- |
| `Match` | — |
| `Mismatch` | — |

### `verify`

**fn** · `pub` · [lines 135–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L135-L193)

```rust
pub fn verify(options: &VerifyOptions) -> Result<VerifyReport, String>
```

Executes selected fixtures and writes versioned JSON and text reports.

The checksum and every manifest are validated before worker threads start.
Each executable case runs in an isolated temporary directory. Reports are
sorted by identifier, so worker scheduling cannot affect serialized output.

An `xfail` that passes is reported as `ResultKind::UnexpectedPass` and
makes `VerifyReport::success` false; callers must promote it explicitly.

#### Errors

Returns an error for invalid options, checksum or fixture failures, process
setup failures, and report I/O errors. A compiler or expectation mismatch is
represented in the returned report instead.

### `execute_case`

**fn** · `pub(crate)` · [lines 195–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L195-L258)

```rust
pub(crate) fn execute_case(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> CaseReport
```

*undocumented.*

### `platform_matches`

**fn** · `pub(crate)` · [lines 260–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L260-L265)

```rust
pub(crate) fn platform_matches(platforms: &[String]) -> bool
```

*undocumented.*

### `execute_target`

**fn** · `pub(crate)` · [lines 267–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L267-L287)

```rust
pub(crate) fn execute_target(
    case: &Case,
    compiler: &Path,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

### `execute_reader`

**fn** · `pub(crate)` · [lines 289–339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L289-L339)

```rust
pub(crate) fn execute_reader(case: &Case, compiler: &Path, timeout: Duration) -> MatchResult
```

*undocumented.*

### `execute_build_run`

**fn** · `pub(crate)` · [lines 341–457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L341-L457)

```rust
pub(crate) fn execute_build_run(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

### `compare_stream`

**fn** · `pub(crate)` · [lines 459–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L459-L499)

```rust
pub(crate) fn compare_stream(
    case: &Case,
    label: &str,
    text_name: &str,
    binary_name: &str,
    actual: &[u8],
    required: bool,
) -> Result<(), String>
```

*undocumented.*

### `execute_build_error`

**fn** · `pub(crate)` · [lines 501–575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L501-L575)

```rust
pub(crate) fn execute_build_error(
    case: &Case,
    compiler: &Path,
    timeout: Duration,
    ir_optimization: Option<&str>,
    ir_experiment: Option<&str>,
) -> MatchResult
```

*undocumented.*

### `run_process`

**fn** · `pub(crate)` · [lines 577–582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L577-L582)

```rust
pub(crate) fn run_process(
    command: &mut Command,
    timeout: Duration,
) -> Result<ProcessOutput, String>
```

*undocumented.*

### `run_process_with_stdin`

**fn** · `pub(crate)` · [lines 584–660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L584-L660)

```rust
pub(crate) fn run_process_with_stdin(
    command: &mut Command,
    timeout: Duration,
    stdin: Option<&[u8]>,
) -> Result<ProcessOutput, String>
```

*undocumented.*

### `read_pipe`

**fn** · `pub(crate)` · [lines 662–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L662-L666)

```rust
pub(crate) fn read_pipe(mut pipe: impl Read) -> io::Result<Vec<u8>>
```

*undocumented.*

### `output_text`

**fn** · `pub(crate)` · [lines 668–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L668-L670)

```rust
pub(crate) fn output_text(bytes: &[u8]) -> String
```

*undocumented.*

### `normalize_newlines`

**fn** · `pub` · [lines 676–678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L676-L678)

```rust
pub fn normalize_newlines(text: &str) -> String
```

Converts CRLF and lone carriage returns to line feeds.

This is the only platform-dependent normalization applied before textual
fixture comparison.

### `normalize_text`

**fn** · `pub(crate)` · [lines 680–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L680-L684)

```rust
pub(crate) fn normalize_text(text: &str, case: &Case) -> String
```

*undocumented.*

### `error_category`

**fn** · `pub` · [lines 690–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L690-L709)

```rust
pub fn error_category(stderr: &str) -> Option<String>
```

Extracts the stable category used in conformance reports.

Timeout text has precedence, followed by the first ``Edddd`` compiler
diagnostic code. Other non-empty output is classified as `runtime-error`.
