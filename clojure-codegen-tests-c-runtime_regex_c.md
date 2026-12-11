# `src/compiler/clojure-codegen/tests/c/runtime_regex.c`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/tests/c](clojure-codegen-tests-c) · **Source:** [runtime_regex.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c) · **Language:** C · **Lines:** 276 · **Functions:** 7 (2 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 5 c function, 1 enum, 2 macro, 2 struct, 6 test
- **Entry points** (public or exported): `main`
- **Depends on:** [10_gc.c](clojure-codegen-runtime-10_gc_c) (13), [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) (7), [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) (5), [00_types.c](clojure-codegen-runtime-00_types_c) (3), [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) (3), [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) (2), [30_vector.c](clojure-codegen-runtime-30_vector_c) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L20) | macro | `CHECK` | *undocumented* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L29) | enum | `OK…` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L31) | struct | `DialectCase` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L38) | macro | `RX_CASE` | *undocumented* |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L45) | struct | `MatchCase` | A match case: mode 'f' (re-find) or 'm' (re-matches) and the JVM result as rendered by `render`. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L112) | c function | `str_value` | *undocumented* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L117) | c function | `expected_message` | The expected compile result of a dialect case: "" or "<class>: <message>". |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L127) | test | `test_dialect_table_matches_the_analyzer` | *test; its name states the checked behavior* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L150) | c function | `render` | Renders an engine result like the generator of MATCH_CASES: nil, or the groups g0\|g1\|... |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L170) | test | `test_matches_agree_with_the_jvm` | *test; its name states the checked behavior* |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L191) | test | `test_find_starts_at_the_given_offset_and_reports_the_end` | *test; its name states the checked behavior* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L203) | c function | `str_equals` | *undocumented* |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L210) | test | `test_cursors_slice_and_step_by_code_point` | *test; its name states the checked behavior* |
| [232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L232) | test | `test_prefixes_compile_or_fail_cleanly` | Compiles every prefix of every table pattern and runs each program found over adversarial inputs; the result is ignored, only memory safety and termination are… |
| [253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L253) | test | `test_limits_are_errors` | *test; its name states the checked behavior* |
| [266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L266) | c function | `main` | *undocumented* |

## Items

### `CHECK`

**macro** · [lines 20–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L20-L27)

```c
#define CHECK(condition)                                                        \
    do {                                                                        \
        if (!(condition)) {                                                     \
            fprintf(stderr, "CHECK falhou em %s:%d: %s\n", __FILE__, __LINE__, \
                    #condition);                                                \
            return 1;                                                           \
        }                                                                       \
    } while (0)
```

*undocumented.*

### `OK…`

**enum** · [lines 29–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L29)

```c
enum { … }
```

*undocumented.*

### `DialectCase`

**struct** · [lines 31–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L31-L35)

```c
typedef struct { … } DialectCase;
```

*undocumented.*

**Exercised by tests** (3): `(top level)` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L37)), `expected_message` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L117)), `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L130))  

### `RX_CASE`

**macro** · [lines 38–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L38)

```c
#define RX_CASE(kind, pattern, message) {kind, pattern, message},
```

*undocumented.*

### `MatchCase`

**struct** · [lines 45–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L45-L50)

```c
typedef struct { … } MatchCase;
```

A match case: mode 'f' (re-find) or 'm' (re-matches) and the JVM result as
rendered by `render`.

**Exercised by tests** (2): `(top level)` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L52)), `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L173))  

### `str_value`

**c function** · `static` · [lines 112–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L112-L114)

```c
static Value str_value(const char *s)
```

*undocumented.*

**Calls** (1): [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c)  
**Exercised by tests** (6): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L131)), `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L174)), `test_find_starts_at_the_given_offset_and_reports_the_end` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L192)), `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L211)), `test_prefixes_compile_or_fail_cleanly` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L244)), `test_limits_are_errors` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L261))  

### `expected_message`

**c function** · `static` · [lines 117–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L117-L125)

```c
static void expected_message(const DialectCase *c, char *buf, size_t size)
```

The expected compile result of a dialect case: "" or "<class>: <message>".

**Calls** (1): [`DialectCase`](clojure-codegen-tests-c-runtime_regex_c)  
**Exercised by tests** (1): `test_dialect_table_matches_the_analyzer` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L132))  

### `test_dialect_table_matches_the_analyzer`

**test** · `static` · [lines 127–146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L127-L146)

```c
static int test_dialect_table_matches_the_analyzer(void)
```

*test; its name states the checked behavior.*

**Calls** (6): [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_regex_compile`](clojure-codegen-runtime-99_regex_program_c), [`DialectCase`](clojure-codegen-tests-c-runtime_regex_c), [`expected_message`](clojure-codegen-tests-c-runtime_regex_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `render`

**c function** · `static` · [lines 150–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L150-L168)

```c
static void render(Value result, char *buf, size_t size)
```

Renders an engine result like the generator of MATCH_CASES: nil, or the
groups g0|g1|... in brackets with ~ for an unset group.

**Calls** (3): [`Str`](clojure-codegen-runtime-00_types_c), [`cljn_vec_count_raw`](clojure-codegen-runtime-30_vector_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c)  
**Exercised by tests** (1): `test_matches_agree_with_the_jvm` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L181))  

### `test_matches_agree_with_the_jvm`

**test** · `static` · [lines 170–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L170-L189)

```c
static int test_matches_agree_with_the_jvm(void)
```

*test; its name states the checked behavior.*

**Calls** (9): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_regex_find`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_matches`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_compile`](clojure-codegen-runtime-99_regex_program_c), [`MatchCase`](clojure-codegen-tests-c-runtime_regex_c), [`render`](clojure-codegen-tests-c-runtime_regex_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `test_find_starts_at_the_given_offset_and_reports_the_end`

**test** · `static` · [lines 191–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L191-L201)

```c
static int test_find_starts_at_the_given_offset_and_reports_the_end(void)
```

*test; its name states the checked behavior.*

**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_nth`](clojure-codegen-runtime-60_records_and_dispatch_c), [`cljn_regex_find`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_compile`](clojure-codegen-runtime-99_regex_program_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `str_equals`

**c function** · `static` · [lines 203–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L203-L208)

```c
static int str_equals(Value v, const char *expected)
```

*undocumented.*

**Calls** (2): [`Str`](clojure-codegen-runtime-00_types_c), [`obj_type`](clojure-codegen-runtime-10_gc_c)  
**Exercised by tests** (1): `test_cursors_slice_and_step_by_code_point` in [runtime_regex.c](clojure-codegen-tests-c-runtime_regex_c) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L217))  

### `test_cursors_slice_and_step_by_code_point`

**test** · `static` · [lines 210–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L210-L222)

```c
static int test_cursors_slice_and_step_by_code_point(void)
```

*test; its name states the checked behavior.*

**Calls** (6): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`cljn_regex_next`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_slice`](clojure-codegen-runtime-99_regex_match_c), [`str_equals`](clojure-codegen-tests-c-runtime_regex_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `test_prefixes_compile_or_fail_cleanly`

**test** · `static` · [lines 232–251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L232-L251)

```c
static int test_prefixes_compile_or_fail_cleanly(void)
```

Compiles every prefix of every table pattern and runs each program found
over adversarial inputs; the result is ignored, only memory safety and
termination are checked.

**Calls** (8): [`cljn_gc_popn`](clojure-codegen-runtime-10_gc_c), [`cljn_gc_push`](clojure-codegen-runtime-10_gc_c), [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_regex_find`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_matches`](clojure-codegen-runtime-99_regex_match_c), [`cljn_regex_compile`](clojure-codegen-runtime-99_regex_program_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `test_limits_are_errors`

**test** · `static` · [lines 253–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L253-L264)

```c
static int test_limits_are_errors(void)
```

*test; its name states the checked behavior.*

**Calls** (4): [`obj_type`](clojure-codegen-runtime-10_gc_c), [`cljn_str_from`](clojure-codegen-runtime-20_values_and_functions_c), [`cljn_regex_compile`](clojure-codegen-runtime-99_regex_program_c), [`str_value`](clojure-codegen-tests-c-runtime_regex_c)  

### `main`

**c function** · `extern` · [lines 266–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/c/runtime_regex.c#L266-L275)

```c
int main(void)
```

*undocumented.*
