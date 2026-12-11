# `src/compiler/clojure-analyzer/src/binding.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [binding.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs) · **Language:** Rust · **Lines:** 188 · **Functions:** 4 (4 documented)

## Overview

`binding` of dynamic Vars in compiled code.

The supported runtime Vars (`*out*`, `*err*`, `*flush-on-newline*`, `*in*`,
`*command-line-args*`) are rebound through nested `__cljn-with-binding` thunks,
which restore the previous value on normal and exceptional exit.

A form that also binds user-defined globals (issue #283) evaluates every value
first, as the JVM does, then stores each global with `__cljn-set-global!` and
restores it in a `finally`. Natively a global is not thread-bound (the runtime is
single-threaded) and any `def`, `^:dynamic` or not, can be bound.

## At a glance

- **Defines:** 4 method
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (12), [ast.rs](clojure-analyzer-src-ast_rs) (5), [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-diagnostics-src-lib_rs) (4), [analysis.rs](clojure-analyzer-src-analysis_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L25) | method | `crate::analysis::Analyzer::analyze_binding` | Lowers `binding` to nested runtime rebinding calls and zero-arity thunks. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L78) | method | `crate::analysis::Analyzer::analyze_user_binding` | Lowers a `binding` form whose targets include user-defined globals. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L146) | method | `crate::analysis::Analyzer::global_index` | The permanent-root index of the global `def` named by `name`. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L163) | method | `crate::analysis::Analyzer::analyze_set_global` | Lowers the internal `(__cljn-set-global! |

## Items

### `crate::analysis::Analyzer::analyze_binding`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 25–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L25-L71)

```rust
pub(crate) fn analyze_binding(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers `binding` to nested runtime rebinding calls and zero-arity thunks.

The runtime restores each dynamic Var even on exception. Binding values
evaluate in order after the preceding rebind; this differs from the JVM
only when a later value reads a Var already rebound by the same form.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L320))  
**Calls** (10): [`analyze_body`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`dyn_var_id`](clojure-analyzer-src-ast_rs), [`analyze_user_binding`](clojure-analyzer-src-binding_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_user_binding`

**method** · `pub(in ::binding)` · in `impl crate::analysis::Analyzer` · [lines 78–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L78-L143)

```rust
fn analyze_user_binding(
    &mut self,
    binds: &[SForm],
    body: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers a `binding` form whose targets include user-defined globals.

#### Errors

Returns E0100 when a target is neither a runtime Var nor a global `def`.

**Used by** (1): `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L50))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`dyn_var_id`](clojure-analyzer-src-ast_rs), [`global_index`](clojure-analyzer-src-binding_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::global_index`

**method** · `pub(in ::binding)` · in `impl crate::analysis::Analyzer` · [lines 146–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L146-L155)

```rust
fn global_index(&self, name: &Name, span: Span) -> Result<u32, Diagnostic>
```

The permanent-root index of the global `def` named by `name`.

**Used by** (2): `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L117)), `analyze_set_global` in [binding.rs](clojure-analyzer-src-binding_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L180))  
**Calls** (4): [`resolve_top`](clojure-analyzer-src-analysis_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_set_global`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 163–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L163-L186)

```rust
pub(crate) fn analyze_set_global(
    &mut self,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers the internal `(__cljn-set-global! global value)`: store `value` in a
global `def` and yield nil.

#### Errors

Returns E0100 for a malformed call or a target that is not a global `def`.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L367))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`global_index`](clojure-analyzer-src-binding_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
