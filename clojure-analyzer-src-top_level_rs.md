# `src/compiler/clojure-analyzer/src/top_level.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [top_level.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs) · **Language:** Rust · **Lines:** 753 · **Functions:** 19 (18 documented)

## Overview

Top-level form recognition: `def`, `defn`, `defrecord`, `defprotocol`,
`extend-type`, `defmulti`, and `defmethod`, plus the `analyze`/
`analyze_expanded` entry points that drive per-form analysis.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L24) | fn | `analyze` | Expands and analyzes top-level forms into a compilable program. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L30) | struct | `AnalyzeOptions` | Build options that change how the analyzer lowers source forms. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L42) | fn | `analyze_with` | `analyze` with explicit build `options`. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L48) | fn | `analyze_expanded` | *undocumented* |
| [346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L346) | type | `MethodDecl` | *undocumented* |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L349) | type | `MethodImpls` | The implementations of one `extend-type`: each method name with its arities. |
| [352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L352) | type | `ProtocolMethods` | A `defprotocol` name with each method's name and signature arities. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L355) | fn | `match_defn` | Recognizes single- and multi-arity `defn` and returns its declarations. |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L397) | fn | `mangle` | Mangles a namespace-qualified top-level name into a unique linker symbol, e.g. |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L402) | fn | `form_ns` | The namespace name declared by a `(ns name ...)` form, if this form is one. |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L420) | fn | `form_aliases` | The `alias -> target-namespace` pairs from a `(ns ... |
| [471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L471) | fn | `keyword_text` | Full keyword text including any namespace, e.g. |
| [480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L480) | fn | `match_def` | Recognizes `(def name value)` (top-level data). |
| [507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L507) | fn | `match_defrecord` | Recognizes `(defrecord Name [fields...])`. |
| [530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L530) | fn | `match_defprotocol` | Extracts a protocol name and `(method, arity)` declarations. |
| [557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L557) | fn | `protocol_signature` | A `defprotocol` method `(name `params`... |
| [581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L581) | fn | `match_extend_type` | Extracts an `extend-type` target and its method implementations. |
| [619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L619) | fn | `match_defmulti` | Extracts a multimethod name and dispatch-function form, skipping an optional docstring and attribute map. |
| [646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L646) | fn | `match_defmethod` | Extracts a method name, dispatch value, parameters, and body from `defmethod`. |
| [672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L672) | fn | `core_capability_mid` | Maps core capability names to reserved negative method IDs. |
| [688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L688) | fn | `key_for` | Builds the runtime dispatch key for a declared type name: a record (short or fully qualified name), a built-in type (`type_names::dispatch_code`) or a host-obj… |
| [699](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L699) | fn | `parse_methods` | Parses either ``params` body...` or multi-arity method lists. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L724) | fn | `parse_params` | Splits a parameter vector into fixed names and an optional rest name. |

## Items

### `analyze`

**fn** · `pub` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L24-L26)

```rust
pub fn analyze(forms: &[SForm]) -> Result<Program, Diagnostics>
```

Expands and analyzes top-level forms into a compilable program.

Analysis is deterministic for a fixed form sequence. It collects top-level
signatures before analyzing bodies, allowing forward references between
functions.

#### Errors

Returns all diagnostics collected while analyzing independent top-level
forms. No partial `Program` is returned when any error is present.

### `AnalyzeOptions`

**struct** · `pub` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L30-L35)

```rust
pub struct AnalyzeOptions
```

Build options that change how the analyzer lowers source forms.

| Member | Description |
| --- | --- |
| `jvm_interop` | `build --jvm-interop` (ADR-0024, #459). |

### `analyze_with`

**fn** · `pub` · [lines 42–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L42-L46)

```rust
pub fn analyze_with(forms: &[SForm], options: &AnalyzeOptions) -> Result<Program, Diagnostics>
```

`analyze` with explicit build `options`.

#### Errors

As `analyze`.

### `analyze_expanded`

**fn** · `pub(crate)` · [lines 48–344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L48-L344)

```rust
pub(crate) fn analyze_expanded(
    forms: &[SForm],
    options: &AnalyzeOptions,
) -> Result<Program, Diagnostics>
```

*undocumented.*

### `MethodDecl`

**type** · `pub(crate)` · [lines 346–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L346)

```rust
pub(crate) type MethodDecl = (Vec<String>, Option<String>, Vec<SForm>);
```

*undocumented.*

### `MethodImpls`

**type** · `pub(crate)` · [lines 349–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L349)

```rust
pub(crate) type MethodImpls = Vec<(String, Vec<MethodDecl>)>;
```

The implementations of one `extend-type`: each method name with its arities.

### `ProtocolMethods`

**type** · `pub(crate)` · [lines 352–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L352)

```rust
pub(crate) type ProtocolMethods = (String, Vec<(String, Vec<usize>)>);
```

A `defprotocol` name with each method's name and signature arities.

### `match_defn`

**fn** · `pub(crate)` · [lines 355–390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L355-L390)

```rust
pub(crate) fn match_defn(f: &SForm) -> Option<(String, Vec<MethodDecl>)>
```

Recognizes single- and multi-arity `defn` and returns its declarations.

### `mangle`

**fn** · `pub(crate)` · [lines 397–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L397-L399)

```rust
pub(crate) fn mangle(ns: &str, name: &str) -> String
```

Mangles a namespace-qualified top-level name into a unique linker symbol, e.g.
`cljn.http.request` + `valid?` -> `cljn_http_request__valid?` (ADR-0013). Dots
become underscores; the `__` separator keeps names from distinct namespaces
disjoint. `def`/`defn` names are namespaced; protocol/multimethod/record names
stay global (project-wide unique) in the current P1 subset.

### `form_ns`

**fn** · `pub(crate)` · [lines 402–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L402-L416)

```rust
pub(crate) fn form_ns(f: &SForm) -> Option<String>
```

The namespace name declared by a `(ns name ...)` form, if this form is one.

### `form_aliases`

**fn** · `pub(crate)` · [lines 420–466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L420-L466)

```rust
pub(crate) fn form_aliases(f: &SForm) -> Vec<(String, String)>
```

The `alias -> target-namespace` pairs from a `(ns ... (:require [t :as a]))`
form. Bare `(:require t)` specs contribute `t -> t` so `t/name` also resolves.

### `keyword_text`

**fn** · `pub(crate)` · [lines 471–476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L471-L476)

```rust
pub(crate) fn keyword_text(n: &clojure_syntax::Name) -> String
```

Full keyword text including any namespace, e.g. `cljn.error/domain`. The
runtime stores keywords as interned strings, so a namespaced keyword is simply
one whose name contains a slash.

### `match_def`

**fn** · `pub(crate)` · [lines 480–501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L480-L501)

```rust
pub(crate) fn match_def(f: &SForm) -> Option<(String, SForm)>
```

Recognizes `(def name value)` (top-level data). Returns the name and the
initializer form. A docstring between name and value is ignored.

### `match_defrecord`

**fn** · `pub(crate)` · [lines 507–527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L507-L527)

```rust
pub(crate) fn match_defrecord(f: &SForm) -> Option<(String, Vec<String>)>
```

Recognizes `(defrecord Name [fields...])`.

Inline protocol implementations are not accepted approximately; remaining
forms are left for the analyzer to diagnose.

### `match_defprotocol`

**fn** · `pub(crate)` · [lines 530–552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L530-L552)

```rust
pub(crate) fn match_defprotocol(f: &SForm) -> Option<ProtocolMethods>
```

Extracts a protocol name and `(method, arity)` declarations.

### `protocol_signature`

**fn** · `pub(in ::top_level)` · [lines 557–572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L557-L572)

```rust
fn protocol_signature(m: &SForm) -> Option<(String, Vec<usize>)>
```

A `defprotocol` method `(name `params`... "doc"?)` as its name and the
parameter counts of its signatures (several arities, #364), or `None` for
other forms.

### `match_extend_type`

**fn** · `pub(crate)` · [lines 581–615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L581-L615)

```rust
pub(crate) fn match_extend_type(f: &SForm) -> Option<(String, MethodImpls)>
```

Extracts an `extend-type` target and its method implementations.

Interleaved protocol names are ignored because current dispatch identity is
the method name. A method has one arity `(m `params` body...)` or several
`(m (`params` body...) ...)`; repeated entries for the same method, as inline
record methods write them, join into one multi-arity implementation (#364).
Rest parameters are rejected, as protocols do not allow them.

### `match_defmulti`

**fn** · `pub(crate)` · [lines 619–643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L619-L643)

```rust
pub(crate) fn match_defmulti(f: &SForm) -> Option<(String, SForm)>
```

Extracts a multimethod name and dispatch-function form, skipping an optional
docstring and attribute map.

### `match_defmethod`

**fn** · `pub(crate)` · [lines 646–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L646-L666)

```rust
pub(crate) fn match_defmethod(f: &SForm) -> Option<(String, SForm, Vec<String>, Vec<SForm>)>
```

Extracts a method name, dispatch value, parameters, and body from `defmethod`.

### `core_capability_mid`

**fn** · `pub(crate)` · [lines 672–679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L672-L679)

```rust
pub(crate) fn core_capability_mid(mname: &str) -> Option<i64>
```

Maps core capability names to reserved negative method IDs.

ABI: values must match `CORE_ASSOC_ONE`, `CORE_NTH`, and `CORE_NTH_OR` in the
C runtime. These IDs are deliberately separate from program protocol IDs.

### `key_for`

**fn** · `pub(crate)` · [lines 688–696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L688-L696)

```rust
pub(crate) fn key_for(typename: &str, records: &std::collections::HashSet<String>) -> Option<Ast>
```

Builds the runtime dispatch key for a declared type name: a record (short or
fully qualified name), a built-in type (`type_names::dispatch_code`) or a
host-object class (`type_names::host_object_key`).

ABI: record types use keywords, built-in types use fixnums and host-object
classes their class name symbol, matching `cljn_type_key` in
`runtime/60_records_and_dispatch.c`.

### `parse_methods`

**fn** · `pub(crate)` · [lines 699–718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L699-L718)

```rust
pub(crate) fn parse_methods(forms: &[SForm]) -> Option<Vec<MethodDecl>>
```

Parses either ``params` body...` or multi-arity method lists.

### `parse_params`

**fn** · `pub(crate)` · [lines 724–748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L724-L748)

```rust
pub(crate) fn parse_params(f: &SForm) -> Option<(Vec<String>, Option<String>)>
```

Splits a parameter vector into fixed names and an optional rest name.

Returns `None` unless the vector is `[name* (& name)?]` with simple names, so
a form after the rest name is rejected instead of silently ignored.
