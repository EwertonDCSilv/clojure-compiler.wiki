# `src/compiler/clojure-codegen/runtime/100_exceptions.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [100_exceptions.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c) · **Language:** C · **Lines:** 150 · **Functions:** 10 (10 documented)

## Overview

Native throw and try/catch/finally control flow.

setjmp/longjmp remain entirely inside cljn_try; generated Cranelift frames do
not contain setjmp state. Throw unwinds to the nearest Handler, which restores
both shadow-stack depth and no-GC nesting before invoking user handlers.

ABI: body, catch, and finally are closures using (self, argc, argv).

## At a glance

- **Defines:** 10 c function, 1 struct
- **Entry points** (public or exported): `cljn_throw`, `cljn_try`
- **Used by:** [130_io.c](clojure-codegen-runtime-130_io_c) (8), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (5), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (2), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [150_http.c](clojure-codegen-runtime-150_http_c) (2), [90_print.c](clojure-codegen-runtime-90_print_c) (2), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (2), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (2), [00_types.c](clojure-codegen-runtime-00_types_c) (1), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (1), [140_reader.c](clojure-codegen-runtime-140_reader_c) (1), [160_server.c](clojure-codegen-runtime-160_server_c) (1)
- **Depends on:** [90_print.c](clojure-codegen-runtime-90_print_c) (2), [10_gc.c](clojure-codegen-runtime-10_gc_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (14), [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) (2), [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) (2), [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) (1), [http_parse_fuzz.c](clojure-codegen-tests-fuzz-http_parse_fuzz_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L15) | c function | `call_fn0` | Call closure `f` with no arguments; `argv` is the unused shadow-stack top. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L20) | c function | `call_fn1` | Call closure `f` with `a`, pushed on the shadow stack for the duration of the call so that `argv` points at rooted storage. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L27) | c function | `call_fn2` | Call closure `f` with `a` and `b`, rooted on the shadow stack as in call_fn1. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L35) | c function | `call_fn3` | Call closure `f` with `a`, `b` and `c`, rooted on the shadow stack as in call_fn1. |
| [44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L44) | struct | `Handler` | One active cljn_try frame, linked to the enclosing one. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L59) | c function | `cljn_throw` | Throw tagged Value `v` to the nearest active handler. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L77) | c function | `try_finally_rethrow` | Run `finally` and rethrow the in-flight exception `ex`. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L86) | c function | `try_restore` | Unwind bookkeeping after a longjmp to handler `h`: pop it and restore the shadow-stack depth and no-GC nesting saved when it was installed. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L98) | c function | `try_guarded_catch` | Call `catch` with `ex` so that `finally` (non-nil) still runs when the catch throws, including the rethrow of a typed catch whose classes do not match. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L120) | c function | `cljn_try` | Invoke body with optional catch and finally closures. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L149) | c function | `gc_mark_exceptions` | Mark the most recently thrown exception value. |

## Items

### `call_fn0`

**c function** · `static` · [lines 15–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L15-L17)

```c
static Value call_fn0(Value f)
```

Call closure `f` with no arguments; `argv` is the unused shadow-stack top.

**Used by** (4): `try_finally_rethrow` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L79)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L128)), `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L798)), `cljn_with_binding` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L829](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L829))  

### `call_fn1`

**c function** · `static` · [lines 20–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L20-L25)

```c
static Value call_fn1(Value f, Value a)
```

Call closure `f` with `a`, pushed on the shadow stack for the duration of the
call so that `argv` points at rooted storage.

**Used by** (4): `try_guarded_catch` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L105)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L139)), `(top level)` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L393)), `write_hooked` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L411))  

### `call_fn2`

**c function** · `static` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L27-L32)

```c
static Value call_fn2(Value f, Value a, Value b)
```

Call closure `f` with `a` and `b`, rooted on the shadow stack as in call_fn1.

**Used by** (2): `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L211)), `cljn_nth` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L265))  

### `call_fn3`

**c function** · `static` · [lines 35–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L35-L40)

```c
static Value call_fn3(Value f, Value a, Value b, Value c)
```

Call closure `f` with `a`, `b` and `c`, rooted on the shadow stack as in
call_fn1.

**Used by** (3): `(top level)` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L212)), `cljn_assoc` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L235)), `cljn_nth_or` in [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/60_records_and_dispatch.c#L277))  

### `Handler`

**struct** · [lines 44–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L44-L49)

```c
typedef struct Handler { … } Handler;
```

One active cljn_try frame, linked to the enclosing one. `env` is the longjmp
target of cljn_throw; `saved_sp` and `saved_gc_disabled` restore the
shadow-stack depth and the no-GC nesting when an exception unwinds to it.

**Used by** (6): `(top level)` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L50)), `try_restore` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L86)), `try_guarded_catch` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L99)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L121)), `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L792](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L792)), `cljn_with_binding` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L822](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L822))  
**Exercised by tests** (9): `parse_one` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L14)), `main` in [runtime_http.c](clojure-codegen-tests-c-runtime_http_c) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_http.c#L74)), `http_test_accept_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L723)), `http_test_open_host_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L780)), `http_test_serialize_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L834](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L834)), `test_throwing_catch_runs_finally` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1131)), `read_string_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1464)), `LLVMFuzzerTestOneInput` in [edn_read_fuzz.c](clojure-codegen-tests-fuzz-edn_read_fuzz_c) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/edn_read_fuzz.c#L14)), `LLVMFuzzerTestOneInput` in [http_parse_fuzz.c](clojure-codegen-tests-fuzz-http_parse_fuzz_c) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/fuzz/http_parse_fuzz.c#L16))  

### `cljn_throw`

**c function** · `extern` · [lines 59–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L59-L69)

```c
Value cljn_throw(Value v)
```

Throw tagged Value `v` to the nearest active handler.

Never returns normally when a handler exists. Without a handler, prints the
value and terminates. GC: exception_value is a permanent in-flight root.

**Used by** (17): `jb_throw` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L129)), `jb_rethrow_pending` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L419)), `(top level)` in [00_types.c](clojure-codegen-runtime-00_types_c) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/00_types.c#L153)), `try_finally_rethrow` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L81)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L137)), `multi_ambiguous` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L52)), `io_throw` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L47)), `cljn_out_check` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L159)), `cljn_with_out_str` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L805](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L805)), `cljn_with_binding` in [130_io.c](clojure-codegen-runtime-130_io_c) ([L836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/130_io.c#L836)), `rs_fail` in [140_reader.c](clojure-codegen-runtime-140_reader_c) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/140_reader.c#L31)), `http_throw` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L32)) and 5 more  
**Calls** (2): [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (4): `(top level)` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L16)), `main` in [runtime_errors.c](clojure-codegen-tests-c-runtime_errors_c) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_errors.c#L35)), `throwing_body` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L397)), `rethrowing_handler` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1115))  

### `try_finally_rethrow`

**c function** · `static` · [lines 77–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L77-L82)

```c
static Value try_finally_rethrow(Value finally, Value ex)
```

Run `finally` and rethrow the in-flight exception `ex`.

GC: `ex` stays rooted on the shadow stack while `finally` runs, since a throw
caught inside `finally` replaces exception_value. Never returns.

**Used by** (2): `try_guarded_catch` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L110)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L135))  
**Calls** (2): [`call_fn0`](clojure-codegen-runtime-100_exceptions_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c)  

### `try_restore`

**c function** · `static` · [lines 86–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L86-L90)

```c
static void try_restore(const Handler *h)
```

Unwind bookkeeping after a longjmp to handler `h`: pop it and restore the
shadow-stack depth and no-GC nesting saved when it was installed.

**Used by** (2): `try_guarded_catch` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L109)), `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L131))  
**Calls** (1): [`Handler`](clojure-codegen-runtime-100_exceptions_c)  
**Exercised by tests** (5): `http_test_accept_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L728](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L728)), `http_test_open_host_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L785)), `http_test_serialize_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L839](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L839)), `test_throwing_catch_runs_finally` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1142)), `read_string_error` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1469))  

### `try_guarded_catch`

**c function** · `static` · [lines 98–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L98-L111)

```c
static Value try_guarded_catch(Value catch, Value ex, Value finally)
```

Call `catch` with `ex` so that `finally` (non-nil) still runs when the catch
throws, including the rethrow of a typed catch whose classes do not match.
Returns the catch result (the caller then runs `finally`); when the catch
throws, runs `finally` and rethrows.

**Used by** (1): `cljn_try` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L139))  
**Calls** (4): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`call_fn1`](clojure-codegen-runtime-100_exceptions_c), [`try_finally_rethrow`](clojure-codegen-runtime-100_exceptions_c), [`try_restore`](clojure-codegen-runtime-100_exceptions_c)  

### `cljn_try`

**c function** · `extern` · [lines 120–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L120-L147)

```c
Value cljn_try(Value body, Value catch, Value finally)
```

Invoke body with optional catch and finally closures.

Catch receives the thrown Value. Finally runs after normal or caught exit, and
before the rethrow when there is no catch or the catch throws. Restores GC
bookkeeping on longjmp and returns the body/catch result.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L505))  
**Calls** (7): [`Handler`](clojure-codegen-runtime-100_exceptions_c), [`call_fn0`](clojure-codegen-runtime-100_exceptions_c), [`call_fn1`](clojure-codegen-runtime-100_exceptions_c), [`cljn_throw`](clojure-codegen-runtime-100_exceptions_c), [`try_finally_rethrow`](clojure-codegen-runtime-100_exceptions_c), [`try_guarded_catch`](clojure-codegen-runtime-100_exceptions_c), [`try_restore`](clojure-codegen-runtime-100_exceptions_c)  
**Exercised by tests** (2): `test_exception_unwind_restores_runtime_state` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L426)), `test_throwing_catch_runs_finally` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1139))  

### `gc_mark_exceptions`

**c function** · `static` · [lines 149–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L149)

```c
static void gc_mark_exceptions(void)
```

Mark the most recently thrown exception value.

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L421)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L432))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)
