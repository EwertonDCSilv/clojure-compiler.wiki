# `src/stdlib/clojure/core/async/impl/protocols.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure/core/async/impl](stdlib-clojure-core-async-impl) · **Source:** [protocols.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async/impl/protocols.clj) · **Language:** Clojure · **Lines:** 14 · **Functions:** 0 (0 documented)

## Overview

Compiler-owned native `clojure.core.async.impl.protocols` namespace (ADR-0023,
#369).

Unchanged library source requires this namespace and imports its `ReadPort`
interface for `(instance? ReadPort c)`. Natively, `ReadPort` and `WritePort`
are host-class registry entries (ADR-0021) that every channel is an instance
of; the JVM protocols themselves (`take!`, `put!`, `close!` on ports, handlers
and buffers) are not defined, so `satisfies?` on them does not resolve.

## At a glance

- **Defines:** 1 def
- **Used by:** [async.clj](stdlib-clojure-core-async_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async/impl/protocols.clj#L11) | def | `MAX-QUEUE-SIZE` | The most pending puts, or pending takes, one channel accepts, as on the JVM. |

## Items

### `MAX-QUEUE-SIZE`

**def** · `public` · [lines 11–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async/impl/protocols.clj#L11-L13)

```clojure
(def MAX-QUEUE-SIZE …)
```

The most pending puts, or pending takes, one channel accepts, as on the JVM.

**Used by** (1): `check-pending` in [async.clj](stdlib-clojure-core-async_clj) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L117))
