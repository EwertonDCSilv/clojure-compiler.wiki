# `src/compiler/clojure-native-cli/tests/`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-native-cli](clojure-native-cli) · **Source:** [src/compiler/clojure-native-cli/tests](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests) · **Files:** 104 · **Functions:** 102 (75 documented)

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [fixtures/](clojure-native-cli-tests-fixtures) | 57 | 0 | 0 |
| [unit/](clojure-native-cli-tests-unit) | 4 | 7 | 0 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [allocation_budget.rs](clojure-native-cli-tests-allocation_budget_rs) | 144 | 1 (1 doc) | Allocation budgets of hot operations (#470, #471, #472, #484, #653). |
| [auto_keywords.rs](clojure-native-cli-tests-auto_keywords_rs) | 120 | 5 (0 doc) | CLI contracts for static-source auto-keywords and per-file namespace isolation. |
| [buildtime_config.rs](clojure-native-cli-tests-buildtime_config_rs) | 75 | 3 (2 doc) | Build-time configuration read by user macros (#268). |
| [cli_commands.rs](clojure-native-cli-tests-cli_commands_rs) | 73 | 1 (1 doc) | Process contracts for reader and interpreter commands shipped in the image. |
| [clojure_java_io.rs](clojure-native-cli-tests-clojure_java_io_rs) | 124 | 4 (3 doc) | Native clojure.java.io loading, writer ownership and explicit compatibility limits. |
| [clojure_pprint.rs](clojure-native-cli-tests-clojure_pprint_rs) | 45 | 0 (0 doc) | Native `clojure.pprint` (#243). |
| [clojure_set.rs](clojure-native-cli-tests-clojure_set_rs) | 45 | 0 (0 doc) | Native `clojure.set` (#231). |
| [clojure_string.rs](clojure-native-cli-tests-clojure_string_rs) | 45 | 0 (0 doc) | Native `clojure.string` without regex (#230). |
| [clojure_walk.rs](clojure-native-cli-tests-clojure_walk_rs) | 45 | 0 (0 doc) | Native `clojure.walk` (#262). |
| [core_async.rs](clojure-native-cli-tests-core_async_rs) | 117 | 2 (2 doc) | The single-threaded `clojure.core.async` subset (ADR-0023, #369). |
| [core_macros.rs](clojure-native-cli-tests-core_macros_rs) | 45 | 0 (0 doc) | Conditional, threading and `condp` macros, `declare` and variadic `comp` (#226). |
| [core_maps.rs](clojure-native-cli-tests-core_maps_rs) | 45 | 0 (0 doc) | Compiled-core map functions and nil-safe map primitives (#224). |
| [core_seqs.rs](clojure-native-cli-tests-core_seqs_rs) | 45 | 0 (0 doc) | Compiled-core sequence functions and the `seq?` primitive (#225). |
| [cross_ns_macros.rs](clojure-native-cli-tests-cross_ns_macros_rs) | 98 | 2 (2 doc) | Macros defined in one namespace and used from another (#213, ADR-0004). |
| [destructuring.rs](clojure-native-cli-tests-destructuring_rs) | 136 | 2 (2 doc) | Native sequential destructuring in `let`, `loop`, `fn`, `defn`, and `defn-`. |
| [diagnostic_lines.rs](clojure-native-cli-tests-diagnostic_lines_rs) | 44 | 2 (2 doc) | Diagnostics locate lines ended by LF, CR, or CRLF, as Clojure's `LineNumberingPushbackReader` does. |
| [e2e.rs](clojure-native-cli-tests-e2e_rs) | 1986 | 8 (5 doc) | End-to-end contracts for native compilation. |
| [fast_path_semantics.rs](clojure-native-cli-tests-fast_path_semantics_rs) | 96 | 1 (1 doc) | Semantic contracts of inline fast paths from the pre-release performance audit (#651). |
| [gc_frames.rs](clojure-native-cli-tests-gc_frames_rs) | 107 | 4 (1 doc) | End-to-end contracts for generated shadow-stack frame restoration. |
| [gensym_macros.rs](clojure-native-cli-tests-gensym_macros_rs) | 65 | 2 (2 doc) | `gensym` in build-time macros of several namespaces (#247). |
| [host_interop.rs](clojure-native-cli-tests-host_interop_rs) | 384 | 3 (3 doc) | Java interop through the closed host-class registry (ADR-0021, #323). |
| [http_bind_host.rs](clojure-native-cli-tests-http_bind_host_rs) | 116 | 4 (4 doc) | HTTP listener bind address (#645). |
| [http_keep_alive.rs](clojure-native-cli-tests-http_keep_alive_rs) | 248 | 12 (11 doc) | Persistent HTTP connections of the native provider (ADR-0025, #678). |
| [http_multi_value_headers.rs](clojure-native-cli-tests-http_multi_value_headers_rs) | 71 | 1 (1 doc) | Multi-value response headers (#646). |
| [java_io_file.rs](clojure-native-cli-tests-java_io_file_rs) | 82 | 2 (2 doc) | `java.io.File` over native paths and `instance? |
| [jvm_bridge.rs](clojure-native-cli-tests-jvm_bridge_rs) | 146 | 3 (3 doc) | Generic JVM bridge, `build --jvm-interop` (ADR-0024 amendment, #459). |
| [macro_destructuring.rs](clojure-native-cli-tests-macro_destructuring_rs) | 45 | 0 (0 doc) | Build-time user macros with destructured parameters (#245). |
| [macro_metadata.rs](clojure-native-cli-tests-macro_metadata_rs) | 45 | 0 (0 doc) | Type hints and array-map in build-time user macros (#246). |
| [native_symbols.rs](clojure-native-cli-tests-native_symbols_rs) | 83 | 2 (2 doc) | Native symbol values and `quote` of constant data (#214). |
| [ns_macros.rs](clojure-native-cli-tests-ns_macros_rs) | 61 | 2 (2 doc) | `*ns*`, `ns-name` and `dissoc` in build-time macros (#256). |
| [process_stop_signals.rs](clojure-native-cli-tests-process_stop_signals_rs) | 112 | 4 (4 doc) | Stop signals for programs without an HTTP server (#647). |
| [qualified_core.rs](clojure-native-cli-tests-qualified_core_rs) | 82 | 2 (2 doc) | `clojure.core`-qualified names compile like their unqualified spelling (#218). |
| [reader_eval.rs](clojure-native-cli-tests-reader_eval_rs) | 60 | 2 (2 doc) | Reader-eval `#=` is a security boundary: building or reading a source that contains it fails with E0032, and the embedded form never runs. |
| [refer_functions.rs](clojure-native-cli-tests-refer_functions_rs) | 77 | 2 (2 doc) | `:refer`, `:refer :all` and `:use ... |
| [regex.rs](clojure-native-cli-tests-regex_rs) | 145 | 2 (2 doc) | CLI regex reading, bootstrap data, and native compilation of regex literals: a literal in the ADR-0022 dialect builds into a Pattern, and one outside it or inv… |
| [reify_reduce_init.rs](clojure-native-cli-tests-reify_reduce_init_rs) | 63 | 1 (1 doc) | Native-only contracts of `reify` (#462). |
| [resource_roots.rs](clojure-native-cli-tests-resource_roots_rs) | 143 | 7 (2 doc) | Declared resource roots for `clojure.java.io/resource` (#409). |
| [ring_codec_interop.rs](clojure-native-cli-tests-ring_codec_interop_rs) | 78 | 1 (1 doc) | Native-only contracts of the ring.util.codec host members (#452, #453). |
| [slf4j_provider.rs](clojure-native-cli-tests-slf4j_provider_rs) | 128 | 2 (2 doc) | The native slf4j provider (#367). |
| [synchronous_future.rs](clojure-native-cli-tests-synchronous_future_rs) | 82 | 1 (1 doc) | The single-threaded `future` and the piped byte streams over it (#432). |
| [syntax_quote.rs](clojure-native-cli-tests-syntax_quote_rs) | 83 | 1 (0 doc) | Native CLI syntax-quote reading and scalar execution contracts. |
| [user_macros.rs](clojure-native-cli-tests-user_macros_rs) | 114 | 2 (2 doc) | Build-time expansion of same-namespace user macros (#212, ADR-0004). |
| [var_objects.rs](clojure-native-cli-tests-var_objects_rs) | 100 | 2 (2 doc) | `var`, Var objects and `eval` (#366). |
