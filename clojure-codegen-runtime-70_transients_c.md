# `src/compiler/clojure-codegen/runtime/70_transients.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [70_transients.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c) · **Language:** C · **Lines:** 158 · **Functions:** 6 (5 documented)

## Overview

Batched mutation through transient collections.

A transient vector shares the persistent trie and mutates only nodes carrying
its unique edit token; other nodes copy on first write. Map/set transients are
mutable boxes around persistent values. persistent! invalidates vector
ownership and returns a wrapper sharing the frozen trie.

INVARIANT: mutation after vector persistent! is rejected. The analyzer only
threads transient receivers along uniqueness-proven paths.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L14) | c function | `cljn_transient` | Convert a persistent collection to its transient representation. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L38) | c function | `tv_check` | *undocumented* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L47) | c function | `cljn_conj_bang` | Mutate transient `t` by adjoining `x` and return the same transient. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L92) | c function | `cljn_assoc_bang` | Mutate one transient association and return the same transient. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L122) | c function | `cljn_dissoc_bang` | Remove a key from a boxed transient map and return the same box. |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L137) | c function | `cljn_persistent_bang` | Freeze a transient and return its persistent value. |

## Items

### `cljn_transient`

**c function** · `extern` · [lines 14–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L14-L37)

```c
Value cljn_transient(Value coll)
```

Convert a persistent collection to its transient representation. O(1).

### `tv_check`

**c function** · `static` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L38-L40)

```c
static void tv_check(TVec *tv, const char *op)
```

*undocumented.*

### `cljn_conj_bang`

**c function** · `extern` · [lines 47–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L47-L89)

```c
Value cljn_conj_bang(Value t, Value x)
```

Mutate transient `t` by adjoining `x` and return the same transient.

Complexity: amortized O(1) for vectors. Invalid receivers or invalidated
vector tokens terminate through the fatal path.

### `cljn_assoc_bang`

**c function** · `extern` · [lines 92–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L92-L120)

```c
Value cljn_assoc_bang(Value t, Value k, Value v)
```

Mutate one transient association and return the same transient. O(log32 n)
for vectors; boxed collections delegate to persistent association.

### `cljn_dissoc_bang`

**c function** · `extern` · [lines 122–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L122-L130)

```c
Value cljn_dissoc_bang(Value t, Value k)
```

Remove a key from a boxed transient map and return the same box.

### `cljn_persistent_bang`

**c function** · `extern` · [lines 137–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/70_transients.c#L137-L157)

```c
Value cljn_persistent_bang(Value t)
```

Freeze a transient and return its persistent value.

Vector freezing is O(1) and invalidates the edit token. Boxed map/set
transients return their inner persistent collection.
