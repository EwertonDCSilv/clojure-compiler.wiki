# `src/stdlib/clojure/core/async.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/clojure/core](stdlib-clojure-core) · **Source:** [async.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj) · **Language:** Clojure · **Lines:** 311 · **Functions:** 25 (25 documented)

## Overview

Compiler-owned native `clojure.core.async` namespace: the single-threaded
subset of ADR-0023 (#369).

A channel is a host object of class
`clojure.core.async.impl.channels.ManyToManyChannel` (an instance of `ReadPort`
and `WritePort`) whose slot 0 holds its state map: `:capacity` (0 for an
unbuffered channel), `:buffer`, `:takes` (pending take callbacks), `:puts`
(pending `[value callback]` pairs) and `:closed?`; the three queues are
PersistentQueues.

There are no threads. Callbacks that the JVM would run on its dispatch pool are
appended to one FIFO dispatch queue, which runs only at yield points: `<!!`
and `>!!` run it until their own operation completes, and the compiled program
runs it to empty after its last top-level form (`__run-pending!`). A yield
point that empties the queue without completing throws IllegalStateException
(deadlock) rather than hanging.

`go` is not a function: the analyzer rewrites each `(go body...)` in
continuation-passing style into calls of `__go`, `__take`, `__put` and
`__bounce` (see the analyzer's `go_blocks` module). `<!` and `>!` called
outside `go` throw the JVM's assertion message. Not provided: `thread`,
`alts!`, `timeout`, buffer constructors, transducers, `pipe`, `mult`, `pub`,
`mix` and `pipeline`; their names do not resolve. Dynamic bindings are not
captured by `go` or callbacks: a dispatched function sees the bindings in
effect when it runs.

## At a glance

- **Defines:** 1 def, 14 defn, 11 defn-
- **Entry points** (public or exported): `__run-pending!`, `chan`, `put!`, `take!`, `close!`, `<!!`, `>!!`, `<!`, `>!`, `go`, `__go`, `__take`, `__put`, `__bounce`
- **Depends on:** [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) (33), [protocols.clj](stdlib-clojure-core-async-impl-protocols_clj) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L35) | def | `dispatch-queue` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L38) | defn- | `dispatch!` | Appends the zero-argument function `f` to the dispatch queue and returns nil. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L44) | defn- | `report-uncaught` | Prints `e` to `*err*` as the JVM's default handler does for an exception that escapes a dispatch thread (first line only; there is no stack trace). |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L51) | defn- | `run-next!` | Runs the oldest queued function, reporting an exception that escapes it, and returns true; returns false when the queue is empty. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L66) | defn- | `run-until!` | Runs queued functions until `(done?)` is true. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L79) | defn | `__run-pending!` | Internal: runs the dispatch queue until it is empty. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L89) | defn- | `channel-state` | The state map of channel `port`. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L94) | defn- | `set-channel-state!` | Replaces the state map of channel `port` with `state`. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L99) | defn | `chan` | Returns a new channel: unbuffered with no argument or `0`, else with a fixed buffer of `n` items. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L115) | defn- | `check-pending` | Throws the JVM's assertion message when `queue` of pending `kind` ("puts" or "takes") already holds MAX-QUEUE-SIZE entries. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L126) | defn- | `complete` | Calls `fn1` with `v` now when `on-caller?`, else queues the call; nil `fn1` is ignored. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L135) | defn- | `offer!` | Delivers the `:val` of put request `req` to the oldest pending take, else buffers it, else queues it as a pending put, given the channel's current state `s`; t… |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L156) | defn | `put!` | Puts `val` on channel `port` without blocking and returns false when `port` is closed, else true, also when the put stays pending. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L175) | defn- | `accept-pending-put!` | Moves the oldest pending put of state `s` into the buffer, when there is one, stores the state and queues the put's callback with true. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L186) | defn- | `take-from-puts!` | Takes the value of the oldest pending put of unbuffered state `s`, queues the put's callback with true and returns the value. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L196) | defn | `take!` | Takes a value from channel `port` without blocking and returns nil. |
| [221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L221) | defn | `close!` | Closes channel `port` and returns nil. |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L233) | defn | `<!!` | Takes a value from channel `port`, running the dispatch queue until one is available, and returns it, or nil once `port` is closed and drained. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L246) | defn | `>!!` | Puts `val` on channel `port`, running the dispatch queue until the put completes, and returns true, or false when `port` is closed. |
| [261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L261) | defn | `<!` | Parking take; valid only inside `go`, where the compiler rewrites it. |
| [268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L268) | defn | `>!` | Parking put; valid only inside `go`, where the compiler rewrites it. |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L275) | defn | `go` | Placeholder for the `go` macro, which the compiler rewrites; it exists so that `:refer [go]` resolves. |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L282) | defn | `__go` | Internal target of `go`: queues `(body k)`, where `k` puts the body's value on a new channel of size one and closes it, and returns that channel. |
| [294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L294) | defn | `__take` | Internal target of `<!` inside `go`: takes from `port` and continues with `k` through the dispatch queue, so long `go` loops do not grow the stack. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L300) | defn | `__put` | Internal target of `>!` inside `go`: puts `val` on `port` and continues with `k` through the dispatch queue. |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L306) | defn | `__bounce` | Internal target of `recur` in a `go` loop that parks: runs `thunk` through the dispatch queue, so each iteration starts on an empty stack. |

## Items

### `dispatch-queue`

**def** · `private` · [lines 35–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L35-L36)

```clojure
(def dispatch-queue …)
```

*undocumented.*

**Used by** (2): `dispatch!` in [async.clj](stdlib-clojure-core-async_clj) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L41)), `run-next!` in [async.clj](stdlib-clojure-core-async_clj) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L55))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `dispatch!`

**defn-** · `private` · [lines 38–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L38-L42)

```clojure
(defn- dispatch! [f])
```

Appends the zero-argument function `f` to the dispatch queue and returns nil.

**Used by** (5): `complete` in [async.clj](stdlib-clojure-core-async_clj) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L133)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L145)), `close!` in [async.clj](stdlib-clojure-core-async_clj) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L230)), `__go` in [async.clj](stdlib-clojure-core-async_clj) ([L287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L287)), `__bounce` in [async.clj](stdlib-clojure-core-async_clj) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L310))  
**Calls** (2): [`swap!`](clojure-native-cli-src-core_compiled_clj), [`dispatch-queue`](stdlib-clojure-core-async_clj)  

### `report-uncaught`

**defn-** · `private` · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L44-L49)

```clojure
(defn- report-uncaught [e])
```

Prints `e` to `*err*` as the JVM's default handler does for an exception that
escapes a dispatch thread (first line only; there is no stack trace).

**Used by** (1): `run-next!` in [async.clj](stdlib-clojure-core-async_clj) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L63))  

### `run-next!`

**defn-** · `private` · [lines 51–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L51-L64)

```clojure
(defn- run-next! [])
```

Runs the oldest queued function, reporting an exception that escapes it, and
returns true; returns false when the queue is empty.

**Used by** (2): `run-until!` in [async.clj](stdlib-clojure-core-async_clj) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L74)), `__run-pending!` in [async.clj](stdlib-clojure-core-async_clj) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L84))  
**Calls** (5): [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`reset!`](clojure-native-cli-src-core_compiled_clj), [`dispatch-queue`](stdlib-clojure-core-async_clj), [`report-uncaught`](stdlib-clojure-core-async_clj)  

### `run-until!`

**defn-** · `private` · [lines 66–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L66-L77)

```clojure
(defn- run-until! [done? op])
```

Runs queued functions until `(done?)` is true. Throws IllegalStateException
naming operation `op` when the queue empties first, since no queued work can
complete the operation (deadlock).

**Used by** (2): `<!!` in [async.clj](stdlib-clojure-core-async_clj) ([L243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L243)), `>!!` in [async.clj](stdlib-clojure-core-async_clj) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L256))  
**Calls** (2): [`complete`](stdlib-clojure-core-async_clj), [`run-next!`](stdlib-clojure-core-async_clj)  

### `__run-pending!`

**defn** · `public` · [lines 79–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L79-L85)

```clojure
(defn __run-pending! [])
```

Internal: runs the dispatch queue until it is empty. The compiled program calls
it after its last top-level form when it loads this namespace (ADR-0023).

**Calls** (1): [`run-next!`](stdlib-clojure-core-async_clj)  

### `channel-state`

**defn-** · `private` · [lines 89–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L89-L92)

```clojure
(defn- channel-state [port])
```

The state map of channel `port`.

**Used by** (3): `put!` in [async.clj](stdlib-clojure-core-async_clj) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L168)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L203)), `close!` in [async.clj](stdlib-clojure-core-async_clj) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L226))  

### `set-channel-state!`

**defn-** · `private` · [lines 94–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L94-L97)

```clojure
(defn- set-channel-state! [port state])
```

Replaces the state map of channel `port` with `state`.

**Used by** (5): `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L144)), `accept-pending-put!` in [async.clj](stdlib-clojure-core-async_clj) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L181)), `take-from-puts!` in [async.clj](stdlib-clojure-core-async_clj) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L192)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L218)), `close!` in [async.clj](stdlib-clojure-core-async_clj) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L228))  

### `chan`

**defn** · `public` · [lines 99–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L99-L113)

```clojure
(defn chan [])
(defn chan [n])
```

Returns a new channel: unbuffered with no argument or `0`, else with a fixed
buffer of `n` items. Buffer objects (`dropping-buffer`, `sliding-buffer`) and
transducers are not supported natively.

**Used by** (1): `__go` in [async.clj](stdlib-clojure-core-async_clj) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L286))  
**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `check-pending`

**defn-** · `private` · [lines 115–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L115-L124)

```clojure
(defn- check-pending [queue kind])
```

Throws the JVM's assertion message when `queue` of pending `kind` ("puts" or
"takes") already holds MAX-QUEUE-SIZE entries.

**Used by** (2): `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L153)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L217))  
**Calls** (2): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`MAX-QUEUE-SIZE`](stdlib-clojure-core-async-impl-protocols_clj)  

### `complete`

**defn-** · `private` · [lines 126–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L126-L133)

```clojure
(defn- complete [fn1 v on-caller?])
```

Calls `fn1` with `v` now when `on-caller?`, else queues the call; nil `fn1` is
ignored.

**Used by** (6): `run-until!` in [async.clj](stdlib-clojure-core-async_clj) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L69)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L146)), `put!` in [async.clj](stdlib-clojure-core-async_clj) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L170)), `accept-pending-put!` in [async.clj](stdlib-clojure-core-async_clj) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L184)), `take-from-puts!` in [async.clj](stdlib-clojure-core-async_clj) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L193)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L208))  
**Calls** (1): [`dispatch!`](stdlib-clojure-core-async_clj)  

### `offer!`

**defn-** · `private` · [lines 135–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L135-L154)

```clojure
(defn- offer! [port s {:keys [val fn1 on-caller?]}])
```

Delivers the `:val` of put request `req` to the oldest pending take, else
buffers it, else queues it as a pending put, given the channel's current state
`s`; the request's `:fn1` then receives true as `complete` does.

**Used by** (1): `put!` in [async.clj](stdlib-clojure-core-async_clj) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L172))  
**Calls** (8): [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`update`](clojure-native-cli-src-core_compiled_clj), [`val`](clojure-native-cli-src-core_compiled_clj), [`check-pending`](stdlib-clojure-core-async_clj), [`complete`](stdlib-clojure-core-async_clj), [`dispatch!`](stdlib-clojure-core-async_clj), [`set-channel-state!`](stdlib-clojure-core-async_clj)  

### `put!`

**defn** · `public` · [lines 156–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L156-L173)

```clojure
(defn put! [port val])
(defn put! [port val fn1])
(defn put! [port val fn1 on-caller?])
```

Puts `val` on channel `port` without blocking and returns false when `port` is
closed, else true, also when the put stays pending. `fn1`, if given, receives
that result: now when the put completes at once and `on-caller?` (default
true), else later through the dispatch queue. Putting nil throws
IllegalArgumentException; more than 1024 pending puts throw the JVM's assertion
message.

**Used by** (3): `>!!` in [async.clj](stdlib-clojure-core-async_clj) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L253)), `__go` in [async.clj](stdlib-clojure-core-async_clj) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L290)), `__put` in [async.clj](stdlib-clojure-core-async_clj) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L304))  
**Calls** (4): [`val`](clojure-native-cli-src-core_compiled_clj), [`channel-state`](stdlib-clojure-core-async_clj), [`complete`](stdlib-clojure-core-async_clj), [`offer!`](stdlib-clojure-core-async_clj)  

### `accept-pending-put!`

**defn-** · `private` · [lines 175–184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L175-L184)

```clojure
(defn- accept-pending-put! [port s])
```

Moves the oldest pending put of state `s` into the buffer, when there is one,
stores the state and queues the put's callback with true.

**Used by** (1): `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L207))  
**Calls** (6): [`into`](clojure-native-cli-src-core_compiled_clj), [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`val`](clojure-native-cli-src-core_compiled_clj), [`complete`](stdlib-clojure-core-async_clj), [`set-channel-state!`](stdlib-clojure-core-async_clj)  

### `take-from-puts!`

**defn-** · `private` · [lines 186–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L186-L194)

```clojure
(defn- take-from-puts! [port s])
```

Takes the value of the oldest pending put of unbuffered state `s`, queues the
put's callback with true and returns the value.

**Used by** (1): `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L211))  
**Calls** (5): [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`val`](clojure-native-cli-src-core_compiled_clj), [`complete`](stdlib-clojure-core-async_clj), [`set-channel-state!`](stdlib-clojure-core-async_clj)  

### `take!`

**defn** · `public` · [lines 196–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L196-L219)

```clojure
(defn take! [port fn1])
(defn take! [port fn1 on-caller?])
```

Takes a value from channel `port` without blocking and returns nil. `fn1`
receives the value, or nil once `port` is closed and drained: now when a value
is available and `on-caller?` (default true), else later through the dispatch
queue. More than 1024 pending takes throw the JVM's assertion message.

**Used by** (2): `<!!` in [async.clj](stdlib-clojure-core-async_clj) ([L240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L240)), `__take` in [async.clj](stdlib-clojure-core-async_clj) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L298))  
**Calls** (9): [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`update`](clojure-native-cli-src-core_compiled_clj), [`accept-pending-put!`](stdlib-clojure-core-async_clj), [`channel-state`](stdlib-clojure-core-async_clj), [`check-pending`](stdlib-clojure-core-async_clj), [`complete`](stdlib-clojure-core-async_clj), [`set-channel-state!`](stdlib-clojure-core-async_clj), [`take-from-puts!`](stdlib-clojure-core-async_clj)  

### `close!`

**defn** · `public` · [lines 221–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L221-L231)

```clojure
(defn close! [port])
```

Closes channel `port` and returns nil. Buffered values and pending puts can
still be taken; pending takes receive nil through the dispatch queue. Closing a
closed channel does nothing.

**Calls** (3): [`channel-state`](stdlib-clojure-core-async_clj), [`dispatch!`](stdlib-clojure-core-async_clj), [`set-channel-state!`](stdlib-clojure-core-async_clj)  

### `<!!`

**defn** · `public` · [lines 233–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L233-L244)

```clojure
(defn <!! [port])
```

Takes a value from channel `port`, running the dispatch queue until one is
available, and returns it, or nil once `port` is closed and drained. Throws
IllegalStateException when the queue empties first (deadlock).

**Calls** (4): [`volatile!`](clojure-native-cli-src-core_compiled_clj), [`vreset!`](clojure-native-cli-src-core_compiled_clj), [`run-until!`](stdlib-clojure-core-async_clj), [`take!`](stdlib-clojure-core-async_clj)  

### `>!!`

**defn** · `public` · [lines 246–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L246-L257)

```clojure
(defn >!! [port val])
```

Puts `val` on channel `port`, running the dispatch queue until the put
completes, and returns true, or false when `port` is closed. Throws
IllegalStateException when the queue empties first (deadlock).

**Calls** (5): [`val`](clojure-native-cli-src-core_compiled_clj), [`volatile!`](clojure-native-cli-src-core_compiled_clj), [`vreset!`](clojure-native-cli-src-core_compiled_clj), [`put!`](stdlib-clojure-core-async_clj), [`run-until!`](stdlib-clojure-core-async_clj)  

### `<!`

**defn** · `public` · [lines 261–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L261-L266)

```clojure
(defn <! [_port])
```

Parking take; valid only inside `go`, where the compiler rewrites it. Called
elsewhere it throws the JVM's assertion message.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `>!`

**defn** · `public` · [lines 268–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L268-L273)

```clojure
(defn >! [_port _val])
```

Parking put; valid only inside `go`, where the compiler rewrites it. Called
elsewhere it throws the JVM's assertion message.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `go`

**defn** · `public` · [lines 275–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L275-L280)

```clojure
(defn go [& _body])
```

Placeholder for the `go` macro, which the compiler rewrites; it exists so that
`:refer [go]` resolves. Calling it as a function throws.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `__go`

**defn** · `public` · [lines 282–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L282-L292)

```clojure
(defn __go [body])
```

Internal target of `go`: queues `(body k)`, where `k` puts the body's value on
a new channel of size one and closes it, and returns that channel.

**Calls** (4): [`some?`](clojure-native-cli-src-core_compiled_clj), [`chan`](stdlib-clojure-core-async_clj), [`dispatch!`](stdlib-clojure-core-async_clj), [`put!`](stdlib-clojure-core-async_clj)  

### `__take`

**defn** · `public` · [lines 294–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L294-L298)

```clojure
(defn __take [port k])
```

Internal target of `<!` inside `go`: takes from `port` and continues with `k`
through the dispatch queue, so long `go` loops do not grow the stack.

**Calls** (1): [`take!`](stdlib-clojure-core-async_clj)  

### `__put`

**defn** · `public` · [lines 300–304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L300-L304)

```clojure
(defn __put [port val k])
```

Internal target of `>!` inside `go`: puts `val` on `port` and continues with `k`
through the dispatch queue.

**Calls** (2): [`val`](clojure-native-cli-src-core_compiled_clj), [`put!`](stdlib-clojure-core-async_clj)  

### `__bounce`

**defn** · `public` · [lines 306–310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/clojure/core/async.clj#L306-L310)

```clojure
(defn __bounce [thunk])
```

Internal target of `recur` in a `go` loop that parks: runs `thunk` through the
dispatch queue, so each iteration starts on an empty stack.

**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`dispatch!`](stdlib-clojure-core-async_clj)
