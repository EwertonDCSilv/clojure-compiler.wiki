# `src/compiler/clojure-codegen/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs) · **Language:** Rust · **Lines:** 3060 · **Functions:** 94 (54 documented)

## Overview

Native object generation from an analyzed compiler program.

`compile_object` lowers a `Program` through Cranelift into a relocatable
object for the host target. Generated code and the embedded C runtime share a
tagged 64-bit `Value` representation: fixnums use `(n << 1) | 1`, heap
pointers have low bits `000`, and several scalar values are immediate.

All callable entries use the uniform ABI `(self, argc, argv) -> Value`.
Heap-capable values live in a generated shadow stack across allocation
safepoints. Semantic slow paths, allocation, collections, exceptions,
dispatch, and I/O are provided by `RUNTIME_C`; selected fixnum and vector
operations have guarded inline fast paths.

## At a glance

- **Defines:** 1 const, 3 fn, 1 macro, 90 method, 2 struct
- **Entry points** (public or exported): `compile_object`, `compile_object_with_options`, `compile_object_with_options_and_stats`
- **Used by:** [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (8), [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) (7), [function_constants.rs](clojure-codegen-src-function_constants_rs) (6), [symbols.rs](clojure-codegen-src-symbols_rs) (6), [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) (4), [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) (4), [strings.rs](clojure-codegen-src-strings_rs) (4), [vector_literal.rs](clojure-codegen-src-vector_literal_rs) (4), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (3), [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) (1), [main.rs](clojure-native-cli-src-main_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (59), [lib.rs](clojure-diagnostics-src-lib_rs) (51), [builder.rs](clojure-ir-src-builder_rs) (38), [constants.rs](clojure-codegen-src-constants_rs) (33), [value.rs](clojure-codegen-src-value_rs) (27), [options.rs](clojure-codegen-src-options_rs) (6), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (5), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (3), [stats.rs](clojure-codegen-src-stats_rs) (3), [symbols.rs](clojure-codegen-src-symbols_rs) (3), [function_constants.rs](clojure-codegen-src-function_constants_rs) (2), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (2) and 8 more files
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (9), [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) (1), [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L56) | macro | `embed_runtime_modules` | *undocumented* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L73) | const | `RUNTIME_C` | Amalgamated C runtime source compiled during the native link step. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L117) | fn | `compile_object` | Compiles `program` into a relocatable object for the host target. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L132) | fn | `compile_object_with_options` | Compiles `program` with explicit backend options. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L143) | fn | `compile_object_with_options_and_stats` | Compiles a program and returns deterministic structural lowering metrics. |
| [403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L403) | struct | `RecurTarget` | Recur target containing a loop header and slots to rebind. |
| [408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L408) | struct | `FnGen` | *undocumented* |
| [443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L443) | method | `FnGen::new` | *undocumented* |
| [478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L478) | method | `FnGen::new_var` | *undocumented* |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L485) | method | `FnGen::slot_kind` | *undocumented* |
| [494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L494) | method | `FnGen::kind_of` | Classifies an expression, with `extra` overriding not-yet-bound slots. |
| [552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L552) | method | `FnGen::loop_slot_kinds` | Computes loop-slot kinds to a monotone `Imm -> Heap` fixed point. |
| [592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L592) | method | `FnGen::collect_recur_kinds` | Joins argument kinds from every `recur` targeting the current loop. |
| [624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L624) | method | `FnGen::plan_method_roots` | Plans compact root slots from conservative method representation facts. |
| [651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L651) | method | `FnGen::collect_bound_roots` | *undocumented* |
| [753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L753) | method | `FnGen::expr_pushes` | Returns whether evaluating `ast` leaves a temporary shadow-stack root. |
| [779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L779) | method | `FnGen::operand` | Evaluates an operand and reports whether it left a shadow-stack root. |
| [790](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L790) | method | `FnGen::raw_fixnum_operand` | Evaluates a proven fixnum as an untagged payload. |
| [820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L820) | method | `FnGen::spill_arg` | Evaluates a call argument and guarantees a contiguous shadow-stack slot. |
| [831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L831) | method | `FnGen::ensure_sp_var` | Returns the Cranelift variable that caches `gc_sp`, initializing it on first use by loading from the global. |
| [845](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L845) | method | `FnGen::read_sp` | *undocumented* |
| [849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L849) | method | `FnGen::write_sp` | *undocumented* |
| [855](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L855) | method | `FnGen::flush_sp` | Stores the cached `gc_sp` to the global so that GC or callee functions see the current root depth. |
| [865](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L865) | method | `FnGen::sync_sp` | Reloads `gc_sp` from the global into the cache. |
| [876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L876) | method | `FnGen::addr_gc_sp` | *undocumented* |
| [882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L882) | method | `FnGen::addr_gc_stack` | *undocumented* |
| [889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L889) | method | `FnGen::slot_addr` | Computes the address of `gc_stack`idx``. |
| [896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L896) | method | `FnGen::gc_push_val` | Pushes one root: stores `v` at `gc_stack`gc_sp`` and increments the cached sp. |
| [903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L903) | method | `FnGen::gc_popn` | *undocumented* |
| [911](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L911) | method | `FnGen::gc_popn_val` | Pops a root count computed at runtime. |
| [917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L917) | method | `FnGen::gc_set_local` | Writes a local root slot as `gc_stack[base + slot] = v`. |
| [930](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L930) | method | `FnGen::bind_local` | Binds a heap-capable local and mirrors it into its root slot. |
| [938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L938) | method | `FnGen::bind_local_kind` | Binds a local whose static value kind is known. |
| [952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L952) | method | `FnGen::bind_raw_fixnum` | Binds one local as an untagged fixnum payload. |
| [974](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L974) | method | `FnGen::enter_planned_frame` | GC: enters a frame unless zero fixed slots and a balanced result prove it redundant. |
| [986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L986) | method | `FnGen::leave_frame` | *undocumented* |
| [995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L995) | method | `FnGen::build_entry` | *undocumented* |
| [1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1080) | method | `FnGen::build_specialized_fixnum_entry` | Builds the compiler-private raw-fixnum entry for one closed method. |
| [1137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1137) | method | `FnGen::gen_dispatch` | Resolves a protocol implementation and forwards the original arguments. |
| [1175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1175) | method | `FnGen::gen_method_body` | Binds fixed/rest parameters and compiles one matched arity body. |
| [1219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1219) | method | `FnGen::build_main` | *undocumented* |
| [1244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1244) | method | `FnGen::konst` | *undocumented* |
| [1248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1248) | method | `FnGen::call1` | *undocumented* |
| [1256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1256) | method | `FnGen::call2` | *undocumented* |
| [1264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1264) | method | `FnGen::call0` | *undocumented* |
| [1272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1272) | method | `FnGen::call3` | *undocumented* |
| [1280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1280) | method | `FnGen::call_void3` | *undocumented* |
| [1287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1287) | method | `FnGen::call_void4` | *undocumented* |
| [1295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1295) | method | `FnGen::func_addr` | Materializes the code address of a declared function. |
| [1299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1299) | method | `FnGen::call_void` | *undocumented* |
| [1310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1310) | method | `FnGen::expr_val` | Evaluates an expression in a non-diverging operand position. |
| [1327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1327) | method | `FnGen::expr` | Lowers an expression while preserving the root-stack invariant. |
| [1498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1498) | method | `FnGen::gen_vec` | Builds a persistent vector through successive net-zero `conj` calls. |
| [1516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1516) | method | `FnGen::gen_const_vec` | Loads or initializes an immediate-only vector literal cache site. |
| [1540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1540) | method | `FnGen::gen_vec_build` | *undocumented* |
| [1562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1562) | method | `FnGen::gen_sorted_set` | Builds a sorted set by conjoining each item into an empty tree. |
| [1579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1579) | method | `FnGen::gen_sorted_map` | Builds a sorted map by associating each pair into a rooted empty tree. |
| [1597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1597) | method | `FnGen::gen_set` | *undocumented* |
| [1611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1611) | method | `FnGen::gen_map` | *undocumented* |
| [1633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1633) | method | `FnGen::gen_nth_fast` | Emits the inline fast path for two-argument `(nth vector index)`. |
| [1785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1785) | method | `FnGen::gen_assoc` | Lowers variadic assoc by evaluating all operands before a left fold. |
| [1809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1809) | method | `FnGen::make_kw_value` | Loads the cached keyword `name` without pushing the result (#472). |
| [1814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1814) | method | `FnGen::gen_make_record` | Builds a record with net-zero shadow-stack depth. |
| [1833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1833) | method | `FnGen::gen_make_fn` | Evaluates captures, allocates a function object, and fills `freev`. |
| [1859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1859) | method | `FnGen::gen_call_value` | Emits an indirect callable invocation with net-zero shadow-stack depth. |
| [1888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1888) | method | `FnGen::gen_apply` | Lowers apply by rooting callable/fixed args and spreading the collection. |
| [1924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1924) | method | `FnGen::if_condition` | The branch condition of `(if test ...)`: an inline type test branches on the type byte (#484); other tests compare with nil/false (`cljn_truthy` if pushed). |
| [1946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1946) | method | `FnGen::gen_if` | *undocumented* |
| [2001](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2001) | method | `FnGen::gen_loop` | *undocumented* |
| [2035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2035) | method | `FnGen::gen_recur` | *undocumented* |
| [2074](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2074) | method | `FnGen::gen_call` | Calls a function or primitive with net-zero shadow-stack effect. |
| [2131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2131) | method | `FnGen::fix_both_guard` | Tests whether both operands are fixnums with `(a & b & 1) != 0`. |
| [2136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2136) | method | `FnGen::fix_guard` | *undocumented* |
| [2140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2140) | method | `FnGen::fix_retag` | *undocumented* |
| [2145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2145) | method | `FnGen::fix_in_range` | Tests whether `raw` is in the representable fixnum range. |
| [2158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2158) | method | `FnGen::gen_fix_arith` | Emits guarded inline addition/subtraction with runtime fallback. |
| [2205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2205) | method | `FnGen::gen_fix_mul` | Emits guarded inline multiplication with runtime fallback. |
| [2242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2242) | method | `FnGen::gen_fix_unop` | Emits guarded inline increment/decrement with runtime fallback. |
| [2278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2278) | method | `FnGen::gen_fix_div` | Emits guarded inline quotient or floored modulus with runtime fallback. |
| [2336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2336) | method | `FnGen::gen_fix_cmp` | Emits guarded inline numeric comparison with runtime fallback. |
| [2380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2380) | method | `FnGen::fold_fix` | Folds addition or subtraction through the pairwise fast path. |
| [2401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2401) | method | `FnGen::fix_cmp2` | *undocumented* |
| [2414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2414) | method | `FnGen::fix_una` | *undocumented* |
| [2429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2429) | method | `FnGen::gen_raw_fix_arith` | Checked raw fixnum addition/subtraction with the tagged runtime as the semantic overflow slow path. |
| [2467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2467) | method | `FnGen::gen_raw_fix_mul` | *undocumented* |
| [2497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2497) | method | `FnGen::gen_raw_fix_unop` | *undocumented* |
| [2524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2524) | method | `FnGen::gen_raw_fix_div` | *undocumented* |
| [2577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2577) | method | `FnGen::gen_raw_fixnum_prim` | Lowers one proven arithmetic island entirely in raw fixnum form. |
| [2634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2634) | method | `FnGen::gen_proven_fixnum_prim` | Lowers an IR-proven fixnum primitive without redundant tag guards. |
| [2683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2683) | method | `FnGen::gen_tagged_proven_fixnum_prim` | Preserves the admitted ADR-0014 tagged lowering when ADR-0015 is off. |
| [2771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2771) | method | `FnGen::gen_prim` | *undocumented* |
| [2971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2971) | method | `FnGen::tern` | Calls a ternary primitive with net-zero root-stack effect. |
| [2980](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2980) | method | `FnGen::bin` | *undocumented* |
| [2987](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2987) | method | `FnGen::una` | *undocumented* |
| [2994](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2994) | method | `FnGen::gen_print` | *undocumented* |
| [3018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3018) | method | `FnGen::gen_str` | *undocumented* |
| [3040](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3040) | method | `FnGen::gen_list` | *undocumented* |

## Items

### `embed_runtime_modules`

**macro** · `pub(crate)` · [lines 56–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L56-L71)

```rust
macro_rules! embed_runtime_modules
```

*undocumented.*

**Used by** (1): `RUNTIME_C` in [lib.rs](clojure-codegen-src-lib_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L73))  
**Calls** (1): [`RUNTIME_C`](clojure-codegen-src-lib_rs)  

### `RUNTIME_C`

**const** · `pub` · [lines 73–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L73-L107)

```rust
embed_runtime_modules!(
    ("types", "../runtime/00_types.c"),
    ("gc", "../runtime/10_gc.c"),
    (
        "values-and-functions",
        "../runtime/20_values_and_functions.c"
    ),
    ("vector", "../runtime/30_vector.c"),
    ("hash-collections", "../runtime/40_hash_collections.c"),
    ("sorted-collections", "../runtime/50_sorted_collections.c"),
    (
        "records-and-dispatch",
        "../runtime/60_records_and_dispatch.c"
    ),
    ("transients", "../runtime/70_transients.c"),
    ("core-operations", "../runtime/80_core_operations.c"),
    ("writers", "../runtime/85_writers.c"),
    ("print", "../runtime/90_print.c"),
    ("strings", "../runtime/95_strings.c"),
    ("string-builder", "../runtime/97_string_builder.c"),
    …
```

Amalgamated C runtime source compiled during the native link step.

Runtime fragments remain separate for review and subsystem tests but
are concatenated in the declared order. The C compiler receives one
translation unit, preserving internal visibility and cross-subsystem
optimization.

**Used by** (2): `embed_runtime_modules` in [lib.rs](clojure-codegen-src-lib_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L64)), `runtime` in [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L71))  
**Calls** (1): [`embed_runtime_modules`](clojure-codegen-src-lib_rs)  
**Exercised by tests** (2): `embedded_runtime_is_the_ordered_concatenation_of_unique_modules` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L14)), `runtime_without_bridge_is_the_plain_runtime` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L43))  

### `compile_object`

**fn** · `pub` · [lines 117–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L117-L119)

```rust
pub fn compile_object(program: &Program) -> Result<Vec<u8>, Diagnostics>
```

Compiles `program` into a relocatable object for the host target.

Uses `CodegenOptions::default`.

#### Errors

Returns diagnostics when the host ISA, Cranelift configuration, symbol
declaration, lowering, verification, or object emission fails.

**Calls** (4): [`Program`](clojure-analyzer-src-ast_rs), [`compile_object_with_options`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (1): `compiles_minimal_program_to_nonempty_object` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L87))  

### `compile_object_with_options`

**fn** · `pub` · [lines 132–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L132-L137)

```rust
pub fn compile_object_with_options(
    program: &Program,
    options: CodegenOptions,
) -> Result<Vec<u8>, Diagnostics>
```

Compiles `program` with explicit backend options.

Output contains generated program functions and external references to the C
runtime ABI; the CLI is responsible for compiling `RUNTIME_C` and linking
both objects into an executable.

#### Errors

Returns diagnostics when the target or Cranelift setup fails, an analyzed AST
violates a lowering invariant, generated IR fails verification, or the object
cannot be emitted.

**Used by** (1): `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L118))  
**Calls** (4): [`Program`](clojure-analyzer-src-ast_rs), [`compile_object_with_options_and_stats`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (1): `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L106))  

### `compile_object_with_options_and_stats`

**fn** · `pub` · [lines 143–399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L143-L399)

```rust
pub fn compile_object_with_options_and_stats(
    program: &Program,
    options: CodegenOptions,
) -> Result<(Vec<u8>, OptimizationStats), Diagnostics>
```

Compiles a program and returns deterministic structural lowering metrics.

The object bytes are identical to `compile_object_with_options` for the
same inputs and options; collecting counters does not alter generated IR.

**Used by** (2): `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L136)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L380))  
**Calls** (18): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`ConstSites`](clojure-codegen-src-constants_rs), [`collect_strings`](clojure-codegen-src-constants_rs), [`single_d`](clojure-codegen-src-diagnostics_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`FnGen`](clojure-codegen-src-lib_rs), [`build_entry`](clojure-codegen-src-lib_rs), [`build_main`](clojure-codegen-src-lib_rs), [`build_specialized_fixnum_entry`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`cranelift_value`](clojure-codegen-src-options_rs), [`declare_runtime`](clojure-codegen-src-runtime_abi_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`has_errors`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (7): `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L14)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L164)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L207)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L288)), `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L343)), `runtime_calls_for_unary_body` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L392)), `runtime_calls_for_call_with` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L504))  

### `RecurTarget`

**struct** · `pub(crate)` · [lines 403–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L403-L406)

```rust
struct RecurTarget
```

Recur target containing a loop header and slots to rebind.

**Used by** (4): `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L421)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1114)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1201)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2024](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2024))  
**Calls** (1): [`Block`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `header` | — |
| `slots` | — |

### `FnGen`

**struct** · `pub(crate)` · [lines 408–439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L408-L439)

```rust
struct FnGen<'a>
```

*undocumented.*

**Used by** (12): `(top level)` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L13)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L281)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L441)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L456)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L17)), `(top level)` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L16)), `(top level)` in [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L14)), `(top level)` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L20)), `(top level)` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L21)), `(top level)` in [strings.rs](clojure-codegen-src-strings_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L7)), `(top level)` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L13)), `(top level)` in [vector_literal.rs](clojure-codegen-src-vector_literal_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/vector_literal.rs#L14))  
**Calls** (6): [`ConstSites`](clojure-codegen-src-constants_rs), [`RecurTarget`](clojure-codegen-src-lib_rs), [`Runtime`](clojure-codegen-src-runtime_abi_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs), [`VKind`](clojure-codegen-src-value_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs)  

| Member | Description |
| --- | --- |
| `module` | — |
| `builder` | — |
| `ptr` | — |
| `rt` | — |
| `fn_ids` | — |
| `specialized_fn_ids` | — |
| `str_data` | — |
| `vars` | — |
| `kinds` | Static Value kind for each in-scope local slot. |
| `raw_fixnum_slots` | Locals stored as untagged fixnum payloads in the ADR-0015 candidate. |
| `recur_targets` | — |
| `frame_base` | Raw shadow-stack frame base established at function entry. |
| `gc_sp_var` | Cached `gc_sp` value (D1, ADR-0018): loaded once per function from the global and updated locally on each push/pop. |
| `root_slots` | Compact source-local to shadow-stack slot mapping. |
| `self_var` | Current closure `self`, used to read capture slots. |
| `next_const` | Program-wide constant-vector site counter. |
| `enable_adr15` | Whether the isolated ADR-0015 candidate bundle is enabled. |
| `stats` | Shared aggregate metrics for every generated entry. |

### `FnGen::new`

**method** · `pub(crate)` · in `impl FnGen` · [lines 443–476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L443-L476)

```rust
fn new(
    module: &'a mut ObjectModule,
    func: &'a mut cranelift_codegen::ir::Function,
    fbctx: &'a mut FunctionBuilderContext,
    ptr: types::Type,
    rt: &'a Runtime,
    fn_ids: &'a HashMap<String, (FuncId, usize)>,
    specialized_fn_ids: &'a HashMap<(String, usize), FuncId>,
    str_data: &'a HashMap<String, (DataId, usize)>,
    next_const: &'a ConstSites,
    enable_adr15: bool,
    stats: &'a RefCell<OptimizationStats>,
) -> Self
```

*undocumented.*

**Calls** (5): [`ConstSites`](clojure-codegen-src-constants_rs), [`FnGen`](clojure-codegen-src-lib_rs), [`Runtime`](clojure-codegen-src-runtime_abi_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs)  

### `FnGen::new_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 478–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L478-L482)

```rust
fn new_var(&mut self, slot: u32) -> Variable
```

*undocumented.*

**Used by** (2): `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L941)), `bind_raw_fixnum` in [lib.rs](clojure-codegen-src-lib_rs) ([L955](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L955))  

### `FnGen::slot_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 485–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L485-L491)

```rust
fn slot_kind(&self, slot: u32, extra: &HashMap<u32, VKind>) -> VKind
```

*undocumented.*

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L512))  
**Calls** (1): [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::kind_of`

**method** · `pub(crate)` · in `impl FnGen` · [lines 494–546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L494-L546)

```rust
fn kind_of(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> VKind
```

Classifies an expression, with `extra` overriding not-yet-bound slots.

**Used by** (6): `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L558)), `collect_recur_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L604)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L662)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L766)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1399)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1948))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`slot_kind`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs), [`prim_fixnum_result`](clojure-codegen-src-value_rs), [`prim_imm_result`](clojure-codegen-src-value_rs)  

### `FnGen::loop_slot_kinds`

**method** · `pub(crate)` · in `impl FnGen` · [lines 552–585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L552-L585)

```rust
fn loop_slot_kinds(
    &self,
    slots: &[(u32, Ast)],
    body: &Ast,
    extra: &HashMap<u32, VKind>,
) -> HashMap<u32, VKind>
```

Computes loop-slot kinds to a monotone `Imm -> Heap` fixed point.

A slot remains immediate only when its initializer and every matching
recur argument are immediate.

**Used by** (4): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L524)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L671)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L771)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2004](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2004))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`collect_recur_kinds`](clojure-codegen-src-lib_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::collect_recur_kinds`

**method** · `pub(crate)` · in `impl FnGen` · [lines 592–621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L592-L621)

```rust
fn collect_recur_kinds(
    &self,
    ast: &Ast,
    env: &HashMap<u32, VKind>,
    rec: &mut [VKind],
    seen: &mut bool,
)
```

Joins argument kinds from every `recur` targeting the current loop.

Nested loops own their recurs. Because `recur` occurs only in tail
position, traversal needs only conditional branches, let bodies, and do
statements.

**Used by** (1): `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L567))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::plan_method_roots`

**method** · `pub(crate)` · in `impl FnGen` · [lines 624–649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L624-L649)

```rust
fn plan_method_roots(&mut self, methods: &[FnMethod])
```

Plans compact root slots from conservative method representation facts.

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1032))  
**Calls** (2): [`collect_bound_roots`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::collect_bound_roots`

**method** · `pub(crate)` · in `impl FnGen` · [lines 651–746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L651-L746)

```rust
fn collect_bound_roots(
    &self,
    ast: &Ast,
    environment: &HashMap<u32, VKind>,
    rooted: &mut BTreeSet<u32>,
)
```

*undocumented.*

**Used by** (2): `plan_method_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L642)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1095](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1095))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::expr_pushes`

**method** · `pub(crate)` · in `impl FnGen` · [lines 753–776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L753-L776)

```rust
fn expr_pushes(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> bool
```

Returns whether evaluating `ast` leaves a temporary shadow-stack root.

Heap expressions normally push. A local does not because either it is
immediate or its frame slot already roots it. `Do`, `Let`, and `Loop`
delegate the decision to the expression that produces their result.

**Used by** (4): `operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L780)), `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1037](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1037)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1101)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1949))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 779–783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L779-L783)

```rust
fn operand(&mut self, ast: &Ast) -> Result<(CValue, bool), Diagnostic>
```

Evaluates an operand and reports whether it left a shadow-stack root.

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`expr_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::raw_fixnum_operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 790–814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L790-L814)

```rust
fn raw_fixnum_operand(&mut self, ast: &Ast) -> Result<(CValue, usize), Diagnostic>
```

Evaluates a proven fixnum as an untagged payload.

Raw locals and nested proven arithmetic remain unboxed. Other proven
expressions cross the tagged boundary once and retain the ordinary
temporary-root accounting.

**Used by** (6): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1401)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2009](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2009)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2046](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2046)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2091](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2091)), `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2585)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2649))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`gen_raw_fixnum_prim`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::spill_arg`

**method** · `pub(crate)` · in `impl FnGen` · [lines 820–826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L820-L826)

```rust
fn spill_arg(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates a call argument and guarantees a contiguous shadow-stack slot.

Even immediate arguments are spilled because `argv` points directly into
the root stack.

**Used by** (14): `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L48)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1445)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1546)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1565)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1582)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1600)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1614)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1841)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1861)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1890)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3005)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3025](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3025)) and 2 more  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::ensure_sp_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 831–844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L831-L844)

```rust
fn ensure_sp_var(&mut self) -> Variable
```

Returns the Cranelift variable that caches `gc_sp`, initializing it on
first use by loading from the global.

**Used by** (3): `read_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L846)), `write_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L850)), `enter_planned_frame` in [lib.rs](clojure-codegen-src-lib_rs) ([L975](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L975))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::read_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 845–848](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L845-L848)

```rust
fn read_sp(&mut self) -> CValue
```

*undocumented.*

**Used by** (5): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L897)), `gc_popn` in [lib.rs](clojure-codegen-src-lib_rs) ([L905](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L905)), `gc_popn_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L912)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L34)), `inline_argv` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L80))  
**Calls** (1): [`ensure_sp_var`](clojure-codegen-src-lib_rs)  

### `FnGen::write_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 849–852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L849-L852)

```rust
fn write_sp(&mut self, val: CValue)
```

*undocumented.*

**Used by** (4): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L901](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L901)), `gc_popn` in [lib.rs](clojure-codegen-src-lib_rs) ([L907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L907)), `gc_popn_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L914)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L54))  
**Calls** (1): [`ensure_sp_var`](clojure-codegen-src-lib_rs)  

### `FnGen::flush_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 855–862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L855-L862)

```rust
fn flush_sp(&mut self)
```

Stores the cached `gc_sp` to the global so that GC or callee functions
see the current root depth.  Called before every runtime call.

**Used by** (11): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1162)), `call1` in [lib.rs](clojure-codegen-src-lib_rs) ([L1250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1250)), `call2` in [lib.rs](clojure-codegen-src-lib_rs) ([L1258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1258)), `call0` in [lib.rs](clojure-codegen-src-lib_rs) ([L1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1266)), `call3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1274)), `call_void3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1282)), `call_void4` in [lib.rs](clojure-codegen-src-lib_rs) ([L1289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1289)), `call_void` in [lib.rs](clojure-codegen-src-lib_rs) ([L1301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1301)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1876)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1908](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1908)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2098))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::sync_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 865–874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L865-L874)

```rust
fn sync_sp(&mut self)
```

Reloads `gc_sp` from the global into the cache.  Called after calls
that may modify the global (e.g. `cljn_spread_args`).

**Used by** (11): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1167)), `call1` in [lib.rs](clojure-codegen-src-lib_rs) ([L1253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1253)), `call2` in [lib.rs](clojure-codegen-src-lib_rs) ([L1261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1261)), `call0` in [lib.rs](clojure-codegen-src-lib_rs) ([L1269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1269)), `call3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1277)), `call_void3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1285)), `call_void4` in [lib.rs](clojure-codegen-src-lib_rs) ([L1292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1292)), `call_void` in [lib.rs](clojure-codegen-src-lib_rs) ([L1304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1304)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1881)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1913)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2100))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::addr_gc_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 876–881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L876-L881)

```rust
fn addr_gc_sp(&mut self) -> CValue
```

*undocumented.*

**Used by** (4): `ensure_sp_var` in [lib.rs](clojure-codegen-src-lib_rs) ([L836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L836)), `flush_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L857](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L857)), `sync_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L867)), `inline_gc_leave` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L74))  

### `FnGen::addr_gc_stack`

**method** · `pub(crate)` · in `impl FnGen` · [lines 882–887](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L882-L887)

```rust
fn addr_gc_stack(&mut self) -> CValue
```

*undocumented.*

**Used by** (1): `slot_addr` in [lib.rs](clojure-codegen-src-lib_rs) ([L890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L890))  

### `FnGen::slot_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 889–893](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L889-L893)

```rust
fn slot_addr(&mut self, idx: CValue) -> CValue
```

Computes the address of `gc_stack`idx``.

**Used by** (4): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L898)), `gc_set_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L925)), `clear_slots` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L63)), `inline_argv` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L82))  
**Calls** (1): [`addr_gc_stack`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_push_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 896–902](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L896-L902)

```rust
fn gc_push_val(&mut self, v: CValue)
```

Pushes one root: stores `v` at `gc_stack`gc_sp`` and increments the
cached sp.  The global is not written until the next `flush_sp`.

**Used by** (14): `gen_fn_ref` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L26)), `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L45)), `spill_arg` in [lib.rs](clojure-codegen-src-lib_rs) ([L823](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L823)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1339)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1549)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1568)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1587)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1795)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1824)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1850)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1967](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1967)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3028](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3028)) and 2 more  
**Calls** (3): [`read_sp`](clojure-codegen-src-lib_rs), [`slot_addr`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_popn`

**method** · `pub(crate)` · in `impl FnGen` · [lines 903–909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L903-L909)

```rust
fn gc_popn(&mut self, n: usize)
```

*undocumented.*

**Used by** (33): `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1234)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1355)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1552)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1571)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1590)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1604)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1620)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1777)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1799)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1828](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1828)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1849)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1883](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1883)) and 21 more  
**Calls** (2): [`read_sp`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_popn_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 911–915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L911-L915)

```rust
fn gc_popn_val(&mut self, n: CValue)
```

Pops a root count computed at runtime.

**Used by** (1): `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1918](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1918))  
**Calls** (2): [`read_sp`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_set_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 917–928](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L917-L928)

```rust
fn gc_set_local(&mut self, slot: u32, v: CValue)
```

Writes a local root slot as `gc_stack[base + slot] = v`.

**Used by** (1): `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L947](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L947))  
**Calls** (1): [`slot_addr`](clojure-codegen-src-lib_rs)  

### `FnGen::bind_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 930–932](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L930-L932)

```rust
fn bind_local(&mut self, slot: u32, v: CValue)
```

Binds a heap-capable local and mirrors it into its root slot.

**Used by** (1): `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1194))  
**Calls** (2): [`bind_local_kind`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::bind_local_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 938–949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L938-L949)

```rust
fn bind_local_kind(&mut self, slot: u32, v: CValue, kind: VKind)
```

Binds a local whose static value kind is known.

An immediate updates only the Cranelift variable; its frame slot safely
remains NIL.

**Used by** (5): `bind_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L931)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1187)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1406)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2014](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2014)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2061](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2061))  
**Calls** (3): [`gc_set_local`](clojure-codegen-src-lib_rs), [`new_var`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::bind_raw_fixnum`

**method** · `pub(crate)` · in `impl FnGen` · [lines 952–961](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L952-L961)

```rust
fn bind_raw_fixnum(&mut self, slot: u32, raw: CValue)
```

Binds one local as an untagged fixnum payload.

**Used by** (4): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1107)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1402)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2010](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2010)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2058](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2058))  
**Calls** (2): [`new_var`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::enter_planned_frame`

**method** · `pub(crate)` · in `impl FnGen` · [lines 974–985](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L974-L985)

```rust
fn enter_planned_frame(&mut self, result_rooted: bool)
```

GC: enters a frame unless zero fixed slots and a balanced result prove it redundant.

D1 (ADR-0018): initializes the cached `gc_sp` variable unconditionally here,
in the function's entry block, which every other block is dominated by.
`ensure_sp_var` is otherwise lazy (first `read_sp`/`write_sp` wins), and a
lazy first use inside one arm of a conditional does not dominate uses in a
sibling arm or after the merge; Cranelift's SSA construction then resolves
those undominated uses to a stale or zero value, silently desynchronizing
the global `gc_sp` from actual root-stack depth (GC: this was reachable
with `CLJN_GC_STRESS=1`, which collects on a live stack whose reported
depth is wrong, freeing depended-upon roots and corrupting the heap).

**Used by** (3): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1038](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1038)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1102)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1230))  
**Calls** (3): [`needs_gc_frame`](clojure-codegen-src-gc_frame_rs), [`ensure_sp_var`](clojure-codegen-src-lib_rs), [`inline_gc_enter`](clojure-codegen-src-shadow_stack_rs)  

### `FnGen::leave_frame`

**method** · `pub(crate)` · in `impl FnGen` · [lines 986–994](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L986-L994)

```rust
fn leave_frame(&mut self)
```

*undocumented.*

**Used by** (3): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1124)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1211)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1237))  
**Calls** (1): [`inline_gc_leave`](clojure-codegen-src-shadow_stack_rs)  

### `FnGen::build_entry`

**method** · `pub(crate)` · in `impl FnGen` · [lines 995–1071](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L995-L1071)

```rust
fn build_entry(
    mut self,
    methods: &[FnMethod],
    _local_count: u32,
    dispatch: Dispatch,
) -> Result<(), Diagnostic>
```

*undocumented.*

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L294))  
**Calls** (13): [`Dispatch`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call3`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`gen_dispatch`](clojure-codegen-src-lib_rs), [`gen_method_body`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`plan_method_roots`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::build_specialized_fixnum_entry`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1080–1132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1080-L1132)

```rust
fn build_specialized_fixnum_entry(mut self, method: &FnMethod) -> Result<(), Diagnostic>
```

Builds the compiler-private raw-fixnum entry for one closed method.

Parameters and the return value are untagged signed payloads. The
existing body lowering still owns checked arithmetic and semantic slow
paths, so values are tagged once at entry and untagged once at return.
Direct recursive calls use the same specialized ABI and never construct
a generic `argv` array.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L336))  
**Calls** (12): [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`collect_bound_roots`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_dispatch`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1137–1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1137-L1170)

```rust
fn gen_dispatch(&mut self, mid: i64, argc_v: CValue, argv_v: CValue)
```

Resolves a protocol implementation and forwards the original arguments.

The lookup is `lookup_protocol(mid, type_key(argv[0]))` (Map/Object fallbacks).

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1017](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1017))  
**Calls** (9): [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_method_body`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1175–1217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1175-L1217)

```rust
fn gen_method_body(
    &mut self,
    m: &FnMethod,
    argc_v: CValue,
    argv_v: CValue,
) -> Result<(), Diagnostic>
```

Binds fixed/rest parameters and compiles one matched arity body.

The body ends in either a returned value or diverged `recur` control flow.

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1058](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1058))  
**Calls** (11): [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_local`](clojure-codegen-src-lib_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`call3`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::build_main`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1219–1242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1219-L1242)

```rust
fn build_main(mut self, body: &[Ast], local_count: u32) -> Result<(), Diagnostic>
```

*undocumented.*

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L379))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`call_void`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::konst`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1244–1246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1244-L1246)

```rust
fn konst(&mut self, tagged: i64) -> CValue
```

*undocumented.*

**Used by** (10): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1066](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1066)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1150)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1332)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2117)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2693)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2776)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3015)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3020)), `equal_to_fixnum_literal` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L55)), `gen_type_test` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L37))  

### `FnGen::call1`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1248–1255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1248-L1255)

```rust
fn call1(&mut self, id: FuncId, a: CValue) -> CValue
```

*undocumented.*

**Used by** (12): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1139)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1338)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1603)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1619)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1865](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1865)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1899](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1899)), `if_condition` in [lib.rs](clojure-codegen-src-lib_rs) ([L1930](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1930)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2265)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2515)), `una` in [lib.rs](clojure-codegen-src-lib_rs) ([L2989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2989)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3021](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3021)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/shadow_stack.rs#L32))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call2`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1256–1263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1256-L1263)

```rust
fn call2(&mut self, id: FuncId, a: CValue, b: CValue) -> CValue
```

*undocumented.*

**Used by** (21): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1141)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1353)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1551)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1570)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1770](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1770)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1827](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1827)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1898)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2193)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2233)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2327)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2371)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2458)) and 9 more  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call0`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1264–1271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1264-L1271)

```rust
pub(crate) fn call0(&mut self, id: FuncId) -> CValue
```

*undocumented.*

**Used by** (6): `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1548)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1567)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1586)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2879)), `gen_list` in [lib.rs](clojure-codegen-src-lib_rs) ([L3045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3045)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L39))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1272–1279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1272-L1279)

```rust
fn call3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue) -> CValue
```

*undocumented.*

**Used by** (7): `build_function` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L70)), `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1023)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1193)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1589)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1798)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1847](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1847)), `tern` in [lib.rs](clojure-codegen-src-lib_rs) ([L2975](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2975))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call_void3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1280–1286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1280-L1286)

```rust
fn call_void3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue)
```

*undocumented.*

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1448)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1853))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call_void4`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1287–1293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1287-L1293)

```rust
fn call_void4(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue, d: CValue)
```

*undocumented.*

**Used by** (1): `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1623))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::func_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1295–1298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1295-L1298)

```rust
fn func_addr(&mut self, id: FuncId) -> CValue
```

Materializes the code address of a declared function.

**Used by** (2): `build_function` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/function_constants.rs#L67)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1844))  

### `FnGen::call_void`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1299–1305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1299-L1305)

```rust
fn call_void(&mut self, id: FuncId, args: &[CValue])
```

*undocumented.*

**Used by** (9): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1065)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1149)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1228)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1458)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1534)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1606)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2775)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L2999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2999)), `cached_constant` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L69))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::expr_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1310–1318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1310-L1318)

```rust
fn expr_val(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates an expression in a non-diverging operand position.

The analyzer guarantees that `recur` occurs only in tail position.

**Used by** (1): `operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L781](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L781))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`expr`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::expr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1327–1493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1327-L1493)

```rust
fn expr(&mut self, ast: &Ast) -> Result<Flow, Diagnostic>
```

Lowers an expression while preserving the root-stack invariant.

INVARIANT: on `Flow::Val(v)`, `v` is at the shadow-stack top exactly when
`expr_pushes(ast)` is true. Heap values other than an already rooted local
push; immediates and local reads do not. Consumers use `operand` or
`spill_arg` to reconcile that state. `Flow::Diverged` has already
terminated its block with the target's expected root depth.

**Used by** (5): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1119)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1206)), `expr_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L1311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1311)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1963](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1963)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2029](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2029))  
**Calls** (35): [`Ast`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`NIL`](clojure-codegen-src-constants_rs), [`NamedKind`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`gen_fn_ref`](clojure-codegen-src-function_constants_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`call_void3`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`gen_apply`](clojure-codegen-src-lib_rs), [`gen_call`](clojure-codegen-src-lib_rs), [`gen_call_value`](clojure-codegen-src-lib_rs), [`gen_if`](clojure-codegen-src-lib_rs), [`gen_loop`](clojure-codegen-src-lib_rs) and 15 more  

### `FnGen::gen_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1498–1511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1498-L1511)

```rust
fn gen_vec(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a persistent vector through successive net-zero `conj` calls.

GC: the accumulator remains rooted during trie allocation.

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1478)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2851))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gen_const_vec`](clojure-codegen-src-lib_rs), [`gen_vec_build`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_const_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1516–1539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1516-L1539)

```rust
fn gen_const_vec(&mut self, id: u32, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Loads or initializes an immediate-only vector literal cache site.

A newly constructed vector becomes a permanent GC root. The function
does not push its result, matching `gen_vec`.

**Used by** (1): `gen_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1507))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gen_vec_build`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_vec_build`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1540–1557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1540-L1557)

```rust
fn gen_vec_build(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (2): `gen_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1510)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1532))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`VEC_TAIL_WIDTH`](clojure-codegen-src-vector_literal_rs), [`gen_vec_of`](clojure-codegen-src-vector_literal_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_sorted_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1562–1576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1562-L1576)

```rust
fn gen_sorted_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a sorted set by conjoining each item into an empty tree.

GC: the accumulator remains rooted during LLRB allocation.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2861))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_sorted_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1579–1595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1579-L1595)

```rust
fn gen_sorted_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

Builds a sorted map by associating each pair into a rooted empty tree.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2867))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1597–1609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1597-L1609)

```rust
fn gen_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1483)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2852))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1611–1626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1611-L1626)

```rust
fn gen_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (3): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1488)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1823](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1823)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2859))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call_void4`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_nth_fast`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1633–1779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1633-L1779)

```rust
fn gen_nth_fast(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits the inline fast path for two-argument `(nth vector index)`.

A `T_VEC` with an in-range fixnum index reads its tail or trie without
dispatch. Every other case calls `cljn_nth` for nil, capability,
sequential, and error semantics from ADR-0008. Neither path allocates.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2844))  
**Calls** (13): [`Ast`](clojure-analyzer-src-ast_rs), [`PV_COUNT`](clojure-codegen-src-constants_rs), [`PV_ROOT`](clojure-codegen-src-constants_rs), [`PV_SHIFT`](clojure-codegen-src-constants_rs), [`PV_TAIL`](clojure-codegen-src-constants_rs), [`PV_TAILLEN`](clojure-codegen-src-constants_rs), [`T_VEC`](clojure-codegen-src-constants_rs), [`VNODE_SLOTS`](clojure-codegen-src-constants_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_assoc`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1785–1806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1785-L1806)

```rust
fn gen_assoc(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers variadic assoc by evaluating all operands before a left fold.

GC: heap operands and the current accumulator stay rooted across every
`cljn_assoc` allocation.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2845](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2845))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::make_kw_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1809–1811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1809-L1811)

```rust
fn make_kw_value(&mut self, name: &str) -> CValue
```

Loads the cached keyword `name` without pushing the result (#472).

**Used by** (1): `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1825))  
**Calls** (2): [`NamedKind`](clojure-codegen-src-constants_rs), [`named_value`](clojure-codegen-src-symbols_rs)  

### `FnGen::gen_make_record`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1814–1830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1814-L1830)

```rust
fn gen_make_record(
    &mut self,
    type_name: &str,
    fields: &[(String, Ast)],
) -> Result<CValue, Diagnostic>
```

Builds a record with net-zero shadow-stack depth.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1436))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`gen_map`](clojure-codegen-src-lib_rs), [`make_kw_value`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_make_fn`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1833–1856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1833-L1856)

```rust
fn gen_make_fn(
    &mut self,
    lambda: &str,
    arity: usize,
    captures: &[Ast],
) -> Result<Flow, Diagnostic>
```

Evaluates captures, allocates a function object, and fills `freev`.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1474](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1474))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`call_void3`](clojure-codegen-src-lib_rs), [`func_addr`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_call_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1859–1885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1859-L1885)

```rust
fn gen_call_value(&mut self, f: &Ast, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits an indirect callable invocation with net-zero shadow-stack depth.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1426))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_apply`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1888–1920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1888-L1920)

```rust
fn gen_apply(&mut self, f: &Ast, fixed: &[Ast], coll: &Ast) -> Result<CValue, Diagnostic>
```

Lowers apply by rooting callable/fixed args and spreading the collection.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1431))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_popn_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::if_condition`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1924–1944](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1924-L1944)

```rust
fn if_condition(&mut self, test: &Ast) -> Result<CValue, Diagnostic>
```

The branch condition of `(if test ...)`: an inline type test branches on the
type byte (#484); other tests compare with nil/false (`cljn_truthy` if pushed).

**Used by** (1): `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L1952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1952))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`type_test_condition`](clojure-codegen-src-runtime_calls-type_tests_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_if`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1946–1999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1946-L1999)

```rust
fn gen_if(&mut self, test: &Ast, then: &Ast, els: &Ast) -> Result<Flow, Diagnostic>
```

*undocumented.*

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1414))  
**Calls** (12): [`Ast`](clojure-analyzer-src-ast_rs), [`expr`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`if_condition`](clojure-codegen-src-lib_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`Block`](clojure-ir-src-model_rs)  

### `FnGen::gen_loop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2001–2033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2001-L2033)

```rust
fn gen_loop(&mut self, slots: &[(u32, Ast)], body: &Ast) -> Result<Flow, Diagnostic>
```

*undocumented.*

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1415))  
**Calls** (13): [`Ast`](clojure-analyzer-src-ast_rs), [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_recur`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2035–2067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2035-L2067)

```rust
fn gen_recur(&mut self, args: &[Ast]) -> Result<Flow, Diagnostic>
```

*undocumented.*

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1416))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_call`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2074–2127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2074-L2127)

```rust
fn gen_call(&mut self, callee: &Callee, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a function or primitive with net-zero shadow-stack effect.

Arguments are evaluated and temporarily rooted before the call. This
function removes those roots and returns an unpushed result; `expr`
decides whether the result itself needs a root.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1418))  
**Calls** (15): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`spill_call_arg`](clojure-codegen-src-function_constants_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_prim`](clojure-codegen-src-lib_rs), [`gen_proven_fixnum_prim`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_both_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2131–2135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2131-L2135)

```rust
fn fix_both_guard(&mut self, a: CValue, b: CValue) -> CValue
```

Tests whether both operands are fixnums with `(a & b & 1) != 0`.

**Used by** (5): `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2170)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2210)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2290)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2352)), `gen_extremum` in [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L34))  

### `FnGen::fix_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2136–2139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2136-L2139)

```rust
fn fix_guard(&mut self, a: CValue) -> CValue
```

*undocumented.*

**Used by** (1): `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2247))  

### `FnGen::fix_retag`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2140–2143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2140-L2143)

```rust
fn fix_retag(&mut self, raw: CValue) -> CValue
```

*undocumented.*

**Used by** (11): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1379)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2103)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2188)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2228)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2260)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2310)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2456)), `gen_raw_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2486)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2514)), `gen_raw_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2565)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2643))  

### `FnGen::fix_in_range`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2145–2155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2145-L2155)

```rust
fn fix_in_range(&mut self, raw: CValue) -> CValue
```

Tests whether `raw` is in the representable fixnum range.

**Used by** (8): `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2183)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2222)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2255)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2305)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2441)), `gen_raw_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2472)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2499)), `gen_raw_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2542))  
**Calls** (2): [`FIX_MAX`](clojure-codegen-src-constants_rs), [`FIX_MIN`](clojure-codegen-src-constants_rs)  

### `FnGen::gen_fix_arith`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2158–2199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2158-L2199)

```rust
fn gen_fix_arith(
    &mut self,
    a: CValue,
    b: CValue,
    add: bool,
    slow: FuncId,
    guard_types: bool,
) -> CValue
```

Emits guarded inline addition/subtraction with runtime fallback.

**Used by** (2): `fold_fix` in [lib.rs](clojure-codegen-src-lib_rs) ([L2396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2396)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2694))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2205–2239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2205-L2239)

```rust
fn gen_fix_mul(&mut self, a: CValue, b: CValue, slow: FuncId, guard_types: bool) -> CValue
```

Emits guarded inline multiplication with runtime fallback.

The fast path uses low/high signed products to detect i64 overflow,
checks the narrower fixnum range, and retags the result.

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2711)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2803](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2803))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2242–2271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2242-L2271)

```rust
fn gen_fix_unop(&mut self, a: CValue, delta: i64, slow: FuncId, guard_type: bool) -> CValue
```

Emits guarded inline increment/decrement with runtime fallback.

**Used by** (1): `fix_una` in [lib.rs](clojure-codegen-src-lib_rs) ([L2422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2422))  
**Calls** (6): [`call1`](clojure-codegen-src-lib_rs), [`fix_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_div`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2278–2333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2278-L2333)

```rust
fn gen_fix_div(
    &mut self,
    a: CValue,
    b: CValue,
    is_quot: bool,
    slow: FuncId,
    guard_types: bool,
) -> CValue
```

Emits guarded inline quotient or floored modulus with runtime fallback.

Zero divisors use the slow path for the user-facing error. Quotient also
guards the minimum-fixnum divided by -1 overflow case. Modulus adjusts a
non-zero C remainder when operand signs differ.

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2724)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2817](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2817))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_cmp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2336–2377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2336-L2377)

```rust
fn gen_fix_cmp(
    &mut self,
    a: CValue,
    b: CValue,
    cc: IntCC,
    slow: FuncId,
    guard_types: bool,
) -> CValue
```

Emits guarded inline numeric comparison with runtime fallback.

**Used by** (1): `fix_cmp2` in [lib.rs](clojure-codegen-src-lib_rs) ([L2410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2410))  
**Calls** (6): [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::fold_fix`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2380–2400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2380-L2400)

```rust
fn fold_fix(
    &mut self,
    args: &[Ast],
    add: bool,
    slow: FuncId,
    guard_types: bool,
) -> Result<CValue, Diagnostic>
```

Folds addition or subtraction through the pairwise fast path.

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2689)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2781](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2781))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_arith`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_cmp2`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2401–2413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2401-L2413)

```rust
fn fix_cmp2(
    &mut self,
    args: &[Ast],
    cc: IntCC,
    slow: FuncId,
    guard_types: bool,
) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (3): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2752)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2809)), `gen_equality` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L31))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_cmp`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_una`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2414–2425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2414-L2425)

```rust
fn fix_una(
    &mut self,
    args: &[Ast],
    delta: i64,
    slow: FuncId,
    guard_type: bool,
) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2735)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2831))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_unop`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_raw_fix_arith`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2429–2465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2429-L2465)

```rust
fn gen_raw_fix_arith(
    &mut self,
    left: CValue,
    right: CValue,
    add: bool,
    slow: FuncId,
) -> CValue
```

Checked raw fixnum addition/subtraction with the tagged runtime as the
semantic overflow slow path.

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2593))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2467–2495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2467-L2495)

```rust
fn gen_raw_fix_mul(&mut self, left: CValue, right: CValue) -> CValue
```

*undocumented.*

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2611))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2497–2522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2497-L2522)

```rust
fn gen_raw_fix_unop(&mut self, value: CValue, delta: i64, slow: FuncId) -> CValue
```

*undocumented.*

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2617))  
**Calls** (5): [`call1`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_div`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2524–2574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2524-L2574)

```rust
fn gen_raw_fix_div(
    &mut self,
    left: CValue,
    right: CValue,
    quotient: bool,
    slow: FuncId,
) -> CValue
```

*undocumented.*

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2615](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2615))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2577–2627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2577-L2627)

```rust
fn gen_raw_fixnum_prim(
    &mut self,
    primitive: Prim,
    arguments: &[Ast],
) -> Result<(CValue, usize), Diagnostic>
```

Lowers one proven arithmetic island entirely in raw fixnum form.

**Used by** (2): `raw_fixnum_operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L807)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2642))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`gen_raw_fix_arith`](clojure-codegen-src-lib_rs), [`gen_raw_fix_div`](clojure-codegen-src-lib_rs), [`gen_raw_fix_mul`](clojure-codegen-src-lib_rs), [`gen_raw_fix_unop`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_proven_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2634–2680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2634-L2680)

```rust
fn gen_proven_fixnum_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers an IR-proven fixnum primitive without redundant tag guards.

Overflow, division by zero, and fixnum-range failures still branch to
the original runtime slow path. Only the operand type checks are
removed, because `clojure-ir` proved their tagged representation.

**Used by** (1): `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2077](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2077))  
**Calls** (11): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_raw_fixnum_prim`](clojure-codegen-src-lib_rs), [`gen_tagged_proven_fixnum_prim`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_tagged_proven_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2683–2769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2683-L2769)

```rust
fn gen_tagged_proven_fixnum_prim(
    &mut self,
    prim: Prim,
    args: &[Ast],
) -> Result<CValue, Diagnostic>
```

Preserves the admitted ADR-0014 tagged lowering when ADR-0015 is off.

**Used by** (1): `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2636))  
**Calls** (14): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`fix_cmp2`](clojure-codegen-src-lib_rs), [`fix_una`](clojure-codegen-src-lib_rs), [`fold_fix`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_arith`](clojure-codegen-src-lib_rs), [`gen_fix_div`](clojure-codegen-src-lib_rs), [`gen_fix_mul`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2771–2966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2771-L2966)

```rust
fn gen_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (1): `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2076](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2076))  
**Calls** (34): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`char_literal`](clojure-codegen-src-constants_rs), [`bin`](clojure-codegen-src-lib_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`fix_cmp2`](clojure-codegen-src-lib_rs), [`fix_una`](clojure-codegen-src-lib_rs), [`fold_fix`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_assoc`](clojure-codegen-src-lib_rs), [`gen_fix_div`](clojure-codegen-src-lib_rs), [`gen_fix_mul`](clojure-codegen-src-lib_rs), [`gen_list`](clojure-codegen-src-lib_rs), [`gen_map`](clojure-codegen-src-lib_rs), [`gen_nth_fast`](clojure-codegen-src-lib_rs), [`gen_print`](clojure-codegen-src-lib_rs) and 14 more  

### `FnGen::tern`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2971–2978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2971-L2978)

```rust
pub(crate) fn tern(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a ternary primitive with net-zero root-stack effect.

Only heap-capable operands are rooted and subsequently removed.

**Used by** (3): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2841)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L49)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L23))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::bin`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2980–2986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2980-L2986)

```rust
pub(crate) fn bin(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (5): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2829](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2829)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L38)), `gen_builder_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L97)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L24)), `gen_symbol_prim` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L103))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::una`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2987–2992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2987-L2992)

```rust
pub(crate) fn una(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (5): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2833)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L35)), `gen_builder_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/runtime_calls.rs#L96)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/strings.rs#L27)), `gen_symbol_prim` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/symbols.rs#L102))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_print`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2994–3016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2994-L3016)

```rust
fn gen_print(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2773))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_str`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3018–3038](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3018-L3038)

```rust
fn gen_str(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2778](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2778))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_list`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3040–3054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3040-L3054)

```rust
fn gen_list(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2779))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
