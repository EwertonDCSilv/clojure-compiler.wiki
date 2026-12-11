# `src/compiler/clojure-reader/src/syntax_quote.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs) · **Language:** Rust · **Lines:** 346 · **Functions:** 13 (13 documented)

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
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L18) | method | `crate::Reader::read_syntax_quote` | Expands one template and restores the enclosing gensym scope on errors. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L32) | method | `crate::Reader::read_unquote` | Reads an unquote marker structurally; template expansion validates splicing. |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L55) | method | `crate::Reader::syntax_quote` | Expands one syntax-quoted form. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L117) | method | `crate::Reader::quoted_sequence` | `(seq (concat ...))` of the items: `~x` becomes `(list x)`, `~@x` is inserted as is, and any other item is syntax-quoted inside `(list ...)`. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L137) | method | `crate::Reader::syntax_quoted_placeholder` | Counts `symbol` as an argument of the anonymous function being read when it is a placeholder, and returns that placeholder. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L151) | method | `crate::Reader::quoted_symbol` | Resolves a symbol for syntax quote. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L216) | fn | `anchored` | Gives the expansion of a whole template the span `span` of `` `form ``. |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L230) | fn | `core_symbol` | `clojure.core`-qualified symbol at the start of `span`. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L238) | fn | `call` | `(clojure.core/name args...)`. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L245) | fn | `quoted` | `(quote form)`. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L258) | fn | `unquote` | Whether `form` is `~x` (false) or `~@x` (true), with its operand; a missing operand is nil. |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L282) | fn | `is_special` | Whether `symbol` names a special form, which syntax quote leaves unqualified. |
| [321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L321) | fn | `explicit_metadata` | Splits `form` into its unannotated base and the merged entries of every metadata wrapper around it, outer entries winning. |

## Items

### `crate::Reader::read_syntax_quote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 18–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L18-L29)

```rust
pub(super) fn read_syntax_quote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Expands one template and restores the enclosing gensym scope on errors.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L281))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`anchored`](clojure-reader-src-syntax_quote_rs), [`syntax_quote`](clojure-reader-src-syntax_quote_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::read_unquote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 32–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L32-L49)

```rust
pub(super) fn read_unquote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads an unquote marker structurally; template expansion validates splicing.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L282))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::syntax_quote`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 55–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L55-L113)

```rust
fn syntax_quote(&mut self, form: &SForm) -> Result<SForm, Diagnostic>
```

Expands one syntax-quoted form. Symbols are resolved and quoted; collections
become `seq`/`concat` calls (through `apply vector`, `hash-set` or `hash-map`);
meaningful metadata becomes `with-meta`; `~x` yields `x`. A splice outside a
collection is E0026.

**Used by** (2): `read_syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L23)), `quoted_sequence` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L127))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`core_symbol`](clojure-reader-src-syntax_quote_rs), [`explicit_metadata`](clojure-reader-src-syntax_quote_rs), [`quoted_sequence`](clojure-reader-src-syntax_quote_rs), [`quoted_symbol`](clojure-reader-src-syntax_quote_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::quoted_sequence`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 117–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L117-L133)

```rust
fn quoted_sequence(&mut self, items: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

`(seq (concat ...))` of the items: `~x` becomes `(list x)`, `~@x` is inserted
as is, and any other item is syntax-quoted inside `(list ...)`.

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L70))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`syntax_quote`](clojure-reader-src-syntax_quote_rs), [`unquote`](clojure-reader-src-syntax_quote_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `crate::Reader::syntax_quoted_placeholder`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 137–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L137-L146)

```rust
fn syntax_quoted_placeholder(&mut self, symbol: &Name) -> Option<Placeholder>
```

Counts `symbol` as an argument of the anonymous function being read
when it is a placeholder, and returns that placeholder.

**Used by** (1): `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L155))  
**Calls** (4): [`Placeholder`](clojure-reader-src-anon_fn_args_rs), [`placeholder`](clojure-reader-src-anon_fn_args_rs), [`record`](clojure-reader-src-anon_fn_args_rs), [`Name`](clojure-syntax-src-lib_rs)  

### `crate::Reader::quoted_symbol`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 151–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L151-L208)

```rust
fn quoted_symbol(&mut self, symbol: &Name) -> Name
```

Resolves a symbol for syntax quote. Special forms stay; `x#` becomes the
scope's auto-gensym; classes, aliases and referred vars resolve through the
context; other unqualified symbols take the current namespace.

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L66))  
**Calls** (12): [`canonical_name`](clojure-reader-src-anon_fn_args_rs), [`current_namespace`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`resolve_class`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`is_special`](clojure-reader-src-syntax_quote_rs), [`syntax_quoted_placeholder`](clojure-reader-src-syntax_quote_rs), [`as_ref`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `anchored`

**fn** · `pub(in ::syntax_quote)` · [lines 216–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L216-L227)

```rust
fn anchored(mut expanded: SForm, span: Span) -> SForm
```

Gives the expansion of a whole template the span `span` of `` `form ``.

INVARIANT: a synthetic operator heading the expansion, such as `seq`,
`quote`, `apply` or `with-meta`, has an empty span at the start of its list;
it moves with the list to the backtick. Literal results keep no operator.

**Used by** (1): `read_syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L24))  
**Calls** (4): [`Span`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `core_symbol`

**fn** · `pub(in ::syntax_quote)` · [lines 230–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L230-L235)

```rust
fn core_symbol(name: &str, span: Span) -> SForm
```

`clojure.core`-qualified symbol at the start of `span`.

**Used by** (2): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L81)), `call` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L239))  
**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `call`

**fn** · `pub(in ::syntax_quote)` · [lines 238–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L238-L242)

```rust
fn call(span: Span, name: &str, args: Vec<SForm>) -> SForm
```

`(clojure.core/name args...)`.

**Calls** (5): [`core_symbol`](clojure-reader-src-syntax_quote_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `quoted`

**fn** · `pub(in ::syntax_quote)` · [lines 245–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L245-L254)

```rust
fn quoted(form: SForm) -> SForm
```

`(quote form)`.

**Calls** (5): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `unquote`

**fn** · `pub(in ::syntax_quote)` · [lines 258–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L258-L279)

```rust
fn unquote(form: &SForm) -> Option<(bool, SForm)>
```

Whether `form` is `~x` (false) or `~@x` (true), with its operand; a missing
operand is nil.

**Used by** (3): `read_unquote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L45)), `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L56)), `quoted_sequence` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L120))  
**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `is_special`

**fn** · `pub(in ::syntax_quote)` · [lines 282–310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L282-L310)

```rust
fn is_special(symbol: &Name) -> bool
```

Whether `symbol` names a special form, which syntax quote leaves unqualified.

**Used by** (1): `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L152))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  

### `explicit_metadata`

**fn** · `pub(in ::syntax_quote)` · [lines 321–341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L321-L341)

```rust
fn explicit_metadata(form: &SForm) -> Result<(&SForm, MetadataPairs), Diagnostic>
```

Splits `form` into its unannotated base and the merged entries of every
metadata wrapper around it, outer entries winning.

The reader already merges chained metadata into one wrapper; this also
accepts nested wrappers built by later stages.

#### Errors

E0027 when a base cannot carry metadata or a descriptor is invalid.

**Used by** (1): `syntax_quote` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L100))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`MetadataPairs`](clojure-reader-src-metadata_rs), [`accepts_metadata`](clojure-reader-src-metadata_rs), [`merge_metadata`](clojure-reader-src-metadata_rs), [`metadata_entries`](clojure-reader-src-metadata_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `nested_wrappers_merge_outer_metadata_over_inner` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L36)), `invalid_descriptor_reports_its_own_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L50)), `metadata_on_a_non_collection_base_reports_the_wrapper_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L62))
