# `src/compiler/clojure-native-cli/src/macroexpand.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [macroexpand.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs) · **Language:** Rust · **Lines:** 400 · **Functions:** 14 (12 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L52) | const | `MAX_EXPANSION_DEPTH` | Maximum chain of nested expansions of one call before E0131. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L55) | type | `Registry` | Macro tables of every namespace expanded so far, by namespace name. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L66) | fn | `expand_user_macros` | Expands user macros in `forms`, preserving the order of every other form. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L96) | fn | `expand_namespace` | Expands the top-level forms of one namespace in source order. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L132) | enum | `Owner` | Which namespace's interpreter runs a resolved macro. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L138) | type | `Resolved` | A macro resolved from a call head: its owner and simple name. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L141) | struct | `GroupExpander` | Expansion state of one namespace group. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L155) | method | `GroupExpander::run` | Defines macros and expands every other form, in source order. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L179) | method | `GroupExpander::define` | Evaluates one `defmacro` in this namespace's interpreter. |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L201) | method | `GroupExpander::expand` | Replaces macro calls in `form` until no resolvable call remains. |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L234) | method | `GroupExpander::thread` | Threads a core threading-macro call before its steps are expanded, as the JVM expands the outer form first (#379), so a user macro used as a step receives the… |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L246) | method | `GroupExpander::expand_all` | *undocumented* |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L253) | method | `GroupExpander::expand_pairs` | *undocumented* |
| [273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L273) | method | `GroupExpander::resolve` | Resolves the macro named by a call's head, if any. |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L299) | method | `GroupExpander::resolve_own` | Resolves a macro of this namespace, rejecting calls before its definition. |
| [314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L314) | method | `GroupExpander::resolve_foreign` | Resolves a public macro of another, already expanded namespace. |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L337) | method | `GroupExpander::call` | Invokes a resolved macro with `&form`, `&env` and its unevaluated arguments. |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L374) | fn | `expansion_failure` | Builds an E0130 diagnostic, naming helpers the owning interpreter skipped. |
| [390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L390) | fn | `unavailable` | Reports that the macro interpreter could not be prepared. |

## Items

### `MAX_EXPANSION_DEPTH`

**const** · `pub(in ::macroexpand)` · [lines 52–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L52)

```rust
const MAX_EXPANSION_DEPTH: usize
```

Maximum chain of nested expansions of one call before E0131.

### `Registry`

**type** · `pub(in ::macroexpand)` · [lines 55–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L55)

```rust
type Registry = HashMap<String, NamespaceMacros>;
```

Macro tables of every namespace expanded so far, by namespace name.

### `expand_user_macros`

**fn** · `pub(crate)` · [lines 66–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L66-L93)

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

### `expand_namespace`

**fn** · `pub(in ::macroexpand)` · [lines 96–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L96-L129)

```rust
fn expand_namespace(
    namespace: &str,
    forms: Vec<SForm>,
    registry: &mut Registry,
    gensym: &GensymCounter,
) -> Result<Vec<SForm>, Diagnostic>
```

Expands the top-level forms of one namespace in source order.

### `Owner`

**enum** · `pub(in ::macroexpand)` · [lines 132–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L132-L135)

```rust
enum Owner
```

Which namespace's interpreter runs a resolved macro.

| Member | Description |
| --- | --- |
| `Own` | — |
| `Foreign` | — |

### `Resolved`

**type** · `pub(in ::macroexpand)` · [lines 138–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L138)

```rust
type Resolved = Option<(Owner, String)>;
```

A macro resolved from a call head: its owner and simple name.

### `GroupExpander`

**struct** · `pub(in ::macroexpand)` · [lines 141–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L141-L151)

```rust
struct GroupExpander<'r>
```

Expansion state of one namespace group.

| Member | Description |
| --- | --- |
| `namespace` | — |
| `refs` | — |
| `own` | This namespace's macros; `None` when it defines none. |
| `registry` | — |
| `pending` | Macros defined later in this group, so earlier calls are rejected. |
| `threading_locals` | Numbers the locals of threading macros expanded here (#379). |

### `GroupExpander::run`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 155–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L155-L176)

```rust
fn run(&mut self, forms: Vec<SForm>) -> Result<Vec<SForm>, Diagnostic>
```

Defines macros and expands every other form, in source order.

### `GroupExpander::define`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 179–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L179-L198)

```rust
fn define(&mut self, form: &SForm) -> Result<(), Diagnostic>
```

Evaluates one `defmacro` in this namespace's interpreter.

### `GroupExpander::expand`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 201–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L201-L229)

```rust
fn expand(&mut self, form: SForm, depth: usize) -> Result<SForm, Diagnostic>
```

Replaces macro calls in `form` until no resolvable call remains.

### `GroupExpander::thread`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 234–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L234-L244)

```rust
fn thread(&mut self, items: &[SForm], span: clojure_span::Span) -> Option<SForm>
```

Threads a core threading-macro call before its steps are expanded, as the
JVM expands the outer form first (#379), so a user macro used as a step
receives the threaded argument. `None` for any other call.

### `GroupExpander::expand_all`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 246–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L246-L251)

```rust
fn expand_all(&mut self, items: Vec<SForm>, depth: usize) -> Result<Vec<SForm>, Diagnostic>
```

*undocumented.*

### `GroupExpander::expand_pairs`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 253–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L253-L262)

```rust
fn expand_pairs(
    &mut self,
    pairs: Vec<(SForm, SForm)>,
    depth: usize,
) -> Result<Vec<(SForm, SForm)>, Diagnostic>
```

*undocumented.*

### `GroupExpander::resolve`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 273–296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L273-L296)

```rust
fn resolve(&self, items: &[SForm], span: clojure_span::Span) -> Result<Resolved, Diagnostic>
```

Resolves the macro named by a call's head, if any.

An unqualified head tries this namespace, then referred namespaces; a
qualified head tries the namespace its qualifier or alias names.

#### Errors

Returns E0134 for a call to a macro of this namespace defined later and
E0135 for a call to another namespace's private macro.

### `GroupExpander::resolve_own`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 299–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L299-L311)

```rust
fn resolve_own(&self, head: &Name, span: clojure_span::Span) -> Result<Resolved, Diagnostic>
```

Resolves a macro of this namespace, rejecting calls before its definition.

### `GroupExpander::resolve_foreign`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 314–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L314-L334)

```rust
fn resolve_foreign(
    &self,
    target: &str,
    name: &str,
    span: clojure_span::Span,
) -> Result<Resolved, Diagnostic>
```

Resolves a public macro of another, already expanded namespace.

### `GroupExpander::call`

**method** · `pub(in ::macroexpand)` · in `impl GroupExpander` · [lines 337–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L337-L370)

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

### `expansion_failure`

**fn** · `pub(in ::macroexpand)` · [lines 374–387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L374-L387)

```rust
fn expansion_failure(
    at: &SForm,
    name: &str,
    message: &str,
    macros: &NamespaceMacros,
) -> Diagnostic
```

Builds an E0130 diagnostic, naming helpers the owning interpreter skipped.

### `unavailable`

**fn** · `pub(in ::macroexpand)` · [lines 390–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L390-L395)

```rust
fn unavailable(message: String) -> Diagnostic
```

Reports that the macro interpreter could not be prepared.
