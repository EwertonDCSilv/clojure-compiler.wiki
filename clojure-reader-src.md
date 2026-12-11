# `src/compiler/clojure-reader/src/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-reader](clojure-reader) · **Source:** [src/compiler/clojure-reader/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src) · **Files:** 23 · **Functions:** 168 (168 documented)

## Overview

Reads UTF-8 Clojure source into spanned structural forms.

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) | 107 | 6 (6 doc) | Validates the argument placeholders and nesting of anonymous function literals `#(...)`. |
| [char_literal.rs](clojure-reader-src-char_literal_rs) | 150 | 6 (6 doc) | Reads character literals with the token rules of Clojure 1.12.5. |
| [context.rs](clojure-reader-src-context_rs) | 208 | 13 (13 doc) | Immutable name-resolution snapshots for context-sensitive reader features. |
| [decimal_literal.rs](clojure-reader-src-decimal_literal_rs) | 74 | 4 (4 doc) | Matches decimal number tokens against Clojure 1.12.5's number grammar. |
| [discard.rs](clojure-reader-src-discard_rs) | 53 | 1 (1 doc) | Reads the discard reader macro `#_`, which drops exactly one form. |
| [duplicates.rs](clojure-reader-src-duplicates_rs) | 148 | 8 (8 doc) | Rejects duplicate map keys and set elements while literals are read. |
| [form_reader.rs](clojure-reader-src-form_reader_rs) | 126 | 6 (6 doc) | Incremental reading of one source buffer, one top-level form at a time. |
| [integer_literal.rs](clojure-reader-src-integer_literal_rs) | 226 | 10 (10 doc) | Reads Clojure integer literals written with a radix: hexadecimal `0x2a`, octal `052`, and explicit radix `2r101010` through `36rZ`. |
| [lib.rs](clojure-reader-src-lib_rs) | 683 | 32 (32 doc) | Reads UTF-8 Clojure source into spanned structural forms. |
| [metadata.rs](clojure-reader-src-metadata_rs) | 150 | 6 (6 doc) | Reads reader metadata `^meta form` and its legacy spelling `#^meta form`. |
| [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) | 153 | 9 (9 doc) | Namespaced map literals `#:ns{...}`, `#::{...}` and `#::alias{...}`, read as Clojure 1.12.5 `LispReader$NamespaceMapReader` does. |
| [prefix_form.rs](clojure-reader-src-prefix_form_rs) | 112 | 5 (5 doc) | Reads the prefix reader macros that wrap exactly one following form. |
| [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) | 204 | 8 (8 doc) | Reader conditionals `#?(...)` and `#?@(...)`, read as Clojure 1.12.5 `LispReader$ConditionalReader` does with `{:read-cond :allow}`. |
| [reader_eval.rs](clojure-reader-src-reader_eval_rs) | 30 | 1 (1 doc) | Rejects Clojure reader-eval `#=form`. |
| [record_literal.rs](clojure-reader-src-record_literal_rs) | 134 | 5 (5 doc) | Record constructor literals `#pkg.Rec[...]` and `#pkg.Rec{...}`. |
| [regex.rs](clojure-reader-src-regex_rs) | 49 | 2 (2 doc) | Reads opaque regex tokens without interpreting the pattern's escape grammar. |
| [source_context.rs](clojure-reader-src-source_context_rs) | 182 | 4 (4 doc) | Derives snapshots from literal top-level namespace and Var declarations. |
| [string_literal.rs](clojure-reader-src-string_literal_rs) | 261 | 11 (11 doc) | Reads string literals with the escape grammar of Clojure 1.12.5. |
| [symbol_token.rs](clojure-reader-src-symbol_token_rs) | 103 | 7 (7 doc) | Decides which symbolic tokens are symbols or keywords, as Clojure 1.12.5 `LispReader.matchSymbol` does, and splits them into a `Name`. |
| [symbolic_value.rs](clojure-reader-src-symbolic_value_rs) | 59 | 2 (2 doc) | Reads the symbolic floating-point values `##Inf`, `##-Inf`, and `##NaN`. |
| [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) | 346 | 13 (13 doc) | Expands syntax-quote templates into spanned Clojure constructor forms. |
| [tagged_literal.rs](clojure-reader-src-tagged_literal_rs) | 111 | 4 (4 doc) | Reads `#tag value`, the dispatch Clojure 1.12.5 `LispReader.CtorReader` handles when no other dispatch macro matches the character after `#`. |
| [trivia.rs](clojure-reader-src-trivia_rs) | 71 | 5 (5 doc) | Source trivia: whitespace, commas, and line comments. |
