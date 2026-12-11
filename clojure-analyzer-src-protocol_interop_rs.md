# `src/compiler/clojure-analyzer/src/protocol_interop.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [protocol_interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs) · **Language:** Rust · **Lines:** 96 · **Functions:** 4 (4 documented)

## Overview

Protocol methods called through their generated interface (issue #393).

On the JVM, `defprotocol` also generates a Java interface, and code such as
Pedestal's `component->interceptor` calls a method through it with a type hint:
`(.enter ^io.pedestal.interceptor.OnEnter component context)`. Native protocols
have no interface, so `Analyzer::analyze_interop` first asks this module
whether the target of `(.method target args)` is hinted with a protocol of the
program that declares `method`. If so, the form becomes the protocol method call
`(method target args)`, bound directly to the protocol method so a local or
`defn` with the same name cannot capture it. The hint may be qualified (only its
last dotted segment is compared, as protocol names are project-global) or short.

Without a hint, or with a hint that is not a protocol declaring the method, the
host-class registry lowering applies unchanged. Unlike the JVM, a value that
satisfies the protocol through `extend-type` instead of an inline implementation
is accepted rather than raising ClassCastException.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L27) | fn | `hint_name` | The simple class name of the type hint on `form`: `^Name x` or `^{:tag Name} x`, reduced to its last dotted segment; `None` without a hint. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L40) | fn | `tag_symbol` | The symbol under `:tag` in a metadata map, if any. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L56) | fn | `declares_method` | Whether the protocol whose first method id is `first` declares method id `mid`. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L69) | method | `crate::analysis::Analyzer::analyze_protocol_interface_call` | Analyzes `(.method target args)` as a protocol method call when `target` is hinted with a program protocol that declares `method`, or returns `None` to leave t… |

## Items

### `hint_name`

**fn** · `pub(in ::protocol_interop)` · [lines 27–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L27-L37)

```rust
fn hint_name(form: &SForm) -> Option<&str>
```

The simple class name of the type hint on `form`: `^Name x` or
`^{:tag Name} x`, reduced to its last dotted segment; `None` without a hint.

### `tag_symbol`

**fn** · `pub(in ::protocol_interop)` · [lines 40–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L40-L49)

```rust
fn tag_symbol(pairs: &[(SForm, SForm)]) -> Option<&Name>
```

The symbol under `:tag` in a metadata map, if any.

### `declares_method`

**fn** · `pub(in ::protocol_interop)` · [lines 56–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L56-L58)

```rust
fn declares_method(protocols: &HashMap<String, i64>, first: i64, mid: i64) -> bool
```

Whether the protocol whose first method id is `first` declares method id `mid`.

INVARIANT: pass 1 of top-level analysis gives each protocol's methods
consecutive ids in declaration order, so a method belongs to the protocol with
the greatest first id not above its own.

### `crate::analysis::Analyzer::analyze_protocol_interface_call`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 69–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interop.rs#L69-L90)

```rust
pub(crate) fn analyze_protocol_interface_call(
    &mut self,
    method: &str,
    args: &[SForm],
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Analyzes `(.method target args)` as a protocol method call when `target`
is hinted with a program protocol that declares `method`, or returns `None`
to leave the form to the host-class registry. `args` includes the target.

#### Errors

E0103 when the protocol method has no arity for `args`, and analysis errors
of the arguments.
