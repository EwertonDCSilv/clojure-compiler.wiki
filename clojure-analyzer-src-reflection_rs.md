# `src/compiler/clojure-analyzer/src/reflection.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [reflection.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs) · **Language:** Rust · **Lines:** 173 · **Functions:** 7 (7 documented)

## Overview

Namespace reflection in compiled code: `resolve`, `requiring-resolve` and
`find-ns` (issues #266 and #281).

Namespaces and vars are fixed at build time. When a program uses one of these
forms, `table_forms` appends two synthesized `clojure.core` functions: a var
table mapping every top-level `def`/`defn` symbol `ns/name` to its current value,
and the set of the program's namespace symbols (plus `user` and
`clojure.core`). The forms then lower to lookups in them:

- `(resolve s)` / `(requiring-resolve s)`: the value of `s` (an unqualified
  symbol resolves in `clojure.core`, as from the JVM's `user` namespace), or nil.
  The value itself is returned, not a Var object, so `((resolve 'f))` works but
  printing differs; nothing is loaded at run time. Core primitives such as
  `inc` are not vars natively and resolve to nil.
- `(find-ns s)`: `s` when it names a program namespace, else nil; namespaces are
  their symbols, as `*ns*` and `ns-name` treat them.

They are special forms, so they cannot be passed as values. Programs that do not
use them get no table.

## At a glance

- **Defines:** 1 const, 5 fn, 2 method
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (1), [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (11), [lib.rs](clojure-span-src-lib_rs) (7), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (3), [top_level.rs](clojure-analyzer-src-top_level_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (3), [ast.rs](clojure-analyzer-src-ast_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L31) | const | `REFLECTION_FORMS` | The reflection forms, which trigger the synthesized table. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L34) | fn | `uses_reflection` | Whether `form` contains a symbol naming a reflection form. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L51) | fn | `table_source` | The Clojure source of the synthesized table functions for `forms`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L75) | fn | `table_forms` | The synthesized top-level forms for `forms`, or none when no form uses reflection. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L84) | fn | `substitute` | Replaces the placeholder symbol `__cljn_arg` in `template` by `arg`. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L103) | method | `crate::analysis::Analyzer::analyze_reflection` | Lowers `(resolve s)`, `(requiring-resolve s)` or `(find-ns s)`. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L134) | method | `crate::analysis::Analyzer::analyze_ns_resolve` | Lowers `(ns-resolve ns sym)`: `sym` qualified by `ns` when unqualified, then `clojure.core`, as names referred into a namespace would resolve. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L149) | fn | `substitute_named` | Replaces the placeholder symbol `placeholder` in `template` by `arg`. |

## Items

### `REFLECTION_FORMS`

**const** · `pub(in ::reflection)` · [lines 31–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L31)

```rust
const REFLECTION_FORMS: [&str; 4]
```

The reflection forms, which trigger the synthesized table.

**Used by** (1): `uses_reflection` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L38))  

### `uses_reflection`

**fn** · `pub(in ::reflection)` · [lines 34–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L34-L48)

```rust
fn uses_reflection(form: &SForm) -> bool
```

Whether `form` contains a symbol naming a reflection form.

**Calls** (4): [`REFLECTION_FORMS`](clojure-analyzer-src-reflection_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `table_source`

**fn** · `pub(in ::reflection)` · [lines 51–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L51-L72)

```rust
fn table_source(forms: &[SForm]) -> String
```

The Clojure source of the synthesized table functions for `forms`.

**Used by** (1): `table_forms` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L80))  
**Calls** (6): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`form_ns`](clojure-analyzer-src-top_level_rs), [`match_def`](clojure-analyzer-src-top_level_rs), [`match_defn`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `the_table_lists_every_namespace_and_top_level_definition` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L16))  

### `table_forms`

**fn** · `pub(crate)` · [lines 75–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L75-L81)

```rust
pub(crate) fn table_forms(forms: &[SForm]) -> Vec<SForm>
```

The synthesized top-level forms for `forms`, or none when no form uses reflection.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L64))  
**Calls** (3): [`table_source`](clojure-analyzer-src-reflection_rs), [`read_all`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `programs_without_reflection_get_no_table` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L11)), `the_table_lists_every_namespace_and_top_level_definition` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L26))  

### `substitute`

**fn** · `pub(in ::reflection)` · [lines 84–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L84-L95)

```rust
fn substitute(template: SForm, arg: &SForm) -> SForm
```

Replaces the placeholder symbol `__cljn_arg` in `template` by `arg`.

**Used by** (2): `analyze_reflection` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L123)), `analyze_ns_resolve` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L144))  
**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `substitute_replaces_only_the_placeholder` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L34))  

### `crate::analysis::Analyzer::analyze_reflection`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 103–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L103-L124)

```rust
pub(crate) fn analyze_reflection(
    &mut self,
    name: &str,
    args: &[SForm],
    span: Span,
) -> Result<Ast, Diagnostic>
```

Lowers `(resolve s)`, `(requiring-resolve s)` or `(find-ns s)`.

#### Errors

Returns E0100 for a wrong argument count; analysis errors propagate.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L390))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`analyze_ns_resolve`](clojure-analyzer-src-reflection_rs), [`substitute`](clojure-analyzer-src-reflection_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_ns_resolve`

**method** · `pub(in ::reflection)` · in `impl crate::analysis::Analyzer` · [lines 134–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L134-L145)

```rust
fn analyze_ns_resolve(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `(ns-resolve ns sym)`: `sym` qualified by `ns` when unqualified, then
`clojure.core`, as names referred into a namespace would resolve.

#### Errors

Returns E0100 for a wrong argument count; analysis errors propagate.

**Used by** (1): `analyze_reflection` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L110))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`substitute`](clojure-analyzer-src-reflection_rs), [`substitute_named`](clojure-analyzer-src-reflection_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `substitute_named`

**fn** · `pub(in ::reflection)` · [lines 149–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L149-L168)

```rust
fn substitute_named(template: SForm, placeholder: &str, arg: &SForm) -> SForm
```

Replaces the placeholder symbol `placeholder` in `template` by `arg`.

**Used by** (1): `analyze_ns_resolve` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L143))  
**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
