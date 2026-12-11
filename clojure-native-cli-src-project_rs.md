# `src/compiler/clojure-native-cli/src/project.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [project.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs) · **Language:** Rust · **Lines:** 255 · **Functions:** 6 (6 documented)

## Overview

Offline, deterministic namespace-dependency loading for `build`.

Resolves a source file's `:require` clauses and any qualified reference to a
compiler-owned built-in namespace (ADR-0013 §8) into a topologically ordered
form list, with no Maven, JAR, Git, or network access.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L11) | const | `BUILTIN_MODULES` | Compiler-owned built-in namespaces, embedded and resolved ahead of any local `--source-path` root (ADR-0013 §8). |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L80) | fn | `exit_forms` | The forms appended after the entry namespace for the loaded built-in namespaces that must run work at program exit, with `span` as their span. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L93) | fn | `builtin_source` | Returns the embedded source of a built-in namespace, if any. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L106) | fn | `parse_requires` | Extracts required namespace names from the `ns` form's `:require` and `:use` clauses (`:use` loads its targets too, issue #244). |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L157) | fn | `implicit_builtin_requires` | Collects compiler-owned built-in namespaces referenced through a qualified symbol (for example `cljn.io/exists?`) without an explicit `:require`. |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L193) | fn | `resolve_ns_path` | Resolves a namespace name to a source file within the given roots. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L202) | fn | `load_deps` | Loads `requires` and their transitive dependencies into `out`, in dependency (post-order) order, before any dependent. |

## Items

### `BUILTIN_MODULES`

**const** · `pub(crate)` · [lines 11–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L11-L73)

```rust
pub(crate) const BUILTIN_MODULES: &[(&str, &str)]
```

Compiler-owned built-in namespaces, embedded and resolved ahead of any local
`--source-path` root (ADR-0013 §8). Offline and deterministic.

### `exit_forms`

**fn** · `pub(crate)` · [lines 80–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L80-L90)

```rust
pub(crate) fn exit_forms(
    loaded: &std::collections::HashSet<String>,
    span: clojure_span::Span,
) -> Vec<clojure_syntax::SForm>
```

The forms appended after the entry namespace for the loaded built-in
namespaces that must run work at program exit, with `span` as their span.

`clojure.core.async` runs its dispatch queue to empty (ADR-0023), so callbacks
and `go` blocks accepted before the last top-level form still run.

### `builtin_source`

**fn** · `pub(crate)` · [lines 93–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L93-L98)

```rust
pub(crate) fn builtin_source(ns: &str) -> Option<&'static str>
```

Returns the embedded source of a built-in namespace, if any.

### `parse_requires`

**fn** · `pub(crate)` · [lines 106–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L106-L148)

```rust
pub(crate) fn parse_requires(forms: &[clojure_syntax::SForm]) -> Vec<String>
```

Extracts required namespace names from the `ns` form's `:require` and `:use`
clauses (`:use` loads its targets too, issue #244).

Only literal `(ns name (:require spec...))` is inspected. Each spec is a bare
namespace symbol or a vector whose head is the namespace symbol (ADR-0013).
`:as-alias` declares only reader qualification and does not load a dependency.

### `implicit_builtin_requires`

**fn** · `pub(crate)` · [lines 157–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L157-L187)

```rust
pub(crate) fn implicit_builtin_requires(forms: &[clojure_syntax::SForm]) -> Vec<String>
```

Collects compiler-owned built-in namespaces referenced through a qualified
symbol (for example `cljn.io/exists?`) without an explicit `:require`.

The `cljn.io` and `cljn.process` namespaces are always-available native I/O
sugar (issue #103): using a qualified name is enough to pull in the built-in
module. Only namespaces backed by `builtin_source` are auto-loaded, so a
typo in a user namespace still fails as an unresolved reference.

### `resolve_ns_path`

**fn** · `pub(in ::project)` · [lines 193–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L193-L196)

```rust
fn resolve_ns_path(ns: &str, roots: &[std::path::PathBuf]) -> Option<std::path::PathBuf>
```

Resolves a namespace name to a source file within the given roots.

Dots become directory separators and hyphens become underscores in each path
segment, matching the Clojure file-naming convention.

### `load_deps`

**fn** · `pub(crate)` · [lines 202–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/project.rs#L202-L254)

```rust
pub(crate) fn load_deps(
    requires: &[String],
    roots: &[std::path::PathBuf],
    sm: &mut SourceMap,
    loaded: &mut std::collections::HashSet<String>,
    stack: &mut Vec<String>,
    out: &mut Vec<clojure_syntax::SForm>,
) -> Result<(), String>
```

Loads `requires` and their transitive dependencies into `out`, in dependency
(post-order) order, before any dependent. Detects cycles and missing files.

Resolution is offline and deterministic: no Maven, JAR, Git, or network access.
