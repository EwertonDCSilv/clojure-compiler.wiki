# `src/compiler/clojure-codegen/runtime/100_exceptions.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [100_exceptions.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c) · **Language:** C · **Lines:** 138 · **Functions:** 10 (5 documented)

## Overview

Native throw and try/catch/finally control flow.

setjmp/longjmp remain entirely inside cljn_try; generated Cranelift frames do
not contain setjmp state. Throw unwinds to the nearest Handler, which restores
both shadow-stack depth and no-GC nesting before invoking user handlers.

ABI: body, catch, and finally are closures using (self, argc, argv).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L12) | c function | `call_fn0` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L15) | c function | `call_fn1` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L21) | c function | `call_fn2` | *undocumented* |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L27) | c function | `call_fn3` | *undocumented* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L33) | struct | `Handler` | *undocumented* |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L48) | c function | `cljn_throw` | Throw tagged Value `v` to the nearest active handler. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L66) | c function | `try_finally_rethrow` | Run `finally` and rethrow the in-flight exception `ex`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L75) | c function | `try_restore` | Unwind bookkeeping after a longjmp to handler `h`: pop it and restore the shadow-stack depth and no-GC nesting saved when it was installed. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L87) | c function | `try_guarded_catch` | Call `catch` with `ex` so that `finally` (non-nil) still runs when the catch throws, including the rethrow of a typed catch whose classes do not match. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L109) | c function | `cljn_try` | Invoke body with optional catch and finally closures. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L137) | c function | `gc_mark_exceptions` | *undocumented* |

## Items

### `call_fn0`

**c function** · `static` · [lines 12–14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L12-L14)

```c
static Value call_fn0(Value f)
```

*undocumented.*

### `call_fn1`

**c function** · `static` · [lines 15–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L15-L20)

```c
static Value call_fn1(Value f, Value a)
```

*undocumented.*

### `call_fn2`

**c function** · `static` · [lines 21–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L21-L26)

```c
static Value call_fn2(Value f, Value a, Value b)
```

*undocumented.*

### `call_fn3`

**c function** · `static` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L27-L32)

```c
static Value call_fn3(Value f, Value a, Value b, Value c)
```

*undocumented.*

### `Handler`

**struct** · [lines 33–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L33-L38)

```c
typedef struct Handler
```

*undocumented.*

### `cljn_throw`

**c function** · `extern` · [lines 48–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L48-L58)

```c
Value cljn_throw(Value v)
```

Throw tagged Value `v` to the nearest active handler.

Never returns normally when a handler exists. Without a handler, prints the
value and terminates. GC: exception_value is a permanent in-flight root.

### `try_finally_rethrow`

**c function** · `static` · [lines 66–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L66-L71)

```c
static Value try_finally_rethrow(Value finally, Value ex)
```

Run `finally` and rethrow the in-flight exception `ex`.

GC: `ex` stays rooted on the shadow stack while `finally` runs, since a throw
caught inside `finally` replaces exception_value. Never returns.

### `try_restore`

**c function** · `static` · [lines 75–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L75-L79)

```c
static void try_restore(const Handler *h)
```

Unwind bookkeeping after a longjmp to handler `h`: pop it and restore the
shadow-stack depth and no-GC nesting saved when it was installed.

### `try_guarded_catch`

**c function** · `static` · [lines 87–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L87-L100)

```c
static Value try_guarded_catch(Value catch, Value ex, Value finally)
```

Call `catch` with `ex` so that `finally` (non-nil) still runs when the catch
throws, including the rethrow of a typed catch whose classes do not match.
Returns the catch result (the caller then runs `finally`); when the catch
throws, runs `finally` and rethrows.

### `cljn_try`

**c function** · `extern` · [lines 109–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L109-L136)

```c
Value cljn_try(Value body, Value catch, Value finally)
```

Invoke body with optional catch and finally closures.

Catch receives the thrown Value. Finally runs after normal or caught exit, and
before the rethrow when there is no catch or the catch throws. Restores GC
bookkeeping on longjmp and returns the body/catch result.

### `gc_mark_exceptions`

**c function** · `static` · [lines 137–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L137)

```c
static void gc_mark_exceptions(void)
```

*undocumented.*
