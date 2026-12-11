# `src/compiler/clojure-value/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-value/src](clojure-value-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs) · **Language:** Rust · **Lines:** 458 · **Functions:** 20 (18 documented)

## Overview

Values owned by the bootstrap interpreter.

`Value` is a safe Rust representation used only while interpreting source
during bootstrap. It is not the tagged 64-bit `Value` ABI used by generated
native code and the C runtime. Sharing uses `Rc`; opaque regex literals retain
the syntax layer's `Arc` identity without an engine. Lists are immutable cons
cells, while vectors, maps, and sets use copy-on-write vectors suitable for
the bootstrap path. Native persistent data structures and garbage collection
belong to `clojure-codegen` and its C runtime.

## At a glance

- **Defines:** 2 enum, 4 fn, 16 method, 5 struct, 3 trait impl method, 1 type
- **Entry points** (public or exported): `List::empty`, `List::count`, `List::cons`, `List::from_vec`, `List::iter`, `FnMethod::arity_matches`, `Closure::method_for`, `NativeFn::new`, `Scope::child`, `Scope::lookup`, `Value::str`, `Value::symbol`, `Value::keyword`, `Value::is_truthy`, `Value::type_name` and 3 more
- **Used by:** [primitives.rs](clojure-interp-src-primitives_rs) (66), [lib.rs](clojure-interp-src-lib_rs) (65), [strings.rs](clojure-interp-src-strings_rs) (41), [destructure.rs](clojure-interp-src-destructure_rs) (31), [tests.rs](clojure-interp-src-tests_rs) (16), [host.rs](clojure-interp-src-host_rs) (9), [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) (9), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (7), [project.rs](clojure-native-cli-src-project_rs) (7), [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) (6), [render-http-charts.rs](benchmarks-render-http-charts_rs) (6), [namespace.rs](clojure-interp-src-namespace_rs) (6) and 10 more files
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (4)
- **Exercised by tests in:** [mod.rs](clojure-value-tests-unit-lib-mod_rs) (43), [mod.rs](clojure-interp-tests-unit-tests-mod_rs) (16), [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) (11), [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) (7), [regex.rs](clojure-interp-tests-regex_rs) (6), [macro_support.rs](clojure-interp-tests-macro_support_rs) (5), [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) (4), [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) (3), [destructuring.rs](clojure-interp-tests-destructuring_rs) (2), [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) (2), [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) (1), [e2e.rs](clojure-native-cli-tests-e2e_rs) (1) and 3 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L21) | enum | `Value` | Runtime value understood by the bootstrap interpreter. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L58) | enum | `List` | Persistent list built from immutable cons cells. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L74) | method | `List::empty` | Creates an empty shared list. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L79) | method | `List::count` | Returns the cached number of elements in `O(1)`. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L87) | method | `List::cons` | Prepends `head` to `tail` without modifying the tail. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L105) | method | `List::from_vec` | Converts a vector to a list while preserving iteration order. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L114) | method | `List::iter` | Iterates from the list head to its empty tail. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L120) | struct | `ListIter` | Borrowing iterator over an immutable `List`. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L126) | trait impl method | `ListIter::next` | *trait implementation; see the trait's documentation* |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L138) | struct | `FnMethod` | One arity implementation of an interpreted function. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L149) | method | `FnMethod::arity_matches` | Returns whether this method accepts `n` arguments. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L159) | struct | `Closure` | Interpreted function methods and their captured lexical environment. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L173) | method | `Closure::method_for` | Selects the implementation for `n` arguments. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L186) | type | `NativeCallable` | Callable signature used by Rust bootstrap primitives. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L189) | struct | `NativeFn` | Named primitive implemented in Rust. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L198) | method | `NativeFn::new` | Wraps a Rust closure as a shared bootstrap primitive. |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L213) | struct | `Scope` | Immutable lexical frame linked to an optional parent frame. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L220) | method | `Scope::child` | Creates a lexical frame with an optional parent. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L225) | method | `Scope::lookup` | Finds and clones the nearest value bound to `name`. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L235) | method | `Value::str` | Creates an immutable string value. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L240) | method | `Value::symbol` | Creates a symbol value from a syntax name. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L245) | method | `Value::keyword` | Creates a keyword value from a syntax name. |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L250) | method | `Value::is_truthy` | Returns Clojure truthiness: only `nil` and `false` are false. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L255) | method | `Value::type_name` | Returns the bootstrap category name used in diagnostics. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L278) | method | `Value::is_callable` | Returns whether the interpreter can invoke this value. |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L290) | trait impl method | `Value::eq` | *trait implementation; see the trait's documentation* |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L322) | fn | `pr_str` | Returns deterministic, readable `pr-str`-style text. |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L331) | fn | `print_str` | Returns deterministic `print`/`str`-style text. |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L337) | fn | `write_value` | *undocumented* |
| [439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L439) | fn | `char_name` | *undocumented* |
| [450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L450) | trait impl method | `Value::fmt` | *trait implementation; see the trait's documentation* |

## Items

### `Value`

**enum** · `pub` · [lines 21–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L21-L55)

```rust
pub enum Value
```

Runtime value understood by the bootstrap interpreter.

**Used by** (125): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L26)), `Key` in [destructure.rs](clojure-interp-src-destructure_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L46)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L134)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L226)), `lookup` in [destructure.rs](clojure-interp-src-destructure_rs) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L243)), `remaining` in [destructure.rs](clojure-interp-src-destructure_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L248)), `bind_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L307)), `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L327)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L355)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L385)), `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L12)), `gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L61)) and 113 more  
**Calls** (4): [`Name`](clojure-syntax-src-lib_rs), [`Closure`](clojure-value-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`NativeFn`](clojure-value-src-lib_rs)  
**Exercised by tests** (51): `literals_and_arith` in [tests.rs](clojure-interp-src-tests_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L23)), `if_let_fn_closures` in [tests.rs](clojure-interp-src-tests_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L41)), `defn_and_recursion` in [tests.rs](clojure-interp-src-tests_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L56)), `loop_recur` in [tests.rs](clojure-interp-src-tests_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L62)), `recur_tail_no_overflow` in [tests.rs](clojure-interp-src-tests_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L69)), `core_higher_order` in [tests.rs](clojure-interp-src-tests_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L74)), `macros_cond_and_or_thread` in [tests.rs](clojure-interp-src-tests_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L85)), `collections` in [tests.rs](clojure-interp-src-tests_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L99)), `quote_yields_data` in [tests.rs](clojure-interp-src-tests_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L125)), `arithmetic_comparisons_and_numeric_errors` in [tests.rs](clojure-interp-src-tests_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L131)), `predicates_cover_scalars_collections_and_functions` in [tests.rs](clojure-interp-src-tests_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L159)), `collection_constructors_and_accessors` in [tests.rs](clojure-interp-src-tests_rs) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L172)) and 39 more  

| Member | Description |
| --- | --- |
| `Nil` | The singleton `nil` value. |
| `Bool` | A boolean value. |
| `Int` | A signed 64-bit integer. |
| `Float` | An IEEE-754 double-precision number. |
| `Char` | A Unicode scalar value. |
| `Str` | An immutable UTF-8 string. |
| `Regex` | Opaque regex text shared with its source literal; matching is not implemented. |
| `Symbol` | A symbolic name treated as data. |
| `Keyword` | An internable keyword name, stored directly during bootstrap. |
| `List` | An immutable singly linked list. |
| `Vector` | A copy-on-write vector. |
| `Map` | Bootstrap array map whose pairs preserve insertion order. |
| `Set` | Bootstrap set whose elements preserve insertion order. |
| `Fn` | An interpreted closure with one or more arities. |
| `Native` | A primitive implemented in Rust. |

### `List`

**enum** · `pub` · [lines 58–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L58-L70)

```rust
pub enum List
```

Persistent list built from immutable cons cells.

**Used by** (51): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L26)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L227)), `remaining` in [destructure.rs](clojure-interp-src-destructure_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L250)), `wrap` in [destructure.rs](clojure-interp-src-destructure_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L289)), `expand_macro` in [host.rs](clojure-interp-src-host_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L95)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L11)), `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L262)), `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L288)), `sf_fn` in [lib.rs](clojure-interp-src-lib_rs) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L397)), `expand_macro` in [lib.rs](clojure-interp-src-lib_rs) ([L627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L627)), `thread_into` in [lib.rs](clojure-interp-src-lib_rs) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L753)), `bind_params` in [lib.rs](clojure-interp-src-lib_rs) ([L831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L831)) and 39 more  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (12): `(top level)` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L7)), `variadic_function_accepts_at_least_its_fixed_parameter_count` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L88)), `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L54)), `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L91)), `parameter_patterns_wrap_only_when_a_pattern_was_seen` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L120)), `compiles_protocols` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1101)), `defmacro_is_removed_and_calls_expand_with_the_call_span` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L31)), `sequential_equality_is_symmetric_and_characters_compare_by_value` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L25)), `equality` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L47)), `printing` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L57)), `persistent_list_keeps_count_and_order` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L63)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L134))  

| Member | Description |
| --- | --- |
| `Empty` | Empty list. |
| `Cons` | One head value followed by a shared tail. |

### `List::empty`

**method** · `pub` · in `impl List` · [lines 74–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L74-L76)

```rust
pub fn empty() -> Rc<List>
```

Creates an empty shared list.

**Used by** (4): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L288)), `cons` in [primitives.rs](clojure-interp-src-primitives_rs) ([L558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L558)), `conj` in [primitives.rs](clojure-interp-src-primitives_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L571)), `from_vec` in [lib.rs](clojure-value-src-lib_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L106))  
**Calls** (1): [`List`](clojure-value-src-lib_rs)  
**Exercised by tests** (3): `the_first_root_wins_and_empty_roots_generate_no_form` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L76)), `persistent_list_keeps_count_and_order` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L63)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L134))  

### `List::count`

**method** · `pub` · in `impl List` · [lines 79–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L79-L84)

```rust
pub fn count(&self) -> usize
```

Returns the cached number of elements in `O(1)`.

**Calls** (1): [`List`](clojure-value-src-lib_rs)  

### `List::cons`

**method** · `pub` · in `impl List` · [lines 87–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L87-L90)

```rust
pub fn cons(head: Value, tail: Rc<List>) -> Rc<List>
```

Prepends `head` to `tail` without modifying the tail.

**Calls** (2): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `List::from_vec`

**method** · `pub` · in `impl List` · [lines 105–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L105-L111)

```rust
pub fn from_vec(items: Vec<Value>) -> Rc<List>
```

Converts a vector to a list while preserving iteration order.

#### Examples

```rust
use clojure_value::{List, Value};

let list = List::from_vec(vec![Value::Int(1), Value::Int(2)]);
assert_eq!(list.iter().cloned().collect::<Vec<_>>(), vec![
    Value::Int(1),
    Value::Int(2),
]);
```

**Used by** (7): `remaining` in [destructure.rs](clojure-interp-src-destructure_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L250)), `bind_params` in [lib.rs](clojure-interp-src-lib_rs) ([L831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L831)), `form_to_value` in [lib.rs](clojure-interp-src-lib_rs) ([L853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L853)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L247)), `rest` in [primitives.rs](clojure-interp-src-primitives_rs) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L552)), `cons` in [primitives.rs](clojure-interp-src-primitives_rs) ([L564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L564)), `range` in [primitives.rs](clojure-interp-src-primitives_rs) ([L742](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L742))  
**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs)  
**Exercised by tests** (5): `variadic_function_accepts_at_least_its_fixed_parameter_count` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L88)), `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L91)), `sequential_equality_is_symmetric_and_characters_compare_by_value` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L25)), `equality` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L47)), `printing` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L57))  

### `List::iter`

**method** · `pub` · in `impl List` · [lines 114–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L114-L116)

```rust
pub fn iter(&self) -> ListIter<'_>
```

Iterates from the list head to its empty tail.

**Used by** (68): `estimate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L277)), `evaluate_gate` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L333)), `aggregate_pairs` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L394)), `chapter_pairs` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L417)), `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L446)), `render_ratio_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L260)), `render_memory_chart` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L399)), `winner_counts` in [render-benchmark-charts.rs](benchmarks-render-benchmark-charts_rs) ([L624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-benchmark-charts.rs#L624)), `parse_rounds` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L141)), `series` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L208)), `median_of` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L229)), `render_bars` in [render-http-charts.rs](benchmarks-render-http-charts_rs) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/render-http-charts.rs#L423)) and 56 more  
**Calls** (1): [`ListIter`](clojure-value-src-lib_rs)  
**Exercised by tests** (10): `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L57)), `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L56)), `start` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L58)), `dropped_connections_release_their_descriptors` in [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_keep_alive.rs#L227)), `run` in [http_multi_value_headers.rs](clojure-native-cli-tests-http_multi_value_headers_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L51)), `strings` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L6)), `expanded` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L13)), `failures_name_skipped_helpers` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L65)), `each_source_file_starts_in_user_even_after_another_namespace` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L112)), `persistent_list_keeps_count_and_order` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L65))  

### `ListIter`

**struct** · `pub` · [lines 120–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L120-L122)

```rust
pub struct ListIter<'a>
```

Borrowing iterator over an immutable `List`.

**Used by** (2): `iter` in [lib.rs](clojure-value-src-lib_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L114)), `(top level)` in [lib.rs](clojure-value-src-lib_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L124))  
**Calls** (1): [`List`](clojure-value-src-lib_rs)  

| Member | Description |
| --- | --- |
| `cur` | — |

### `ListIter::next`

**trait impl method** · `private` · in `impl Iterator for ListIter` · [lines 126–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L126-L134)

```rust
fn next(&mut self) -> Option<&'a Value>
```

*trait implementation; see the trait's documentation.*

**Calls** (2): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `FnMethod`

**struct** · `pub` · [lines 138–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L138-L145)

```rust
pub struct FnMethod
```

One arity implementation of an interpreted function.

**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `params` | Fixed parameter names in binding order. |
| `rest` | Optional rest parameter bound to arguments after the fixed parameters. |
| `body` | Function body evaluated in order. |

### `FnMethod::arity_matches`

**method** · `pub` · in `impl FnMethod` · [lines 149–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L149-L155)

```rust
pub fn arity_matches(&self, n: usize) -> bool
```

Returns whether this method accepts `n` arguments.

**Used by** (2): `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L605)), `method_for` in [lib.rs](clojure-value-src-lib_rs) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L178))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `Closure`

**struct** · `pub` · [lines 159–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L159-L166)

```rust
pub struct Closure
```

Interpreted function methods and their captured lexical environment.

**Used by** (4): `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L11)), `sf_fn` in [lib.rs](clojure-interp-src-lib_rs) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L407)), `Value` in [lib.rs](clojure-value-src-lib_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L52)), `(top level)` in [lib.rs](clojure-value-src-lib_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L168))  
**Calls** (1): [`Scope`](clojure-value-src-lib_rs)  
**Exercised by tests** (3): `function_methods_prefer_fixed_arity_then_variadic` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L87)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L120)), `printing_covers_collections_functions_and_escapes` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L167))  

| Member | Description |
| --- | --- |
| `name` | Optional name used for self-reference and printed representations. |
| `methods` | Fixed and variadic arity implementations. |
| `env` | Lexical environment captured when the function was created. |

### `Closure::method_for`

**method** · `pub` · in `impl Closure` · [lines 173–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L173-L179)

```rust
pub fn method_for(&self, n: usize) -> Option<&FnMethod>
```

Selects the implementation for `n` arguments.

Exact fixed arity takes precedence over a matching variadic method,
independent of declaration order.

**Used by** (1): `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L568))  
**Calls** (3): [`len`](clojure-span-src-lib_rs), [`arity_matches`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `function_methods_prefer_fixed_arity_then_variadic` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L92))  

### `NativeCallable`

**type** · `pub` · [lines 186–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L186)

```rust
pub type NativeCallable = dyn Fn(&[Value]) -> Result<Value, String>;
```

Callable signature used by Rust bootstrap primitives.

Primitive failures use user-facing strings; `clojure-interp` attaches the
call-site span at the interpreter boundary.

**Used by** (1): `NativeFn` in [lib.rs](clojure-value-src-lib_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L193))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `NativeFn`

**struct** · `pub` · [lines 189–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L189-L194)

```rust
pub struct NativeFn
```

Named primitive implemented in Rust.

**Used by** (9): `(top level)` in [host.rs](clojure-interp-src-host_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L19)), `install` in [host.rs](clojure-interp-src-host_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L26)), `(top level)` in [primitives.rs](clojure-interp-src-primitives_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L9)), `install_fn` in [primitives.rs](clojure-interp-src-primitives_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L46)), `(top level)` in [strings.rs](clojure-interp-src-strings_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L19)), `install` in [strings.rs](clojure-interp-src-strings_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L49)), `Value` in [lib.rs](clojure-value-src-lib_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L54)), `(top level)` in [lib.rs](clojure-value-src-lib_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L196)), `new` in [lib.rs](clojure-value-src-lib_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L201))  
**Calls** (1): [`NativeCallable`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L117)), `printing_covers_collections_functions_and_escapes` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L177))  

| Member | Description |
| --- | --- |
| `name` | Name used in printed values and error context. |
| `f` | Primitive implementation. |

### `NativeFn::new`

**method** · `pub` · in `impl NativeFn` · [lines 198–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L198-L206)

```rust
pub fn new(
    name: impl Into<String>,
    f: impl Fn(&[Value]) -> Result<Value, String> + 'static,
) -> Rc<NativeFn>
```

Wraps a Rust closure as a shared bootstrap primitive.

**Calls** (2): [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Scope`

**struct** · `pub` · [lines 213–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L213-L216)

```rust
pub struct Scope
```

Immutable lexical frame linked to an optional parent frame.

Bindings are searched from the end so a later binding shadows an earlier
binding in the same frame before lookup continues in the parent.

**Used by** (23): `render_report` in [analyze-ir-ab.rs](benchmarks-analyze-ir-ab_rs) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/analyze-ir-ab.rs#L480)), `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L26)), `Bound` in [destructure.rs](clojure-interp-src-destructure_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L29)), `bind_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L308)), `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L328)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L356)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L384)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L11)), `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L232)), `resolve` in [lib.rs](clojure-interp-src-lib_rs) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L267)), `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L285)), `sf_if` in [lib.rs](clojure-interp-src-lib_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L335)) and 11 more  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `scope_lookup_prefers_latest_local_then_parent` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L99))  

| Member | Description |
| --- | --- |
| `bindings` | — |
| `parent` | — |

### `Scope::child`

**method** · `pub` · in `impl Scope` · [lines 220–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L220-L222)

```rust
pub fn child(parent: Option<Rc<Scope>>, bindings: Vec<(String, Value)>) -> Rc<Scope>
```

Creates a lexical frame with an optional parent.

**Used by** (5): `bind_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L312)), `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L346)), `bind_map` in [destructure.rs](clojure-interp-src-destructure_rs) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L363)), `sf_loop` in [lib.rs](clojure-interp-src-lib_rs) ([L448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L448)), `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L588))  
**Calls** (2): [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `scope_lookup_prefers_latest_local_then_parent` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L99))  

### `Scope::lookup`

**method** · `pub` · in `impl Scope` · [lines 225–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L225-L230)

```rust
pub fn lookup(&self, name: &str) -> Option<Value>
```

Finds and clones the nearest value bound to `name`.

**Calls** (3): [`as_ref`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `Value::str`

**method** · `pub` · in `impl Value` · [lines 235–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L235-L237)

```rust
pub fn str(s: impl Into<Rc<str>>) -> Value
```

Creates an immutable string value.

**Used by** (10): `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L135)), `form_to_value` in [lib.rs](clojure-interp-src-lib_rs) ([L849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L849)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L198)), `lower_case` in [strings.rs](clojure-interp-src-strings_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L92)), `upper_case` in [strings.rs](clojure-interp-src-strings_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L97)), `trim` in [strings.rs](clojure-interp-src-strings_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L103)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L147)), `slice` in [strings.rs](clojure-interp-src-strings_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L161)), `replace_all` in [strings.rs](clojure-interp-src-strings_rs) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L221)), `regex_expand` in [strings.rs](clojure-interp-src-strings_rs) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L280))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (9): `names_ranges_and_sequence_errors` in [tests.rs](clojure-interp-src-tests_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L195)), `regex_identity_and_explicit_string_conversion_match_bootstrap_contract` in [regex.rs](clojure-interp-tests-regex_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L41)), `gensym_names_follow_the_jvm_shapes` in [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L19)), `names_ranges_and_sequence_errors` in [mod.rs](clojure-interp-tests-unit-tests-mod_rs) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L195)), `readable_escapes_and_debug_formatting_cover_character_boundaries` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L17)), `truthiness` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L39)), `printing` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L54)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L131)), `printing_covers_collections_functions_and_escapes` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L197))  

### `Value::symbol`

**method** · `pub` · in `impl Value` · [lines 240–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L240-L242)

```rust
pub fn symbol(name: Name) -> Value
```

Creates a symbol value from a syntax name.

**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Value::keyword`

**method** · `pub` · in `impl Value` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L245-L247)

```rust
pub fn keyword(name: Name) -> Value
```

Creates a keyword value from a syntax name.

**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Value::is_truthy`

**method** · `pub` · in `impl Value` · [lines 250–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L250-L252)

```rust
pub fn is_truthy(&self) -> bool
```

Returns Clojure truthiness: only `nil` and `false` are false.

**Used by** (2): `sf_if` in [lib.rs](clojure-interp-src-lib_rs) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L340)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L132))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `truthiness` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L35))  

### `Value::type_name`

**method** · `pub` · in `impl Value` · [lines 255–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L255-L273)

```rust
pub fn type_name(&self) -> &'static str
```

Returns the bootstrap category name used in diagnostics.

**Used by** (12): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L333)), `install_natives` in [host.rs](clojure-interp-src-host_rs) ([L53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L53)), `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L615)), `as_num` in [primitives.rs](clojure-interp-src-primitives_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L23)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L302)), `dissoc` in [primitives.rs](clojure-interp-src-primitives_rs) ([L659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L659)), `assoc` in [primitives.rs](clojure-interp-src-primitives_rs) ([L722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L722)), `seq_or_err` in [primitives.rs](clojure-interp-src-primitives_rs) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L753)), `string` in [strings.rs](clojure-interp-src-strings_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L85)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L145)), `compiled` in [strings.rs](clojure-interp-src-strings_rs) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L155)), `value_to_form` in [to_form.rs](clojure-interp-src-to_form_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L45))  
**Calls** (3): [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `regex_values_are_self_evaluating_and_quote_preserves_their_type` in [regex.rs](clojure-interp-tests-regex_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L19)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L142))  

### `Value::is_callable`

**method** · `pub` · in `impl Value` · [lines 278–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L278-L280)

```rust
pub fn is_callable(&self) -> bool
```

Returns whether the interpreter can invoke this value.

Interpreted functions, native primitives, and keywords are callable.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `regex_values_are_self_evaluating_and_quote_preserves_their_type` in [regex.rs](clojure-interp-tests-regex_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L12)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L144))  

### `Value::eq`

**trait impl method** · `private` · in `impl PartialEq for Value` · [lines 290–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L290-L315)

```rust
fn eq(&self, other: &Value) -> bool
```

*trait implementation; see the trait's documentation.*

**Calls** (4): [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `pr_str`

**fn** · `pub` · [lines 322–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L322-L326)

```rust
pub fn pr_str(v: &Value) -> String
```

Returns deterministic, readable `pr-str`-style text.

Strings and characters include delimiters or names and escape control
characters.

**Used by** (3): `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L235)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L122)), `fmt` in [lib.rs](clojure-value-src-lib_rs) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L451))  
**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`write_value`](clojure-value-src-lib_rs)  
**Exercised by tests** (13): `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L14)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L13)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L19)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L10)), `interpreters_sharing_a_gensym_counter_never_repeat_a_name` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L114)), `star_ns_names_the_current_or_assigned_namespace` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L142)), `regex_values_are_self_evaluating_and_quote_preserves_their_type` in [regex.rs](clojure-interp-tests-regex_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L20)), `map_pattern_collects_named_reads_defaults_and_whole_name` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L58)), `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L94)), `gensym_names_follow_the_jvm_shapes` in [mod.rs](clojure-interp-tests-unit-gensym-mod_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/gensym/mod.rs#L18)), `readable_escapes_and_debug_formatting_cover_character_boundaries` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L14)), `printing` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L54)) and 1 more  

### `print_str`

**fn** · `pub` · [lines 331–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L331-L335)

```rust
pub fn print_str(v: &Value) -> String
```

Returns deterministic `print`/`str`-style text.

Strings and characters are emitted without reader delimiters.

**Used by** (3): `gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L64)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L204)), `str_of` in [strings.rs](clojure-interp-src-strings_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L71))  
**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`write_value`](clojure-value-src-lib_rs)  
**Exercised by tests** (3): `readable_escapes_and_debug_formatting_cover_character_boundaries` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L15)), `printing` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L55)), `printing_covers_collections_functions_and_escapes` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L182))  

### `write_value`

**fn** · `pub(crate)` · [lines 337–437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L337-L437)

```rust
fn write_value(out: &mut String, v: &Value, readable: bool)
```

*undocumented.*

**Used by** (2): `pr_str` in [lib.rs](clojure-value-src-lib_rs) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L324)), `print_str` in [lib.rs](clojure-value-src-lib_rs) ([L333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L333))  
**Calls** (3): [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `char_name`

**fn** · `pub(crate)` · [lines 439–447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L439-L447)

```rust
fn char_name(c: char) -> String
```

*undocumented.*

### `Value::fmt`

**trait impl method** · `private` · in `impl Debug for Value` · [lines 450–452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L450-L452)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

**Calls** (1): [`pr_str`](clojure-value-src-lib_rs)
