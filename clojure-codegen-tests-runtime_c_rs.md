# `src/compiler/clojure-codegen/tests/runtime_c.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests](clojure-codegen-tests) · **Source:** [runtime_c.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs) · **Language:** Rust · **Lines:** 211 · **Functions:** 7 (0 documented)

## Overview

Compiles and executes the native runtime's C harnesses.

Keeping these harnesses under `cargo test` makes the workspace gate validate
the same amalgamated runtime linked into generated native executables.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L20) | fn | `drop` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L25) | fn | `manifest_dir` | *undocumented* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L29) | fn | `c_compiler` | *undocumented* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L33) | fn | `temporary_directory` | *undocumented* |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L41) | fn | `compile` | *undocumented* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L85) | fn | `run` | *undocumented* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L97) | fn | `assert_success` | *undocumented* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L114) | test | `runtime_internal_unit_suite` | *test; its name states the checked behavior* |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L129) | test | `runtime_http_parser_serializer_fuzz_suite` | *test; its name states the checked behavior* |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L147) | test | `runtime_regex_engine_suite` | *test; its name states the checked behavior* |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L164) | test | `runtime_public_abi_integration_suite` | *test; its name states the checked behavior* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L181) | test | `runtime_error_contracts_are_observable_at_process_boundary` | *test; its name states the checked behavior* |

## Items

### `drop`

**fn** · `private` · [lines 20–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L20-L22)

```rust
fn drop(&mut self)
```

*undocumented.*

### `manifest_dir`

**fn** · `private` · [lines 25–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L25-L27)

```rust
fn manifest_dir() -> PathBuf
```

*undocumented.*

### `c_compiler`

**fn** · `private` · [lines 29–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L29-L31)

```rust
fn c_compiler() -> OsString
```

*undocumented.*

### `temporary_directory`

**fn** · `private` · [lines 33–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L33-L39)

```rust
fn temporary_directory(suite: &str) -> PathBuf
```

*undocumented.*

### `compile`

**fn** · `private` · [lines 41–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L41-L83)

```rust
fn compile(suite: &str, sources: &[&Path]) -> TestBinary
```

*undocumented.*

### `run`

**fn** · `private` · [lines 85–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L85-L95)

```rust
fn run(executable: &Path, args: &[&str], environment: &[(&str, &str)]) -> Output
```

*undocumented.*

### `assert_success`

**fn** · `private` · [lines 97–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L97-L111)

```rust
fn assert_success(output: &Output, expected_stdout: &str)
```

*undocumented.*

### `runtime_internal_unit_suite`

**test** · `private` · [lines 114–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L114-L126)

```rust
fn runtime_internal_unit_suite()
```

*test; its name states the checked behavior.*

### `runtime_http_parser_serializer_fuzz_suite`

**test** · `private` · [lines 129–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L129-L144)

```rust
fn runtime_http_parser_serializer_fuzz_suite()
```

*test; its name states the checked behavior.*

### `runtime_regex_engine_suite`

**test** · `private` · [lines 147–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L147-L161)

```rust
fn runtime_regex_engine_suite()
```

*test; its name states the checked behavior.*

### `runtime_public_abi_integration_suite`

**test** · `private` · [lines 164–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L164-L178)

```rust
fn runtime_public_abi_integration_suite()
```

*test; its name states the checked behavior.*

### `runtime_error_contracts_are_observable_at_process_boundary`

**test** · `private` · [lines 181–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/runtime_c.rs#L181-L211)

```rust
fn runtime_error_contracts_are_observable_at_process_boundary()
```

*test; its name states the checked behavior.*
