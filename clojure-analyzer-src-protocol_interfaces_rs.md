# `src/compiler/clojure-analyzer/src/protocol_interfaces.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [protocol_interfaces.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs) · **Language:** Rust · **Lines:** 169 · **Functions:** 9 (9 documented)

## Overview

Protocol interfaces as `extend-type` targets (issue #416).

On the JVM, `defprotocol` also generates a Java interface, and a record that
implements the protocol inline implements that interface. Extending another
protocol to the interface, as `io.pedestal.http.route` extends
`ExpandableRoutes` to `RoutingFragment`, therefore reaches every record that
implements `RoutingFragment` inline. Native protocols have no interface, so this
module rewrites `(extend-type Interface Proto methods...)`, where `Interface`
names a protocol of the program and no record, into one `extend-type` per
record that implements `Interface` inline, before
`crate::records::split_inline_impls` erases the difference between inline and
external implementations.

As on the JVM, a record that implements `Proto` itself (inline or through its
own `extend-type`) keeps that implementation: the interface section for `Proto`
is not copied to it. A type that satisfies `Interface` only through
`extend-type` does not implement the interface and is not reached. An
interface without inline implementors yields no declarations. Names are
compared by their last dotted segment, as protocol and record names are
project-global in the native subset.

## At a glance

- **Defines:** 4 fn, 5 method, 1 struct
- **Used by:** [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) (3), [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (3), [reflection.rs](clojure-analyzer-src-reflection_rs) (3), [top_level.rs](clojure-analyzer-src-top_level_rs) (3), [analysis.rs](clojure-analyzer-src-analysis_rs) (2), [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) (2), [associative.rs](clojure-analyzer-src-destructure-associative_rs) (2), [expand.rs](clojure-analyzer-src-expand_rs) (2), [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) (2), [letfn.rs](clojure-analyzer-src-letfn_rs) (2), [prim_values.rs](clojure-analyzer-src-prim_values_rs) (2), [quote.rs](clojure-analyzer-src-quote_rs) (2) and 7 more files
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (14), [lib.rs](clojure-span-src-lib_rs) (3), [core_names.rs](clojure-analyzer-src-core_names_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-top_level-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-type_names-mod_rs) (2), [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) (1), [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L29) | fn | `expand_interface_targets` | `forms` with every `extend-type` whose target is a protocol interface replaced by the `extend-type` forms of the records that implement it inline. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L43) | struct | `Interfaces` | The program facts the rewrite needs, keyed by short names. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L57) | method | `Interfaces::collect` | Collects protocols, records, inline implementors and direct implementations from the top-level `forms`. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L72) | method | `Interfaces::add_record` | Records `(defrecord Name `fields` Proto methods...)` and its inline protocols. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L85) | method | `Interfaces::add_extension` | Records the protocols that `(extend-type Type Proto methods...)` implements. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L95) | method | `Interfaces::expand` | The replacement of `form` when it extends a protocol interface, or `None`. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L111) | method | `Interfaces::declaration` | `(extend-type record sections...)` for the interface extension `form`, without the sections of protocols `record` implements directly; `None` when no section r… |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L133) | fn | `headed` | The items of list `form` when its head names the core form `head`. |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L144) | fn | `short_symbol` | The last dotted segment of symbol `form`, ignoring its namespace qualifier. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L154) | fn | `protocol_sections` | Splits the tail of an `extend-type` into `(protocol, [protocol method...])` sections, each starting at a protocol symbol and holding the method lists that foll… |

## Items

### `expand_interface_targets`

**fn** · `pub(crate)` · [lines 29–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L29-L39)

```rust
pub(crate) fn expand_interface_targets(forms: &[SForm]) -> Vec<SForm>
```

`forms` with every `extend-type` whose target is a protocol interface replaced
by the `extend-type` forms of the records that implement it inline.

**Used by** (1): `analyze_expanded` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L58))  
**Calls** (3): [`Interfaces`](clojure-analyzer-src-protocol_interfaces_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `expand_source` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L7))  

### `Interfaces`

**struct** · `pub(in ::protocol_interfaces)` · [lines 43–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L43-L52)

```rust
struct Interfaces
```

The program facts the rewrite needs, keyed by short names.

**Used by** (2): `expand_interface_targets` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L30)), `(top level)` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L54))  

| Member | Description |
| --- | --- |
| `protocols` | Names declared by `defprotocol`. |
| `records` | Names declared by `defrecord`. |
| `implementors` | Protocol name → records that implement it inline, in source order. |
| `direct` | `(type, protocol)` pairs implemented directly, inline or by `extend-type`. |

### `Interfaces::collect`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 57–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L57-L69)

```rust
fn collect(forms: &[SForm]) -> Self
```

Collects protocols, records, inline implementors and direct
implementations from the top-level `forms`.

**Used by** (36): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L157)), `analyze_seq` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L522)), `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L226)), `catch_handler` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L271)), `first_parameter_error` in [destructure.rs](clojure-analyzer-src-destructure_rs) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure.rs#L261)), `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L80)), `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L166)), `expand_all` in [expand.rs](clojure-analyzer-src-expand_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L33)), `expand` in [expand.rs](clojure-analyzer-src-expand_rs) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L135)), `rewrite_methods` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L63)), `rewrite_body` in [fn_conditions.rs](clojure-analyzer-src-fn_conditions_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/fn_conditions.rs#L93)), `of_ns_form` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L86)) and 24 more  
**Calls** (4): [`add_extension`](clojure-analyzer-src-protocol_interfaces_rs), [`add_record`](clojure-analyzer-src-protocol_interfaces_rs), [`headed`](clojure-analyzer-src-protocol_interfaces_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (17): `handler` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L25)), `try_splits_body_catches_and_finally_in_order` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L48)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L10)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L230)), `extend_protocol_distinguishes_literal_nil_from_a_record_named_nil` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L123)), `a_record_name_as_a_value_is_its_dispatch_key_unless_shadowed` in [mod.rs](clojure-analyzer-tests-unit-lib-mod_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/lib/mod.rs#L161)), `expand_source` in [mod.rs](clojure-analyzer-tests-unit-protocol_interfaces-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interfaces/mod.rs#L10)), `a_method_belongs_to_the_protocol_with_the_greatest_first_id_below_it` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L37)), `fields` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L10)), `split_source` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L10)), `factories` in [mod.rs](clojure-analyzer-tests-unit-records-mod_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/records/mod.rs#L37)), `cases` in [mod.rs](clojure-analyzer-tests-unit-regex_dialect-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/regex_dialect/mod.rs#L52)) and 5 more  

### `Interfaces::add_record`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 72–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L72-L82)

```rust
fn add_record(&mut self, items: &[SForm])
```

Records `(defrecord Name `fields` Proto methods...)` and its inline protocols.

**Used by** (1): `collect` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L63))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Interfaces::add_extension`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 85–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L85-L92)

```rust
fn add_extension(&mut self, items: &[SForm])
```

Records the protocols that `(extend-type Type Proto methods...)` implements.

**Used by** (1): `collect` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L65))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `Interfaces::expand`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 95–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L95-L106)

```rust
fn expand(&self, form: &SForm) -> Option<Vec<SForm>>
```

The replacement of `form` when it extends a protocol interface, or `None`.

**Calls** (6): [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`declaration`](clojure-analyzer-src-protocol_interfaces_rs), [`headed`](clojure-analyzer-src-protocol_interfaces_rs), [`protocol_sections`](clojure-analyzer-src-protocol_interfaces_rs), [`short_symbol`](clojure-analyzer-src-protocol_interfaces_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Interfaces::declaration`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 111–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L111-L129)

```rust
fn declaration(
    &self,
    record: &str,
    form: &SForm,
    sections: &[(String, Vec<SForm>)],
) -> Option<SForm>
```

`(extend-type record sections...)` for the interface extension `form`,
without the sections of protocols `record` implements directly; `None`
when no section remains.

**Used by** (1): `expand` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L104))  
**Calls** (5): [`headed`](clojure-analyzer-src-protocol_interfaces_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `headed`

**fn** · `pub(in ::protocol_interfaces)` · [lines 133–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L133-L141)

```rust
fn headed<'f>(form: &'f SForm, head: &str) -> Option<&'f [SForm]>
```

The items of list `form` when its head names the core form `head`.

**Used by** (3): `collect` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L60)), `expand` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L96)), `declaration` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L117))  
**Calls** (4): [`names_form`](clojure-analyzer-src-core_names_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `short_symbol`

**fn** · `pub(in ::protocol_interfaces)` · [lines 144–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L144-L149)

```rust
fn short_symbol(form: &SForm) -> Option<String>
```

The last dotted segment of symbol `form`, ignoring its namespace qualifier.

**Used by** (2): `expand` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L98)), `protocol_sections` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L157))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `protocol_sections`

**fn** · `pub(in ::protocol_interfaces)` · [lines 154–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L154-L164)

```rust
fn protocol_sections(tail: &[SForm]) -> Vec<(String, Vec<SForm>)>
```

Splits the tail of an `extend-type` into `(protocol, [protocol method...])`
sections, each starting at a protocol symbol and holding the method lists that
follow it.

**Used by** (1): `expand` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L102))  
**Calls** (2): [`short_symbol`](clojure-analyzer-src-protocol_interfaces_rs), [`SForm`](clojure-syntax-src-lib_rs)
