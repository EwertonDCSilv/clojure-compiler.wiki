# `src/compiler/clojure-analyzer/src/refers.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [refers.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs) · **Language:** Rust · **Lines:** 171 · **Functions:** 8 (6 documented)

## Overview

`:refer` and `:use` resolution for compiled code (issue #244).

An `ns` form's `(:require [target :refer [a b]])`, `(:require [target :refer
:all])`, `(:use target)` and `(:use [target :only [a b]])` make names of
`target` resolvable unqualified in that namespace. `form_refers` collects them
per namespace before analysis; `Analyzer::referred` resolves a name after the
namespace's own definitions and project-global names and before `clojure.core`,
as on the JVM. A referred name resolves only to a definition that `target`
actually compiles; names referred from a namespace that only defines macros
are expanded before analysis and never reach this lookup.

`:rename` and `:exclude` are not interpreted; such names stay unresolved.

The same pass records `(:import pkg.Class)`, `(:import (pkg A B))` and
`[pkg A B]` specs as short class names of that namespace, which
`Analyzer::host_class` resolves through the
host-class registry (ADR-0021, #326).

## At a glance

- **Defines:** 3 fn, 5 method, 1 struct
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (4), [top_level.rs](clojure-analyzer-src-top_level_rs) (2), [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (18), [lib.rs](clojure-span-src-lib_rs) (3), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1), [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-refers-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L26) | struct | `NamespaceRefers` | The names one namespace refers from other namespaces. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L35) | fn | `keyword_is` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L39) | fn | `symbol_text` | *undocumented* |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L50) | method | `NamespaceRefers::add_spec` | Records the names of one `[target & options]` spec; `names_key` is `"refer"` for `:require` and `"only"` for `:use`, whose spec without that option refers ever… |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L71) | method | `NamespaceRefers::add_import` | Records one `:import` spec: `pkg.Class`, or `(pkg A B)`/`[pkg A B]`. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L97) | method | `NamespaceRefers::add_clause` | Records every spec of one `(:require ...)`, `(:use ...)` or `(:import ...)` clause. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L123) | fn | `form_refers` | The names `(ns name clauses...)` refers, or an empty set for other forms. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L141) | method | `crate::analysis::Analyzer::referred` | The mangled symbol a referred `name` resolves to in the current namespace. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L156) | method | `crate::analysis::Analyzer::unresolved_message` | The text of an unresolved-name diagnostic of `kind` for `name`, naming the target namespace when `name` was explicitly referred from it. |

## Items

### `NamespaceRefers`

**struct** · `pub(crate)` · [lines 26–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L26-L33)

```rust
pub(crate) struct NamespaceRefers
```

The names one namespace refers from other namespaces.

**Used by** (4): `Analyzer` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L56)), `(top level)` in [refers.rs](clojure-analyzer-src-refers_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L46)), `form_refers` in [refers.rs](clojure-analyzer-src-refers_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L123)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L81))  
**Exercised by tests** (2): `refers_of` in [mod.rs](clojure-analyzer-tests-unit-refers-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L6)), `other_forms_and_clauses_refer_nothing` in [mod.rs](clojure-analyzer-tests-unit-refers-mod_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L29))  

| Member | Description |
| --- | --- |
| `names` | Explicitly referred simple name -> its target namespace. |
| `all` | Namespaces referred wholesale (`:refer :all`, `:use` without `:only`). |
| `imports` | Imported short class name -> its fully qualified name (`:import`). |

### `keyword_is`

**fn** · `pub(in ::refers)` · [lines 35–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L35-L37)

```rust
fn keyword_is(form: &SForm, name: &str) -> bool
```

*undocumented.*

**Used by** (2): `add_spec` in [refers.rs](clojure-analyzer-src-refers_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L56)), `add_clause` in [refers.rs](clojure-analyzer-src-refers_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L100))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `symbol_text`

**fn** · `pub(in ::refers)` · [lines 39–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L39-L44)

```rust
fn symbol_text(form: &SForm) -> Option<String>
```

*undocumented.*

**Used by** (1): `add_import` in [refers.rs](clojure-analyzer-src-refers_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L73))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `NamespaceRefers::add_spec`

**method** · `pub(in ::refers)` · in `impl NamespaceRefers` · [lines 50–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L50-L68)

```rust
fn add_spec(&mut self, spec: &[SForm], names_key: &str)
```

Records the names of one `[target & options]` spec; `names_key` is
`"refer"` for `:require` and `"only"` for `:use`, whose spec without that
option refers everything.

**Calls** (5): [`keyword_is`](clojure-analyzer-src-refers_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `NamespaceRefers::add_import`

**method** · `pub(in ::refers)` · in `impl NamespaceRefers` · [lines 71–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L71-L93)

```rust
fn add_import(&mut self, spec: &SForm)
```

Records one `:import` spec: `pkg.Class`, or `(pkg A B)`/`[pkg A B]`.

**Used by** (1): `add_clause` in [refers.rs](clojure-analyzer-src-refers_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L102))  
**Calls** (6): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`symbol_text`](clojure-analyzer-src-refers_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `NamespaceRefers::add_clause`

**method** · `pub(in ::refers)` · in `impl NamespaceRefers` · [lines 97–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L97-L119)

```rust
fn add_clause(&mut self, clause: &[SForm])
```

Records every spec of one `(:require ...)`, `(:use ...)` or `(:import ...)`
clause.

**Used by** (1): `form_refers` in [refers.rs](clojure-analyzer-src-refers_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L130))  
**Calls** (5): [`add_import`](clojure-analyzer-src-refers_rs), [`keyword_is`](clojure-analyzer-src-refers_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `form_refers`

**fn** · `pub(crate)` · [lines 123–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L123-L134)

```rust
pub(crate) fn form_refers(f: &SForm) -> NamespaceRefers
```

The names `(ns name clauses...)` refers, or an empty set for other forms.

**Used by** (2): `of_ns_form` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L80)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L91))  
**Calls** (5): [`NamespaceRefers`](clojure-analyzer-src-refers_rs), [`add_clause`](clojure-analyzer-src-refers_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `refers_of` in [mod.rs](clojure-analyzer-tests-unit-refers-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/refers/mod.rs#L7))  

### `crate::analysis::Analyzer::referred`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 141–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L141-L152)

```rust
pub(crate) fn referred(&self, name: &str) -> Option<String>
```

The mangled symbol a referred `name` resolves to in the current namespace.

An explicitly referred name wins over wholesale refers; it resolves only
when its target defines it. Returns `None` when nothing referred matches.

**Used by** (1): `resolve_top` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L409))  
**Calls** (2): [`mangle`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs)  

### `crate::analysis::Analyzer::unresolved_message`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 156–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/refers.rs#L156-L165)

```rust
pub(crate) fn unresolved_message(&self, kind: &str, name: &str) -> String
```

The text of an unresolved-name diagnostic of `kind` for `name`, naming
the target namespace when `name` was explicitly referred from it.

**Used by** (2): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L246)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L515))
