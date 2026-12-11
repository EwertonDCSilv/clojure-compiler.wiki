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

## At a glance

- **Defines:** 1 const, 10 fn
- **Depends on:** [lib.rs](clojure-interp-src-lib_rs) (10), [lib.rs](clojure-span-src-lib_rs) (7), [options.rs](clojure-codegen-src-options_rs) (4), [project.rs](clojure-native-cli-src-project_rs) (4), [context.rs](clojure-reader-src-context_rs) (4), [top_level.rs](clojure-analyzer-src-top_level_rs) (2), [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) (2), [lib.rs](clojure-value-src-lib_rs) (2), [lib.rs](clojure-codegen-src-lib_rs) (1), [stats.rs](clojure-codegen-src-stats_rs) (1), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (1), [resources.rs](clojure-native-cli-src-resources_rs) (1) and 2 more files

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

**Used by** (1): `core_forms` in [main.rs](clojure-native-cli-src-main_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L186))  

### `main`

**fn** · `pub(crate)` · [lines 23–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L23-L40)

```rust
fn main() -> ExitCode
```

*undocumented.*

**Calls** (5): [`cmd_build`](clojure-native-cli-src-main_rs), [`cmd_eval`](clojure-native-cli-src-main_rs), [`cmd_read`](clojure-native-cli-src-main_rs), [`cmd_run`](clojure-native-cli-src-main_rs), [`map`](clojure-span-src-lib_rs)  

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

**Used by** (3): `cmd_read` in [main.rs](clojure-native-cli-src-main_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L79)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L137)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L299))  

### `cmd_read`

**fn** · `pub(crate)` · [lines 74–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L74-L101)

```rust
fn cmd_read(args: &[String]) -> ExitCode
```

*undocumented.*

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L26))  
**Calls** (4): [`read_file`](clojure-native-cli-src-main_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs), [`SourceMap`](clojure-span-src-lib_rs)  

### `cmd_eval`

**fn** · `pub(crate)` · [lines 103–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L103-L130)

```rust
fn cmd_eval(args: &[String]) -> ExitCode
```

*undocumented.*

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L27))  
**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `cmd_run`

**fn** · `pub(crate)` · [lines 132–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L132-L164)

```rust
fn cmd_run(args: &[String]) -> ExitCode
```

*undocumented.*

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L28))  
**Calls** (7): [`Interp`](clojure-interp-src-lib_rs), [`call_main`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`read_file`](clojure-native-cli-src-main_rs), [`iter`](clojure-value-src-lib_rs)  

### `default_output`

**fn** · `pub(crate)` · [lines 167–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L167-L172)

```rust
fn default_output(path: &str) -> String
```

The executable name `build` writes without `-o`: the stem of `path`, or `a`.

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L303))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  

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

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L313))  
**Calls** (5): [`CORE_COMPILED`](clojure-native-cli-src-main_rs), [`resource_forms`](clojure-native-cli-src-resources_rs), [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `cmd_build`

**fn** · `pub(crate)` · [lines 193–454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L193-L454)

```rust
fn cmd_build(args: &[String]) -> ExitCode
```

*undocumented.*

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L33))  
**Calls** (23): [`AnalyzeOptions`](clojure-analyzer-src-top_level_rs), [`analyze_with`](clojure-analyzer-src-top_level_rs), [`compile_object_with_options_and_stats`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs), [`to_json`](clojure-codegen-src-stats_rs), [`runtime`](clojure-native-cli-src-jvm_link_rs), [`take_options`](clojure-native-cli-src-jvm_link_rs), [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`core_forms`](clojure-native-cli-src-main_rs), [`default_output`](clojure-native-cli-src-main_rs), [`read_file`](clojure-native-cli-src-main_rs), [`exit_forms`](clojure-native-cli-src-project_rs), [`implicit_builtin_requires`](clojure-native-cli-src-project_rs), [`load_deps`](clojure-native-cli-src-project_rs), [`parse_requires`](clojure-native-cli-src-project_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs) and 3 more  

### `report`

**fn** · `pub(crate)` · [lines 456–461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L456-L461)

```rust
fn report(e: &clojure_interp::EvalError)
```

*undocumented.*

**Calls** (1): [`EvalError`](clojure-interp-src-lib_rs)
