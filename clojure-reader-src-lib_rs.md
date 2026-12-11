# `src/compiler/clojure-reader/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs) · **Language:** Rust · **Lines:** 660 · **Functions:** 32 (18 documented)

## Overview

Reads UTF-8 Clojure source into spanned structural forms.

`read_all` tokenizes one source buffer and returns `SForm` values whose
`Span` offsets refer to that exact buffer. The reader recognizes numeric,
string, character, symbol, keyword, collection, metadata, quote, dereference,
var-quote, discard, opaque regex literals, anonymous functions and syntax quote.
Syntax quote expands
constructor forms; user macros are not evaluated. Auto-keywords and quoted
names use an explicit namespace/alias context.
Symbolic tokens retain embedded quote, `#`, and `%`; numeric tokens stop at
every reader macro. A leading quote or `#` still invokes its reader macro.
`read_all` is structural; `read_all_with_context` fixes one immutable
snapshot, while `read_source` follows static top-level namespace declarations.
`FormReader` reads the same forms one at a time, with a distinct
end-of-input result and a cursor that never passes the form it returned.

Unsupported reader features fail with stable diagnostics rather than being
accepted approximately. These include ratios and arbitrary-precision numeric
literals. Regex pattern validation is deferred.

## At a glance

- **Defines:** 1 enum, 8 fn, 24 method, 1 struct
- **Entry points** (public or exported): `read_all`, `read_all_with_context`, `read_source`
- **Used by:** [string_literal.rs](clojure-reader-src-string_literal_rs) (11), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (9), [char_literal.rs](clojure-reader-src-char_literal_rs) (6), [form_reader.rs](clojure-reader-src-form_reader_rs) (6), [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) (6), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (6), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (5), [regex.rs](clojure-reader-src-regex_rs) (4), [reflection.rs](clojure-analyzer-src-reflection_rs) (3), [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) (3), [discard.rs](clojure-reader-src-discard_rs) (3), [metadata.rs](clojure-reader-src-metadata_rs) (3) and 13 more files
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (34), [lib.rs](clojure-syntax-src-lib_rs) (29), [lib.rs](clojure-diagnostics-src-lib_rs) (27), [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) (7), [form_reader.rs](clojure-reader-src-form_reader_rs) (7), [context.rs](clojure-reader-src-context_rs) (5), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (5), [duplicates.rs](clojure-reader-src-duplicates_rs) (4), [discard.rs](clojure-reader-src-discard_rs) (3), [trivia.rs](clojure-reader-src-trivia_rs) (3), [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) (2), [metadata.rs](clojure-reader-src-metadata_rs) (2) and 11 more files
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-lib-mod_rs) (30), [mod.rs](clojure-reader-tests-unit-metadata-mod_rs) (6), [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) (5), [regex.rs](clojure-reader-tests-regex_rs) (4), [mod.rs](clojure-reader-tests-unit-discard-mod_rs) (4), [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) (4), [mod.rs](clojure-reader-tests-unit-tagged_literal-mod_rs) (4), [mod.rs](clojure-analyzer-tests-unit-prim_values-mod_rs) (3), [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) (3), [mod.rs](clojure-reader-tests-unit-reader_conditional-mod_rs) (3), [mod.rs](clojure-reader-tests-unit-record_literal-mod_rs) (3), [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) (2) and 36 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L77) | fn | `read_all` | Reads every top-level form from `text`. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L91) | fn | `read_all_with_context` | Reads forms with a fixed explicit context, without applying `ns` declarations. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L111) | fn | `read_source` | Reads a source file using static namespace/alias declarations in source order. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L120) | fn | `read_forms` | Reads every remaining form of `reader`, stopping at the first error. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L128) | struct | `Reader` | *undocumented* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L151) | enum | `TokenKind` | *undocumented* |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L157) | method | `Reader::new` | *undocumented* |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L175) | method | `Reader::at_eof` | *undocumented* |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L179) | method | `Reader::peek` | *undocumented* |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L183) | method | `Reader::peek2` | *undocumented* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L188) | method | `Reader::offset` | Returns the current byte offset, or the source length at EOF. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L195) | method | `Reader::bump` | *undocumented* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L203) | method | `Reader::span_from` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L207) | method | `Reader::err` | *undocumented* |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L216) | method | `Reader::skip_trivia` | Skips whitespace, commas, comments, shebang lines, `#_` forms and reader conditionals, stopping early once a conditional queued forms. |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L233) | method | `Reader::read_form` | *undocumented* |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L275) | method | `Reader::read_dispatch` | *undocumented* |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L301) | method | `Reader::unreadable_form` | Rejects the unreadable printed-object prefix `#<` with E0029. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L316) | method | `Reader::read_anon_fn` | Desugars `#(...)` to an `fn*` form with inferred `%N` parameters. |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L361) | method | `Reader::read_coll` | Reads the forms of a collection whose opener, `open` or the dispatch `#open` that starts at `start`, is next, through its `close`. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L378) | method | `Reader::read_coll_items` | Reads forms through `close`, after the opener `open` that starts at `start`. |
| [398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L398) | method | `Reader::at_coll_end` | Skips trivia and reports whether `close` ends the collection opened by `open` at `start`, consuming it; forms queued by a conditional come first. |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L427) | method | `Reader::read_map` | *undocumented* |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L434) | method | `Reader::map_from_items` | Pairs the forms `items` of a map literal spanning `span`: E0006 for an odd count, then the duplicate-key diagnostic. |
| [448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L448) | method | `Reader::read_keyword` | *undocumented* |
| [483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L483) | method | `Reader::read_atom` | Reads a numeric literal, scalar literal, or symbol. |
| [503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L503) | method | `Reader::classify_token` | *undocumented* |
| [525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L525) | method | `Reader::invalid_token` | Builds E0036 for the symbolic token `token` at `span`, which is neither a symbol nor a keyword in Clojure 1.12.5. |
| [530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L530) | method | `Reader::parse_number` | *undocumented* |
| [557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L557) | method | `Reader::read_token_str` | *undocumented* |
| [571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L571) | fn | `valid_auto_keyword` | Checks the auto-keyword branch of LispReader's token grammar before resolution. |
| [592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L592) | fn | `is_terminator` | Numeric tokens stop at every macro; symbolic tokens retain quote, # and %. |
| [604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L604) | fn | `collect_pct` | Finds the highest `%N` and whether `%&` occurs in an anonymous function. |
| [631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L631) | fn | `rewrite_pct` | Recursively rewrites bare `%` to `%1`, preserving every source span. |

## Items

### `read_all`

**fn** · `pub` · [lines 77–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L77-L79)

```rust
pub fn read_all(src: SourceId, text: &str) -> Result<Vec<SForm>, Diagnostics>
```

Reads every top-level form from `text`.

`src` is copied into every returned span and must identify the same text in
the caller's source map. Commas, whitespace, comments, shebang lines, and
discarded forms are treated as trivia.

#### Errors

Returns the first lexical or structural error as a `Diagnostics`
collection. Successfully read forms before that error are not returned.
Auto-keywords require explicit context and return E0023 in this structural API.

#### Examples

```rust
use clojure_reader::read_all;
use clojure_syntax::Form;

let forms = read_all(7, "(inc 1) :done").unwrap();
assert_eq!(forms.len(), 2);
assert!(matches!(forms[0].node, Form::List(_)));
assert_eq!(forms[0].span.source, 7);
```

**Used by** (8): `analyze_prim_value` in [prim_values.rs](clojure-analyzer-src-prim_values_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/prim_values.rs#L97)), `table_forms` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L80)), `analyze_reflection` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L120)), `analyze_ns_resolve` in [reflection.rs](clojure-analyzer-src-reflection_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/reflection.rs#L140)), `eval_source` in [lib.rs](clojure-interp-src-lib_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L184)), `core_forms` in [main.rs](clojure-native-cli-src-main_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L187)), `resource_forms` in [resources.rs](clojure-native-cli-src-resources_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L48)), `parse_forms` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L29))  
**Calls** (5): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`read_forms`](clojure-reader-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (103): `read` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L7)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-comprehension-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L6)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L6)), `form` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L6)), `validate_reports_a_repeated_map_directive` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L107)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L6)), `extend_protocol_preserves_target_and_method_spans` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L90)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-fn_conditions-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L6)), `rewritten` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L9)), `names_follow_the_namespace_alias_refer_and_full_name` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L16)), `read` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L6)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-letfn-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/letfn/mod.rs#L7)) and 91 more  

### `read_all_with_context`

**fn** · `pub` · [lines 91–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L91-L97)

```rust
pub fn read_all_with_context(
    src: SourceId,
    text: &str,
    context: ReaderContext<'_>,
) -> Result<Vec<SForm>, Diagnostics>
```

Reads forms with a fixed explicit context, without applying `ns` declarations.

Ordinary symbols remain structural. Auto-keywords and syntax quote use the
supplied namespace, aliases and symbolic bindings. The caller's snapshot is
copied once for this read and never modified.

#### Errors

Returns the first reader error, including E0023 for required missing context,
E0024 for an unknown alias or E0025 for a malformed auto-keyword.

**Calls** (7): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`ReaderContext`](clojure-reader-src-context_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`with_context`](clojure-reader-src-form_reader_rs), [`read_forms`](clojure-reader-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (6): `fixed_context_matches_pinned_jvm_valid_fixture` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L10)), `malformed_tokens_and_missing_aliases_have_full_spans` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L45)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L139)), `printed` in [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L9)), `first_error` in [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L21)), `spans_of` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L119))  

### `read_source`

**fn** · `pub` · [lines 111–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L111-L117)

```rust
pub fn read_source(
    src: SourceId,
    text: &str,
    initial: &Resolver,
) -> Result<Vec<SForm>, Diagnostics>
```

Reads a source file using static namespace/alias declarations in source order.

Starts from `initial`, then snapshots top-level `(ns ...)` declarations and
their literal aliases, named refers and imports, plus top-level Var names.
Core exclusions/renames are applied to the optional identity profile. Revisiting
a namespace reuses bindings declared earlier in this source. No source is
evaluated and no dependency is loaded. Ordinary symbols remain structural.

#### Errors

Returns the first structural or resolution error with byte spans, including
E0026 for a root splice and E0027 for invalid syntax-quote metadata.

**Calls** (7): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`Resolver`](clojure-reader-src-context_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`for_source`](clojure-reader-src-form_reader_rs), [`read_forms`](clojure-reader-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `read_forms`

**fn** · `pub(crate)` · [lines 120–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L120-L126)

```rust
fn read_forms(mut reader: FormReader<'_>) -> Result<Vec<SForm>, Diagnostics>
```

Reads every remaining form of `reader`, stopping at the first error.

**Used by** (3): `read_all` in [lib.rs](clojure-reader-src-lib_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L78)), `read_all_with_context` in [lib.rs](clojure-reader-src-lib_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L96)), `read_source` in [lib.rs](clojure-reader-src-lib_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L116))  
**Calls** (4): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader`

**struct** · `pub(crate)` · [lines 128–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L128-L148)

```rust
struct Reader<'a>
```

*undocumented.*

**Used by** (23): `(top level)` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L20)), `(top level)` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L19)), `(top level)` in [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/decimal_literal.rs#L14)), `(top level)` in [discard.rs](clojure-reader-src-discard_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L15)), `(top level)` in [duplicates.rs](clojure-reader-src-duplicates_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/duplicates.rs#L11)), `(top level)` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L21)), `FormReader` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L42)), `new` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L56)), `(top level)` in [integer_literal.rs](clojure-reader-src-integer_literal_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/integer_literal.rs#L15)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L156)), `new` in [lib.rs](clojure-reader-src-lib_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L159)), `(top level)` in [metadata.rs](clojure-reader-src-metadata_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L19)) and 11 more  
**Calls** (5): [`Resolver`](clojure-reader-src-context_rs), [`DiscardedArgs`](clojure-reader-src-discard_rs), [`SourceId`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (7): `suffix_classification_reports_e0021_or_e0022_over_the_token` in [mod.rs](clojure-reader-tests-unit-decimal_literal-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/decimal_literal/mod.rs#L31)), `discarded_placeholders_are_recorded_inside_an_anonymous_function` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L8)), `discarded_placeholders_are_ignored_outside_an_anonymous_function` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L21)), `a_discard_without_a_form_reports_e0033_over_the_prefix` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L28)), `a_malformed_discarded_form_keeps_its_own_error` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L37)), `macro_boundaries_matrix_consumes_each_token_once` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L97)), `escape_digits_accumulate_up_to_the_limit` in [mod.rs](clojure-reader-tests-unit-string_literal-mod_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/string_literal/mod.rs#L61))  

| Member | Description |
| --- | --- |
| `src` | — |
| `chars` | `(byte offset, scalar value)` pairs preserve exact UTF-8 spans. |
| `len` | Source length in bytes, also used as the EOF offset. |
| `pos` | — |
| `text` | — |
| `resolver` | — |
| `gensyms` | — |
| `next_gensym` | — |
| `discarded_args` | Placeholders of forms discarded inside the `#(...)` being read, or `None` outside an anonymous function. |
| `pending` | Forms produced by reader conditionals and not yet read, last first. |
| `suppressed` | Depth of unselected reader-conditional branches being read. |
| `coll_depth` | Depth of collections and conditional lists being read; zero is the top level. |

### `TokenKind`

**enum** · `pub(crate)` · [lines 151–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L151-L154)

```rust
enum TokenKind
```

*undocumented.*

**Used by** (7): `(top level)` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L19)), `read_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L40)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L454)), `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L488)), `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L503)), `read_token_str` in [lib.rs](clojure-reader-src-lib_rs) ([L557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L557)), `is_terminator` in [lib.rs](clojure-reader-src-lib_rs) ([L592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L592))  

| Member | Description |
| --- | --- |
| `Symbolic` | — |
| `Number` | — |

### `Reader::new`

**method** · `pub(crate)` · in `impl Reader` · [lines 157–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L157-L173)

```rust
fn new(src: SourceId, text: &'a str) -> Self
```

*undocumented.*

**Calls** (4): [`Reader`](clojure-reader-src-lib_rs), [`SourceId`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `Reader::at_eof`

**method** · `pub(crate)` · in `impl Reader` · [lines 175–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L175-L177)

```rust
fn at_eof(&self) -> bool
```

*undocumented.*

**Used by** (1): `next_form` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L108))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `Reader::peek`

**method** · `pub(crate)` · in `impl Reader` · [lines 179–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L179-L181)

```rust
fn peek(&self) -> Option<char>
```

*undocumented.*

**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `Reader::peek2`

**method** · `pub(crate)` · in `impl Reader` · [lines 183–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L183-L185)

```rust
fn peek2(&self) -> Option<char>
```

*undocumented.*

**Used by** (2): `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L224)), `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L486))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `Reader::offset`

**method** · `pub(crate)` · in `impl Reader` · [lines 188–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L188-L193)

```rust
fn offset(&self) -> u32
```

Returns the current byte offset, or the source length at EOF.

**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `Reader::bump`

**method** · `pub(crate)` · in `impl Reader` · [lines 195–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L195-L201)

```rust
fn bump(&mut self) -> Option<char>
```

*undocumented.*

**Used by** (27): `nested_anon_fn` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L94)), `read_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L35)), `skip_discarded_form` in [discard.rs](clojure-reader-src-discard_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L40)), `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L220)), `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L255)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L276)), `unreadable_form` in [lib.rs](clojure-reader-src-lib_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L302)), `read_coll` in [lib.rs](clojure-reader-src-lib_rs) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L370)), `at_coll_end` in [lib.rs](clojure-reader-src-lib_rs) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L412)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L449)), `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L496)), `read_token_str` in [lib.rs](clojure-reader-src-lib_rs) ([L564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L564)) and 15 more  

### `Reader::span_from`

**method** · `pub(crate)` · in `impl Reader` · [lines 203–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L203-L205)

```rust
fn span_from(&self, start: u32) -> Span
```

*undocumented.*

**Used by** (31): `nested_anon_fn` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L98)), `read_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L37)), `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L242)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L293)), `unreadable_form` in [lib.rs](clojure-reader-src-lib_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L306)), `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L351)), `read_coll` in [lib.rs](clojure-reader-src-lib_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L374)), `at_coll_end` in [lib.rs](clojure-reader-src-lib_rs) ([L408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L408)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L456)), `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L493)), `read_meta` in [metadata.rs](clojure-reader-src-metadata_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/metadata.rs#L123)), `map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L50)) and 19 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  

### `Reader::err`

**method** · `pub(crate)` · in `impl Reader` · [lines 207–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L207-L209)

```rust
fn err(&self, code: &'static str, msg: impl Into<String>, span: Span) -> Diagnostic
```

*undocumented.*

**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Reader::skip_trivia`

**method** · `pub(crate)` · in `impl Reader` · [lines 216–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L216-L231)

```rust
fn skip_trivia(&mut self) -> Result<(), Diagnostic>
```

Skips whitespace, commas, comments, shebang lines, `#_` forms and
reader conditionals, stopping early once a conditional queued forms.

Discard is recursive because the ignored form is parsed with the normal
reader, including nested discard macros.

**Used by** (4): `next_form` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L107)), `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L234)), `at_coll_end` in [lib.rs](clojure-reader-src-lib_rs) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L399)), `read_required_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L92))  
**Calls** (7): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`skip_discarded_form`](clojure-reader-src-discard_rs), [`bump`](clojure-reader-src-lib_rs), [`peek2`](clojure-reader-src-lib_rs), [`read_conditional`](clojure-reader-src-reader_conditional_rs), [`is_separator`](clojure-reader-src-trivia_rs), [`skip_line_comment`](clojure-reader-src-trivia_rs)  

### `Reader::read_form`

**method** · `pub(crate)` · in `impl Reader` · [lines 233–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L233-L273)

```rust
fn read_form(&mut self) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (5): `next_form` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/form_reader.rs#L111)), `read_coll_items` in [lib.rs](clojure-reader-src-lib_rs) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L386)), `read_required_form` in [prefix_form.rs](clojure-reader-src-prefix_form_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/prefix_form.rs#L96)), `read_branches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_conditional.rs#L89)), `read_suppressed` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_conditional.rs#L107))  
**Calls** (20): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`read_char`](clojure-reader-src-char_literal_rs), [`bump`](clojure-reader-src-lib_rs), [`read_atom`](clojure-reader-src-lib_rs), [`read_coll`](clojure-reader-src-lib_rs), [`read_dispatch`](clojure-reader-src-lib_rs), [`read_keyword`](clojure-reader-src-lib_rs), [`read_map`](clojure-reader-src-lib_rs), [`skip_trivia`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`read_meta`](clojure-reader-src-metadata_rs), [`PrefixForm`](clojure-reader-src-prefix_form_rs), [`read_prefix_form`](clojure-reader-src-prefix_form_rs), [`read_string`](clojure-reader-src-string_literal_rs), [`read_syntax_quote`](clojure-reader-src-syntax_quote_rs), [`read_unquote`](clojure-reader-src-syntax_quote_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `macro_boundaries_matrix_consumes_each_token_once` in [mod.rs](clojure-reader-tests-unit-lib-mod_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/lib/mod.rs#L98))  

### `Reader::read_dispatch`

**method** · `pub(crate)` · in `impl Reader` · [lines 275–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L275-L295)

```rust
fn read_dispatch(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L270))  
**Calls** (20): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`DistinctEntries`](clojure-reader-src-duplicates_rs), [`reject_duplicates`](clojure-reader-src-duplicates_rs), [`bump`](clojure-reader-src-lib_rs), [`read_anon_fn`](clojure-reader-src-lib_rs), [`read_coll`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`unreadable_form`](clojure-reader-src-lib_rs), [`read_meta`](clojure-reader-src-metadata_rs), [`read_namespaced_map`](clojure-reader-src-namespaced_map_rs), [`PrefixForm`](clojure-reader-src-prefix_form_rs), [`missing_form`](clojure-reader-src-prefix_form_rs), [`read_prefix_form`](clojure-reader-src-prefix_form_rs), [`reject_reader_eval`](clojure-reader-src-reader_eval_rs), [`read_regex`](clojure-reader-src-regex_rs), [`read_symbolic_value`](clojure-reader-src-symbolic_value_rs), [`read_tagged`](clojure-reader-src-tagged_literal_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::unreadable_form`

**method** · `pub(crate)` · in `impl Reader` · [lines 301–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L301-L309)

```rust
fn unreadable_form(&mut self, start: u32) -> Diagnostic
```

Rejects the unreadable printed-object prefix `#<` with E0029.

INVARIANT: only `#<` is consumed and spanned. The text after the prefix
is a printed host object, not Clojure syntax, so it is never read.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L286))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `Reader::read_anon_fn`

**method** · `pub(crate)` · in `impl Reader` · [lines 316–353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L316-L353)

```rust
fn read_anon_fn(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Desugars `#(...)` to an `fn*` form with inferred `%N` parameters.

The highest positional placeholder determines fixed arity; `%&` appends
a rest binding. Bare `%` is canonicalized to `%1`. Placeholders of
forms discarded with `#_` in the body also count, as in Clojure.

**Used by** (1): `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L284))  
**Calls** (13): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`in_anon_fn`](clojure-reader-src-anon_fn_args_rs), [`nested_anon_fn`](clojure-reader-src-anon_fn_args_rs), [`DiscardedArgs`](clojure-reader-src-discard_rs), [`collect_pct`](clojure-reader-src-lib_rs), [`read_coll`](clojure-reader-src-lib_rs), [`rewrite_pct`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`point`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::read_coll`

**method** · `pub(crate)` · in `impl Reader` · [lines 361–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L361-L375)

```rust
fn read_coll(
    &mut self,
    start: u32,
    open: char,
    close: char,
) -> Result<(Vec<SForm>, Span), Diagnostic>
```

Reads the forms of a collection whose opener, `open` or the dispatch
`#open` that starts at `start`, is next, through its `close`.

Nothing after `close` is read. E0004 spans the collection to the end
of the source; E0005 spans it through the wrong closing delimiter.
Both quote the complete opener, so `#{1` names `#{`.

**Used by** (5): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L248)), `read_dispatch` in [lib.rs](clojure-reader-src-lib_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L279)), `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L321)), `read_map` in [lib.rs](clojure-reader-src-lib_rs) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L428)), `read_namespaced_map` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L41))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`read_coll_items`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::read_coll_items`

**method** · `pub(crate)` · in `impl Reader` · [lines 378–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L378-L389)

```rust
fn read_coll_items(
    &mut self,
    start: u32,
    open: &str,
    close: char,
) -> Result<Vec<SForm>, Diagnostic>
```

Reads forms through `close`, after the opener `open` that starts at `start`.

**Used by** (1): `read_coll` in [lib.rs](clojure-reader-src-lib_rs) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L372))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`at_coll_end`](clojure-reader-src-lib_rs), [`read_form`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::at_coll_end`

**method** · `pub(crate)` · in `impl Reader` · [lines 398–425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L398-L425)

```rust
fn at_coll_end(&mut self, start: u32, open: &str, close: char) -> Result<bool, Diagnostic>
```

Skips trivia and reports whether `close` ends the collection opened by
`open` at `start`, consuming it; forms queued by a conditional come first.

#### Errors

E0004 at the end of the source and E0005 for another closing delimiter,
both spanning from `start`.

**Used by** (2): `read_coll_items` in [lib.rs](clojure-reader-src-lib_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L385)), `read_branches` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_conditional.rs#L84))  
**Calls** (5): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`skip_trivia`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)  

### `Reader::read_map`

**method** · `pub(crate)` · in `impl Reader` · [lines 427–430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L427-L430)

```rust
fn read_map(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L253))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map_from_items`](clojure-reader-src-lib_rs), [`read_coll`](clojure-reader-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::map_from_items`

**method** · `pub(crate)` · in `impl Reader` · [lines 434–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L434-L446)

```rust
fn map_from_items(&self, items: Vec<SForm>, span: Span) -> Result<SForm, Diagnostic>
```

Pairs the forms `items` of a map literal spanning `span`: E0006 for an
odd count, then the duplicate-key diagnostic.

**Used by** (2): `read_map` in [lib.rs](clojure-reader-src-lib_rs) ([L429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L429)), `read_namespaced_map` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/namespaced_map.rs#L42))  
**Calls** (10): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`DistinctEntries`](clojure-reader-src-duplicates_rs), [`reject_duplicates`](clojure-reader-src-duplicates_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::read_keyword`

**method** · `pub(crate)` · in `impl Reader` · [lines 448–480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L448-L480)

```rust
fn read_keyword(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L264))  
**Calls** (15): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`ReaderContext`](clojure-reader-src-context_rs), [`resolve_namespace`](clojure-reader-src-context_rs), [`TokenKind`](clojure-reader-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`invalid_token`](clojure-reader-src-lib_rs), [`read_token_str`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`valid_auto_keyword`](clojure-reader-src-lib_rs), [`keyword_name`](clojure-reader-src-symbol_token_rs), [`Spanned`](clojure-span-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::read_atom`

**method** · `pub(crate)` · in `impl Reader` · [lines 483–501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L483-L501)

```rust
fn read_atom(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads a numeric literal, scalar literal, or symbol.

**Used by** (1): `read_form` in [lib.rs](clojure-reader-src-lib_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L271))  
**Calls** (9): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`TokenKind`](clojure-reader-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`classify_token`](clojure-reader-src-lib_rs), [`peek2`](clojure-reader-src-lib_rs), [`read_token_str`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Reader::classify_token`

**method** · `pub(crate)` · in `impl Reader` · [lines 503–521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L503-L521)

```rust
fn classify_token(&self, tok: &str, span: Span, kind: TokenKind) -> Result<Form, Diagnostic>
```

*undocumented.*

**Used by** (1): `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L499))  
**Calls** (13): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`in_anon_fn`](clojure-reader-src-anon_fn_args_rs), [`invalid_placeholder`](clojure-reader-src-anon_fn_args_rs), [`placeholder`](clojure-reader-src-anon_fn_args_rs), [`TokenKind`](clojure-reader-src-lib_rs), [`invalid_token`](clojure-reader-src-lib_rs), [`parse_number`](clojure-reader-src-lib_rs), [`symbol_name`](clojure-reader-src-symbol_token_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `Reader::invalid_token`

**method** · `pub(crate)` · in `impl Reader` · [lines 525–528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L525-L528)

```rust
fn invalid_token(&self, token: &str, span: Span) -> Diagnostic
```

Builds E0036 for the symbolic token `token` at `span`, which is neither a
symbol nor a keyword in Clojure 1.12.5.

**Used by** (2): `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L477)), `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L520))  
**Calls** (3): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Reader::parse_number`

**method** · `pub(crate)` · in `impl Reader` · [lines 530–555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L530-L555)

```rust
fn parse_number(&self, tok: &str, span: Span) -> Result<Form, Diagnostic>
```

*undocumented.*

**Used by** (1): `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L513))  
**Calls** (8): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`arbitrary_precision_suffix`](clojure-reader-src-decimal_literal_rs), [`is_float_literal`](clojure-reader-src-decimal_literal_rs), [`radix_integer`](clojure-reader-src-integer_literal_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  

### `Reader::read_token_str`

**method** · `pub(crate)` · in `impl Reader` · [lines 557–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L557-L567)

```rust
fn read_token_str(&mut self, kind: TokenKind) -> String
```

*undocumented.*

**Used by** (3): `read_char` in [char_literal.rs](clojure-reader-src-char_literal_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/char_literal.rs#L40)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L454)), `read_atom` in [lib.rs](clojure-reader-src-lib_rs) ([L492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L492))  
**Calls** (3): [`TokenKind`](clojure-reader-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`is_terminator`](clojure-reader-src-lib_rs)  

### `valid_auto_keyword`

**fn** · `pub(crate)` · [lines 571–589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L571-L589)

```rust
fn valid_auto_keyword(token: &str) -> bool
```

Checks the auto-keyword branch of LispReader's token grammar before resolution.

**Used by** (1): `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L460))  

### `is_terminator`

**fn** · `pub(crate)` · [lines 592–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L592-L598)

```rust
fn is_terminator(c: char, kind: TokenKind) -> bool
```

Numeric tokens stop at every macro; symbolic tokens retain quote, # and %.

**Used by** (1): `read_token_str` in [lib.rs](clojure-reader-src-lib_rs) ([L560](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L560))  
**Calls** (2): [`TokenKind`](clojure-reader-src-lib_rs), [`is_whitespace`](clojure-reader-src-trivia_rs)  

### `collect_pct`

**fn** · `pub(crate)` · [lines 604–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L604-L628)

```rust
fn collect_pct(f: &SForm, max_pos: &mut u32, has_rest: &mut bool)
```

Finds the highest `%N` and whether `%&` occurs in an anonymous function.

INVARIANT: metadata and every collection container are traversed, so
placeholder discovery and rewriting observe the same tree.

**Used by** (3): `skip_discarded_form` in [discard.rs](clojure-reader-src-discard_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L44)), `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L333)), `read_suppressed` in [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/reader_conditional.rs#L111))  
**Calls** (4): [`Placeholder`](clojure-reader-src-anon_fn_args_rs), [`placeholder`](clojure-reader-src-anon_fn_args_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `rewrite_pct`

**fn** · `pub(crate)` · [lines 631–651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L631-L651)

```rust
fn rewrite_pct(f: SForm) -> SForm
```

Recursively rewrites bare `%` to `%1`, preserving every source span.

**Used by** (1): `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L336))  
**Calls** (4): [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
