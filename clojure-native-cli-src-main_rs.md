# `src/compiler/clojure-native-cli/src/main.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [main.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs) · **Language:** Rust · **Lines:** 477 · **Functions:** 10 (10 documented)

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
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L21) | const | `CORE_COMPILED` | Compilable `clojure.core` subset prepended to every native build. |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L24) | fn | `main` | Runs the subcommand; no argument or `--help` prints the usage. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L44) | fn | `print_usage` | Prints the Portuguese usage text. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L70) | fn | `read_file` | Reads `path`, reporting a failure on stderr. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L78) | fn | `cmd_read` | `read <file>`: prints each form of the file on its own line. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L109) | fn | `cmd_eval` | `eval <expr>`: evaluates the joined arguments with the interpreter and prints the captured output, then the value. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L139) | fn | `cmd_run` | `run <file> [--main]`: interprets the file, then calls `-main` with `--main`. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L174) | fn | `default_output` | The executable name `build` writes without `-o`: the stem of `path`, or `a`. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L189) | fn | `core_forms` | Stage 0 prepends the compiled bootstrap core, so its functions are available without user declarations (ADR-0005); the forms that embed the declared resource r… |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L203) | fn | `cmd_build` | `build <file>`: parses the flags; reads the compiled core, resources, required namespaces and the entry; expands user macros; analyzes; emits the object; and l… |
| [467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L467) | fn | `report` | Prints an interpreter error with its source range. |

## Items

### `CORE_COMPILED`

**const** · `pub(crate)` · [lines 21–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L21)

```rust
const CORE_COMPILED: &str
```

Compilable `clojure.core` subset prepended to every native build.

**Used by** (1): `core_forms` in [main.rs](clojure-native-cli-src-main_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L193))  

### `main`

**fn** · `pub(crate)` · [lines 24–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L24-L41)

```rust
fn main() -> ExitCode
```

Runs the subcommand; no argument or `--help` prints the usage.

**Calls** (5): [`cmd_build`](clojure-native-cli-src-main_rs), [`cmd_eval`](clojure-native-cli-src-main_rs), [`cmd_read`](clojure-native-cli-src-main_rs), [`cmd_run`](clojure-native-cli-src-main_rs), [`map`](clojure-span-src-lib_rs)  

### `print_usage`

**fn** · `pub(crate)` · [lines 44–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L44-L67)

```rust
fn print_usage()
```

Prints the Portuguese usage text.

### `read_file`

**fn** · `pub(crate)` · [lines 70–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L70-L75)

```rust
fn read_file(path: &str) -> Result<String, ExitCode>
```

Reads `path`, reporting a failure on stderr.

**Used by** (3): `cmd_read` in [main.rs](clojure-native-cli-src-main_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L83)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L144)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L309))  

### `cmd_read`

**fn** · `pub(crate)` · [lines 78–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L78-L105)

```rust
fn cmd_read(args: &[String]) -> ExitCode
```

`read <file>`: prints each form of the file on its own line.

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L27))  
**Calls** (4): [`read_file`](clojure-native-cli-src-main_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs), [`SourceMap`](clojure-span-src-lib_rs)  

### `cmd_eval`

**fn** · `pub(crate)` · [lines 109–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L109-L136)

```rust
fn cmd_eval(args: &[String]) -> ExitCode
```

`eval <expr>`: evaluates the joined arguments with the interpreter and prints
the captured output, then the value.

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L28))  
**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`pr_str`](clojure-value-src-lib_rs)  

### `cmd_run`

**fn** · `pub(crate)` · [lines 139–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L139-L171)

```rust
fn cmd_run(args: &[String]) -> ExitCode
```

`run <file> [--main]`: interprets the file, then calls `-main` with `--main`.

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L29))  
**Calls** (7): [`Interp`](clojure-interp-src-lib_rs), [`call_main`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`take_output`](clojure-interp-src-lib_rs), [`with_core`](clojure-interp-src-lib_rs), [`read_file`](clojure-native-cli-src-main_rs), [`iter`](clojure-value-src-lib_rs)  

### `default_output`

**fn** · `pub(crate)` · [lines 174–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L174-L179)

```rust
fn default_output(path: &str) -> String
```

The executable name `build` writes without `-o`: the stem of `path`, or `a`.

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L313))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `core_forms`

**fn** · `pub(crate)` · [lines 189–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L189-L198)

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

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L323))  
**Calls** (5): [`CORE_COMPILED`](clojure-native-cli-src-main_rs), [`resource_forms`](clojure-native-cli-src-resources_rs), [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `cmd_build`

**fn** · `pub(crate)` · [lines 203–464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L203-L464)

```rust
fn cmd_build(args: &[String]) -> ExitCode
```

`build <file>`: parses the flags; reads the compiled core, resources,
required namespaces and the entry; expands user macros; analyzes; emits the
object; and links it with the C runtime.

**Used by** (1): `main` in [main.rs](clojure-native-cli-src-main_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L34))  
**Calls** (23): [`AnalyzeOptions`](clojure-analyzer-src-top_level_rs), [`analyze_with`](clojure-analyzer-src-top_level_rs), [`compile_object_with_options_and_stats`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`OptimizationLevel`](clojure-codegen-src-options_rs), [`to_json`](clojure-codegen-src-stats_rs), [`runtime`](clojure-native-cli-src-jvm_link_rs), [`take_options`](clojure-native-cli-src-jvm_link_rs), [`expand_user_macros`](clojure-native-cli-src-macroexpand_rs), [`core_forms`](clojure-native-cli-src-main_rs), [`default_output`](clojure-native-cli-src-main_rs), [`read_file`](clojure-native-cli-src-main_rs), [`exit_forms`](clojure-native-cli-src-project_rs), [`implicit_builtin_requires`](clojure-native-cli-src-project_rs), [`load_deps`](clojure-native-cli-src-project_rs), [`parse_requires`](clojure-native-cli-src-project_rs), [`Resolver`](clojure-reader-src-context_rs), [`with_clojure_core`](clojure-reader-src-context_rs) and 3 more  

### `report`

**fn** · `pub(crate)` · [lines 467–472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L467-L472)

```rust
fn report(e: &clojure_interp::EvalError)
```

Prints an interpreter error with its source range.

**Calls** (1): [`EvalError`](clojure-interp-src-lib_rs)
