# `src/compiler/clojure-analyzer/src/reflection.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [reflection.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs) · **Language:** Rust · **Lines:** 173 · **Functions:** 7 (7 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L31) | const | `REFLECTION_FORMS` | The reflection forms, which trigger the synthesized table. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L34) | fn | `uses_reflection` | Whether `form` contains a symbol naming a reflection form. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L51) | fn | `table_source` | The Clojure source of the synthesized table functions for `forms`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L75) | fn | `table_forms` | The synthesized top-level forms for `forms`, or none when no form uses reflection. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L84) | fn | `substitute` | Replaces the placeholder symbol `__cljn_arg` in `template` by `arg`. |
| [103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L103) | method | `crate::analysis::Analyzer::analyze_reflection` | Lowers `(resolve s)`, `(requiring-resolve s)` or `(find-ns s)`. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L134) | method | `crate::analysis::Analyzer::analyze_ns_resolve` | Lowers `(ns-resolve ns sym)`: `sym` qualified by `ns` when unqualified, then `clojure.core`, as names referred into a namespace would resolve. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L149) | fn | `substitute_named` | Replaces the placeholder symbol `placeholder` in `template` by `arg`. |

## Items

### `REFLECTION_FORMS`

**const** · `pub(in ::reflection)` · [lines 31–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L31)

```rust
const REFLECTION_FORMS: [&str; 4]
```

The reflection forms, which trigger the synthesized table.

### `uses_reflection`

**fn** · `pub(in ::reflection)` · [lines 34–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L34-L48)

```rust
fn uses_reflection(form: &SForm) -> bool
```

Whether `form` contains a symbol naming a reflection form.

### `table_source`

**fn** · `pub(in ::reflection)` · [lines 51–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L51-L72)

```rust
fn table_source(forms: &[SForm]) -> String
```

The Clojure source of the synthesized table functions for `forms`.

### `table_forms`

**fn** · `pub(crate)` · [lines 75–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L75-L81)

```rust
pub(crate) fn table_forms(forms: &[SForm]) -> Vec<SForm>
```

The synthesized top-level forms for `forms`, or none when no form uses reflection.

### `substitute`

**fn** · `pub(in ::reflection)` · [lines 84–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L84-L95)

```rust
fn substitute(template: SForm, arg: &SForm) -> SForm
```

Replaces the placeholder symbol `__cljn_arg` in `template` by `arg`.

### `crate::analysis::Analyzer::analyze_reflection`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 103–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L103-L124)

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

### `crate::analysis::Analyzer::analyze_ns_resolve`

**method** · `pub(in ::reflection)` · in `impl crate::analysis::Analyzer` · [lines 134–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L134-L145)

```rust
fn analyze_ns_resolve(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `(ns-resolve ns sym)`: `sym` qualified by `ns` when unqualified, then
`clojure.core`, as names referred into a namespace would resolve.

#### Errors

Returns E0100 for a wrong argument count; analysis errors propagate.

### `substitute_named`

**fn** · `pub(in ::reflection)` · [lines 149–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L149-L168)

```rust
fn substitute_named(template: SForm, placeholder: &str, arg: &SForm) -> SForm
```

Replaces the placeholder symbol `placeholder` in `template` by `arg`.
