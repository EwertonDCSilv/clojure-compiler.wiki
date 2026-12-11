# `src/compiler/clojure-codegen/runtime/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-codegen](clojure-codegen) · **Source:** [src/compiler/clojure-codegen/runtime](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime) · **Files:** 29 · **Functions:** 608 (525 documented)

## Overview

Ordered native runtime amalgamation.

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [00_types.c](clojure-codegen-runtime-00_types_c) | 170 | 11 (3 doc) | Native Value ABI, heap layouts, and shared runtime declarations. |
| [100_exceptions.c](clojure-codegen-runtime-100_exceptions_c) | 138 | 10 (5 doc) | Native throw and try/catch/finally control flow. |
| [105_class_hierarchy.c](clojure-codegen-runtime-105_class_hierarchy_c) | 245 | 6 (6 doc) | JVM class hierarchy of native values (#417). |
| [10_gc.c](clojure-codegen-runtime-10_gc_c) | 408 | 28 (17 doc) | Garbage collector and generated-code shadow stack. |
| [110_multimethods.c](clojure-codegen-runtime-110_multimethods_c) | 129 | 8 (6 doc) | Multimethod registration and invocation. |
| [120_test_introspection.c](clojure-codegen-runtime-120_test_introspection_c) | 12 | 2 (2 doc) | Test-only GC introspection ABI. |
| [130_io.c](clojure-codegen-runtime-130_io_c) | 842 | 57 (57 doc) | Synchronous native I/O and POSIX filesystem operations. |
| [140_reader.c](clojure-codegen-runtime-140_reader_c) | 351 | 22 (13 doc) | Runtime EDN reader used by read-string. |
| [150_http.c](clojure-codegen-runtime-150_http_c) | 433 | 19 (18 doc) | Strict bounded HTTP/1.x request parser (ADR-0013 Gate 4, §5). |
| [155_http_connections.c](clojure-codegen-runtime-155_http_connections_c) | 291 | 21 (21 doc) | Persistent connections of the loopback HTTP provider (ADR-0025, #678). |
| [160_server.c](clojure-codegen-runtime-160_server_c) | 419 | 25 (24 doc) | Loopback HTTP/1.1 provider (ADR-0013 Gate 4, §3/§4; ADR-0025). |
| [20_values_and_functions.c](clojure-codegen-runtime-20_values_and_functions_c) | 371 | 26 (26 doc) | Scalar constructors, cons cells, first-class functions, and call ABI. |
| [30_vector.c](clojure-codegen-runtime-30_vector_c) | 207 | 19 (8 doc) | Persistent and transient 32-way bitmapped vector tries. |
| [40_hash_collections.c](clojure-codegen-runtime-40_hash_collections_c) | 539 | 31 (25 doc) | Hash sets and maps. |
| [50_sorted_collections.c](clojure-codegen-runtime-50_sorted_collections_c) | 251 | 30 (21 doc) | Persistent sorted maps and sets implemented as LLRB trees. |
| [60_records_and_dispatch.c](clojure-codegen-runtime-60_records_and_dispatch_c) | 318 | 22 (21 doc) | Records, protocol/capability dispatch, and generic collection operations. |
| [70_transients.c](clojure-codegen-runtime-70_transients_c) | 158 | 6 (5 doc) | Batched mutation through transient collections. |
| [80_core_operations.c](clojure-codegen-runtime-80_core_operations_c) | 671 | 64 (60 doc) | Core arithmetic, equality, predicates, and sequence operations. |
| [85_writers.c](clojure-codegen-runtime-85_writers_c) | 350 | 25 (20 doc) | Dynamic Vars, writers, readers, and UTF-8 stream primitives. |
| [90_print.c](clojure-codegen-runtime-90_print_c) | 615 | 37 (30 doc) | Deterministic Value formatting and output. |
| [95_strings.c](clojure-codegen-runtime-95_strings_c) | 485 | 32 (32 doc) | String search, replacement, ASCII case mapping, trimming (issue #230), substrings and capitalization (issue #229). |
| [97_string_builder.c](clojure-codegen-runtime-97_string_builder_c) | 147 | 11 (11 doc) | Mutable string builders backing `java.lang.StringBuilder` (ADR-0021, #324). |
| [98_host_objects.c](clojure-codegen-runtime-98_host_objects_c) | 204 | 13 (13 doc) | Instances of registered host classes without a dedicated runtime type (ADR-0021): the Throwable family and java.lang.StackTraceElement (#325), java.util.concur… |
| [99_regex_match.c](clojure-codegen-runtime-99_regex_match_c) | 497 | 28 (28 doc) | Regular expressions, part 4 of 4: matching (ADR-0022, #371). |
| [99_regex_parse.c](clojure-codegen-runtime-99_regex_parse_c) | 280 | 15 (15 doc) | Regular expressions, part 2 of 4: grammar (ADR-0022, #371). |
| [99_regex_program.c](clojure-codegen-runtime-99_regex_program_c) | 262 | 13 (13 doc) | Regular expressions, part 3 of 4: program generation (ADR-0022, #371). |
| [99_regex_syntax.c](clojure-codegen-runtime-99_regex_syntax_c) | 445 | 27 (25 doc) | Regular expressions, part 1 of 4: syntax (ADR-0022, #371). |
| [README.md](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/README.md) | 54 | — | Runtime C modules |
| [runtime_all.c](clojure-codegen-runtime-runtime_all_c) | 35 | 0 (0 doc) | Ordered native runtime amalgamation. |
