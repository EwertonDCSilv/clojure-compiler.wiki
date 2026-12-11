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

### `RecurTarget`

**struct** · `pub(crate)` · [lines 403–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L403-L406)

```rust
struct RecurTarget
```

Recur target containing a loop header and slots to rebind.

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

### `FnGen::new_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 478–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L478-L482)

```rust
fn new_var(&mut self, slot: u32) -> Variable
```

*undocumented.*

### `FnGen::slot_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 485–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L485-L491)

```rust
fn slot_kind(&self, slot: u32, extra: &HashMap<u32, VKind>) -> VKind
```

*undocumented.*

### `FnGen::kind_of`

**method** · `pub(crate)` · in `impl FnGen` · [lines 494–546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L494-L546)

```rust
fn kind_of(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> VKind
```

Classifies an expression, with `extra` overriding not-yet-bound slots.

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

### `FnGen::plan_method_roots`

**method** · `pub(crate)` · in `impl FnGen` · [lines 624–649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L624-L649)

```rust
fn plan_method_roots(&mut self, methods: &[FnMethod])
```

Plans compact root slots from conservative method representation facts.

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

### `FnGen::expr_pushes`

**method** · `pub(crate)` · in `impl FnGen` · [lines 753–776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L753-L776)

```rust
fn expr_pushes(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> bool
```

Returns whether evaluating `ast` leaves a temporary shadow-stack root.

Heap expressions normally push. A local does not because either it is
immediate or its frame slot already roots it. `Do`, `Let`, and `Loop`
delegate the decision to the expression that produces their result.

### `FnGen::operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 779–783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L779-L783)

```rust
fn operand(&mut self, ast: &Ast) -> Result<(CValue, bool), Diagnostic>
```

Evaluates an operand and reports whether it left a shadow-stack root.

### `FnGen::raw_fixnum_operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 790–814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L790-L814)

```rust
fn raw_fixnum_operand(&mut self, ast: &Ast) -> Result<(CValue, usize), Diagnostic>
```

Evaluates a proven fixnum as an untagged payload.

Raw locals and nested proven arithmetic remain unboxed. Other proven
expressions cross the tagged boundary once and retain the ordinary
temporary-root accounting.

### `FnGen::spill_arg`

**method** · `pub(crate)` · in `impl FnGen` · [lines 820–826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L820-L826)

```rust
fn spill_arg(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates a call argument and guarantees a contiguous shadow-stack slot.

Even immediate arguments are spilled because `argv` points directly into
the root stack.

### `FnGen::ensure_sp_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 831–844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L831-L844)

```rust
fn ensure_sp_var(&mut self) -> Variable
```

Returns the Cranelift variable that caches `gc_sp`, initializing it on
first use by loading from the global.

### `FnGen::read_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 845–848](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L845-L848)

```rust
fn read_sp(&mut self) -> CValue
```

*undocumented.*

### `FnGen::write_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 849–852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L849-L852)

```rust
fn write_sp(&mut self, val: CValue)
```

*undocumented.*

### `FnGen::flush_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 855–862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L855-L862)

```rust
fn flush_sp(&mut self)
```

Stores the cached `gc_sp` to the global so that GC or callee functions
see the current root depth.  Called before every runtime call.

### `FnGen::sync_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 865–874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L865-L874)

```rust
fn sync_sp(&mut self)
```

Reloads `gc_sp` from the global into the cache.  Called after calls
that may modify the global (e.g. `cljn_spread_args`).

### `FnGen::addr_gc_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 876–881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L876-L881)

```rust
fn addr_gc_sp(&mut self) -> CValue
```

*undocumented.*

### `FnGen::addr_gc_stack`

**method** · `pub(crate)` · in `impl FnGen` · [lines 882–887](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L882-L887)

```rust
fn addr_gc_stack(&mut self) -> CValue
```

*undocumented.*

### `FnGen::slot_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 889–893](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L889-L893)

```rust
fn slot_addr(&mut self, idx: CValue) -> CValue
```

Computes the address of `gc_stack`idx``.

### `FnGen::gc_push_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 896–902](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L896-L902)

```rust
fn gc_push_val(&mut self, v: CValue)
```

Pushes one root: stores `v` at `gc_stack`gc_sp`` and increments the
cached sp.  The global is not written until the next `flush_sp`.

### `FnGen::gc_popn`

**method** · `pub(crate)` · in `impl FnGen` · [lines 903–909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L903-L909)

```rust
fn gc_popn(&mut self, n: usize)
```

*undocumented.*

### `FnGen::gc_popn_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 911–915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L911-L915)

```rust
fn gc_popn_val(&mut self, n: CValue)
```

Pops a root count computed at runtime.

### `FnGen::gc_set_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 917–928](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L917-L928)

```rust
fn gc_set_local(&mut self, slot: u32, v: CValue)
```

Writes a local root slot as `gc_stack[base + slot] = v`.

### `FnGen::bind_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 930–932](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L930-L932)

```rust
fn bind_local(&mut self, slot: u32, v: CValue)
```

Binds a heap-capable local and mirrors it into its root slot.

### `FnGen::bind_local_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 938–949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L938-L949)

```rust
fn bind_local_kind(&mut self, slot: u32, v: CValue, kind: VKind)
```

Binds a local whose static value kind is known.

An immediate updates only the Cranelift variable; its frame slot safely
remains NIL.

### `FnGen::bind_raw_fixnum`

**method** · `pub(crate)` · in `impl FnGen` · [lines 952–961](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L952-L961)

```rust
fn bind_raw_fixnum(&mut self, slot: u32, raw: CValue)
```

Binds one local as an untagged fixnum payload.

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

### `FnGen::leave_frame`

**method** · `pub(crate)` · in `impl FnGen` · [lines 986–994](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L986-L994)

```rust
fn leave_frame(&mut self)
```

*undocumented.*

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

### `FnGen::gen_dispatch`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1137–1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1137-L1170)

```rust
fn gen_dispatch(&mut self, mid: i64, argc_v: CValue, argv_v: CValue)
```

Resolves a protocol implementation and forwards the original arguments.

The lookup is `lookup_protocol(mid, type_key(argv[0]))` (Map/Object fallbacks).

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

### `FnGen::build_main`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1219–1242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1219-L1242)

```rust
fn build_main(mut self, body: &[Ast], local_count: u32) -> Result<(), Diagnostic>
```

*undocumented.*

### `FnGen::konst`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1244–1246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1244-L1246)

```rust
fn konst(&mut self, tagged: i64) -> CValue
```

*undocumented.*

### `FnGen::call1`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1248–1255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1248-L1255)

```rust
fn call1(&mut self, id: FuncId, a: CValue) -> CValue
```

*undocumented.*

### `FnGen::call2`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1256–1263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1256-L1263)

```rust
fn call2(&mut self, id: FuncId, a: CValue, b: CValue) -> CValue
```

*undocumented.*

### `FnGen::call0`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1264–1271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1264-L1271)

```rust
pub(crate) fn call0(&mut self, id: FuncId) -> CValue
```

*undocumented.*

### `FnGen::call3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1272–1279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1272-L1279)

```rust
fn call3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue) -> CValue
```

*undocumented.*

### `FnGen::call_void3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1280–1286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1280-L1286)

```rust
fn call_void3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue)
```

*undocumented.*

### `FnGen::call_void4`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1287–1293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1287-L1293)

```rust
fn call_void4(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue, d: CValue)
```

*undocumented.*

### `FnGen::func_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1295–1298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1295-L1298)

```rust
fn func_addr(&mut self, id: FuncId) -> CValue
```

Materializes the code address of a declared function.

### `FnGen::call_void`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1299–1305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1299-L1305)

```rust
fn call_void(&mut self, id: FuncId, args: &[CValue])
```

*undocumented.*

### `FnGen::expr_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1310–1318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1310-L1318)

```rust
fn expr_val(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates an expression in a non-diverging operand position.

The analyzer guarantees that `recur` occurs only in tail position.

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

### `FnGen::gen_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1498–1511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1498-L1511)

```rust
fn gen_vec(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a persistent vector through successive net-zero `conj` calls.

GC: the accumulator remains rooted during trie allocation.

### `FnGen::gen_const_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1516–1539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1516-L1539)

```rust
fn gen_const_vec(&mut self, id: u32, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Loads or initializes an immediate-only vector literal cache site.

A newly constructed vector becomes a permanent GC root. The function
does not push its result, matching `gen_vec`.

### `FnGen::gen_vec_build`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1540–1557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1540-L1557)

```rust
fn gen_vec_build(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_sorted_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1562–1576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1562-L1576)

```rust
fn gen_sorted_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a sorted set by conjoining each item into an empty tree.

GC: the accumulator remains rooted during LLRB allocation.

### `FnGen::gen_sorted_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1579–1595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1579-L1595)

```rust
fn gen_sorted_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

Builds a sorted map by associating each pair into a rooted empty tree.

### `FnGen::gen_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1597–1609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1597-L1609)

```rust
fn gen_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1611–1626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1611-L1626)

```rust
fn gen_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_nth_fast`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1633–1779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1633-L1779)

```rust
fn gen_nth_fast(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits the inline fast path for two-argument `(nth vector index)`.

A `T_VEC` with an in-range fixnum index reads its tail or trie without
dispatch. Every other case calls `cljn_nth` for nil, capability,
sequential, and error semantics from ADR-0008. Neither path allocates.

### `FnGen::gen_assoc`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1785–1806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1785-L1806)

```rust
fn gen_assoc(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers variadic assoc by evaluating all operands before a left fold.

GC: heap operands and the current accumulator stay rooted across every
`cljn_assoc` allocation.

### `FnGen::make_kw_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1809–1811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1809-L1811)

```rust
fn make_kw_value(&mut self, name: &str) -> CValue
```

Loads the cached keyword `name` without pushing the result (#472).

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

### `FnGen::gen_call_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1859–1885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1859-L1885)

```rust
fn gen_call_value(&mut self, f: &Ast, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits an indirect callable invocation with net-zero shadow-stack depth.

### `FnGen::gen_apply`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1888–1920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1888-L1920)

```rust
fn gen_apply(&mut self, f: &Ast, fixed: &[Ast], coll: &Ast) -> Result<CValue, Diagnostic>
```

Lowers apply by rooting callable/fixed args and spreading the collection.

### `FnGen::if_condition`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1924–1944](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1924-L1944)

```rust
fn if_condition(&mut self, test: &Ast) -> Result<CValue, Diagnostic>
```

The branch condition of `(if test ...)`: an inline type test branches on the
type byte (#484); other tests compare with nil/false (`cljn_truthy` if pushed).

### `FnGen::gen_if`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1946–1999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L1946-L1999)

```rust
fn gen_if(&mut self, test: &Ast, then: &Ast, els: &Ast) -> Result<Flow, Diagnostic>
```

*undocumented.*

### `FnGen::gen_loop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2001–2033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2001-L2033)

```rust
fn gen_loop(&mut self, slots: &[(u32, Ast)], body: &Ast) -> Result<Flow, Diagnostic>
```

*undocumented.*

### `FnGen::gen_recur`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2035–2067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2035-L2067)

```rust
fn gen_recur(&mut self, args: &[Ast]) -> Result<Flow, Diagnostic>
```

*undocumented.*

### `FnGen::gen_call`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2074–2127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2074-L2127)

```rust
fn gen_call(&mut self, callee: &Callee, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a function or primitive with net-zero shadow-stack effect.

Arguments are evaluated and temporarily rooted before the call. This
function removes those roots and returns an unpushed result; `expr`
decides whether the result itself needs a root.

### `FnGen::fix_both_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2131–2135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2131-L2135)

```rust
fn fix_both_guard(&mut self, a: CValue, b: CValue) -> CValue
```

Tests whether both operands are fixnums with `(a & b & 1) != 0`.

### `FnGen::fix_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2136–2139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2136-L2139)

```rust
fn fix_guard(&mut self, a: CValue) -> CValue
```

*undocumented.*

### `FnGen::fix_retag`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2140–2143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2140-L2143)

```rust
fn fix_retag(&mut self, raw: CValue) -> CValue
```

*undocumented.*

### `FnGen::fix_in_range`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2145–2155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2145-L2155)

```rust
fn fix_in_range(&mut self, raw: CValue) -> CValue
```

Tests whether `raw` is in the representable fixnum range.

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

### `FnGen::gen_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2205–2239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2205-L2239)

```rust
fn gen_fix_mul(&mut self, a: CValue, b: CValue, slow: FuncId, guard_types: bool) -> CValue
```

Emits guarded inline multiplication with runtime fallback.

The fast path uses low/high signed products to detect i64 overflow,
checks the narrower fixnum range, and retags the result.

### `FnGen::gen_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2242–2271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2242-L2271)

```rust
fn gen_fix_unop(&mut self, a: CValue, delta: i64, slow: FuncId, guard_type: bool) -> CValue
```

Emits guarded inline increment/decrement with runtime fallback.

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

### `FnGen::gen_raw_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2467–2495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2467-L2495)

```rust
fn gen_raw_fix_mul(&mut self, left: CValue, right: CValue) -> CValue
```

*undocumented.*

### `FnGen::gen_raw_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2497–2522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2497-L2522)

```rust
fn gen_raw_fix_unop(&mut self, value: CValue, delta: i64, slow: FuncId) -> CValue
```

*undocumented.*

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

### `FnGen::gen_proven_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2634–2680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2634-L2680)

```rust
fn gen_proven_fixnum_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers an IR-proven fixnum primitive without redundant tag guards.

Overflow, division by zero, and fixnum-range failures still branch to
the original runtime slow path. Only the operand type checks are
removed, because `clojure-ir` proved their tagged representation.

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

### `FnGen::gen_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2771–2966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2771-L2966)

```rust
fn gen_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::tern`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2971–2978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2971-L2978)

```rust
pub(crate) fn tern(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a ternary primitive with net-zero root-stack effect.

Only heap-capable operands are rooted and subsequently removed.

### `FnGen::bin`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2980–2986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2980-L2986)

```rust
pub(crate) fn bin(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::una`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2987–2992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2987-L2992)

```rust
pub(crate) fn una(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_print`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2994–3016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L2994-L3016)

```rust
fn gen_print(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_str`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3018–3038](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3018-L3038)

```rust
fn gen_str(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*

### `FnGen::gen_list`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3040–3054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/lib.rs#L3040-L3054)

```rust
fn gen_list(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

*undocumented.*
