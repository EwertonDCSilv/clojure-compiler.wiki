# `src/compiler/clojure-native-cli/src/main.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [main.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs) · **Language:** Rust · **Lines:** 466 · **Functions:** 10 (2 documented)

## Overview

`clojure-native` command-line frontend.

`read` emits a deterministic form dump; `eval` and `run` execute through the
bootstrap interpreter; and `build` reads the compiled core and user source
as one program, analyzes it, emits a Cranelift object, and links it with the
embedded C runtime. Temporary object and runtime-source files are removed
after the host C compiler exits. User-facing diagnostics remain Portuguese.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L21) | const | `CORE_COMPILED` | Compilable `clojure.core` subset prepended to every native build. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L23) | fn | `main` | *undocumented* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L42) | fn | `print_usage` | *undocumented* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L67) | fn | `read_file` | *undocumented* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L74) | fn | `cmd_read` | *undocumented* |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L103) | fn | `cmd_eval` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L132) | fn | `cmd_run` | *undocumented* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L167) | fn | `default_output` | The executable name `build` writes without `-o`: the stem of `path`, or `a`. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L182) | fn | `core_forms` | Stage 0 prepends the compiled bootstrap core, so its functions are available without user declarations (ADR-0005); the forms that embed the declared resource r… |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L193) | fn | `cmd_build` | *undocumented* |
| [456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L456) | fn | `report` | *undocumented* |

## Items

### `CORE_COMPILED`

**const** · `pub(crate)` · [lines 21–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L21)

```rust
const CORE_COMPILED: &str
```

Compilable `clojure.core` subset prepended to every native build.

### `main`

**fn** · `pub(crate)` · [lines 23–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L23-L40)

```rust
fn main() -> ExitCode
```

*undocumented.*

### `print_usage`

**fn** · `pub(crate)` · [lines 42–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L42-L65)

```rust
fn print_usage()
```

*undocumented.*

### `read_file`

**fn** · `pub(crate)` · [lines 67–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L67-L72)

```rust
fn read_file(path: &str) -> Result<String, ExitCode>
```

*undocumented.*

### `cmd_read`

**fn** · `pub(crate)` · [lines 74–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L74-L101)

```rust
fn cmd_read(args: &[String]) -> ExitCode
```

*undocumented.*

### `cmd_eval`

**fn** · `pub(crate)` · [lines 103–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L103-L130)

```rust
fn cmd_eval(args: &[String]) -> ExitCode
```

*undocumented.*

### `cmd_run`

**fn** · `pub(crate)` · [lines 132–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L132-L164)

```rust
fn cmd_run(args: &[String]) -> ExitCode
```

*undocumented.*

### `default_output`

**fn** · `pub(crate)` · [lines 167–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L167-L172)

```rust
fn default_output(path: &str) -> String
```

The executable name `build` writes without `-o`: the stem of `path`, or `a`.

### `core_forms`

**fn** · `pub(crate)` · [lines 182–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L182-L191)

```rust
fn core_forms(
    sm: &mut SourceMap,
    resource_roots: &[std::path::PathBuf],
) -> Result<Vec<clojure_syntax::SForm>, String>
```

Stage 0 prepends the compiled bootstrap core, so its functions are available
without user declarations (ADR-0005); the forms that embed the declared
resource roots follow it, ahead of every dependency (#409).

#### Errors

The rendered message of an internal core reader error or of a resource
root that cannot be embedded.

### `cmd_build`

**fn** · `pub(crate)` · [lines 193–454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L193-L454)

```rust
fn cmd_build(args: &[String]) -> ExitCode
```

*undocumented.*

### `report`

**fn** · `pub(crate)` · [lines 456–461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L456-L461)

```rust
fn report(e: &clojure_interp::EvalError)
```

*undocumented.*
