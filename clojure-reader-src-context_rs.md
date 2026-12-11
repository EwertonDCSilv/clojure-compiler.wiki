# `src/compiler/clojure-reader/src/context.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs) · **Language:** Rust · **Lines:** 208 · **Functions:** 13 (13 documented)

## Overview

Immutable name-resolution snapshots for context-sensitive reader features.

Callers supply namespace, alias, Var and symbolic class bindings explicitly,
optionally selecting a pinned core identity profile.
Lookups never evaluate source, load classes, inspect the analyzer or consult
global state. Auto-keywords consume this contract through contextual/source
reading; ordinary `crate::read_all` remains structural.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L20) | struct | `Resolver` | Owned resolution environment corresponding to `LispReader.Resolver` lookups. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L30) | method | `Resolver::new` | Creates an empty snapshot in `namespace`, with no implicit core bindings. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L45) | method | `Resolver::with_clojure_core` | Adds pinned Clojure 1.12.5 core Var and default class identities. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L70) | method | `Resolver::fresh_namespace` | Seeds a new namespace with the selected profile, excluding local bindings. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L80) | method | `Resolver::with_alias` | Returns a snapshot with `alias` mapped to `namespace`, replacing that key. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L86) | method | `Resolver::with_var` | Returns a snapshot mapping a source symbol to its supplied Var identity. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L92) | method | `Resolver::without_var` | Removes one local Var identity for a literal core exclusion or rename. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L100) | method | `Resolver::with_class` | Returns a snapshot mapping a source symbol to a symbolic class identity. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L106) | method | `Resolver::current_namespace` | Returns the explicitly supplied current namespace. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L111) | method | `Resolver::resolve_alias` | Looks up an alias exactly; an unknown alias returns `None`. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L116) | method | `Resolver::resolve_var` | Looks up a Var identity exactly, without namespace or alias inference. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L121) | method | `Resolver::resolve_class` | Looks up a symbolic class identity exactly, without JVM reflection. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L131) | enum | `ReaderContext` | Explicit choice between structural reading and a borrowed resolution snapshot. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L149) | method | `ReaderContext::resolve_namespace` | Returns the current namespace or strictly resolves a required alias. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L189) | method | `ReaderContext::resolve_symbol` | Resolves an ordinary symbol identity, or preserves it in structural mode. |

## Items

### `Resolver`

**struct** · `pub` · [lines 20–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L20-L26)

```rust
pub struct Resolver
```

Owned resolution environment corresponding to `LispReader.Resolver` lookups.

Values represent identities, not live Vars or JVM classes. Consuming builders
create a new snapshot; an existing borrowed snapshot cannot change. Names must
use the reader's canonical namespace/name split; bindings are caller-validated.

| Member | Description |
| --- | --- |
| `namespace` | — |
| `aliases` | — |
| `vars` | — |
| `classes` | — |
| `core_profile` | — |

### `Resolver::new`

**method** · `pub` · in `impl Resolver` · [lines 30–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L30-L38)

```rust
pub fn new(namespace: impl Into<String>) -> Self
```

Creates an empty snapshot in `namespace`, with no implicit core bindings.

### `Resolver::with_clojure_core`

**method** · `pub` · in `impl Resolver` · [lines 45–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L45-L67)

```rust
pub fn with_clojure_core(mut self) -> Self
```

Adds pinned Clojure 1.12.5 core Var and default class identities.

Existing explicit bindings win. This opt-in profile performs no JVM calls,
class loading or runtime feature installation. Source-file reading carries
the profile, but not namespace-local bindings, into newly declared namespaces.

### `Resolver::fresh_namespace`

**method** · `pub(crate)` · in `impl Resolver` · [lines 70–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L70-L77)

```rust
pub(super) fn fresh_namespace(&self, namespace: &str) -> Self
```

Seeds a new namespace with the selected profile, excluding local bindings.

### `Resolver::with_alias`

**method** · `pub` · in `impl Resolver` · [lines 80–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L80-L83)

```rust
pub fn with_alias(mut self, alias: impl Into<String>, namespace: impl Into<String>) -> Self
```

Returns a snapshot with `alias` mapped to `namespace`, replacing that key.

### `Resolver::with_var`

**method** · `pub` · in `impl Resolver` · [lines 86–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L86-L89)

```rust
pub fn with_var(mut self, symbol: Name, identity: Name) -> Self
```

Returns a snapshot mapping a source symbol to its supplied Var identity.

### `Resolver::without_var`

**method** · `pub(crate)` · in `impl Resolver` · [lines 92–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L92-L95)

```rust
pub(super) fn without_var(mut self, symbol: &Name) -> Self
```

Removes one local Var identity for a literal core exclusion or rename.

### `Resolver::with_class`

**method** · `pub` · in `impl Resolver` · [lines 100–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L100-L103)

```rust
pub fn with_class(mut self, symbol: Name, identity: Name) -> Self
```

Returns a snapshot mapping a source symbol to a symbolic class identity.

This neither checks class existence nor loads or instantiates a class.

### `Resolver::current_namespace`

**method** · `pub` · in `impl Resolver` · [lines 106–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L106-L108)

```rust
pub fn current_namespace(&self) -> &str
```

Returns the explicitly supplied current namespace.

### `Resolver::resolve_alias`

**method** · `pub` · in `impl Resolver` · [lines 111–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L111-L113)

```rust
pub fn resolve_alias(&self, alias: &str) -> Option<&str>
```

Looks up an alias exactly; an unknown alias returns `None`.

### `Resolver::resolve_var`

**method** · `pub` · in `impl Resolver` · [lines 116–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L116-L118)

```rust
pub fn resolve_var(&self, symbol: &Name) -> Option<&Name>
```

Looks up a Var identity exactly, without namespace or alias inference.

### `Resolver::resolve_class`

**method** · `pub` · in `impl Resolver` · [lines 121–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L121-L123)

```rust
pub fn resolve_class(&self, symbol: &Name) -> Option<&Name>
```

Looks up a symbolic class identity exactly, without JVM reflection.

### `ReaderContext`

**enum** · `pub` · [lines 131–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L131-L137)

```rust
pub enum ReaderContext<'a>
```

Explicit choice between structural reading and a borrowed resolution snapshot.

Auto-keywords (#10) and syntax quote (#11) consume this context. Namespaced maps
(#20) and metadata class resolution (#24) remain planned consumers.

| Member | Description |
| --- | --- |
| `Structural` | Preserve names as supplied; operations requiring a namespace diagnose it. |
| `Resolved` | Resolve only from this snapshot; no implicit fallback environment exists. |

### `ReaderContext::resolve_namespace`

**method** · `pub` · in `impl ReaderContext` · [lines 149–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L149-L167)

```rust
pub fn resolve_namespace(&self, alias: Option<&str>, span: Span) -> Result<&str, Diagnostic>
```

Returns the current namespace or strictly resolves a required alias.

`None` requests the current namespace. `Some(alias)` requires an existing
alias, unlike an ordinary qualified symbol whose namespace may be literal.

#### Errors

Returns E0023 in structural mode or E0024 for an unknown alias. The supplied
source-byte `span` is attached unchanged to either diagnostic.

### `ReaderContext::resolve_symbol`

**method** · `pub` · in `impl ReaderContext` · [lines 189–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/context.rs#L189-L206)

```rust
pub fn resolve_symbol(&self, symbol: &Name) -> Name
```

Resolves an ordinary symbol identity, or preserves it in structural mode.

Class mappings take precedence. Qualified symbols expand known aliases and
otherwise preserve their literal namespace. Unqualified symbols use a Var
mapping, then the current namespace. Special forms, gensyms, constructor and
member syntax remain the responsibility of the consuming reader feature.

#### Examples

```rust
use clojure_reader::{ReaderContext, Resolver};
use clojure_syntax::Name;

let resolver = Resolver::new("app").with_alias("s", "clojure.string");
let context = ReaderContext::Resolved(&resolver);
assert_eq!(context.resolve_symbol(&Name::qualified("s", "join")),
           Name::qualified("clojure.string", "join"));
assert_eq!(ReaderContext::Structural.resolve_symbol(&Name::simple("x")),
           Name::simple("x"));
```
