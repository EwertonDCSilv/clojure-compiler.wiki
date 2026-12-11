# `src/compiler/clojure-reader/src/syntax_quote.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs) · **Language:** Rust · **Lines:** 331 · **Functions:** 13 (5 documented)

## Overview

Expands syntax-quote templates into spanned Clojure constructor forms.

Resolution uses the reader's explicit snapshot. Gensym environments nest per
template, while identifiers use source ID and read-local ordinal. Constructor
nodes keep source ranges; generated operators use points in the same buffer.
Map/set traversal follows the native form's source order.

## At a glance

- **Defines:** 7 fn, 6 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (23), [lib.rs](clojure-span-src-lib_rs) (20), [lib.rs](clojure-diagnostics-src-lib_rs) (7), [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) (4), [context.rs](clojure-reader-src-context_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (4), [metadata.rs](clojure-reader-src-metadata_rs) (4), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L18) | method | `crate::Reader::read_syntax_quote` | Expands one template and restores the enclosing gensym scope on errors. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L32) | method | `crate::Reader::read_unquote` | Reads an unquote marker structurally; template expansion validates splicing. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L51) | method | `crate::Reader::syntax_quote` | *undocumented* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L111) | method | `crate::Reader::quoted_sequence` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L131) | method | `crate::Reader::syntax_quoted_placeholder` | Counts `symbol` as an argument of the anonymous function being read when it is a placeholder, and returns that placeholder. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L142) | method | `crate::Reader::quoted_symbol` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L207) | fn | `anchored` | Gives the expansion of a whole template the span `span` of `` `form ``. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L220) | fn | `core_symbol` | *undocumented* |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L227) | fn | `call` | *undocumented* |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L233) | fn | `quoted` | *undocumented* |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L244) | fn | `unquote` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L267) | fn | `is_special` | *undocumented* |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L306) | fn | `explicit_metadata` | Splits `form` into its unannotated base and the merged entries of every metadata wrapper around it, outer entries winning. |

## Items

### `crate::Reader::read_syntax_quote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 18–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L18-L29)

```rust
pub(super) fn read_syntax_quote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Expands one template and restores the enclosing gensym scope on errors.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L268))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`anchored`](clojure-reader-src-syntax_quote_rs), [`syntax_quote`](clojure-reader-src-syntax_quote_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_unquote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 32–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L32-L49)

```rust
pub(super) fn read_unquote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads an unquote marker structurally; template expansion validates splicing.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L269))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::syntax_quote`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 51–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L51-L109)

```rust
fn syntax_quote(&mut self, form: &SForm) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (2): `read_syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L23)), `quoted_sequence` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L121))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`core_symbol`](clojure-reader-src-syntax_quote_rs), [`explicit_metadata`](clojure-reader-src-syntax_quote_rs), [`quoted_sequence`](clojure-reader-src-syntax_quote_rs), [`quoted_symbol`](clojure-reader-src-syntax_quote_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::quoted_sequence`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 111–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L111-L127)

```rust
fn quoted_sequence(&mut self, items: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L66))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`syntax_quote`](clojure-reader-src-syntax_quote_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::syntax_quoted_placeholder`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 131–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L131-L140)

```rust
fn syntax_quoted_placeholder(&mut self, symbol: &Name) -> Option<Placeholder>
```

Counts `symbol` as an argument of the anonymous function being read
when it is a placeholder, and returns that placeholder.

**Used by** (1): `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L146))  
**Calls** (4): [`Placeholder`](clojure-reader-src-anon_fn_args_rs), [`placeholder`](clojure-reader-src-anon_fn_args_rs), [`record`](clojure-reader-src-anon_fn_args_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `crate::Reader::quoted_symbol`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 142–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L142-L199)

```rust
fn quoted_symbol(&mut self, symbol: &Name) -> Name
```

*undocumented.*

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L62))  
**Calls** (12): [`canonical_name`](clojure-reader-src-anon_fn_args_rs), [`current_namespace`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`resolve_class`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`is_special`](clojure-reader-src-syntax_quote_rs), [`syntax_quoted_placeholder`](clojure-reader-src-syntax_quote_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `anchored`

**fn** · `pub(in ::syntax_quote)` · [lines 207–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L207-L218)

```rust
fn anchored(mut expanded: SForm, span: Span) -> SForm
```

Gives the expansion of a whole template the span `span` of `` `form ``.

INVARIANT: a synthetic operator heading the expansion, such as `seq`,
`quote`, `apply` or `with-meta`, has an empty span at the start of its list;
it moves with the list to the backtick. Literal results keep no operator.

**Used by** (1): `read_syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L24))  
**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `core_symbol`

**fn** · `pub(in ::syntax_quote)` · [lines 220–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L220-L225)

```rust
fn core_symbol(name: &str, span: Span) -> SForm
```

*undocumented.*

**Used by** (2): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L77)), `call` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L228))  
**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `call`

**fn** · `pub(in ::syntax_quote)` · [lines 227–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L227-L231)

```rust
fn call(span: Span, name: &str, args: Vec<SForm>) -> SForm
```

*undocumented.*

**Calls** (5): [`core_symbol`](clojure-reader-src-syntax_quote_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `quoted`

**fn** · `pub(in ::syntax_quote)` · [lines 233–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L233-L242)

```rust
fn quoted(form: SForm) -> SForm
```

*undocumented.*

**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `unquote`

**fn** · `pub(in ::syntax_quote)` · [lines 244–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L244-L265)

```rust
fn unquote(form: &SForm) -> Option<(bool, SForm)>
```

*undocumented.*

**Used by** (3): `read_unquote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L45)), `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L52)), `quoted_sequence` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L114))  
**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_special`

**fn** · `pub(in ::syntax_quote)` · [lines 267–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L267-L295)

```rust
fn is_special(symbol: &Name) -> bool
```

*undocumented.*

**Used by** (1): `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L143))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  

### `explicit_metadata`

**fn** · `pub(in ::syntax_quote)` · [lines 306–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L306-L326)

```rust
fn explicit_metadata(form: &SForm) -> Result<(&SForm, MetadataPairs), Diagnostic>
```

Splits `form` into its unannotated base and the merged entries of every
metadata wrapper around it, outer entries winning.

The reader already merges chained metadata into one wrapper; this also
accepts nested wrappers built by later stages.

#### Errors

E0027 when a base cannot carry metadata or a descriptor is invalid.

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L96))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`MetadataPairs`](clojure-reader-src-metadata_rs), [`accepts_metadata`](clojure-reader-src-metadata_rs), [`merge_metadata`](clojure-reader-src-metadata_rs), [`metadata_entries`](clojure-reader-src-metadata_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `nested_wrappers_merge_outer_metadata_over_inner` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L36)), `invalid_descriptor_reports_its_own_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L50)), `metadata_on_a_non_collection_base_reports_the_wrapper_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L62))
