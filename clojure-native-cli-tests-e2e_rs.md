# `src/compiler/clojure-native-cli/tests/e2e.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [e2e.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs) · **Language:** Rust · **Lines:** 1986 · **Functions:** 8 (5 documented)

## Overview

End-to-end contracts for native compilation.

The tests invoke the public `build` command on temporary `.clj` sources,
execute the resulting host binaries, and compare observable output. They
require the C compiler driver selected by `CC`, as specified by
`specs/TESTING_STRATEGY.md`.

## At a glance

- **Defines:** 8 fn, 63 test
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (1), [lib.rs](clojure-value-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L10) | fn | `cli` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L14) | fn | `have_cc` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L23) | fn | `build_and_run` | Builds `src`, runs the resulting native program, and returns its stdout. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L28) | fn | `build_and_run_env` | Builds and runs `src` with additional runtime environment variables. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L33) | fn | `build_and_run_argv` | Builds and runs `src` with native command-line arguments. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L58) | fn | `build_and_run_project` | Builds a multi-file project: writes `(rel_path, content)` files under a fresh temp root, then builds `entry` (relative to the root) with `--source-path root` a… |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L90) | fn | `build_and_run_project_env` | Like `build_and_run_project`, but runs the resulting binary with extra environment variables (e.g. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L129) | fn | `build_and_run_with_options` | *undocumented* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L162) | test | `supports_every_cranelift_optimization_level` | *test; its name states the checked behavior* |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L185) | test | `rejects_invalid_cranelift_optimization_level` | *test; its name states the checked behavior* |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L195) | test | `optional_ir_mode_is_explicit_and_matches_the_default_pipeline` | *test; its name states the checked behavior* |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L209) | test | `rejects_invalid_ir_optimization_mode` | *test; its name states the checked behavior* |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L219) | test | `linear_router_params_404_405_and_via_chain` | *test; its name states the checked behavior* |
| [257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L257) | test | `http_server_subprocess_start_serve_stop_cycles` | *test; its name states the checked behavior* |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L324) | test | `http_server_open_close_cycles_do_not_leak` | *test; its name states the checked behavior* |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L349) | test | `http_server_does_not_leak_descriptors_across_requests` | *test; its name states the checked behavior* |
| [425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L425) | test | `http_service_lifecycle_and_signal_shutdown` | *test; its name states the checked behavior* |
| [499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L499) | test | `loopback_http_server_serves_real_requests` | *test; its name states the checked behavior* |
| [575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L575) | test | `http_request_parser_valid_and_malformed` | *test; its name states the checked behavior* |
| [605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L605) | test | `http_response_serializer_bytes_and_validation` | *test; its name states the checked behavior* |
| [631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L631) | test | `router_connector_full_p1_lifecycle` | *test; its name states the checked behavior* |
| [669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L669) | test | `interceptor_chain_enter_leave_terminate_recover` | *test; its name states the checked behavior* |
| [701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L701) | test | `per_namespace_symbols_allow_same_simple_name` | *test; its name states the checked behavior* |
| [726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L726) | test | `static_module_loader_two_namespace_project` | *test; its name states the checked behavior* |
| [755](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L755) | test | `builtin_stdlib_bundle_resolves_cljn_namespaces` | *test; its name states the checked behavior* |
| [776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L776) | test | `namespaced_keywords_and_type_predicates` | *test; its name states the checked behavior* |
| [795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L795) | test | `native_connector_test_request_shared_dispatch` | *test; its name states the checked behavior* |
| [824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L824) | test | `native_connector_validates_request_and_response` | *test; its name states the checked behavior* |
| [853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L853) | test | `native_connector_bodies_and_gc_stress` | *test; its name states the checked behavior* |
| [895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L895) | test | `static_module_loader_rejects_dependency_cycle` | *test; its name states the checked behavior* |
| [937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L937) | test | `top_level_def_globals_are_rooted` | *test; its name states the checked behavior* |
| [966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L966) | test | `compiles_and_runs_hello` | *test; its name states the checked behavior* |
| [981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L981) | test | `compiles_recursion_and_arithmetic` | *test; its name states the checked behavior* |
| [998](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L998) | test | `compiles_strings_and_lists` | *test; its name states the checked behavior* |
| [1018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1018) | test | `compiles_loop_recur` | *test; its name states the checked behavior* |
| [1035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1035) | test | `rooting_elision_preserves_gc_safety` | *test; its name states the checked behavior* |
| [1070](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1070) | test | `fixnum_fast_paths_correct` | *test; its name states the checked behavior* |
| [1091](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1091) | test | `compiles_protocols` | *test; its name states the checked behavior* |
| [1117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1117) | test | `compiles_large_hash_map` | *test; its name states the checked behavior* |
| [1140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1140) | test | `compiles_large_hash_set` | *test; its name states the checked behavior* |
| [1167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1167) | test | `compiles_associative_indexed_dispatch` | *test; its name states the checked behavior* |
| [1203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1203) | test | `compiles_transients` | *test; its name states the checked behavior* |
| [1229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1229) | test | `native_io_slurp_spit_getenv` | *test; its name states the checked behavior* |
| [1260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1260) | test | `with_out_str_captures_and_restores_out` | *test; its name states the checked behavior* |
| [1285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1285) | test | `binding_rebinds_and_restores_dynamic_vars` | *test; its name states the checked behavior* |
| [1309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1309) | test | `read_line_from_with_in_str` | *test; its name states the checked behavior* |
| [1334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1334) | test | `char_type_literals_conversion_and_read_char` | *test; its name states the checked behavior* |
| [1360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1360) | test | `path_helpers_join_name_parent` | *test; its name states the checked behavior* |
| [1381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1381) | test | `bytes_type_and_binary_io` | *test; its name states the checked behavior* |
| [1405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1405) | test | `read_string_edn_reader` | *test; its name states the checked behavior* |
| [1430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1430) | test | `file_streams_and_with_open` | *test; its name states the checked behavior* |
| [1461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1461) | test | `float_type_arithmetic_and_predicates` | *test; its name states the checked behavior* |
| [1488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1488) | test | `command_line_args_and_file_metadata` | *test; its name states the checked behavior* |
| [1512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1512) | test | `filesystem_operations` | *test; its name states the checked behavior* |
| [1545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1545) | test | `constant_vector_literals_are_hoisted` | *test; its name states the checked behavior* |
| [1570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1570) | test | `interprocedural_uniqueness_preserves_semantics` | *test; its name states the checked behavior* |
| [1599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1599) | test | `core_vector_builders_use_transients` | *test; its name states the checked behavior* |
| [1622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1622) | test | `auto_transient_loop_accumulators` | *test; its name states the checked behavior* |
| [1649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1649) | test | `structural_transients_preserve_persistence` | *test; its name states the checked behavior* |
| [1681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1681) | test | `compiles_multimethods` | *test; its name states the checked behavior* |
| [1713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1713) | test | `compiles_try_catch_finally` | *test; its name states the checked behavior* |
| [1740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1740) | test | `compiles_sorted_collections` | *test; its name states the checked behavior* |
| [1776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1776) | test | `compiles_records` | *test; its name states the checked behavior* |
| [1798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1798) | test | `compiles_variadic_multiarity_apply` | *test; its name states the checked behavior* |
| [1825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1825) | test | `compiled_stdlib_available` | *test; its name states the checked behavior* |
| [1848](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1848) | test | `compiles_collections` | *test; its name states the checked behavior* |
| [1873](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1873) | test | `compiles_closures_and_hof` | *test; its name states the checked behavior* |
| [1897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1897) | test | `compiles_core_macros` | *test; its name states the checked behavior* |
| [1917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1917) | test | `gc_correctness_under_stress` | *test; its name states the checked behavior* |
| [1938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1938) | test | `gc_reclaims_loop_garbage` | *test; its name states the checked behavior* |
| [1952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1952) | test | `native_binary_has_no_jvm_dep` | *test; its name states the checked behavior* |

## Items

### `cli`

**fn** · `private` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L10-L12)

```rust
fn cli() -> &'static str
```

*undocumented.*

### `have_cc`

**fn** · `private` · [lines 14–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L14-L20)

```rust
fn have_cc() -> bool
```

*undocumented.*

**Calls** (1): [`map`](clojure-span-src-lib_rs)  

### `build_and_run`

**fn** · `private` · [lines 23–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L23-L25)

```rust
fn build_and_run(name: &str, src: &str) -> String
```

Builds `src`, runs the resulting native program, and returns its stdout.

**Calls** (1): [`build_and_run_with_options`](clojure-native-cli-tests-e2e_rs)  

### `build_and_run_env`

**fn** · `private` · [lines 28–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L28-L30)

```rust
fn build_and_run_env(name: &str, src: &str, env: &[(&str, &str)]) -> String
```

Builds and runs `src` with additional runtime environment variables.

**Calls** (1): [`build_and_run_with_options`](clojure-native-cli-tests-e2e_rs)  
**Exercised by tests** (36): `http_server_open_close_cycles_do_not_leak` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L343)), `http_request_parser_valid_and_malformed` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L599)), `http_response_serializer_bytes_and_validation` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L625)), `top_level_def_globals_are_rooted` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L960)), `rooting_elision_preserves_gc_safety` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1064](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1064)), `fixnum_fast_paths_correct` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1085](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1085)), `compiles_protocols` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1111)), `compiles_large_hash_map` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1134)), `compiles_large_hash_set` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1161)), `compiles_associative_indexed_dispatch` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1197)), `compiles_transients` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1223)), `native_io_slurp_spit_getenv` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1246)) and 24 more  

### `build_and_run_argv`

**fn** · `private` · [lines 33–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L33-L53)

```rust
fn build_and_run_argv(name: &str, src: &str, argv: &[&str]) -> String
```

Builds and runs `src` with native command-line arguments.

**Exercised by tests** (1): `command_line_args_and_file_metadata` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L1502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1502))  

### `build_and_run_project`

**fn** · `private` · [lines 58–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L58-L86)

```rust
fn build_and_run_project(name: &str, files: &[(&str, &str)], entry: &str) -> String
```

Builds a multi-file project: writes `(rel_path, content)` files under a fresh
temp root, then builds `entry` (relative to the root) with `--source-path root`
and runs the resulting binary (ADR-0013 Gate 1 static module loader).

**Exercised by tests** (9): `linear_router_params_404_405_and_via_chain` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L249)), `router_connector_full_p1_lifecycle` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L654)), `interceptor_chain_enter_leave_terminate_recover` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L693)), `per_namespace_symbols_allow_same_simple_name` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L716)), `static_module_loader_two_namespace_project` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L745)), `builtin_stdlib_bundle_resolves_cljn_namespaces` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L770](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L770)), `native_connector_test_request_shared_dispatch` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L818)), `native_connector_validates_request_and_response` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L847](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L847)), `native_connector_bodies_and_gc_stress` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L880))  

### `build_and_run_project_env`

**fn** · `private` · [lines 90–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L90-L127)

```rust
fn build_and_run_project_env(
    name: &str,
    files: &[(&str, &str)],
    entry: &str,
    env: &[(&str, &str)],
) -> String
```

Like `build_and_run_project`, but runs the resulting binary with extra
environment variables (e.g. `CLJN_GC_STRESS`).

**Exercised by tests** (4): `linear_router_params_404_405_and_via_chain` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L251)), `router_connector_full_p1_lifecycle` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L658)), `interceptor_chain_enter_leave_terminate_recover` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L695)), `native_connector_bodies_and_gc_stress` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L884](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L884))  

### `build_and_run_with_options`

**fn** · `private` · [lines 129–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L129-L159)

```rust
fn build_and_run_with_options(
    name: &str,
    src: &str,
    build_options: &[&str],
    env: &[(&str, &str)],
) -> String
```

*undocumented.*

**Exercised by tests** (4): `build_and_run` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L24)), `build_and_run_env` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L29)), `supports_every_cranelift_optimization_level` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L173)), `optional_ir_mode_is_explicit_and_matches_the_default_pipeline` in [e2e.rs](clojure-native-cli-tests-e2e_rs) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L200))  

### `supports_every_cranelift_optimization_level`

**test** · `private` · [lines 162–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L162-L182)

```rust
fn supports_every_cranelift_optimization_level()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_with_options`](clojure-native-cli-tests-e2e_rs)  

### `rejects_invalid_cranelift_optimization_level`

**test** · `private` · [lines 185–192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L185-L192)

```rust
fn rejects_invalid_cranelift_optimization_level()
```

*test; its name states the checked behavior.*

### `optional_ir_mode_is_explicit_and_matches_the_default_pipeline`

**test** · `private` · [lines 195–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L195-L206)

```rust
fn optional_ir_mode_is_explicit_and_matches_the_default_pipeline()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_with_options`](clojure-native-cli-tests-e2e_rs)  

### `rejects_invalid_ir_optimization_mode`

**test** · `private` · [lines 209–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L209-L216)

```rust
fn rejects_invalid_ir_optimization_mode()
```

*test; its name states the checked behavior.*

### `linear_router_params_404_405_and_via_chain`

**test** · `private` · [lines 219–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L219-L254)

```rust
fn linear_router_params_404_405_and_via_chain()
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs), [`build_and_run_project_env`](clojure-native-cli-tests-e2e_rs)  

### `http_server_subprocess_start_serve_stop_cycles`

**test** · `private` · [lines 257–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L257-L321)

```rust
fn http_server_subprocess_start_serve_stop_cycles()
```

*test; its name states the checked behavior.*

### `http_server_open_close_cycles_do_not_leak`

**test** · `private` · [lines 324–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L324-L346)

```rust
fn http_server_open_close_cycles_do_not_leak()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `http_server_does_not_leak_descriptors_across_requests`

**test** · `private` · [lines 349–422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L349-L422)

```rust
fn http_server_does_not_leak_descriptors_across_requests()
```

*test; its name states the checked behavior.*

### `http_service_lifecycle_and_signal_shutdown`

**test** · `private` · [lines 425–496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L425-L496)

```rust
fn http_service_lifecycle_and_signal_shutdown()
```

*test; its name states the checked behavior.*

### `loopback_http_server_serves_real_requests`

**test** · `private` · [lines 499–572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L499-L572)

```rust
fn loopback_http_server_serves_real_requests()
```

*test; its name states the checked behavior.*

### `http_request_parser_valid_and_malformed`

**test** · `private` · [lines 575–602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L575-L602)

```rust
fn http_request_parser_valid_and_malformed()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `http_response_serializer_bytes_and_validation`

**test** · `private` · [lines 605–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L605-L628)

```rust
fn http_response_serializer_bytes_and_validation()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `router_connector_full_p1_lifecycle`

**test** · `private` · [lines 631–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L631-L666)

```rust
fn router_connector_full_p1_lifecycle()
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs), [`build_and_run_project_env`](clojure-native-cli-tests-e2e_rs)  

### `interceptor_chain_enter_leave_terminate_recover`

**test** · `private` · [lines 669–698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L669-L698)

```rust
fn interceptor_chain_enter_leave_terminate_recover()
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs), [`build_and_run_project_env`](clojure-native-cli-tests-e2e_rs)  

### `per_namespace_symbols_allow_same_simple_name`

**test** · `private` · [lines 701–723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L701-L723)

```rust
fn per_namespace_symbols_allow_same_simple_name()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs)  

### `static_module_loader_two_namespace_project`

**test** · `private` · [lines 726–752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L726-L752)

```rust
fn static_module_loader_two_namespace_project()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs)  

### `builtin_stdlib_bundle_resolves_cljn_namespaces`

**test** · `private` · [lines 755–773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L755-L773)

```rust
fn builtin_stdlib_bundle_resolves_cljn_namespaces()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs)  

### `namespaced_keywords_and_type_predicates`

**test** · `private` · [lines 776–792](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L776-L792)

```rust
fn namespaced_keywords_and_type_predicates()
```

*test; its name states the checked behavior.*

### `native_connector_test_request_shared_dispatch`

**test** · `private` · [lines 795–821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L795-L821)

```rust
fn native_connector_test_request_shared_dispatch()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs)  

### `native_connector_validates_request_and_response`

**test** · `private` · [lines 824–850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L824-L850)

```rust
fn native_connector_validates_request_and_response()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs)  

### `native_connector_bodies_and_gc_stress`

**test** · `private` · [lines 853–892](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L853-L892)

```rust
fn native_connector_bodies_and_gc_stress()
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_and_run_project`](clojure-native-cli-tests-e2e_rs), [`build_and_run_project_env`](clojure-native-cli-tests-e2e_rs)  

### `static_module_loader_rejects_dependency_cycle`

**test** · `private` · [lines 895–934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L895-L934)

```rust
fn static_module_loader_rejects_dependency_cycle()
```

*test; its name states the checked behavior.*

### `top_level_def_globals_are_rooted`

**test** · `private` · [lines 937–963](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L937-L963)

```rust
fn top_level_def_globals_are_rooted()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_and_runs_hello`

**test** · `private` · [lines 966–978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L966-L978)

```rust
fn compiles_and_runs_hello()
```

*test; its name states the checked behavior.*

### `compiles_recursion_and_arithmetic`

**test** · `private` · [lines 981–995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L981-L995)

```rust
fn compiles_recursion_and_arithmetic()
```

*test; its name states the checked behavior.*

### `compiles_strings_and_lists`

**test** · `private` · [lines 998–1015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L998-L1015)

```rust
fn compiles_strings_and_lists()
```

*test; its name states the checked behavior.*

### `compiles_loop_recur`

**test** · `private` · [lines 1018–1032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1018-L1032)

```rust
fn compiles_loop_recur()
```

*test; its name states the checked behavior.*

### `rooting_elision_preserves_gc_safety`

**test** · `private` · [lines 1035–1067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1035-L1067)

```rust
fn rooting_elision_preserves_gc_safety()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `fixnum_fast_paths_correct`

**test** · `private` · [lines 1070–1088](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1070-L1088)

```rust
fn fixnum_fast_paths_correct()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_protocols`

**test** · `private` · [lines 1091–1114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1091-L1114)

```rust
fn compiles_protocols()
```

*test; its name states the checked behavior.*

**Calls** (2): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs), [`List`](clojure-value-src-lib_rs)  

### `compiles_large_hash_map`

**test** · `private` · [lines 1117–1137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1117-L1137)

```rust
fn compiles_large_hash_map()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_large_hash_set`

**test** · `private` · [lines 1140–1164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1140-L1164)

```rust
fn compiles_large_hash_set()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_associative_indexed_dispatch`

**test** · `private` · [lines 1167–1200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1167-L1200)

```rust
fn compiles_associative_indexed_dispatch()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_transients`

**test** · `private` · [lines 1203–1226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1203-L1226)

```rust
fn compiles_transients()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `native_io_slurp_spit_getenv`

**test** · `private` · [lines 1229–1257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1229-L1257)

```rust
fn native_io_slurp_spit_getenv()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `with_out_str_captures_and_restores_out`

**test** · `private` · [lines 1260–1282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1260-L1282)

```rust
fn with_out_str_captures_and_restores_out()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `binding_rebinds_and_restores_dynamic_vars`

**test** · `private` · [lines 1285–1306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1285-L1306)

```rust
fn binding_rebinds_and_restores_dynamic_vars()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `read_line_from_with_in_str`

**test** · `private` · [lines 1309–1331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1309-L1331)

```rust
fn read_line_from_with_in_str()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `char_type_literals_conversion_and_read_char`

**test** · `private` · [lines 1334–1357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1334-L1357)

```rust
fn char_type_literals_conversion_and_read_char()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `path_helpers_join_name_parent`

**test** · `private` · [lines 1360–1378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1360-L1378)

```rust
fn path_helpers_join_name_parent()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `bytes_type_and_binary_io`

**test** · `private` · [lines 1381–1402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1381-L1402)

```rust
fn bytes_type_and_binary_io()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `read_string_edn_reader`

**test** · `private` · [lines 1405–1427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1405-L1427)

```rust
fn read_string_edn_reader()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `file_streams_and_with_open`

**test** · `private` · [lines 1430–1458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1430-L1458)

```rust
fn file_streams_and_with_open()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `float_type_arithmetic_and_predicates`

**test** · `private` · [lines 1461–1485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1461-L1485)

```rust
fn float_type_arithmetic_and_predicates()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `command_line_args_and_file_metadata`

**test** · `private` · [lines 1488–1509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1488-L1509)

```rust
fn command_line_args_and_file_metadata()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_argv`](clojure-native-cli-tests-e2e_rs)  

### `filesystem_operations`

**test** · `private` · [lines 1512–1542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1512-L1542)

```rust
fn filesystem_operations()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `constant_vector_literals_are_hoisted`

**test** · `private` · [lines 1545–1567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1545-L1567)

```rust
fn constant_vector_literals_are_hoisted()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `interprocedural_uniqueness_preserves_semantics`

**test** · `private` · [lines 1570–1596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1570-L1596)

```rust
fn interprocedural_uniqueness_preserves_semantics()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `core_vector_builders_use_transients`

**test** · `private` · [lines 1599–1619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1599-L1619)

```rust
fn core_vector_builders_use_transients()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `auto_transient_loop_accumulators`

**test** · `private` · [lines 1622–1646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1622-L1646)

```rust
fn auto_transient_loop_accumulators()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `structural_transients_preserve_persistence`

**test** · `private` · [lines 1649–1678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1649-L1678)

```rust
fn structural_transients_preserve_persistence()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_multimethods`

**test** · `private` · [lines 1681–1710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1681-L1710)

```rust
fn compiles_multimethods()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_try_catch_finally`

**test** · `private` · [lines 1713–1737](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1713-L1737)

```rust
fn compiles_try_catch_finally()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_sorted_collections`

**test** · `private` · [lines 1740–1773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1740-L1773)

```rust
fn compiles_sorted_collections()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_records`

**test** · `private` · [lines 1776–1795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1776-L1795)

```rust
fn compiles_records()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_variadic_multiarity_apply`

**test** · `private` · [lines 1798–1822](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1798-L1822)

```rust
fn compiles_variadic_multiarity_apply()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiled_stdlib_available`

**test** · `private` · [lines 1825–1845](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1825-L1845)

```rust
fn compiled_stdlib_available()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_collections`

**test** · `private` · [lines 1848–1870](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1848-L1870)

```rust
fn compiles_collections()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_closures_and_hof`

**test** · `private` · [lines 1873–1894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1873-L1894)

```rust
fn compiles_closures_and_hof()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `compiles_core_macros`

**test** · `private` · [lines 1897–1914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1897-L1914)

```rust
fn compiles_core_macros()
```

*test; its name states the checked behavior.*

### `gc_correctness_under_stress`

**test** · `private` · [lines 1917–1935](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1917-L1935)

```rust
fn gc_correctness_under_stress()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_and_run_env`](clojure-native-cli-tests-e2e_rs)  

### `gc_reclaims_loop_garbage`

**test** · `private` · [lines 1938–1949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1938-L1949)

```rust
fn gc_reclaims_loop_garbage()
```

*test; its name states the checked behavior.*

### `native_binary_has_no_jvm_dep`

**test** · `private` · [lines 1952–1986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/e2e.rs#L1952-L1986)

```rust
fn native_binary_has_no_jvm_dep()
```

*test; its name states the checked behavior.*
