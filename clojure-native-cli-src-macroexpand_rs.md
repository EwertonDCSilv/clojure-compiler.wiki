# `src/compiler/clojure-native-cli/src/macroexpand.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [macroexpand.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs) · **Language:** Rust · **Lines:** 402 · **Functions:** 14 (14 documented)

## Overview

Build-time expansion of user macros (ADR-0004, issues #212 and #213).

This stage runs after dependency loading and before semantic analysis.
Top-level forms are grouped by source file and, within a file, by its `ns`
declarations; a file starts in `user`, matching the reader's default
context. Dependencies arrive before their dependents, so a namespace's
macros are registered before any namespace that requires it is expanded.

A namespace that defines `defmacro` gets its own bootstrap interpreter (see
`namespace`): each macro becomes an interpreted function of `&form`, `&env`
(always `nil`) and its parameters, and the namespace's `def`/`defn`/`defn-`
forms are evaluated in source order so macro bodies can call earlier helpers.
`defmacro` forms are removed from the compiled program. A namespace that
neither defines macros nor requires a namespace that does passes through
untouched, so programs without user macros reach the analyzer unchanged.

Forms are expanded to a fixed point. A list head names a macro when it is:
an unqualified macro of the current namespace; a name referred through
`:refer` or `:use`; or a name qualified by an alias or by the full name of a
namespace that defines it (syntax quote emits the latter). Each macro runs in
the interpreter of the namespace that defined it, so its helpers stay
available. Results are converted back to syntax with the call's span, and
`quote` forms are never traversed. A core threading macro (`->`, `->>`,
`some->`, `some->>`, `cond->`, `cond->>`) is threaded before its steps are
expanded, as the JVM expands the outer form first, so a user macro used as a
step receives the threaded argument (#379). Expansion does not track lexical locals,
so a local that shadows a macro name in operator position is still expanded.

The interpreter has no file, network, environment or process primitives, so
expansion cannot perform I/O. Helpers the interpreter cannot evaluate are
skipped; a macro that needs them fails with E0130 naming them. A macro body
cannot call helper functions of another namespace at expansion time.

## At a glance

- **Defines:** 1 const, 1 enum, 4 fn, 10 method, 1 struct, 2 type
- **Used by:** [main.rs](clojure-native-cli-src-main_rs) (1)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (23), [lib.rs](clojure-syntax-src-lib_rs) (19), [lib.rs](clojure-span-src-lib_rs) (16), [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) (9), [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) (6), [requires.rs](clojure-native-cli-src-macroexpand-requires_rs) (6), [lib.rs](clojure-value-src-lib_rs) (6), [threading.rs](clojure-analyzer-src-threading_rs) (2), [gensym.rs](clojure-interp-src-gensym_rs) (2), [lib.rs](clojure-interp-src-lib_rs) (1), [to_form.rs](clojure-interp-src-to_form_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L52) | const | `MAX_EXPANSION_DEPTH` | Maximum chain of nested expansions of one call before E0131. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L55) | type | `Registry` | Macro tables of every namespace expanded so far, by namespace name. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L66) | fn | `expand_user_macros` | Expands user macros in `forms`, preserving the order of every other form. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L96) | fn | `expand_namespace` | Expands the top-level forms of one namespace in source order. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L132) | enum | `Owner` | Which namespace's interpreter runs a resolved macro. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L138) | type | `Resolved` | A macro resolved from a call head: its owner and simple name. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L141) | struct | `GroupExpander` | Expansion state of one namespace group. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L155) | method | `GroupExpander::run` | Defines macros and expands every other form, in source order. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L179) | method | `GroupExpander::define` | Evaluates one `defmacro` in this namespace's interpreter. |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L201) | method | `GroupExpander::expand` | Replaces macro calls in `form` until no resolvable call remains. |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L234) | method | `GroupExpander::thread` | Threads a core threading-macro call before its steps are expanded, as the JVM expands the outer form first (#379), so a user macro used as a step receives the… |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L247) | method | `GroupExpander::expand_all` | Expands each of `items` at `depth`. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L255) | method | `GroupExpander::expand_pairs` | Expands the keys and values of map entries at `depth`. |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L275) | method | `GroupExpander::resolve` | Resolves the macro named by a call's head, if any. |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L301) | method | `GroupExpander::resolve_own` | Resolves a macro of this namespace, rejecting calls before its definition. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L316) | method | `GroupExpander::resolve_foreign` | Resolves a public macro of another, already expanded namespace. |
| [339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L339) | method | `GroupExpander::call` | Invokes a resolved macro with `&form`, `&env` and its unevaluated arguments. |
| [376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L376) | fn | `expansion_failure` | Builds an E0130 diagnostic, naming helpers the owning interpreter skipped. |
| [392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L392) | fn | `unavailable` | Reports that the macro interpreter could not be prepared. |

## Items

### `MAX_EXPANSION_DEPTH`

**const** · `pub(in ::macroexpand)` · [lines 52–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L52)

```rust
const MAX_EXPANSION_DEPTH: usize
```

Maximum chain of nested expansions of one call before E0131.

**Used by** (1): `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L346))  

### `Registry`

**type** · `pub(in ::macroexpand)` · [lines 55–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L55)

```rust
type Registry = HashMap<String, NamespaceMacros>;
```

Macro tables of every namespace expanded so far, by namespace name.

**Used by** (3): `expand_user_macros` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L67)), `expand_namespace` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L99)), `GroupExpander` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L146))  
**Calls** (1): [`NamespaceMacros`](clojure-native-cli-src-macroexpand-namespace_rs)  

### `expand_user_macros`

**fn** · `pub(crate)` · [lines 66–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L66-L93)

```rust
pub(crate) fn expand_user_macros(forms: Vec<SForm>) -> Result<Vec<SForm>, Diagnostic>
```

Expands user macros in `forms`, preserving the order of every other form.

#### Errors

Returns E0133 for a malformed `defmacro`; E0130 when a macro definition or
call fails in the interpreter; E0131 when expansion does not terminate within
`MAX_EXPANSION_DEPTH`; E0132 when a macro returns a function; E0134 when a
macro is called before its `defmacro`; and E0135 when another namespace calls
a private macro.

**Used by** (1): `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L365))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`GensymCounter`](clojure-interp-src-gensym_rs), [`Registry`](clojure-native-cli-src-macroexpand_rs), [`expand_namespace`](clojure-native-cli-src-macroexpand_rs), [`declared_namespace`](clojure-native-cli-src-macroexpand-definition_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (4): `expanded` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L11)), `defmacro_is_removed_and_calls_expand_with_the_call_span` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L28)), `failures_name_skipped_helpers` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L62)), `each_source_file_starts_in_user_even_after_another_namespace` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L110))  

### `expand_namespace`

**fn** · `pub(in ::macroexpand)` · [lines 96–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L96-L129)

```rust
fn expand_namespace(
    namespace: &str,
    forms: Vec<SForm>,
    registry: &mut Registry,
    gensym: &GensymCounter,
) -> Result<Vec<SForm>, Diagnostic>
```

Expands the top-level forms of one namespace in source order.

**Used by** (1): `expand_user_macros` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L80))  
**Calls** (12): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`GensymCounter`](clojure-interp-src-gensym_rs), [`GroupExpander`](clojure-native-cli-src-macroexpand_rs), [`Registry`](clojure-native-cli-src-macroexpand_rs), [`parse_defmacro`](clojure-native-cli-src-macroexpand-definition_rs), [`NamespaceMacros`](clojure-native-cli-src-macroexpand-namespace_rs), [`Refs`](clojure-native-cli-src-macroexpand-requires_rs), [`from_forms`](clojure-native-cli-src-macroexpand-requires_rs), [`required`](clojure-native-cli-src-macroexpand-requires_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `Owner`

**enum** · `pub(in ::macroexpand)` · [lines 132–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L132-L135)

```rust
enum Owner
```

Which namespace's interpreter runs a resolved macro.

**Used by** (4): `Resolved` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L138)), `resolve_own` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L303)), `resolve_foreign` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L326)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L341))  

| Member | Description |
| --- | --- |
| `Own` | — |
| `Foreign` | — |

### `Resolved`

**type** · `pub(in ::macroexpand)` · [lines 138–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L138)

```rust
type Resolved = Option<(Owner, String)>;
```

A macro resolved from a call head: its owner and simple name.

**Used by** (3): `resolve` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L275)), `resolve_own` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L301)), `resolve_foreign` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L321))  
**Calls** (1): [`Owner`](clojure-native-cli-src-macroexpand_rs)  

### `GroupExpander`

**struct** · `pub(in ::macroexpand)` · [lines 141–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L141-L151)

```rust
struct GroupExpander<'r>
```

Expansion state of one namespace group.

**Used by** (2): `expand_namespace` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L116)), `(top level)` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L153))  
**Calls** (3): [`Registry`](clojure-native-cli-src-macroexpand_rs), [`NamespaceMacros`](clojure-native-cli-src-macroexpand-namespace_rs), [`Refs`](clojure-native-cli-src-macroexpand-requires_rs)  

| Member | Description |
| --- | --- |
| `namespace` | — |
| `refs` | — |
| `own` | This namespace's macros; `None` when it defines none. |
| `registry` | — |
| `pending` | Macros defined later in this group, so earlier calls are rejected. |
| `threading_locals` | Numbers the locals of threading macros expanded here (#379). |

### `GroupExpander::run`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 155–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L155-L176)

```rust
fn run(&mut self, forms: Vec<SForm>) -> Result<Vec<SForm>, Diagnostic>
```

Defines macros and expands every other form, in source order.

**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`definition_name`](clojure-native-cli-src-macroexpand-definition_rs), [`remember`](clojure-native-cli-src-macroexpand-namespace_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `GroupExpander::define`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 179–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L179-L198)

```rust
fn define(&mut self, form: &SForm) -> Result<(), Diagnostic>
```

Evaluates one `defmacro` in this namespace's interpreter.

**Calls** (10): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`expansion_failure`](clojure-native-cli-src-macroexpand_rs), [`unavailable`](clojure-native-cli-src-macroexpand_rs), [`macro_arity`](clojure-native-cli-src-macroexpand-definition_rs), [`parse_defmacro`](clojure-native-cli-src-macroexpand-definition_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `GroupExpander::expand`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 201–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L201-L229)

```rust
fn expand(&mut self, form: SForm, depth: usize) -> Result<SForm, Diagnostic>
```

Replaces macro calls in `form` until no resolvable call remains.

**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`expand_pairs`](clojure-native-cli-src-macroexpand_rs), [`thread`](clojure-native-cli-src-macroexpand_rs), [`head_is_quote`](clojure-native-cli-src-macroexpand-definition_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `GroupExpander::thread`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 234–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L234-L244)

```rust
fn thread(&mut self, items: &[SForm], span: clojure_span::Span) -> Option<SForm>
```

Threads a core threading-macro call before its steps are expanded, as the
JVM expands the outer form first (#379), so a user macro used as a step
receives the threaded argument. `None` for any other call.

**Used by** (1): `expand` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L210))  
**Calls** (6): [`THREADING_MACROS`](clojure-analyzer-src-threading_rs), [`expand_threading`](clojure-analyzer-src-threading_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `GroupExpander::expand_all`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 247–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L247-L252)

```rust
fn expand_all(&mut self, items: Vec<SForm>, depth: usize) -> Result<Vec<SForm>, Diagnostic>
```

Expands each of `items` at `depth`.

**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `GroupExpander::expand_pairs`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 255–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L255-L264)

```rust
fn expand_pairs(
    &mut self,
    pairs: Vec<(SForm, SForm)>,
    depth: usize,
) -> Result<Vec<(SForm, SForm)>, Diagnostic>
```

Expands the keys and values of map entries at `depth`.

**Used by** (1): `expand` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L221))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `GroupExpander::resolve`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 275–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L275-L298)

```rust
fn resolve(&self, items: &[SForm], span: clojure_span::Span) -> Result<Resolved, Diagnostic>
```

Resolves the macro named by a call's head, if any.

An unqualified head tries this namespace, then referred namespaces; a
qualified head tries the namespace its qualifier or alias names.

#### Errors

Returns E0134 for a call to a macro of this namespace defined later and
E0135 for a call to another namespace's private macro.

**Calls** (11): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Resolved`](clojure-native-cli-src-macroexpand_rs), [`resolve_foreign`](clojure-native-cli-src-macroexpand_rs), [`resolve_own`](clojure-native-cli-src-macroexpand_rs), [`alias`](clojure-native-cli-src-macroexpand-requires_rs), [`refer_targets`](clojure-native-cli-src-macroexpand-requires_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `GroupExpander::resolve_own`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 301–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L301-L313)

```rust
fn resolve_own(&self, head: &Name, span: clojure_span::Span) -> Result<Resolved, Diagnostic>
```

Resolves a macro of this namespace, rejecting calls before its definition.

**Used by** (1): `resolve` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L284))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Owner`](clojure-native-cli-src-macroexpand_rs), [`Resolved`](clojure-native-cli-src-macroexpand_rs), [`has`](clojure-native-cli-src-macroexpand-namespace_rs), [`Span`](clojure-span-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `GroupExpander::resolve_foreign`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 316–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L316-L336)

```rust
fn resolve_foreign(
    &self,
    target: &str,
    name: &str,
    span: clojure_span::Span,
) -> Result<Resolved, Diagnostic>
```

Resolves a public macro of another, already expanded namespace.

**Used by** (1): `resolve` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L293))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Owner`](clojure-native-cli-src-macroexpand_rs), [`Resolved`](clojure-native-cli-src-macroexpand_rs), [`has`](clojure-native-cli-src-macroexpand-namespace_rs), [`is_private`](clojure-native-cli-src-macroexpand-namespace_rs), [`Span`](clojure-span-src-lib_rs)  

### `GroupExpander::call`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 339–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L339-L372)

```rust
fn call(
    &mut self,
    owner: &Owner,
    name: &str,
    call: &SForm,
    depth: usize,
) -> Result<SForm, Diagnostic>
```

Invokes a resolved macro with `&form`, `&env` and its unevaluated arguments.

**Calls** (15): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`form_to_value`](clojure-interp-src-lib_rs), [`value_to_form`](clojure-interp-src-to_form_rs), [`MAX_EXPANSION_DEPTH`](clojure-native-cli-src-macroexpand_rs), [`Owner`](clojure-native-cli-src-macroexpand_rs), [`expansion_failure`](clojure-native-cli-src-macroexpand_rs), [`unavailable`](clojure-native-cli-src-macroexpand_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `expansion_failure`

**fn** · `pub(in ::macroexpand)` · [lines 376–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L376-L389)

```rust
fn expansion_failure(
    at: &SForm,
    name: &str,
    message: &str,
    macros: &NamespaceMacros,
) -> Diagnostic
```

Builds an E0130 diagnostic, naming helpers the owning interpreter skipped.

**Used by** (2): `define` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L195)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L364))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_note`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`NamespaceMacros`](clojure-native-cli-src-macroexpand-namespace_rs), [`skipped_note`](clojure-native-cli-src-macroexpand-namespace_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `unavailable`

**fn** · `pub(in ::macroexpand)` · [lines 392–397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L392-L397)

```rust
fn unavailable(message: String) -> Diagnostic
```

Reports that the macro interpreter could not be prepared.

**Used by** (2): `define` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L192)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L361))  
**Calls** (2): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)
