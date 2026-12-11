# `src/compiler/clojure-codegen/runtime/90_print.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [90_print.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c) · **Language:** C · **Lines:** 615 · **Functions:** 37 (30 documented)

## Overview

Deterministic Value formatting and output.

Formatting first builds an owned temporary byte buffer. print writes through
the current *out* Writer; string conversion copies the bytes into a GC object.
Ownership: every temporary SB buffer is freed by its caller.

## At a glance

- **Defines:** 37 c function, 4 enum, 1 struct
- **Entry points** (public or exported): `cljn_print_set_hook`, `cljn_print_native`, `cljn_print`, `cljn_pr`, `cljn_to_str`, `cljn_str_concat`, `cljn_str_split`, `cljn_print_space`, `cljn_print_newline`
- **Used by:** [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (9), [150_http.c](clojure-codegen-runtime-150_http_c) (6), [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (2), [10_gc.c](clojure-codegen-runtime-10_gc_c) (2), [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) (2), [160_server.c](clojure-codegen-runtime-160_server_c) (1)
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (23), [00_types.c](clojure-codegen-runtime-00_types_c) (8), [85_writers.c](clojure-codegen-runtime-85_writers_c) (8), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (2), [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) (1), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (1), [95_strings.c](clojure-codegen-runtime-95_strings_c) (1), [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) (1)
- **Exercised by tests in:** [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) (18), [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L9) | struct | `(anonymous)` | Deterministic Value formatting and output. |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L10) | c function | `sb_init` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L17) | c function | `sb_reserve` | Ensure room for `extra` more bytes, growing the buffer at most once (#475). |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L32) | c function | `sb_putc` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L39) | c function | `sb_write` | Append `n` bytes from `s` with one capacity check and one memcpy. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L47) | c function | `sb_str` | *undocumented* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L51) | enum | `print_mode` | Formatting styles of the printer (#350). |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L57) | c function | `sb_write_hmap` | *undocumented* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L83) | c function | `sb_write_hset` | *undocumented* |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L106) | c function | `sb_write_tree` | In-order traversal prints sorted collections in ascending order. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L119) | c function | `write_string_builder` | Render a StringBuilder (#324): `str` yields its content; print shows a JVM-like #object without the identity hash, which has no native counterpart. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L129) | enum | `(anonymous)` | Host object slots (#325), as assigned by the compiled core. |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L130) | enum | `(anonymous)` | *undocumented* |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L132) | enum | `(anonymous)` | Bound on the cause chain walked by print, against cycles. |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L135) | c function | `print_class_is` | Whether class name symbol `cls` is exactly `name`. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L143) | c function | `write_stack_frame` | Render a java.lang.StackTraceElement (#325): `str` gives the JVM toString `class.method(file:line)` (`(file)` without a line, `(Unknown Source)` without a file… |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L175) | c function | `write_throwable_text` | The JVM toString of a throwable: its class, then ": message" when the message is non-nil; an ExceptionInfo adds " " and its data map. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L189) | c function | `write_throwable_via` | One `{:type class :message m}` entry of a printed throwable's `:via`, with `:data` when present; the message and data use `mode`. |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L203) | c function | `throwable_root` | The innermost cause of throwable `x`, following at most THROWABLE_CHAIN_MAX links (a guard against cycles). |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L219) | c function | `write_throwable` | Print a throwable as one line `#error {:cause m :data d :via [...] :trace []}`: the root cause's message and data, then the cause chain outermost first (at mos… |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L244) | c function | `write_object_form` | Render a host object shown as `#object[cls "text"]` (#326, #358): AtomicLong (slot 0: its value), Thread (slot 0: its toString text) and java.io.File (#431, sl… |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L260) | c function | `write_host_object` | Render host object `x` (#325) in print mode `mode`. |
| [302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L302) | c function | `print_string_escape` | The escape of byte `c` inside a readable string literal (#350), as the JVM prints it, or NULL when `c` is written as is. |
| [317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L317) | c function | `write_string` | Append string `s`: raw, or quoted with JVM escapes under PRINT_READABLE (#350). |
| [336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L336) | c function | `print_char_name` | The JVM name of character `cp` in a readable literal (\newline...), or NULL for a character printed as itself after the backslash. |
| [350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L350) | c function | `write_char` | Append character `cp`: its UTF-8 bytes, or under PRINT_READABLE a backslash and its name or bytes, as the JVM prints it (#350). |
| [388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L388) | c function | `gc_mark_print_hook` | *undocumented* |
| [393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L393) | c function | `print_hooked` | Whether `v` is formatted by the hook: a record or host object, once installed. |
| [400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L400) | c function | `write_hooked` | Append the hook's text for `v`; a non-string result is a runtime error. |
| [408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L408) | c function | `write_val` | *undocumented* |
| [417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L417) | c function | `write_special_double` | Writes NaN and the infinities as the JVM printer does (`##NaN`, `##Inf`, `##-Inf`) and returns 1; returns 0 for every finite double. |
| [435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L435) | c function | `write_native` | Native formatting of `v` in print mode `mode`; nested values go through write_val (and the hook), readably under PRINT_STR. |
| [515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L515) | c function | `cljn_print_set_hook` | Install `fn` as the print-method hook (see above); returns nil. |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L527) | c function | `cljn_print_native` | Write the native form of `v` to Writer `w` without the hook for `v` itself: the :default print-method. |
| [538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L538) | c function | `print_to_out` | Format `v` in print mode `mode` and write it to current *out*. |
| [550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L550) | c function | `cljn_print` | Write the print/println form of `v` (raw strings and characters) to current *out*. |
| [557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L557) | c function | `cljn_pr` | Write the pr/prn form of `v` (quoted strings, named characters, at every level; #350) to current *out*. |
| [564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L564) | c function | `cljn_to_str` | The str-style text of `v`. |
| [573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L573) | c function | `cljn_str_concat` | Concatenate two runtime strings into a newly allocated string. |
| [590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L590) | c function | `cljn_str_split` | Split `s` on the single-byte ASCII separator char `sep` into a vector of strings (adjacent separators yield empty strings). |
| [612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L612) | c function | `cljn_print_space` | Write one ASCII space to current *out*; may lazily allocate the Writer. |
| [614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L614) | c function | `cljn_print_newline` | Write one newline to current *out*; may lazily allocate the Writer. |

## Items

### `(anonymous)`

**struct** · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L9)

```c
typedef struct { char *p; size_t len, cap; } SB;
```

Deterministic Value formatting and output.

Formatting first builds an owned temporary byte buffer. print writes through
the current *out* Writer; string conversion copies the bytes into a GC object.
Ownership: every temporary SB buffer is freed by its caller.

### `sb_init`

**c function** · `static` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L10)

```c
static void sb_init(SB *b)
```

*undocumented.*

**Used by** (7): `cljn_throw` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L51)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L119)), `cljn_serialize_http_response` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L427)), `cljn_http_server_respond` in [160_server.c](clojure-codegen-runtime-160_server_c) ([L384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/160_server.c#L384)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L531)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L540)), `cljn_to_str` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L568))  
**Calls** (1): [`xalloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (6): `http_test_render` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L103)), `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L156)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L891](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L891)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1092](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1092)), `printed_as` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1170)), `test_special_doubles_print_like_the_jvm` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1415))  

### `sb_reserve`

**c function** · `static` · [lines 17–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L17-L31)

```c
static void sb_reserve(SB *b, size_t extra)
```

Ensure room for `extra` more bytes, growing the buffer at most once (#475).

Capacity doubles until it fits, so repeated appends stay amortized O(1).
Ownership: the caller keeps owning `b->p`. Fatal on size overflow or OOM.

**Used by** (3): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L390)), `sb_putc` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L34)), `sb_write` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L43))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`xrealloc`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (1): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L157))  

### `sb_putc`

**c function** · `static` · [lines 32–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L32-L37)

```c
static inline void sb_putc(SB *b, char c)
```

*undocumented.*

**Used by** (11): `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L393)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L64)), `sb_write_hset` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L87)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L113)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L146)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L182)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L198)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L233)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L322)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L352)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L446))  
**Calls** (1): [`sb_reserve`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L164))  

### `sb_write`

**c function** · `static` · [lines 39–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L39-L46)

```c
static void sb_write(SB *b, const char *s, size_t n)
```

Append `n` bytes from `s` with one capacity check and one memcpy.

**Used by** (9): `jb_write` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L468)), `sb_num` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L196)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L391)), `sb_str` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L47)), `write_string_builder` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L123)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L319)), `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L361)), `write_hooked` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L405)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L438))  
**Calls** (1): [`sb_reserve`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L160)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L895))  

### `sb_str`

**c function** · `static` · [lines 47–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L47)

```c
static void sb_str(SB *b, const char *s)
```

*undocumented.*

**Used by** (15): `jb_write` in [jvm_bridge.c](clojure-codegen-jvm_bridge-jvm_bridge_c) ([L464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/jvm_bridge/jvm_bridge.c#L464)), `http_resp_write` in [150_http.c](clojure-codegen-runtime-150_http_c) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/150_http.c#L394)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L61)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L110)), `write_string_builder` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L121)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L161)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L178)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L190)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L221)), `write_object_form` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L246)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L262)), `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L326)) and 3 more  
**Calls** (1): [`sb_write`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_buffer_appends_blocks` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L162)), `test_http_response_multi_value_headers` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L892](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L892))  

### `print_mode`

**enum** · [lines 51–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L51-L55)

```c
enum print_mode
```

Formatting styles of the printer (#350). A nested value is printed in
PRINT_READABLE under PRINT_STR, as the JVM prints collection elements for str.

### `sb_write_hmap`

**c function** · `static` · [lines 57–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L57-L82)

```c
static void sb_write_hmap(SB *b, Value node, int mode, int *first)
```

*undocumented.*

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L476))  
**Calls** (4): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `sb_write_hset`

**c function** · `static` · [lines 83–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L83-L104)

```c
static void sb_write_hset(SB *b, Value node, int mode, int *first)
```

*undocumented.*

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L468))  
**Calls** (3): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `sb_write_tree`

**c function** · `static` · [lines 106–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L106-L115)

```c
static void sb_write_tree(SB *b, Value node, int is_map, int mode, int *first)
```

In-order traversal prints sorted collections in ascending order.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L479))  
**Calls** (3): [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_string_builder`

**c function** · `static` · [lines 119–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L119-L127)

```c
static void write_string_builder(SB *b, const StrBuilder *x, int mode)
```

Render a StringBuilder (#324): `str` yields its content; print shows a JVM-like
#object without the identity hash, which has no native counterpart. Appends to
the temporary buffer `b` only; does not allocate GC objects.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L494))  
**Calls** (2): [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `(anonymous)`

**enum** · [lines 129–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L129)

```c
enum { THROWABLE_MESSAGE = 0, THROWABLE_CAUSE = 1, THROWABLE_DATA = 2 };
```

Host object slots (#325), as assigned by the compiled core.

### `(anonymous)`

**enum** · [lines 130–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L130)

```c
enum { FRAME_CLASS = 0, FRAME_METHOD = 1, FRAME_FILE = 2, FRAME_LINE = 3 };
```

*undocumented.*

### `(anonymous)`

**enum** · [lines 132–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L132)

```c
enum { THROWABLE_CHAIN_MAX = 64 };
```

Bound on the cause chain walked by print, against cycles.

### `print_class_is`

**c function** · `static` · [lines 135–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L135-L138)

```c
static int print_class_is(Value cls, const char *name)
```

Whether class name symbol `cls` is exactly `name`. Pure.

**Used by** (2): `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L181)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L261))  

### `write_stack_frame`

**c function** · `static` · [lines 143–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L143-L171)

```c
static void write_stack_frame(SB *b, const HostObject *x, int mode)
```

Render a java.lang.StackTraceElement (#325): `str` gives the JVM toString
`class.method(file:line)` (`(file)` without a line, `(Unknown Source)` without a
file); print gives Clojure's `[class method file line]`. Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L284))  
**Calls** (4): [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_throwable_text`

**c function** · `static` · [lines 175–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L175-L185)

```c
static void write_throwable_text(SB *b, const HostObject *x)
```

The JVM toString of a throwable: its class, then ": message" when the message
is non-nil; an ExceptionInfo adds " " and its data map. Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L295))  
**Calls** (4): [`print_class_is`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_throwable_via`

**c function** · `static` · [lines 189–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L189-L199)

```c
static void write_throwable_via(SB *b, const HostObject *x, int mode)
```

One `{:type class :message m}` entry of a printed throwable's `:via`, with
`:data` when present; the message and data use `mode`. Appends to `b` only.

**Used by** (1): `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L229))  
**Calls** (3): [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `throwable_root`

**c function** · `static` · [lines 203–212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L203-L212)

```c
static const HostObject *throwable_root(const HostObject *x)
```

The innermost cause of throwable `x`, following at most THROWABLE_CHAIN_MAX
links (a guard against cycles). Pure.

**Used by** (1): `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L220))  
**Calls** (1): [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `write_throwable`

**c function** · `static` · [lines 219–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L219-L237)

```c
static void write_throwable(SB *b, const HostObject *x, int mode)
```

Print a throwable as one line `#error {:cause m :data d :via [...] :trace []}`:
the root cause's message and data, then the cause chain outermost first (at
most THROWABLE_CHAIN_MAX entries). `:trace` is empty because native frames are
not reported; the JVM prints the same keys over several lines with frames.
Messages and data use `mode` (raw or readable). Appends to `b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L298))  
**Calls** (5): [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`throwable_root`](clojure-codegen-runtime-90_print_c), [`write_throwable_via`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_object_form`

**c function** · `static` · [lines 244–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L244-L254)

```c
static void write_object_form(SB *b, const HostObject *x, int mode)
```

Render a host object shown as `#object[cls "text"]` (#326, #358): AtomicLong
(slot 0: its value), Thread (slot 0: its toString text) and java.io.File
(#431, slot 0: its path). `str` gives the
slot alone; print adds the JVM-like frame without the identity hash. Appends to
`b` only.

**Used by** (1): `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L291))  
**Calls** (2): [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `write_host_object`

**c function** · `static` · [lines 260–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L260-L299)

```c
static void write_host_object(SB *b, const HostObject *x, int mode)
```

Render host object `x` (#325) in print mode `mode`. A Var (#366)
prints as #'ns/name; a PersistentQueue (#363) as its class, as the JVM's
toString does without the hash; a Pattern (ADR-0022) as #"source", or its
source for str.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L495))  
**Calls** (8): [`print_class_is`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`write_object_form`](clojure-codegen-runtime-90_print_c), [`write_stack_frame`](clojure-codegen-runtime-90_print_c), [`write_throwable`](clojure-codegen-runtime-90_print_c), [`write_throwable_text`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c), [`host_repeat_infinite`](clojure-codegen-runtime-98_host_objects_c)  

### `print_string_escape`

**c function** · `static` · [lines 302–313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L302-L313)

```c
static const char *print_string_escape(char c)
```

The escape of byte `c` inside a readable string literal (#350), as the JVM
prints it, or NULL when `c` is written as is. Pure.

**Used by** (1): `write_string` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L324))  

### `write_string`

**c function** · `static` · [lines 317–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L317-L332)

```c
static void write_string(SB *b, const Str *s, int mode)
```

Append string `s`: raw, or quoted with JVM escapes under PRINT_READABLE (#350).
Other bytes, multi-byte UTF-8 included, are copied. Appends to `b` only.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L445))  
**Calls** (4): [`print_string_escape`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `print_char_name`

**c function** · `static` · [lines 336–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L336-L346)

```c
static const char *print_char_name(uint32_t cp)
```

The JVM name of character `cp` in a readable literal (\newline...), or NULL
for a character printed as itself after the backslash. Pure.

**Used by** (1): `write_char` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L353))  

### `write_char`

**c function** · `static` · [lines 350–362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L350-L362)

```c
static void write_char(SB *b, uint32_t cp, int mode)
```

Append character `cp`: its UTF-8 bytes, or under PRINT_READABLE a backslash
and its name or bytes, as the JVM prints it (#350). Appends to `b` only.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L439))  
**Calls** (5): [`utf8_encode`](clojure-codegen-runtime-85_writers_c), [`print_char_name`](clojure-codegen-runtime-90_print_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `gc_mark_print_hook`

**c function** · `static` · [lines 388–390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L388-L390)

```c
static void gc_mark_print_hook(void)
```

*undocumented.*

**Used by** (2): `(top level)` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L393)), `gc_collect` in [10_gc.c](clojure-codegen-runtime-10_gc_c) ([L401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/10_gc.c#L401))  
**Calls** (1): [`gc_mark`](clojure-codegen-runtime-10_gc_c)  

### `print_hooked`

**c function** · `static` · [lines 393–397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L393-L397)

```c
static int print_hooked(Value v)
```

Whether `v` is formatted by the hook: a record or host object, once installed.

**Used by** (1): `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L409))  
**Calls** (2): [`IS_PTR`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `write_hooked`

**c function** · `static` · [lines 400–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L400-L406)

```c
static void write_hooked(SB *b, Value v, int mode)
```

Append the hook's text for `v`; a non-string result is a runtime error.

**Used by** (1): `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L409))  
**Calls** (4): [`call_fn1`](clojure-codegen-runtime-100_exceptions_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`sb_write`](clojure-codegen-runtime-90_print_c)  

### `write_val`

**c function** · `static` · [lines 408–411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L408-L411)

```c
static void write_val(SB *b, Value v, int mode)
```

*undocumented.*

**Used by** (13): `(top level)` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L56)), `sb_write_hmap` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L63)), `sb_write_hset` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L89)), `sb_write_tree` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L112)), `write_stack_frame` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L147)), `write_throwable_text` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L176)), `write_throwable_via` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L191)), `write_throwable` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L222)), `write_object_form` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L247)), `write_host_object` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L263)), `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L452)), `print_to_out` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L541)) and 1 more  
**Calls** (3): [`print_hooked`](clojure-codegen-runtime-90_print_c), [`write_hooked`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (2): `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1093)), `printed_as` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1171))  

### `write_special_double`

**c function** · `static` · [lines 417–431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L417-L431)

```c
static int write_special_double(SB *b, double d)
```

Writes NaN and the infinities as the JVM printer does (`##NaN`, `##Inf`,
`##-Inf`) and returns 1; returns 0 for every finite double. `d != d` holds
only for NaN, and finite doubles never exceed DBL_MAX in magnitude, so no
<math.h> is needed. Does not allocate beyond the buffer growth of `b`.

**Used by** (1): `write_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L486))  
**Calls** (1): [`sb_str`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (1): `test_special_doubles_print_like_the_jvm` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1416))  

### `write_native`

**c function** · `static` · [lines 435–509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L435-L509)

```c
static void write_native(SB *b, Value v, int mode)
```

Native formatting of `v` in print mode `mode`; nested values go through
write_val (and the hook), readably under PRINT_STR.

**Used by** (5): `cljn_throw` in [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/100_exceptions.c#L51)), `cljn_multi_call` in [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/110_multimethods.c#L119)), `(top level)` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L386)), `write_val` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L410)), `cljn_print_native` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L531))  
**Calls** (18): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`IS_FIX`](clojure-codegen-runtime-00_types_c), [`num_unbyte`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`pv_nth`](clojure-codegen-runtime-30_vector_c), [`sb_putc`](clojure-codegen-runtime-90_print_c), [`sb_str`](clojure-codegen-runtime-90_print_c), [`sb_write`](clojure-codegen-runtime-90_print_c), [`sb_write_hmap`](clojure-codegen-runtime-90_print_c), [`sb_write_hset`](clojure-codegen-runtime-90_print_c), [`sb_write_tree`](clojure-codegen-runtime-90_print_c), [`write_char`](clojure-codegen-runtime-90_print_c), [`write_host_object`](clojure-codegen-runtime-90_print_c), [`write_special_double`](clojure-codegen-runtime-90_print_c), [`write_string`](clojure-codegen-runtime-90_print_c), [`write_string_builder`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `cljn_print_set_hook`

**c function** · `extern` · [lines 515–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L515-L519)

```c
Value cljn_print_set_hook(Value fn)
```

Install `fn` as the print-method hook (see above); returns nil. A later call
replaces it. GC: `fn` becomes a permanent root.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L443))  
**Calls** (2): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  

### `cljn_print_native`

**c function** · `extern` · [lines 527–535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L527-L535)

```c
Value cljn_print_native(Value w, Value v)
```

Write the native form of `v` to Writer `w` without the hook for `v` itself:
the :default print-method. Uses and resets the pending str/print style.
Returns nil; a non-Writer `w` is a runtime error. GC: `w` and `v` must be
rooted by the caller (elements of `v` may run user print-methods).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L444))  
**Calls** (5): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`writer_write`](clojure-codegen-runtime-85_writers_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_native`](clojure-codegen-runtime-90_print_c)  

### `print_to_out`

**c function** · `static` · [lines 538–545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L538-L545)

```c
static void print_to_out(Value v, int mode)
```

Format `v` in print mode `mode` and write it to current *out*.

**Used by** (2): `cljn_print` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L551)), `cljn_pr` in [90_print.c](clojure-codegen-runtime-90_print_c) ([L558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L558))  
**Calls** (4): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  

### `cljn_print`

**c function** · `extern` · [lines 550–552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L550-L552)

```c
void cljn_print(Value v)
```

Write the print/println form of `v` (raw strings and characters) to current
*out*. `v` must be rooted by the caller: print-methods may allocate. Returns no
Value; a closed *out* throws through the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L378))  
**Calls** (1): [`print_to_out`](clojure-codegen-runtime-90_print_c)  

### `cljn_pr`

**c function** · `extern` · [lines 557–559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L557-L559)

```c
void cljn_pr(Value v)
```

Write the pr/prn form of `v` (quoted strings, named characters, at every level;
#350) to current *out*. Same rooting and failure contract as cljn_print.
ABI: counterpart `pr` in clojure-codegen/src/runtime_abi.rs.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L379))  
**Calls** (1): [`print_to_out`](clojure-codegen-runtime-90_print_c)  

### `cljn_to_str`

**c function** · `extern` · [lines 564–571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L564-L571)

```c
Value cljn_to_str(Value v)
```

The str-style text of `v`. A string is returned unchanged, as
`String.toString` on the JVM, so `(identical? s (str s))` holds (#653); any
other Value is formatted into a newly allocated string. GC: a non-string `v`
is rooted by the caller across the allocation. ABI: `RuntimeAbi::to_str`.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L374))  
**Calls** (4): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`sb_init`](clojure-codegen-runtime-90_print_c), [`write_val`](clojure-codegen-runtime-90_print_c)  
**Exercised by tests** (5): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L22)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L169)), `test_byte_values` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L667)), `test_to_str_reuses_an_existing_string` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L491)), `test_string_builder_appends_and_grows` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L1088](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L1088))  

### `cljn_str_concat`

**c function** · `extern` · [lines 573–586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L573-L586)

```c
Value cljn_str_concat(Value a, Value b)
```

Concatenate two runtime strings into a newly allocated string. O(a+b).

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L365))  
**Calls** (4): [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`str_obj_alloc`](clojure-codegen-runtime-10_gc_c), [`str_join_seam`](clojure-codegen-runtime-95_strings_c)  
**Exercised by tests** (3): `(top level)` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L21)), `test_heap_values_and_collections` in [runtime_abi.c](clojure-codegen-tests-c-runtime_abi_c) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_abi.c#L162)), `test_str_concat_joins_surrogates_at_the_seam` in [runtime_unit.c](clojure-codegen-tests-c-runtime_unit_c) ([L511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/c/runtime_unit.c#L511))  

### `cljn_str_split`

**c function** · `extern` · [lines 590–610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L590-L610)

```c
Value cljn_str_split(Value s, Value sep)
```

Split `s` on the single-byte ASCII separator char `sep` into a vector of
strings (adjacent separators yield empty strings). GC: `s` rooted; a bounded
no-GC region protects the growing vector and substrings.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L595))  
**Calls** (9): [`CHAR_CP`](clojure-codegen-runtime-00_types_c), [`IS_CHAR`](clojure-codegen-runtime-00_types_c), [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`die`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_vec_empty`](clojure-codegen-runtime-30_vector_c), [`cljn_conj`](clojure-codegen-runtime-60_records_and_dispatch_c)  

### `cljn_print_space`

**c function** · `extern` · [lines 612–612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L612)

```c
void cljn_print_space(void)
```

Write one ASCII space to current *out*; may lazily allocate the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L380))  
**Calls** (2): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)  

### `cljn_print_newline`

**c function** · `extern` · [lines 614–614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/90_print.c#L614)

```c
void cljn_print_newline(void)
```

Write one newline to current *out*; may lazily allocate the Writer.

**Used by** (1): `declare_runtime` in [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) ([L381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_abi.rs#L381))  
**Calls** (2): [`dynvar_get`](clojure-codegen-runtime-85_writers_c), [`writer_write`](clojure-codegen-runtime-85_writers_c)
