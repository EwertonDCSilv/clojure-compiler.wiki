# `src/compiler/clojure-codegen/runtime/90_print.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [90_print.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c) · **Language:** C · **Lines:** 627 · **Functions:** 37 (37 documented)

## Overview

Deterministic Value formatting and output.

Formatting first builds an owned temporary byte buffer. print writes through
the current *out* Writer; string conversion copies the bytes into a GC object.
Ownership: every temporary SB buffer is freed by its caller.

## At a glance

- **Defines:** 37 c function, 4 enum, 1 struct
- **Entry points** (public or exported): `cljn_print_set_hook`, `cljn_print_native`, `cljn_print`, `cljn_pr`, `cljn_to_str`, `cljn_str_concat`, `cljn_str_split`, `cljn_print_space`, `cljn_print_newline`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (9), [150_http.c](clojure-codegen-runtime-150_http_c) (6), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (2), [160_server.c](clojure-codegen-runtime-160_server_c) (1)
- **Depends on:** [00_types.c](clojure-codegen-runtime-00_types_c) (40), [10_gc.c](clojure-codegen-runtime-10_gc_c) (23), [85_writers.c](clojure-codegen-runtime-85_writers_c) (8), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1), [95_strings.c](clojure-codegen-runtime-95_strings_c) (1), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (18), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L9) | struct | `SB` | Deterministic Value formatting and output. |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L11) | c function | `sb_init` | Start an empty buffer with a 32-byte owned allocation. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L18) | c function | `sb_reserve` | Ensure room for `extra` more bytes, growing the buffer at most once (#475). |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L34) | c function | `sb_putc` | Append one byte. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L41) | c function | `sb_write` | Append `n` bytes from `s` with one capacity check and one memcpy. |
| [50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L50) | c function | `sb_str` | Append the NUL-terminated string `s`. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L54) | enum | `print_mode` | Formatting styles of the printer (#350). |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L62) | c function | `sb_write_hmap` | Append the entries of HAMT subtree `node` as `k v` pairs separated by `, `; `*first` records across recursive calls whether a separator is due. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L90) | c function | `sb_write_hset` | Append the elements of HAMT subtree `node` separated by spaces; `*first` as in sb_write_hmap. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L113) | c function | `sb_write_tree` | In-order traversal prints sorted collections in ascending order. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L126) | c function | `write_string_builder` | Render a StringBuilder (#324): `str` yields its content; print shows a JVM-like #object without the identity hash, which has no native counterpart. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L136) | enum | `THROWABLE_MESSAGE…` | Host object slots (#325), as assigned by the compiled core. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L138) | enum | `FRAME_CLASS…` | Slots of a java.lang.StackTraceElement host object. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L140) | enum | `THROWABLE_CHAIN_MAX…` | Bound on the cause chain walked by print, against cycles. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L143) | c function | `print_class_is` | Whether class name symbol `cls` is exactly `name`. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L151) | c function | `write_stack_frame` | Render a java.lang.StackTraceElement (#325): `str` gives the JVM toString `class.method(file:line)` (`(file)` without a line, `(Unknown Source)` without a file… |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L183) | c function | `write_throwable_text` | The JVM toString of a throwable: its class, then ": message" when the message is non-nil; an ExceptionInfo adds " " and its data map. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L197) | c function | `write_throwable_via` | One `{:type class :message m}` entry of a printed throwable's `:via`, with `:data` when present; the message and data use `mode`. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L211) | c function | `throwable_root` | The innermost cause of throwable `x`, following at most THROWABLE_CHAIN_MAX links (a guard against cycles). |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L227) | c function | `write_throwable` | Print a throwable as one line `#error {:cause m :data d :via [...] :trace []}`: the root cause's message and data, then the cause chain outermost first (at mos… |
| [252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L252) | c function | `write_object_form` | Render a host object shown as `#object[cls "text"]` (#326, #358): AtomicLong (slot 0: its value), Thread (slot 0: its toString text) and java.io.File (#431, sl… |
| [268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L268) | c function | `write_host_object` | Render host object `x` (#325) in print mode `mode`. |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L310) | c function | `print_string_escape` | The escape of byte `c` inside a readable string literal (#350), as the JVM prints it, or NULL when `c` is written as is. |
| [325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L325) | c function | `write_string` | Append string `s`: raw, or quoted with JVM escapes under PRINT_READABLE (#350). |
| [344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L344) | c function | `print_char_name` | The JVM name of character `cp` in a readable literal (\newline...), or NULL for a character printed as itself after the backslash. |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L358) | c function | `write_char` | Append character `cp`: its UTF-8 bytes, or under PRINT_READABLE a backslash and its name or bytes, as the JVM prints it (#350). |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L397) | c function | `gc_mark_print_hook` | Mark the installed print-method hook, if any. |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L402) | c function | `print_hooked` | Whether `v` is formatted by the hook: a record or host object, once installed. |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L409) | c function | `write_hooked` | Append the hook's text for `v`; a non-string result is a runtime error. |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L420) | c function | `write_val` | Append the printed form of `v` in `mode`. |
| [429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L429) | c function | `write_special_double` | Writes NaN and the infinities as the JVM printer does (`##NaN`, `##Inf`, `##-Inf`) and returns 1; returns 0 for every finite double. |
| [447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L447) | c function | `write_native` | Native formatting of `v` in print mode `mode`; nested values go through write_val (and the hook), readably under PRINT_STR. |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L527) | c function | `cljn_print_set_hook` | Install `fn` as the print-method hook (see above); returns nil. |
| [539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L539) | c function | `cljn_print_native` | Write the native form of `v` to Writer `w` without the hook for `v` itself: the :default print-method. |
| [550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L550) | c function | `print_to_out` | Format `v` in print mode `mode` and write it to current *out*. |
| [562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L562) | c function | `cljn_print` | Write the print/println form of `v` (raw strings and characters) to current *out*. |
| [569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L569) | c function | `cljn_pr` | Write the pr/prn form of `v` (quoted strings, named characters, at every level; #350) to current *out*. |
| [576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L576) | c function | `cljn_to_str` | The str-style text of `v`. |
| [585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L585) | c function | `cljn_str_concat` | Concatenate two runtime strings into a newly allocated string. |
| [602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L602) | c function | `cljn_str_split` | Split `s` on the single-byte ASCII separator char `sep` into a vector of strings (adjacent separators yield empty strings). |
| [624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L624) | c function | `cljn_print_space` | Write one ASCII space to current *out*; may lazily allocate the Writer. |
| [626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L626) | c function | `cljn_print_newline` | Write one newline to current *out*; may lazily allocate the Writer. |

## Items

### `SB`

**struct** · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L9)

```c
typedef struct { … } SB;
```

Deterministic Value formatting and output.

Formatting first builds an owned temporary byte buffer. print writes through
the current *out* Writer; string conversion copies the bytes into a GC object.
Ownership: every temporary SB buffer is freed by its caller.

### `sb_init`

**c function** · `static` · [lines 11–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L11)

```c
static void sb_init(SB *b)
```

Start an empty buffer with a 32-byte owned allocation.

**Used by** (7): `cljn_throw` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L62)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L121)), `cljn_serialize_http_response` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L428)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/160_server.c#L386)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L543)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L552)), `cljn_to_str` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L580))  
**Calls** (1): [`xalloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (6): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L103)), `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L156)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L891](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L891)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1092](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1092)), `printed_as` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1170)), `test_special_doubles_print_like_the_jvm` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1415))  

### `sb_reserve`

**c function** · `static` · [lines 18–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L18-L32)

```c
static void sb_reserve(SB *b, size_t extra)
```

Ensure room for `extra` more bytes, growing the buffer at most once (#475).

Capacity doubles until it fits, so repeated appends stay amortized O(1).
Ownership: the caller keeps owning `b->p`. Fatal on size overflow or OOM.

**Used by** (3): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L391)), `sb_putc` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L36)), `sb_write` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L45))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (1): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L157))  

### `sb_putc`

**c function** · `static` · [lines 34–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L34-L39)

```c
static inline void sb_putc(SB *b, char c)
```

Append one byte.

**Used by** (11): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L394)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L69)), `sb_write_hset` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L94)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L120)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L154)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L190)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L206)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L241)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L330)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L360)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L458))  
**Calls** (1): [`sb_reserve`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L164))  

### `sb_write`

**c function** · `static` · [lines 41–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L41-L48)

```c
static void sb_write(SB *b, const char *s, size_t n)
```

Append `n` bytes from `s` with one capacity check and one memcpy.

**Used by** (9): `jb_write` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L468)), `sb_num` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L197)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L392)), `sb_str` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L50)), `write_string_builder` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L130)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L327)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L369)), `write_hooked` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L414)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L450))  
**Calls** (1): [`sb_reserve`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L160)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L895))  

### `sb_str`

**c function** · `static` · [lines 50–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L50)

```c
static void sb_str(SB *b, const char *s)
```

Append the NUL-terminated string `s`.

**Used by** (15): `jb_write` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L464)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/150_http.c#L395)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L66)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L117)), `write_string_builder` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L128)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L169)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L186)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L198)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L229)), `write_object_form` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L254)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L270)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L334)) and 3 more  
**Calls** (1): [`sb_write`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L162)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L892](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L892))  

### `print_mode`

**enum** · [lines 54–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L54-L58)

```c
enum print_mode { … }
```

Formatting styles of the printer (#350). A nested value is printed in
PRINT_READABLE under PRINT_STR, as the JVM prints collection elements for str.

### `sb_write_hmap`

**c function** · `static` · [lines 62–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L62-L87)

```c
static void sb_write_hmap(SB *b, Value node, int mode, int *first)
```

Append the entries of HAMT subtree `node` as `k v` pairs separated by `, `;
`*first` records across recursive calls whether a separator is due.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L488))  
**Calls** (6): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `sb_write_hset`

**c function** · `static` · [lines 90–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L90-L111)

```c
static void sb_write_hset(SB *b, Value node, int mode, int *first)
```

Append the elements of HAMT subtree `node` separated by spaces; `*first` as
in sb_write_hmap.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L480))  
**Calls** (5): [`MColl`](clojure-codegen-runtime-00_types_c), [`MNode`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `sb_write_tree`

**c function** · `static` · [lines 113–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L113-L122)

```c
static void sb_write_tree(SB *b, Value node, int is_map, int mode, int *first)
```

In-order traversal prints sorted collections in ascending order.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L491))  
**Calls** (4): [`TNode`](clojure-codegen-runtime-00_types_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_string_builder`

**c function** · `static` · [lines 126–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L126-L134)

```c
static void write_string_builder(SB *b, const StrBuilder *x, int mode)
```

Render a StringBuilder (#324): `str` yields its content; print shows a JVM-like
#object without the identity hash, which has no native counterpart. Appends to
the temporary buffer `b` only; does not allocate GC objects.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L506))  
**Calls** (3): [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `THROWABLE_MESSAGE…`

**enum** · [lines 136–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L136)

```c
enum { … }
```

Host object slots (#325), as assigned by the compiled core.

### `FRAME_CLASS…`

**enum** · [lines 138–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L138)

```c
enum { … }
```

Slots of a java.lang.StackTraceElement host object.

### `THROWABLE_CHAIN_MAX…`

**enum** · [lines 140–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L140)

```c
enum { … }
```

Bound on the cause chain walked by print, against cycles.

### `print_class_is`

**c function** · `static` · [lines 143–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L143-L146)

```c
static int print_class_is(Value cls, const char *name)
```

Whether class name symbol `cls` is exactly `name`. Pure.

**Used by** (2): `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L189)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L269))  
**Calls** (1): [`Str`](clojure-codegen-runtime-00_types_c)  

### `write_stack_frame`

**c function** · `static` · [lines 151–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L151-L179)

```c
static void write_stack_frame(SB *b, const HostObject *x, int mode)
```

Render a java.lang.StackTraceElement (#325): `str` gives the JVM toString
`class.method(file:line)` (`(file)` without a line, `(Unknown Source)` without a
file); print gives Clojure's `[class method file line]`. Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L292))  
**Calls** (5): [`HostObject`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_throwable_text`

**c function** · `static` · [lines 183–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L183-L193)

```c
static void write_throwable_text(SB *b, const HostObject *x)
```

The JVM toString of a throwable: its class, then ": message" when the message
is non-nil; an ExceptionInfo adds " " and its data map. Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L303))  
**Calls** (5): [`HostObject`](clojure-codegen-runtime-00_types_c), [`print_class_is`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_throwable_via`

**c function** · `static` · [lines 197–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L197-L207)

```c
static void write_throwable_via(SB *b, const HostObject *x, int mode)
```

One `{:type class :message m}` entry of a printed throwable's `:via`, with
`:data` when present; the message and data use `mode`. Appends to `b` only.

**Used by** (1): `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L237))  
**Calls** (4): [`HostObject`](clojure-codegen-runtime-00_types_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `throwable_root`

**c function** · `static` · [lines 211–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L211-L220)

```c
static const HostObject *throwable_root(const HostObject *x)
```

The innermost cause of throwable `x`, following at most THROWABLE_CHAIN_MAX
links (a guard against cycles). Pure.

**Used by** (1): `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L228))  
**Calls** (2): [`HostObject`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `write_throwable`

**c function** · `static` · [lines 227–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L227-L245)

```c
static void write_throwable(SB *b, const HostObject *x, int mode)
```

Print a throwable as one line `#error {:cause m :data d :via [...] :trace []}`:
the root cause's message and data, then the cause chain outermost first (at
most THROWABLE_CHAIN_MAX entries). `:trace` is empty because native frames are
not reported; the JVM prints the same keys over several lines with frames.
Messages and data use `mode` (raw or readable). Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L306))  
**Calls** (6): [`HostObject`](clojure-codegen-runtime-00_types_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`throwable_root`](clojure-codegen-runtime-90_print_c), [`write_throwable_via`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_object_form`

**c function** · `static` · [lines 252–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L252-L262)

```c
static void write_object_form(SB *b, const HostObject *x, int mode)
```

Render a host object shown as `#object[cls "text"]` (#326, #358): AtomicLong
(slot 0: its value), Thread (slot 0: its toString text) and java.io.File
(#431, slot 0: its path). `str` gives the
slot alone; print adds the JVM-like frame without the identity hash. Appends to
`b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L299))  
**Calls** (3): [`HostObject`](clojure-codegen-runtime-00_types_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_host_object`

**c function** · `static` · [lines 268–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L268-L307)

```c
static void write_host_object(SB *b, const HostObject *x, int mode)
```

Render host object `x` (#325) in print mode `mode`. A Var (#366)
prints as #'ns/name; a PersistentQueue (#363) as its class, as the JVM's
toString does without the hash; a Pattern (ADR-0022) as #"source", or its
source for str.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L507))  
**Calls** (9): [`HostObject`](clojure-codegen-runtime-00_types_c), [`print_class_is`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_object_form`](clojure-codegen-runtime-90_print_c), [`write_stack_frame`](clojure-codegen-runtime-90_print_c), [`write_throwable`](clojure-codegen-runtime-90_print_c), [`write_throwable_text`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c), [`host_repeat_infinite`](clojure-codegen-runtime-98_host_objects_c)  

### `print_string_escape`

**c function** · `static` · [lines 310–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L310-L321)

```c
static const char *print_string_escape(char c)
```

The escape of byte `c` inside a readable string literal (#350), as the JVM
prints it, or NULL when `c` is written as is. Pure.

**Used by** (1): `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L332))  

### `write_string`

**c function** · `static` · [lines 325–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L325-L340)

```c
static void write_string(SB *b, const Str *s, int mode)
```

Append string `s`: raw, or quoted with JVM escapes under PRINT_READABLE (#350).
Other bytes, multi-byte UTF-8 included, are copied. Appends to `b` only.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L457))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`print_string_escape`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `print_char_name`

**c function** · `static` · [lines 344–354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L344-L354)

```c
static const char *print_char_name(uint32_t cp)
```

The JVM name of character `cp` in a readable literal (\newline...), or NULL
for a character printed as itself after the backslash. Pure.

**Used by** (1): `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L361))  

### `write_char`

**c function** · `static` · [lines 358–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L358-L370)

```c
static void write_char(SB *b, uint32_t cp, int mode)
```

Append character `cp`: its UTF-8 bytes, or under PRINT_READABLE a backslash
and its name or bytes, as the JVM prints it (#350). Appends to `b` only.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L451))  
**Calls** (5): [`utf8_encode`](clojure-codegen-runtime-85_writers_c), [`print_char_name`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `gc_mark_print_hook`

**c function** · `static` · [lines 397–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L397-L399)

```c
static void gc_mark_print_hook(void)
```

Mark the installed print-method hook, if any.

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L424)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/10_gc.c#L436))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `print_hooked`

**c function** · `static` · [lines 402–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L402-L406)

```c
static int print_hooked(Value v)
```

Whether `v` is formatted by the hook: a record or host object, once installed.

**Used by** (1): `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L421))  
**Calls** (2): [`IS_PTR`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `write_hooked`

**c function** · `static` · [lines 409–415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L409-L415)

```c
static void write_hooked(SB *b, Value v, int mode)
```

Append the hook's text for `v`; a non-string result is a runtime error.

**Used by** (1): `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L421))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`call_fn1`](clojure-codegen-runtime-100_exceptions_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `write_val`

**c function** · `static` · [lines 420–423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L420-L423)

```c
static void write_val(SB *b, Value v, int mode)
```

Append the printed form of `v` in `mode`. Records and host objects go through
the installed print-method hook, which runs Clojure code and may allocate;
every other value is formatted natively.

**Used by** (13): `(top level)` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L59)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L68)), `sb_write_hset` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L96)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L119)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L155)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L184)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L199)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L230)), `write_object_form` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L255)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L271)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L464)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L553)) and 1 more  
**Calls** (3): [`print_hooked`](clojure-codegen-runtime-90_print_c), [`write_hooked`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1093)), `printed_as` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1171))  

### `write_special_double`

**c function** · `static` · [lines 429–443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L429-L443)

```c
static int write_special_double(SB *b, double d)
```

Writes NaN and the infinities as the JVM printer does (`##NaN`, `##Inf`,
`##-Inf`) and returns 1; returns 0 for every finite double. `d != d` holds
only for NaN, and finite doubles never exceed DBL_MAX in magnitude, so no
<math.h> is needed. Does not allocate beyond the buffer growth of `b`.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L498))  
**Calls** (1): [`sb_str`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `test_special_doubles_print_like_the_jvm` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1416))  

### `write_native`

**c function** · `static` · [lines 447–521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L447-L521)

```c
static void write_native(SB *b, Value v, int mode)
```

Native formatting of `v` in print mode `mode`; nested values go through
write_val (and the hook), readably under PRINT_STR.

**Used by** (5): `cljn_throw` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/100_exceptions.c#L62)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/110_multimethods.c#L121)), `(top level)` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L394)), `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L422)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L543))  
**Calls** (31): [`Bytes`](clojure-codegen-runtime-00_types_c), [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`Cons`](clojure-codegen-runtime-00_types_c), [`Float`](clojure-codegen-runtime-00_types_c), [`HMap`](clojure-codegen-runtime-00_types_c), [`HostObject`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`JavaHandle`](clojure-codegen-runtime-00_types_c), [`Map`](clojure-codegen-runtime-00_types_c), [`PVec`](clojure-codegen-runtime-00_types_c), [`Record`](clojure-codegen-runtime-00_types_c), [`Sorted`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`StrBuilder`](clojure-codegen-runtime-00_types_c), [`Vec`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`sb_putc`](clojure-codegen-runtime-90_print_c) and 11 more  

### `cljn_print_set_hook`

**c function** · `extern` · [lines 527–531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L527-L531)

```c
Value cljn_print_set_hook(Value fn)
```

Install `fn` as the print-method hook (see above); returns nil. A later call
replaces it. GC: `fn` becomes a permanent root.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L457))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_print_native`

**c function** · `extern` · [lines 539–547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L539-L547)

```c
Value cljn_print_native(Value w, Value v)
```

Write the native form of `v` to Writer `w` without the hook for `v` itself:
the :default print-method. Uses and resets the pending str/print style.
Returns nil; a non-Writer `w` is a runtime error. GC: `w` and `v` must be
rooted by the caller (elements of `v` may run user print-methods).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L458))  
**Calls** (6): [`Writer`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`writer_write`](clojure-codegen-runtime-85_writers_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  

### `print_to_out`

**c function** · `static` · [lines 550–557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L550-L557)

```c
static void print_to_out(Value v, int mode)
```

Format `v` in print mode `mode` and write it to current *out*.

**Used by** (2): `cljn_print` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L563)), `cljn_pr` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L570))  
**Calls** (4): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `cljn_print`

**c function** · `extern` · [lines 562–564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L562-L564)

```c
void cljn_print(Value v)
```

Write the print/println form of `v` (raw strings and characters) to current
*out*. `v` must be rooted by the caller: print-methods may allocate. Returns no
Value; a closed *out* throws through the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L392))  
**Calls** (1): [`print_to_out`](clojure-codegen-runtime-90_print_c)  

### `cljn_pr`

**c function** · `extern` · [lines 569–571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L569-L571)

```c
void cljn_pr(Value v)
```

Write the pr/prn form of `v` (quoted strings, named characters, at every level;
#350) to current *out*. Same rooting and failure contract as cljn_print.
ABI: counterpart `pr` in clojure-codegen/src/runtime_abi.rs.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L393))  
**Calls** (1): [`print_to_out`](clojure-codegen-runtime-90_print_c)  

### `cljn_to_str`

**c function** · `extern` · [lines 576–583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L576-L583)

```c
Value cljn_to_str(Value v)
```

The str-style text of `v`. A string is returned unchanged, as
`String.toString` on the JVM, so `(identical? s (str s))` holds (#653); any
other Value is formatted into a newly allocated string. GC: a non-string `v`
is rooted by the caller across the allocation. ABI: `RuntimeAbi::to_str`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L388))  
**Calls** (4): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (5): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L22)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L169)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L667)), `test_to_str_reuses_an_existing_string` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L491)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1088](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1088))  

### `cljn_str_concat`

**c function** · `extern` · [lines 585–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L585-L598)

```c
Value cljn_str_concat(Value a, Value b)
```

Concatenate two runtime strings into a newly allocated string. O(a+b).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L379))  
**Calls** (5): [`Str`](clojure-codegen-runtime-00_types_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c), [`str_join_seam`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L21)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L162)), `test_str_concat_joins_surrogates_at_the_seam` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L511))  

### `cljn_str_split`

**c function** · `extern` · [lines 602–622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L602-L622)

```c
Value cljn_str_split(Value s, Value sep)
```

Split `s` on the single-byte ASCII separator char `sep` into a vector of
strings (adjacent separators yield empty strings). GC: `s` rooted; a bounded
no-GC region protects the growing vector and substrings.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L609))  
**Calls** (10): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_print_space`

**c function** · `extern` · [lines 624–624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L624)

```c
void cljn_print_space(void)
```

Write one ASCII space to current *out*; may lazily allocate the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L394))  
**Calls** (2): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_print_newline`

**c function** · `extern` · [lines 626–626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/runtime/90_print.c#L626)

```c
void cljn_print_newline(void)
```

Write one newline to current *out*; may lazily allocate the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_abi.rs#L395))  
**Calls** (2): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)
