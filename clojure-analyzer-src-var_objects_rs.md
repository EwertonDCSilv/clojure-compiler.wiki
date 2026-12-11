# `src/compiler/clojure-analyzer/src/var_objects.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [var_objects.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs) · **Language:** Rust · **Lines:** 158 · **Functions:** 6 (6 documented)

## Overview

The `var` special form (`#'x`) in compiled code (issue #366).

Native programs have no runtime Var objects behind their top-level names, so
`(var x)` builds one on demand: it resolves `x` at build time to the
namespace-qualified name of a top-level `def`/`defn`, as the JVM's compiler
does, and lowers to

```clojure
(clojure.core/__cljn-var (quote ns/x) (fn* [] ns/x) setter)
```

The compiled-core `__cljn-var` interns one `clojure.lang.Var` host object per
qualified name, so `#'x` is identical each time; `deref` calls the getter,
which reads the current value, including a `binding` of a dynamic Var. The
getter names `x` qualified, so a local that shadows `x` does not capture it.
For a global `def` the setter is `(fn* `v` (__cljn-set-global! ns/x v))`,
which `with-bindings` uses (#380); a `defn` has no setter (nil), so it cannot
be rebound, as a non-dynamic Var on the JVM. Locals and names that are not
top-level definitions, such as primitives, cannot be named by `var`.

`expand` rewrites the `with-bindings` macro to a call of the compiled-core
`with-bindings*` with a thunk of its body, as Clojure defines it.

## At a glance

- **Defines:** 3 fn, 3 method
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (14), [lib.rs](clojure-span-src-lib_rs) (8), [top_level.rs](clojure-analyzer-src-top_level_rs) (2), [ast.rs](clojure-analyzer-src-ast_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L34) | fn | `setter_form` | `(fn* `v` (__cljn-set-global! |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L51) | fn | `expand` | Expands `(with-bindings bindings body...)` to `(clojure.core/with-bindings* bindings (fn* [] body...))`, or returns `None` for another name or a call without t… |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L71) | fn | `var_form` | The form that interns and returns the Var of `qualified`, with `setter` (a setter function form, or nil) for its value. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L93) | method | `crate::analysis::Analyzer::defines` | Whether namespace `ns` defines the top-level name `name`. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L101) | method | `crate::analysis::Analyzer::var_namespace` | The namespace whose top-level definition `name` names from the current namespace: through its alias or full namespace when qualified, else the current namespac… |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L132) | method | `crate::analysis::Analyzer::analyze_var` | Lowers `(var x)` to the interned Var of the top-level definition `x`. |

## Items

### `setter_form`

**fn** · `pub(in ::var_objects)` · [lines 34–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L34-L46)

```rust
fn setter_form(qualified: &Name, span: Span) -> SForm
```

`(fn* `v` (__cljn-set-global! qualified v))`: stores `v` in global `def`
`qualified`.

**Used by** (1): `analyze_var` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L147))  
**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L31))  

### `expand`

**fn** · `pub(crate)` · [lines 51–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L51-L67)

```rust
pub(crate) fn expand(name: &str, args: &[SForm], span: Span) -> Option<SForm>
```

Expands `(with-bindings bindings body...)` to
`(clojure.core/with-bindings* bindings (fn* [] body...))`, or returns `None`
for another name or a call without the bindings map.

**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `var_form`

**fn** · `pub(in ::var_objects)` · [lines 71–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L71-L89)

```rust
fn var_form(qualified: Name, setter: SForm, span: Span) -> SForm
```

The form that interns and returns the Var of `qualified`, with `setter` (a
setter function form, or nil) for its value.

**Used by** (1): `analyze_var` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L151))  
**Calls** (6): [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L31))  

### `crate::analysis::Analyzer::defines`

**method** · `pub(in ::var_objects)` · in `impl crate::analysis::Analyzer` · [lines 93–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L93-L96)

```rust
fn defines(&self, ns: &str, name: &str) -> bool
```

Whether namespace `ns` defines the top-level name `name`.

**Used by** (1): `var_namespace` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L109))  
**Calls** (1): [`mangle`](clojure-analyzer-src-top_level_rs)  

### `crate::analysis::Analyzer::var_namespace`

**method** · `pub(in ::var_objects)` · in `impl crate::analysis::Analyzer` · [lines 101–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L101-L125)

```rust
fn var_namespace(&self, name: &Name) -> Option<String>
```

The namespace whose top-level definition `name` names from the current
namespace: through its alias or full namespace when qualified, else the
current namespace, a referred namespace, then `clojure.core`.

**Used by** (1): `analyze_var` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L139))  
**Calls** (2): [`defines`](clojure-analyzer-src-var_objects_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `crate::analysis::Analyzer::analyze_var`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 132–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L132-L152)

```rust
pub(crate) fn analyze_var(&mut self, args: &[SForm], span: Span) -> Result<Ast, Diagnostic>
```

Lowers `(var x)` to the interned Var of the top-level definition `x`.

#### Errors

E0100 unless the operand is one symbol naming a top-level `def`/`defn`.

**Used by** (1): `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L388))  
**Calls** (12): [`Ast`](clojure-analyzer-src-ast_rs), [`mangle`](clojure-analyzer-src-top_level_rs), [`setter_form`](clojure-analyzer-src-var_objects_rs), [`var_form`](clojure-analyzer-src-var_objects_rs), [`var_namespace`](clojure-analyzer-src-var_objects_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
