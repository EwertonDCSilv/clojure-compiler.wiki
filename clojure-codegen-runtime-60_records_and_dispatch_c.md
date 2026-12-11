# `src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [60_records_and_dispatch.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c) · **Language:** C · **Lines:** 318 · **Functions:** 22 (21 documented)

## Overview

Records, protocol/capability dispatch, and generic collection operations.

Protocol entries are process-lifetime allocations keyed by raw method ID and
structural type key. The GC treats keys and implementations as permanent
roots. Generic collection functions select built-in tags before consulting
registered capabilities.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L11) | c function | `cljn_make_record` | Allocate a record from rooted type-name and backing-map Values. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L18) | c function | `cljn_record_type` | Return a record's type-name Value; does not allocate. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L20) | c function | `cljn_record_map` | Return a record's persistent backing map; does not allocate. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L23) | struct | `MethodEntry` | Entries are process-lifetime malloc allocations and permanent GC roots. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L33) | c function | `cljn_type_key` | Return the stable dispatch key for a Value. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L60) | c function | `cljn_register_method` | Register `(method_id, key) -> impl`, shadowing older identical entries. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L69) | c function | `cljn_lookup_method` | Look up a registered implementation, returning NIL when absent. |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L76) | enum | `(anonymous)` | Protocol dispatch keys with a fallback role (#462). |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L90) | c function | `cljn_lookup_protocol` | Look up the protocol implementation of method `method_id` for type key `key` (from cljn_type_key), as the JVM resolves extend-protocol (#462): the exact key fi… |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L104) | c function | `cljn_no_method` | Emit a Portuguese missing-protocol diagnostic and terminate the process. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L108) | c function | `gc_mark_method_table` | *undocumented* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L117) | c function | `cljn_get` | Generic associative lookup; returns NIL for absent keys or unsupported types. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L140) | c function | `cljn_contains` | Return tagged boolean key/index membership across supported collections. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L162) | c function | `cljn_get_or` | Associative lookup returning `nf` when `key` is absent: `(get coll key nf)`. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L176) | c function | `cljn_conj` | Add `x` according to the collection's semantics. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L215) | c function | `cljn_assoc` | Associate one key/value pair through built-in or registered capability. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L241) | c function | `nth_builtin` | Built-in indexed lookup returns element, MNOTFOUND, or unsupported sentinel. |
| [257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L257) | c function | `cljn_nth` | Indexed lookup with fatal errors for invalid index, bounds, or receiver. |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L269) | c function | `cljn_nth_or` | Indexed lookup returning `nf` only for a valid out-of-bounds index. |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L283) | c function | `cljn_fnp` | `(fn? |
| [287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L287) | c function | `cljn_sortedp` | `(sorted? |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L291) | c function | `cljn_setp` | `(set? |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L305) | c function | `cljn_satisfies` | `(satisfies? |
| [317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L317) | c function | `cljn_gensym_next` | The next number for `gensym`, as a tagged fixnum. |

## Items

### `cljn_make_record`

**c function** · `extern` · [lines 11–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L11-L16)

```c
Value cljn_make_record(Value type_name, Value map)
```

Allocate a record from rooted type-name and backing-map Values. O(1).

### `cljn_record_type`

**c function** · `extern` · [lines 18–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L18)

```c
Value cljn_record_type(Value r)
```

Return a record's type-name Value; does not allocate.

### `cljn_record_map`

**c function** · `extern` · [lines 20–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L20)

```c
Value cljn_record_map(Value r)
```

Return a record's persistent backing map; does not allocate.

### `MethodEntry`

**struct** · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L23-L28)

```c
typedef struct MethodEntry
```

Entries are process-lifetime malloc allocations and permanent GC roots.

### `cljn_type_key`

**c function** · `extern` · [lines 33–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L33-L53)

```c
Value cljn_type_key(Value v)
```

Return the stable dispatch key for a Value.
ABI: fixnum keys must match analyzer key_for and core capability IDs.

### `cljn_register_method`

**c function** · `extern` · [lines 60–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L60-L67)

```c
void cljn_register_method(Value method_id, Value key, Value impl)
```

Register `(method_id, key) -> impl`, shadowing older identical entries.

Ownership: the MethodEntry lives until process exit. GC: key and impl become
permanent roots. Allocation failure follows the fatal runtime path.

### `cljn_lookup_method`

**c function** · `extern` · [lines 69–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L69-L73)

```c
Value cljn_lookup_method(Value method_id, Value key)
```

Look up a registered implementation, returning NIL when absent. O(entries).

### `(anonymous)`

**enum** · [lines 76–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L76-L80)

```c
enum
```

Protocol dispatch keys with a fallback role (#462). ABI: they match
`dispatch_code` in clojure-analyzer/src/type_names.rs.

### `cljn_lookup_protocol`

**c function** · `extern` · [lines 90–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L90-L102)

```c
Value cljn_lookup_protocol(Value method_id, Value key)
```

Look up the protocol implementation of method `method_id` for type key `key`
(from cljn_type_key), as the JVM resolves extend-protocol (#462): the exact
key first; for a record without its own implementation, the `java.util.Map`
one, as records are maps; then, for any key but nil's, the `Object` one.
Returns NIL when none applies. Multimethods and core capabilities keep the
exact cljn_lookup_method. Does not allocate. O(entries).
ABI: counterpart `lookup_protocol` in clojure-codegen/src/runtime_abi.rs.

### `cljn_no_method`

**c function** · `extern` · [lines 104–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L104-L107)

```c
void cljn_no_method(Value method_id)
```

Emit a Portuguese missing-protocol diagnostic and terminate the process.

### `gc_mark_method_table`

**c function** · `static` · [lines 108–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L108-L113)

```c
static void gc_mark_method_table(void)
```

*undocumented.*

### `cljn_get`

**c function** · `extern` · [lines 117–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L117-L138)

```c
Value cljn_get(Value coll, Value key)
```

Generic associative lookup; returns NIL for absent keys or unsupported types.

### `cljn_contains`

**c function** · `extern` · [lines 140–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L140-L152)

```c
Value cljn_contains(Value coll, Value key)
```

Return tagged boolean key/index membership across supported collections.

### `cljn_get_or`

**c function** · `extern` · [lines 162–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L162-L167)

```c
Value cljn_get_or(Value coll, Value key, Value nf)
```

Associative lookup returning `nf` when `key` is absent: `(get coll key nf)`.

Accepts every receiver of cljn_get/cljn_contains; nil and unsupported values
return `nf`. A present key whose value is nil or false returns that value.
Does not allocate, so inputs need no extra rooting; never throws.
ABI: counterpart `p_get_or` in clojure-codegen/src/runtime_abi.rs (ternary).
Complexity: two lookups of the receiver's cljn_get cost.

### `cljn_conj`

**c function** · `extern` · [lines 176–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L176-L205)

```c
Value cljn_conj(Value coll, Value x)
```

Add `x` according to the collection's semantics.

May allocate. Transient receivers are mutated only on the analyzer's unique
threading path. Invalid map entries or unsupported receivers are fatal.

### `cljn_assoc`

**c function** · `extern` · [lines 215–239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L215-L239)

```c
Value cljn_assoc(Value coll, Value k, Value v)
```

Associate one key/value pair through built-in or registered capability.
NIL creates a map. Unsupported receivers terminate through the fatal path.

### `nth_builtin`

**c function** · `static` · [lines 241–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L241-L255)

```c
static Value nth_builtin(Value coll, int64_t i)
```

Built-in indexed lookup returns element, MNOTFOUND, or unsupported sentinel.

### `cljn_nth`

**c function** · `extern` · [lines 257–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L257-L267)

```c
Value cljn_nth(Value coll, Value idx)
```

Indexed lookup with fatal errors for invalid index, bounds, or receiver.

### `cljn_nth_or`

**c function** · `extern` · [lines 269–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L269-L279)

```c
Value cljn_nth_or(Value coll, Value idx, Value nf)
```

Indexed lookup returning `nf` only for a valid out-of-bounds index.

### `cljn_fnp`

**c function** · `extern` · [lines 283–283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L283)

```c
Value cljn_fnp(Value x)
```

`(fn? x)`: tagged true for function objects. Pure; does not allocate.
ABI: counterpart `fnp` in clojure-codegen/src/runtime_abi.rs (issue #290).

### `cljn_sortedp`

**c function** · `extern` · [lines 287–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L287)

```c
Value cljn_sortedp(Value x)
```

`(sorted? x)`: tagged true for sorted maps and sets. Pure; does not allocate.
ABI: counterpart `sortedp` in clojure-codegen/src/runtime_abi.rs (issue #290).

### `cljn_setp`

**c function** · `extern` · [lines 291–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L291-L294)

```c
Value cljn_setp(Value x)
```

`(set? x)`: tagged true for hashed and sorted sets. Pure; does not allocate.
ABI: counterpart `setp` in clojure-codegen/src/runtime_abi.rs (issue #308).

### `cljn_satisfies`

**c function** · `extern` · [lines 305–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L305-L307)

```c
Value cljn_satisfies(Value method_id, Value x)
```

`(satisfies? P x)`: tagged true when the runtime type of `x` (nil, a builtin
type or a record) has an implementation of method `method_id`, the first method
of protocol P, as registered by extend-type/extend-protocol/defrecord, including
the `java.util.Map` and `Object` fallbacks of cljn_lookup_protocol (#462).

`method_id` is a tagged fixnum emitted by the analyzer. Does not allocate.
ABI: counterpart `satisfies` in clojure-codegen/src/runtime_abi.rs (issue #290).

### `cljn_gensym_next`

**c function** · `extern` · [lines 317–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L317)

```c
Value cljn_gensym_next(void)
```

The next number for `gensym`, as a tagged fixnum. Single-threaded runtime.
ABI: counterpart `gensym_next` in clojure-codegen/src/runtime_abi.rs (#290).
