# `src/compiler/clojure-analyzer/src/top_level.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [top_level.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs) · **Language:** Rust · **Lines:** 758 · **Functions:** 19 (19 documented)

## Overview

Top-level form recognition: `def`, `defn`, `defrecord`, `defprotocol`,
`extend-type`, `defmulti`, and `defmethod`, plus the `analyze`/
`analyze_expanded` entry points that drive per-form analysis.

## At a glance

- **Defines:** 19 fn, 1 struct, 3 type
- **Entry points** (public or exported): `analyze`, `analyze_with`
- **Used by:** [analysis.rs](clojure-analyzer-src-analysis_rs) (6), [reflection.rs](clojure-analyzer-src-reflection_rs) (3), [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (2), [var_objects.rs](clojure-analyzer-src-var_objects_rs) (2), [main.rs](clojure-native-cli-src-main_rs) (2), [lib.rs](clojure-analyzer-src-lib_rs) (1), [quote.rs](clojure-analyzer-src-quote_rs) (1), [records.rs](clojure-analyzer-src-records_rs) (1), [refers.rs](clojure-analyzer-src-refers_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (41), [lib.rs](clojure-span-src-lib_rs) (18), [core_names.rs](clojure-analyzer-src-core_names_rs) (8), [ast.rs](clojure-analyzer-src-ast_rs) (7), [lib.rs](clojure-diagnostics-src-lib_rs) (7), [analysis.rs](clojure-analyzer-src-analysis_rs) (3), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (3), [type_names.rs](clojure-analyzer-src-type_names_rs) (3), [records.rs](clojure-analyzer-src-records_rs) (2), [refers.rs](clojure-analyzer-src-refers_rs) (2), [conditional.rs](clojure-analyzer-src-conditional_rs) (1), [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (1) and 2 more files
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L24) | fn | `analyze` | Expands and analyzes top-level forms into a compilable program. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L30) | struct | `AnalyzeOptions` | Build options that change how the analyzer lowers source forms. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L42) | fn | `analyze_with` | `analyze` with explicit build `options`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L52) | fn | `analyze_expanded` | Analyzes a macro-expanded program. |
| [351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L351) | type | `MethodDecl` | One `defn` arity: its fixed parameter names, its rest parameter and its body. |
| [354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L354) | type | `MethodImpls` | The implementations of one `extend-type`: each method name with its arities. |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L357) | type | `ProtocolMethods` | A `defprotocol` name with each method's name and signature arities. |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L360) | fn | `match_defn` | Recognizes single- and multi-arity `defn` and returns its declarations. |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L402) | fn | `mangle` | Mangles a namespace-qualified top-level name into a unique linker symbol, e.g. |
| [407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L407) | fn | `form_ns` | The namespace name declared by a `(ns name ...)` form, if this form is one. |
| [425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L425) | fn | `form_aliases` | The `alias -> target-namespace` pairs from a `(ns ... |
| [476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L476) | fn | `keyword_text` | Full keyword text including any namespace, e.g. |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L485) | fn | `match_def` | Recognizes `(def name value)` (top-level data). |
| [512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L512) | fn | `match_defrecord` | Recognizes `(defrecord Name [fields...])`. |
| [535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L535) | fn | `match_defprotocol` | Extracts a protocol name and `(method, arity)` declarations. |
| [562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L562) | fn | `protocol_signature` | A `defprotocol` method `(name `params`... |
| [586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L586) | fn | `match_extend_type` | Extracts an `extend-type` target and its method implementations. |
| [624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L624) | fn | `match_defmulti` | Extracts a multimethod name and dispatch-function form, skipping an optional docstring and attribute map. |
| [651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L651) | fn | `match_defmethod` | Extracts a method name, dispatch value, parameters, and body from `defmethod`. |
| [677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L677) | fn | `core_capability_mid` | Maps core capability names to reserved negative method IDs. |
| [693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L693) | fn | `key_for` | Builds the runtime dispatch key for a declared type name: a record (short or fully qualified name), a built-in type (`type_names::dispatch_code`) or a host-obj… |
| [704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L704) | fn | `parse_methods` | Parses either ``params` body...` or multi-arity method lists. |
| [729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L729) | fn | `parse_params` | Splits a parameter vector into fixed names and an optional rest name. |

## Items

### `analyze`

**fn** · `pub` · [lines 24–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L24-L26)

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

**Calls** (5): [`Program`](clojure-analyzer-src-ast_rs), [`AnalyzeOptions`](clojure-analyzer-src-top_level_rs), [`analyze_with`](clojure-analyzer-src-top_level_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `AnalyzeOptions`

**struct** · `pub` · [lines 30–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L30-L35)

```rust
pub struct AnalyzeOptions
```

Build options that change how the analyzer lowers source forms.

**Used by** (5): `(top level)` in [lib.rs](clojure-analyzer-src-lib_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/lib.rs#L64)), `analyze` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L25)), `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L42)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L54)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L373))  

| Member | Description |
| --- | --- |
| `jvm_interop` | `build --jvm-interop` (ADR-0024, #459). |

### `analyze_with`

**fn** · `pub` · [lines 42–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L42-L46)

```rust
pub fn analyze_with(forms: &[SForm], options: &AnalyzeOptions) -> Result<Program, Diagnostics>
```

`analyze` with explicit build `options`.

#### Errors

As `analyze`.

**Used by** (2): `analyze` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L25)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L376))  
**Calls** (6): [`Program`](clojure-analyzer-src-ast_rs), [`rewrite_program`](clojure-analyzer-src-go_blocks_rs), [`AnalyzeOptions`](clojure-analyzer-src-top_level_rs), [`analyze_expanded`](clojure-analyzer-src-top_level_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `analyze_expanded`

**fn** · `pub(crate)` · [lines 52–348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L52-L348)

```rust
pub(crate) fn analyze_expanded(
    forms: &[SForm],
    options: &AnalyzeOptions,
) -> Result<Program, Diagnostics>
```

Analyzes a macro-expanded program. Inline record and protocol-interface forms
are expanded first and a var table is added when needed. A first pass collects
namespaces, signatures, protocols, records, multimethods and globals; the
second analyzes each form. Every error is collected as a diagnostic.

**Used by** (1): `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L45))  
**Calls** (36): [`Analyzer`](clojure-analyzer-src-analysis_rs), [`Frame`](clojure-analyzer-src-analysis_rs), [`analyze_methods`](clojure-analyzer-src-analysis_rs), [`Ast`](clojure-analyzer-src-ast_rs), [`Dispatch`](clojure-analyzer-src-ast_rs), [`MethodOptimization`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`optimize_transients`](clojure-analyzer-src-optimizations_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`expand_interface_targets`](clojure-analyzer-src-protocol_interfaces_rs), [`split_inline_impls`](clojure-analyzer-src-records_rs), [`with_map_factories`](clojure-analyzer-src-records_rs), [`NamespaceRefers`](clojure-analyzer-src-refers_rs), [`form_refers`](clojure-analyzer-src-refers_rs), [`table_forms`](clojure-analyzer-src-reflection_rs), [`AnalyzeOptions`](clojure-analyzer-src-top_level_rs), [`core_capability_mid`](clojure-analyzer-src-top_level_rs), [`form_aliases`](clojure-analyzer-src-top_level_rs), [`form_ns`](clojure-analyzer-src-top_level_rs), [`key_for`](clojure-analyzer-src-top_level_rs) and 16 more  

### `MethodDecl`

**type** · `pub(crate)` · [lines 351–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L351)

```rust
pub(crate) type MethodDecl = (Vec<String>, Option<String>, Vec<SForm>);
```

One `defn` arity: its fixed parameter names, its rest parameter and its body.

**Used by** (4): `analyze_methods` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L671)), `MethodImpls` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L354)), `match_defn` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L360)), `parse_methods` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L704))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `MethodImpls`

**type** · `pub(crate)` · [lines 354–354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L354)

```rust
pub(crate) type MethodImpls = Vec<(String, Vec<MethodDecl>)>;
```

The implementations of one `extend-type`: each method name with its arities.

**Used by** (1): `match_extend_type` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L586))  
**Calls** (1): [`MethodDecl`](clojure-analyzer-src-top_level_rs)  

### `ProtocolMethods`

**type** · `pub(crate)` · [lines 357–357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L357)

```rust
pub(crate) type ProtocolMethods = (String, Vec<(String, Vec<usize>)>);
```

A `defprotocol` name with each method's name and signature arities.

**Used by** (1): `match_defprotocol` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L535))  

### `match_defn`

**fn** · `pub(crate)` · [lines 360–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L360-L395)

```rust
pub(crate) fn match_defn(f: &SForm) -> Option<(String, Vec<MethodDecl>)>
```

Recognizes single- and multi-arity `defn` and returns its declarations.

**Used by** (2): `table_source` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L59)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L110))  
**Calls** (8): [`names_form`](clojure-analyzer-src-core_names_rs), [`MethodDecl`](clojure-analyzer-src-top_level_rs), [`parse_methods`](clojure-analyzer-src-top_level_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `defn_arities` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L46))  

### `mangle`

**fn** · `pub(crate)` · [lines 402–404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L402-L404)

```rust
pub(crate) fn mangle(ns: &str, name: &str) -> String
```

Mangles a namespace-qualified top-level name into a unique linker symbol, e.g.
`cljn.http.request` + `valid?` -> `cljn_http_request__valid?` (ADR-0013). Dots
become underscores; the `__` separator keeps names from distinct namespaces
disjoint. `def`/`defn` names are namespaced; protocol/multimethod/record names
stay global (project-wide unique) in the current P1 subset.

**Used by** (6): `resolve_top` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L411)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L456)), `referred` in [refers.rs](clojure-analyzer-src-refers_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/refers.rs#L147)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L100)), `defines` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L94)), `analyze_var` in [var_objects.rs](clojure-analyzer-src-var_objects_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/var_objects.rs#L146))  

### `form_ns`

**fn** · `pub(crate)` · [lines 407–421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L407-L421)

```rust
pub(crate) fn form_ns(f: &SForm) -> Option<String>
```

The namespace name declared by a `(ns name ...)` form, if this form is one.

**Used by** (3): `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L119)), `table_source` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L56)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L90))  
**Calls** (5): [`names_form`](clojure-analyzer-src-core_names_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `form_aliases`

**fn** · `pub(crate)` · [lines 425–471](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L425-L471)

```rust
pub(crate) fn form_aliases(f: &SForm) -> Vec<(String, String)>
```

The `alias -> target-namespace` pairs from a `(ns ... (:require [t :as a]))`
form. Bare `(:require t)` specs contribute `t -> t` so `t/name` also resolves.

**Used by** (2): `of_ns_form` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L82)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L92))  
**Calls** (5): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `keyword_text`

**fn** · `pub(crate)` · [lines 476–481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L476-L481)

```rust
pub(crate) fn keyword_text(n: &clojure_syntax::Name) -> String
```

Full keyword text including any namespace, e.g. `cljn.error/domain`. The
runtime stores keywords as interned strings, so a namespaced keyword is simply
one whose name contains a slash.

**Used by** (3): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L168)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L288)), `quoted` in [quote.rs](clojure-analyzer-src-quote_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/quote.rs#L53))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  

### `match_def`

**fn** · `pub(crate)` · [lines 485–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L485-L506)

```rust
pub(crate) fn match_def(f: &SForm) -> Option<(String, SForm)>
```

Recognizes `(def name value)` (top-level data). Returns the name and the
initializer form. A docstring between name and value is ignored.

**Used by** (2): `table_source` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/reflection.rs#L61)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L99))  
**Calls** (6): [`names_form`](clojure-analyzer-src-core_names_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `match_defrecord`

**fn** · `pub(crate)` · [lines 512–532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L512-L532)

```rust
pub(crate) fn match_defrecord(f: &SForm) -> Option<(String, Vec<String>)>
```

Recognizes `(defrecord Name [fields...])`.

Inline protocol implementations are not accepted approximately; remaining
forms are left for the analyzer to diagnose.

**Used by** (2): `with_map_factories` in [records.rs](clojure-analyzer-src-records_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/records.rs#L43)), `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L118))  
**Calls** (6): [`names_form`](clojure-analyzer-src-core_names_rs), [`parse_params`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `match_defprotocol`

**fn** · `pub(crate)` · [lines 535–557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L535-L557)

```rust
pub(crate) fn match_defprotocol(f: &SForm) -> Option<ProtocolMethods>
```

Extracts a protocol name and `(method, arity)` declarations.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L122))  
**Calls** (7): [`names_form`](clojure-analyzer-src-core_names_rs), [`ProtocolMethods`](clojure-analyzer-src-top_level_rs), [`protocol_signature`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `protocol_methods_record_every_signature_arity` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L71))  

### `protocol_signature`

**fn** · `pub(in ::top_level)` · [lines 562–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L562-L577)

```rust
fn protocol_signature(m: &SForm) -> Option<(String, Vec<usize>)>
```

A `defprotocol` method `(name `params`... "doc"?)` as its name and the
parameter counts of its signatures (several arities, #364), or `None` for
other forms.

**Used by** (1): `match_defprotocol` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L551))  
**Calls** (5): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `match_extend_type`

**fn** · `pub(crate)` · [lines 586–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L586-L620)

```rust
pub(crate) fn match_extend_type(f: &SForm) -> Option<(String, MethodImpls)>
```

Extracts an `extend-type` target and its method implementations.

Interleaved protocol names are ignored because current dispatch identity is
the method name. A method has one arity `(m `params` body...)` or several
`(m (`params` body...) ...)`; repeated entries for the same method, as inline
record methods write them, join into one multi-arity implementation (#364).
Rest parameters are rejected, as protocols do not allow them.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L219))  
**Calls** (8): [`nil`](clojure-analyzer-src-conditional_rs), [`names_form`](clojure-analyzer-src-core_names_rs), [`MethodImpls`](clojure-analyzer-src-top_level_rs), [`parse_methods`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `extend_type_joins_arities_of_the_same_method` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L83))  

### `match_defmulti`

**fn** · `pub(crate)` · [lines 624–648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L624-L648)

```rust
pub(crate) fn match_defmulti(f: &SForm) -> Option<(String, SForm)>
```

Extracts a multimethod name and dispatch-function form, skipping an optional
docstring and attribute map.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L131))  
**Calls** (6): [`names_form`](clojure-analyzer-src-core_names_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `multi_dispatch` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L101))  

### `match_defmethod`

**fn** · `pub(crate)` · [lines 651–671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L651-L671)

```rust
pub(crate) fn match_defmethod(f: &SForm) -> Option<(String, SForm, Vec<String>, Vec<SForm>)>
```

Extracts a method name, dispatch value, parameters, and body from `defmethod`.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L287))  
**Calls** (6): [`names_form`](clojure-analyzer-src-core_names_rs), [`parse_params`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `core_capability_mid`

**fn** · `pub(crate)` · [lines 677–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L677-L684)

```rust
pub(crate) fn core_capability_mid(mname: &str) -> Option<i64>
```

Maps core capability names to reserved negative method IDs.

ABI: values must match `CORE_ASSOC_ONE`, `CORE_NTH`, and `CORE_NTH_OR` in the
C runtime. These IDs are deliberately separate from program protocol IDs.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L223))  

### `key_for`

**fn** · `pub(crate)` · [lines 693–701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L693-L701)

```rust
pub(crate) fn key_for(typename: &str, records: &std::collections::HashSet<String>) -> Option<Ast>
```

Builds the runtime dispatch key for a declared type name: a record (short or
fully qualified name), a built-in type (`type_names::dispatch_code`) or a
host-object class (`type_names::host_object_key`).

ABI: record types use keywords, built-in types use fixnums and host-object
classes their class name symbol, matching `cljn_type_key` in
`runtime/60_records_and_dispatch.c`.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L236))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`dispatch_code`](clojure-analyzer-src-type_names_rs), [`host_object_key`](clojure-analyzer-src-type_names_rs), [`record_name`](clojure-analyzer-src-type_names_rs), [`map`](clojure-span-src-lib_rs)  

### `parse_methods`

**fn** · `pub(crate)` · [lines 704–723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L704-L723)

```rust
pub(crate) fn parse_methods(forms: &[SForm]) -> Option<Vec<MethodDecl>>
```

Parses either ``params` body...` or multi-arity method lists.

**Used by** (3): `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L840](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/analysis.rs#L840)), `match_defn` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L393)), `match_extend_type` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L610))  
**Calls** (6): [`MethodDecl`](clojure-analyzer-src-top_level_rs), [`parse_params`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `parse_params`

**fn** · `pub(crate)` · [lines 729–753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L729-L753)

```rust
pub(crate) fn parse_params(f: &SForm) -> Option<(Vec<String>, Option<String>)>
```

Splits a parameter vector into fixed names and an optional rest name.

Returns `None` unless the vector is `[name* (& name)?]` with simple names, so
a form after the rest name is rejected instead of silently ignored.

**Used by** (3): `match_defrecord` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L527)), `match_defmethod` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L666)), `parse_methods` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L707))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `params` in [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/top_level/mod.rs#L9))
