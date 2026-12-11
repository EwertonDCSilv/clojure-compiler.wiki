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

### `Interfaces`

**struct** · `pub(in ::protocol_interfaces)` · [lines 43–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L43-L52)

```rust
struct Interfaces
```

The program facts the rewrite needs, keyed by short names.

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

### `Interfaces::add_record`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 72–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L72-L82)

```rust
fn add_record(&mut self, items: &[SForm])
```

Records `(defrecord Name `fields` Proto methods...)` and its inline protocols.

### `Interfaces::add_extension`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 85–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L85-L92)

```rust
fn add_extension(&mut self, items: &[SForm])
```

Records the protocols that `(extend-type Type Proto methods...)` implements.

### `Interfaces::expand`

**method** · `pub(in ::protocol_interfaces)` · in `impl Interfaces` · [lines 95–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L95-L106)

```rust
fn expand(&self, form: &SForm) -> Option<Vec<SForm>>
```

The replacement of `form` when it extends a protocol interface, or `None`.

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

### `headed`

**fn** · `pub(in ::protocol_interfaces)` · [lines 133–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L133-L141)

```rust
fn headed<'f>(form: &'f SForm, head: &str) -> Option<&'f [SForm]>
```

The items of list `form` when its head names the core form `head`.

### `short_symbol`

**fn** · `pub(in ::protocol_interfaces)` · [lines 144–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L144-L149)

```rust
fn short_symbol(form: &SForm) -> Option<String>
```

The last dotted segment of symbol `form`, ignoring its namespace qualifier.

### `protocol_sections`

**fn** · `pub(in ::protocol_interfaces)` · [lines 154–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L154-L164)

```rust
fn protocol_sections(tail: &[SForm]) -> Vec<(String, Vec<SForm>)>
```

Splits the tail of an `extend-type` into `(protocol, [protocol method...])`
sections, each starting at a protocol symbol and holding the method lists that
follow it.
