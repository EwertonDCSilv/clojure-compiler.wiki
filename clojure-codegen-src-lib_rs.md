# `src/compiler/clojure-codegen/src/lib.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs) · **Language:** Rust · **Lines:** 3211 · **Functions:** 94 (94 documented)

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

#### Lowering flow

1. The optional optimization IR (`ir_adapter`) folds pure scalar
   expressions and specializes calls whose fixnum arguments are proven.
2. `runtime_abi::declare_runtime` imports every `cljn_*` function and the
   shadow-stack data symbols; string, keyword and symbol literals become
   object data.
3. Each function method gets a generic `(self, argc, argv)` entry, plus a
   specialized direct entry when its parameters are proven fixnums. `FnGen`
   lowers each body to Cranelift IR, and `main` evaluates the top-level forms.
4. Cranelift emits a relocatable object; the CLI links it with `RUNTIME_C`.

#### Module map

- `constants`: ABI tags, layout offsets and literal-string collection.
- `value`: static value kinds (`VKind`) used to elide GC roots.
- `gc_frame` and `shadow_stack`: frame policy and inline frame entry/exit.
- `runtime_abi`: the imported runtime symbols and their signatures.
- `runtime_calls`, `strings`, `symbols`, `vector_literal` and
  `function_constants`: lowering of primitive families.
- `ir_adapter`: the bridge to the `clojure-ir` optimization passes.
- `options` and `stats`: compilation options and lowering metrics.
- `jvm_bridge`: the optional JVM bridge sources for `--jvm-interop`.
- `diagnostics`: `E0120` backend errors.

## At a glance

- **Defines:** 1 const, 3 fn, 1 macro, 90 method, 2 struct
- **Entry points** (public or exported): `compile_object`, `compile_object_with_options`, `compile_object_with_options_and_stats`
- **Used by:** [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (8), [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) (7), [function_constants.rs](clojure-codegen-src-function_constants_rs) (6), [symbols.rs](clojure-codegen-src-symbols_rs) (6), [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) (4), [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) (4), [strings.rs](clojure-codegen-src-strings_rs) (4), [vector_literal.rs](clojure-codegen-src-vector_literal_rs) (4), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (3), [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) (1), [main.rs](clojure-native-cli-src-main_rs) (1)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (59), [lib.rs](clojure-diagnostics-src-lib_rs) (51), [builder.rs](clojure-ir-src-builder_rs) (38), [constants.rs](clojure-codegen-src-constants_rs) (33), [value.rs](clojure-codegen-src-value_rs) (27), [options.rs](clojure-codegen-src-options_rs) (6), [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) (5), [runtime_abi.rs](clojure-codegen-src-runtime_abi_rs) (3), [stats.rs](clojure-codegen-src-stats_rs) (3), [symbols.rs](clojure-codegen-src-symbols_rs) (3), [function_constants.rs](clojure-codegen-src-function_constants_rs) (2), [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) (2) and 8 more files
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) (9), [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) (1), [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L84) | macro | `embed_runtime_modules` | Embeds the C runtime fragments, in the listed order, as the single `RUNTIME_C` translation unit, and in tests as `RUNTIME_MODULES` for per-fragment checks. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L101) | const | `RUNTIME_C` | Amalgamated C runtime source compiled during the native link step. |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L145) | fn | `compile_object` | Compiles `program` into a relocatable object for the host target. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L160) | fn | `compile_object_with_options` | Compiles `program` with explicit backend options. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L171) | fn | `compile_object_with_options_and_stats` | Compiles a program and returns deterministic structural lowering metrics. |
| [431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L431) | struct | `RecurTarget` | Recur target containing a loop header and slots to rebind. |
| [454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L454) | struct | `FnGen` | Lowering state for one generated function. |
| [491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L491) | method | `FnGen::new` | Creates the lowering state for one function body with empty local and root tables. |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L527) | method | `FnGen::new_var` | Declares a fresh 64-bit Cranelift variable for local `slot` and records it. |
| [536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L536) | method | `FnGen::slot_kind` | Static kind of local `slot`: `extra` (bindings not yet in scope) takes precedence over the recorded kinds; an unknown slot is `Heap`. |
| [545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L545) | method | `FnGen::kind_of` | Classifies an expression, with `extra` overriding not-yet-bound slots. |
| [603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L603) | method | `FnGen::loop_slot_kinds` | Computes loop-slot kinds to a monotone `Imm -> Heap` fixed point. |
| [643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L643) | method | `FnGen::collect_recur_kinds` | Joins argument kinds from every `recur` targeting the current loop. |
| [675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L675) | method | `FnGen::plan_method_roots` | Plans compact root slots from conservative method representation facts. |
| [705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L705) | method | `FnGen::collect_bound_roots` | Collects into `rooted` every `let`, `loop` and `letfn` slot in `ast` whose value may be a heap pointer, so the frame can reserve one root slot for each before… |
| [807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L807) | method | `FnGen::expr_pushes` | Returns whether evaluating `ast` leaves a temporary shadow-stack root. |
| [833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L833) | method | `FnGen::operand` | Evaluates an operand and reports whether it left a shadow-stack root. |
| [844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L844) | method | `FnGen::raw_fixnum_operand` | Evaluates a proven fixnum as an untagged payload. |
| [874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L874) | method | `FnGen::spill_arg` | Evaluates a call argument and guarantees a contiguous shadow-stack slot. |
| [885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L885) | method | `FnGen::ensure_sp_var` | Returns the Cranelift variable that caches `gc_sp`, initializing it on first use by loading from the global. |
| [900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L900) | method | `FnGen::read_sp` | Reads the cached shadow-stack pointer, loading it from `gc_sp` on first use. |
| [906](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L906) | method | `FnGen::write_sp` | Updates the cached shadow-stack pointer. |
| [912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L912) | method | `FnGen::flush_sp` | Stores the cached `gc_sp` to the global so that GC or callee functions see the current root depth. |
| [922](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L922) | method | `FnGen::sync_sp` | Reloads `gc_sp` from the global into the cache. |
| [934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L934) | method | `FnGen::addr_gc_sp` | Address of the runtime global `gc_sp`. |
| [941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L941) | method | `FnGen::addr_gc_stack` | Address of the runtime array `gc_stack`. |
| [948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L948) | method | `FnGen::slot_addr` | Computes the address of `gc_stack`idx``. |
| [955](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L955) | method | `FnGen::gc_push_val` | Pushes one root: stores `v` at `gc_stack`gc_sp`` and increments the cached sp. |
| [964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L964) | method | `FnGen::gc_popn` | Pops `n` roots pushed by this function by lowering the cached pointer; no code is emitted for `n == 0`. |
| [972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L972) | method | `FnGen::gc_popn_val` | Pops a root count computed at runtime. |
| [978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L978) | method | `FnGen::gc_set_local` | Writes a local root slot as `gc_stack[base + slot] = v`. |
| [991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L991) | method | `FnGen::bind_local` | Binds a heap-capable local and mirrors it into its root slot. |
| [999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L999) | method | `FnGen::bind_local_kind` | Binds a local whose static value kind is known. |
| [1013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1013) | method | `FnGen::bind_raw_fixnum` | Binds one local as an untagged fixnum payload. |
| [1035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1035) | method | `FnGen::enter_planned_frame` | GC: enters a frame unless zero fixed slots and a balanced result prove it redundant. |
| [1049](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1049) | method | `FnGen::leave_frame` | Restores `gc_sp` to the frame base on exit, releasing every root of the frame. |
| [1068](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1068) | method | `FnGen::build_entry` | Emits the generic entry of a function with signature `(self, argc, argv)`. |
| [1153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1153) | method | `FnGen::build_specialized_fixnum_entry` | Builds the compiler-private raw-fixnum entry for one closed method. |
| [1210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1210) | method | `FnGen::gen_dispatch` | Resolves a protocol implementation and forwards the original arguments. |
| [1248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1248) | method | `FnGen::gen_method_body` | Binds fixed/rest parameters and compiles one matched arity body. |
| [1299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1299) | method | `FnGen::build_main` | Emits the process entry `main(argc, argv)`: stores the arguments in `*command-line-args*`, opens a frame with one root slot per top-level local, evaluates the… |
| [1325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1325) | method | `FnGen::konst` | Emits a 64-bit constant holding an already tagged value. |
| [1332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1332) | method | `FnGen::call1` | Calls a one-argument runtime function and returns its result. |
| [1341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1341) | method | `FnGen::call2` | Calls a two-argument runtime function and returns its result. |
| [1350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1350) | method | `FnGen::call0` | Calls a runtime function without arguments and returns its result. |
| [1359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1359) | method | `FnGen::call3` | Calls a three-argument runtime function and returns its result. |
| [1368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1368) | method | `FnGen::call_void3` | Calls a three-argument runtime function for its effect. |
| [1376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1376) | method | `FnGen::call_void4` | Calls a four-argument runtime function for its effect. |
| [1384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1384) | method | `FnGen::func_addr` | Materializes the code address of a declared function. |
| [1389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1389) | method | `FnGen::call_void` | Calls a runtime function with any number of arguments for its effect. |
| [1400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1400) | method | `FnGen::expr_val` | Evaluates an expression in a non-diverging operand position. |
| [1417](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1417) | method | `FnGen::expr` | Lowers an expression while preserving the root-stack invariant. |
| [1588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1588) | method | `FnGen::gen_vec` | Builds a persistent vector through successive net-zero `conj` calls. |
| [1606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1606) | method | `FnGen::gen_const_vec` | Loads or initializes an immediate-only vector literal cache site. |
| [1635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1635) | method | `FnGen::gen_vec_build` | Builds a vector literal with dynamic items. |
| [1657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1657) | method | `FnGen::gen_sorted_set` | Builds a sorted set by conjoining each item into an empty tree. |
| [1674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1674) | method | `FnGen::gen_sorted_map` | Builds a sorted map by associating each pair into a rooted empty tree. |
| [1694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1694) | method | `FnGen::gen_set` | Builds a set literal: evaluates and roots every item, allocates a set sized for them and adds each item, which removes duplicates. |
| [1710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1710) | method | `FnGen::gen_map` | Builds a map literal: evaluates and roots every key and value, allocates a map with `n` entries and stores each pair at its index. |
| [1732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1732) | method | `FnGen::gen_nth_fast` | Emits the inline fast path for two-argument `(nth vector index)`. |
| [1884](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1884) | method | `FnGen::gen_assoc` | Lowers variadic assoc by evaluating all operands before a left fold. |
| [1908](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1908) | method | `FnGen::make_kw_value` | Loads the cached keyword `name` without pushing the result (#472). |
| [1913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1913) | method | `FnGen::gen_make_record` | Builds a record with net-zero shadow-stack depth. |
| [1932](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1932) | method | `FnGen::gen_make_fn` | Evaluates captures, allocates a function object, and fills `freev`. |
| [1958](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1958) | method | `FnGen::gen_call_value` | Emits an indirect callable invocation with net-zero shadow-stack depth. |
| [1987](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1987) | method | `FnGen::gen_apply` | Lowers apply by rooting callable/fixed args and spreading the collection. |
| [2023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2023) | method | `FnGen::if_condition` | The branch condition of `(if test ...)`: an inline type test branches on the type byte (#484); other tests compare with nil/false (`cljn_truthy` if pushed). |
| [2051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2051) | method | `FnGen::gen_if` | Lowers `if`: branches on the truthiness of `test` (everything except `nil` and `false`) and merges the values of the branches that fall through. |
| [2110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2110) | method | `FnGen::gen_loop` | Lowers `loop`: binds each slot to its initializer (as a raw fixnum when the ADR-0015 candidate proves it), creates a loop header and registers it as the target… |
| [2151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2151) | method | `FnGen::gen_recur` | Lowers `recur`: evaluates every argument before rebinding any slot, so an argument can read the old values, releases temporary roots, stores the new values and… |
| [2190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2190) | method | `FnGen::gen_call` | Calls a function or primitive with net-zero shadow-stack effect. |
| [2247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2247) | method | `FnGen::fix_both_guard` | Tests whether both operands are fixnums with `(a & b & 1) != 0`. |
| [2253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2253) | method | `FnGen::fix_guard` | Tests whether a tagged value is a fixnum (low bit set). |
| [2258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2258) | method | `FnGen::fix_retag` | Turns a raw fixnum payload into its tagged form, `(raw << 1) \| 1`. |
| [2263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2263) | method | `FnGen::fix_in_range` | Tests whether `raw` is in the representable fixnum range. |
| [2276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2276) | method | `FnGen::gen_fix_arith` | Emits guarded inline addition/subtraction with runtime fallback. |
| [2323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2323) | method | `FnGen::gen_fix_mul` | Emits guarded inline multiplication with runtime fallback. |
| [2360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2360) | method | `FnGen::gen_fix_unop` | Emits guarded inline increment/decrement with runtime fallback. |
| [2396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2396) | method | `FnGen::gen_fix_div` | Emits guarded inline quotient or floored modulus with runtime fallback. |
| [2454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2454) | method | `FnGen::gen_fix_cmp` | Emits guarded inline numeric comparison with runtime fallback. |
| [2498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2498) | method | `FnGen::fold_fix` | Folds addition or subtraction through the pairwise fast path. |
| [2522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2522) | method | `FnGen::fix_cmp2` | Lowers a two-argument comparison with an inline fixnum fast path and the runtime function `slow` for other numbers. |
| [2537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2537) | method | `FnGen::fix_una` | Lowers `inc` or `dec` (`delta` of 1 or -1) with an inline fixnum fast path and the runtime function `slow` for overflow and non-fixnum arguments. |
| [2552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2552) | method | `FnGen::gen_raw_fix_arith` | Checked raw fixnum addition/subtraction with the tagged runtime as the semantic overflow slow path. |
| [2593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2593) | method | `FnGen::gen_raw_fix_mul` | Multiplies two raw fixnum payloads. |
| [2625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2625) | method | `FnGen::gen_raw_fix_unop` | Adds `delta` to a raw fixnum payload, falling back to the tagged runtime function `slow` when the result leaves the fixnum range. |
| [2656](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2656) | method | `FnGen::gen_raw_fix_div` | Divides raw fixnum payloads: `quotient` selects truncating `quot`, otherwise `mod` with the sign of the divisor. |
| [2709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2709) | method | `FnGen::gen_raw_fixnum_prim` | Lowers one proven arithmetic island entirely in raw fixnum form. |
| [2766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2766) | method | `FnGen::gen_proven_fixnum_prim` | Lowers an IR-proven fixnum primitive without redundant tag guards. |
| [2815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2815) | method | `FnGen::gen_tagged_proven_fixnum_prim` | Preserves the admitted ADR-0014 tagged lowering when ADR-0015 is off. |
| [2912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2912) | method | `FnGen::gen_prim` | Lowers a call of a known primitive. |
| [3112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3112) | method | `FnGen::tern` | Calls a ternary primitive with net-zero root-stack effect. |
| [3123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3123) | method | `FnGen::bin` | Lowers a two-argument primitive as a direct call of runtime function `id`, rooting the operands during the call. |
| [3131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3131) | method | `FnGen::una` | Lowers a one-argument primitive as a direct call of runtime function `id`. |
| [3141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3141) | method | `FnGen::gen_print` | Lowers `print`, `println`, `pr` and `prn`: prints each argument with a separating space, then a newline for the `ln` forms, and returns `nil`. |
| [3167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3167) | method | `FnGen::gen_str` | Lowers `str`: converts each argument to a string and concatenates them left to right, keeping arguments and the accumulator rooted. |
| [3191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3191) | method | `FnGen::gen_list` | Lowers `list`: conses the arguments onto the empty list from last to first, keeping the arguments and the accumulator rooted. |

## Items

### `embed_runtime_modules`

**macro** · `pub(crate)` · [lines 84–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L84-L99)

```rust
macro_rules! embed_runtime_modules
```

Embeds the C runtime fragments, in the listed order, as the single
`RUNTIME_C` translation unit, and in tests as `RUNTIME_MODULES` for
per-fragment checks.

**Used by** (1): `RUNTIME_C` in [lib.rs](clojure-codegen-src-lib_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L101))  
**Calls** (1): [`RUNTIME_C`](clojure-codegen-src-lib_rs)  

### `RUNTIME_C`

**const** · `pub` · [lines 101–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L101-L135)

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

**Used by** (2): `embed_runtime_modules` in [lib.rs](clojure-codegen-src-lib_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L92)), `runtime` in [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/jvm_link.rs#L71))  
**Calls** (1): [`embed_runtime_modules`](clojure-codegen-src-lib_rs)  
**Exercised by tests** (2): `embedded_runtime_is_the_ordered_concatenation_of_unique_modules` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L14)), `runtime_without_bridge_is_the_plain_runtime` in [mod.rs](clojure-native-cli-tests-unit-jvm_link-mod_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/jvm_link/mod.rs#L43))  

### `compile_object`

**fn** · `pub` · [lines 145–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L145-L147)

```rust
pub fn compile_object(program: &Program) -> Result<Vec<u8>, Diagnostics>
```

Compiles `program` into a relocatable object for the host target.

Uses `CodegenOptions::default`.

#### Errors

Returns diagnostics when the host ISA, Cranelift configuration, symbol
declaration, lowering, verification, or object emission fails.

**Calls** (4): [`Program`](clojure-analyzer-src-ast_rs), [`compile_object_with_options`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (1): `compiles_minimal_program_to_nonempty_object` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L87))  

### `compile_object_with_options`

**fn** · `pub` · [lines 160–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L160-L165)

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

**Used by** (1): `compile_object` in [lib.rs](clojure-codegen-src-lib_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L146))  
**Calls** (4): [`Program`](clojure-analyzer-src-ast_rs), [`compile_object_with_options_and_stats`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (1): `compiles_with_every_supported_optimization_level` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L106))  

### `compile_object_with_options_and_stats`

**fn** · `pub` · [lines 171–427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L171-L427)

```rust
pub fn compile_object_with_options_and_stats(
    program: &Program,
    options: CodegenOptions,
) -> Result<(Vec<u8>, OptimizationStats), Diagnostics>
```

Compiles a program and returns deterministic structural lowering metrics.

The object bytes are identical to `compile_object_with_options` for the
same inputs and options; collecting counters does not alter generated IR.

**Used by** (2): `compile_object_with_options` in [lib.rs](clojure-codegen-src-lib_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L164)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L390))  
**Calls** (18): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`ConstSites`](clojure-codegen-src-constants_rs), [`collect_strings`](clojure-codegen-src-constants_rs), [`single_d`](clojure-codegen-src-diagnostics_rs), [`optimize_program`](clojure-codegen-src-ir_adapter_rs), [`FnGen`](clojure-codegen-src-lib_rs), [`build_entry`](clojure-codegen-src-lib_rs), [`build_main`](clojure-codegen-src-lib_rs), [`build_specialized_fixnum_entry`](clojure-codegen-src-lib_rs), [`CodegenOptions`](clojure-codegen-src-options_rs), [`IrExperiment`](clojure-codegen-src-options_rs), [`IrOptimizationMode`](clojure-codegen-src-options_rs), [`cranelift_value`](clojure-codegen-src-options_rs), [`declare_runtime`](clojure-codegen-src-runtime_abi_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs), [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`has_errors`](clojure-diagnostics-src-lib_rs)  
**Exercised by tests** (7): `compile_stats` in [gc_frame_elision.rs](clojure-codegen-tests-gc_frame_elision_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/gc_frame_elision.rs#L14)), `adr15_reports_a_specialized_call_without_generic_argv_spills` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L164)), `adr15_compacts_fixnum_locals_but_keeps_an_escaped_generic_boundary` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L207)), `adr15_compiles_every_raw_fixnum_operation_and_loop_slot` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L288)), `adr18_d1_gc_sp_flushed_once_per_call_not_per_push` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L343)), `runtime_calls_for_unary_body` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L392)), `runtime_calls_for_call_with` in [mod.rs](clojure-codegen-tests-unit-lib-mod_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/lib/mod.rs#L504))  

### `RecurTarget`

**struct** · `pub(crate)` · [lines 431–434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L431-L434)

```rust
struct RecurTarget
```

Recur target containing a loop header and slots to rebind.

**Used by** (4): `FnGen` in [lib.rs](clojure-codegen-src-lib_rs) ([L467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L467)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1187)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1274)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2133))  
**Calls** (1): [`Block`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `header` | — |
| `slots` | — |

### `FnGen`

**struct** · `pub(crate)` · [lines 454–485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L454-L485)

```rust
struct FnGen<'a>
```

Lowering state for one generated function.

`FnGen` wraps a Cranelift `FunctionBuilder` and translates analyzer `Ast`
nodes into CLIF. It tracks:

- local slots and their Cranelift variables, static `VKind`s and raw fixnum
  slots;
- the shadow-stack frame, the cached `gc_sp` and the planned root slots of
  heap-capable locals;
- the targets of `recur`.

It consumes the program-wide tables of function ids, string data and
constant sites. A new `FnGen` is created for each closure entry, specialized
entry and `main`, and consumed by `build_entry` or `build_main`.

GC: every heap-capable value that stays live across a call that may allocate
must be in a shadow-stack slot; `FnGen` guarantees this by pushing operands or
writing planned local roots.

**Used by** (12): `(top level)` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L13)), `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L309)), `(top level)` in [lib.rs](clojure-codegen-src-lib_rs) ([L487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L487)), `new` in [lib.rs](clojure-codegen-src-lib_rs) ([L504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L504)), `(top level)` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L17)), `(top level)` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L16)), `(top level)` in [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L14)), `(top level)` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L20)), `(top level)` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L21)), `(top level)` in [strings.rs](clojure-codegen-src-strings_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L7)), `(top level)` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L13)), `(top level)` in [vector_literal.rs](clojure-codegen-src-vector_literal_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/vector_literal.rs#L14))  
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

**method** · `pub(crate)` · in `impl FnGen` · [lines 491–524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L491-L524)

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

Creates the lowering state for one function body with empty local and
root tables.

**Calls** (5): [`ConstSites`](clojure-codegen-src-constants_rs), [`FnGen`](clojure-codegen-src-lib_rs), [`Runtime`](clojure-codegen-src-runtime_abi_rs), [`OptimizationStats`](clojure-codegen-src-stats_rs), [`FunctionBuilder`](clojure-ir-src-builder_rs)  

### `FnGen::new_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 527–531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L527-L531)

```rust
fn new_var(&mut self, slot: u32) -> Variable
```

Declares a fresh 64-bit Cranelift variable for local `slot` and records it.

**Used by** (2): `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L1002](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1002)), `bind_raw_fixnum` in [lib.rs](clojure-codegen-src-lib_rs) ([L1016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1016))  

### `FnGen::slot_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 536–542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L536-L542)

```rust
fn slot_kind(&self, slot: u32, extra: &HashMap<u32, VKind>) -> VKind
```

Static kind of local `slot`: `extra` (bindings not yet in scope) takes
precedence over the recorded kinds; an unknown slot is `Heap`.

**Used by** (1): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L563))  
**Calls** (1): [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::kind_of`

**method** · `pub(crate)` · in `impl FnGen` · [lines 545–597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L545-L597)

```rust
fn kind_of(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> VKind
```

Classifies an expression, with `extra` overriding not-yet-bound slots.

**Used by** (6): `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L609)), `collect_recur_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L655)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L716)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L820)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1489)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2053))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`slot_kind`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs), [`prim_fixnum_result`](clojure-codegen-src-value_rs), [`prim_imm_result`](clojure-codegen-src-value_rs)  

### `FnGen::loop_slot_kinds`

**method** · `pub(crate)` · in `impl FnGen` · [lines 603–636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L603-L636)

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

**Used by** (4): `kind_of` in [lib.rs](clojure-codegen-src-lib_rs) ([L575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L575)), `collect_bound_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L725)), `expr_pushes` in [lib.rs](clojure-codegen-src-lib_rs) ([L825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L825)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2113))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`collect_recur_kinds`](clojure-codegen-src-lib_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::collect_recur_kinds`

**method** · `pub(crate)` · in `impl FnGen` · [lines 643–672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L643-L672)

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

**Used by** (1): `loop_slot_kinds` in [lib.rs](clojure-codegen-src-lib_rs) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L618))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::plan_method_roots`

**method** · `pub(crate)` · in `impl FnGen` · [lines 675–700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L675-L700)

```rust
fn plan_method_roots(&mut self, methods: &[FnMethod])
```

Plans compact root slots from conservative method representation facts.

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1105))  
**Calls** (2): [`collect_bound_roots`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::collect_bound_roots`

**method** · `pub(crate)` · in `impl FnGen` · [lines 705–800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L705-L800)

```rust
fn collect_bound_roots(
    &self,
    ast: &Ast,
    environment: &HashMap<u32, VKind>,
    rooted: &mut BTreeSet<u32>,
)
```

Collects into `rooted` every `let`, `loop` and `letfn` slot in `ast` whose
value may be a heap pointer, so the frame can reserve one root slot for each
before the body runs.

**Used by** (2): `plan_method_roots` in [lib.rs](clojure-codegen-src-lib_rs) ([L693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L693)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1168))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::expr_pushes`

**method** · `pub(crate)` · in `impl FnGen` · [lines 807–830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L807-L830)

```rust
fn expr_pushes(&self, ast: &Ast, extra: &HashMap<u32, VKind>) -> bool
```

Returns whether evaluating `ast` leaves a temporary shadow-stack root.

Heap expressions normally push. A local does not because either it is
immediate or its frame slot already roots it. `Do`, `Let`, and `Loop`
delegate the decision to the expression that produces their result.

**Used by** (4): `operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L834](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L834)), `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1110)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1174)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2054))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 833–837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L833-L837)

```rust
fn operand(&mut self, ast: &Ast) -> Result<(CValue, bool), Diagnostic>
```

Evaluates an operand and reports whether it left a shadow-stack root.

**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`expr_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::raw_fixnum_operand`

**method** · `pub(crate)` · in `impl FnGen` · [lines 844–868](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L844-L868)

```rust
fn raw_fixnum_operand(&mut self, ast: &Ast) -> Result<(CValue, usize), Diagnostic>
```

Evaluates a proven fixnum as an untagged payload.

Raw locals and nested proven arithmetic remain unboxed. Other proven
expressions cross the tagged boundary once and retain the ordinary
temporary-root accounting.

**Used by** (6): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1491)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2118)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2162)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2207)), `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2717)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2781](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2781))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`gen_raw_fixnum_prim`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::spill_arg`

**method** · `pub(crate)` · in `impl FnGen` · [lines 874–880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L874-L880)

```rust
fn spill_arg(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates a call argument and guarantees a contiguous shadow-stack slot.

Even immediate arguments are spilled because `argv` points directly into
the root stack.

**Used by** (14): `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L48)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1535)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1641)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1660)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1677)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1697)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1713)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1940)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1960)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1989)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3152)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3174)) and 2 more  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::ensure_sp_var`

**method** · `pub(crate)` · in `impl FnGen` · [lines 885–898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L885-L898)

```rust
fn ensure_sp_var(&mut self) -> Variable
```

Returns the Cranelift variable that caches `gc_sp`, initializing it on
first use by loading from the global.

**Used by** (3): `read_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L901](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L901)), `write_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L907)), `enter_planned_frame` in [lib.rs](clojure-codegen-src-lib_rs) ([L1036](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1036))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::read_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 900–903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L900-L903)

```rust
fn read_sp(&mut self) -> CValue
```

Reads the cached shadow-stack pointer, loading it from `gc_sp` on first use.

**Used by** (5): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L956)), `gc_popn` in [lib.rs](clojure-codegen-src-lib_rs) ([L966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L966)), `gc_popn_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L973](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L973)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L34)), `inline_argv` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L80))  
**Calls** (1): [`ensure_sp_var`](clojure-codegen-src-lib_rs)  

### `FnGen::write_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 906–909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L906-L909)

```rust
fn write_sp(&mut self, val: CValue)
```

Updates the cached shadow-stack pointer. The global is written by
`flush_sp`.

**Used by** (4): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L960)), `gc_popn` in [lib.rs](clojure-codegen-src-lib_rs) ([L968](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L968)), `gc_popn_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L975](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L975)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L54))  
**Calls** (1): [`ensure_sp_var`](clojure-codegen-src-lib_rs)  

### `FnGen::flush_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 912–919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L912-L919)

```rust
fn flush_sp(&mut self)
```

Stores the cached `gc_sp` to the global so that GC or callee functions
see the current root depth.  Called before every runtime call.

**Used by** (11): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1235)), `call1` in [lib.rs](clojure-codegen-src-lib_rs) ([L1334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1334)), `call2` in [lib.rs](clojure-codegen-src-lib_rs) ([L1343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1343)), `call0` in [lib.rs](clojure-codegen-src-lib_rs) ([L1352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1352)), `call3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1361)), `call_void3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1370)), `call_void4` in [lib.rs](clojure-codegen-src-lib_rs) ([L1378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1378)), `call_void` in [lib.rs](clojure-codegen-src-lib_rs) ([L1391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1391)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1975](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1975)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L2007](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2007)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2214))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::sync_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 922–931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L922-L931)

```rust
fn sync_sp(&mut self)
```

Reloads `gc_sp` from the global into the cache.  Called after calls
that may modify the global (e.g. `cljn_spread_args`).

**Used by** (11): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1240)), `call1` in [lib.rs](clojure-codegen-src-lib_rs) ([L1337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1337)), `call2` in [lib.rs](clojure-codegen-src-lib_rs) ([L1346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1346)), `call0` in [lib.rs](clojure-codegen-src-lib_rs) ([L1355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1355)), `call3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1364)), `call_void3` in [lib.rs](clojure-codegen-src-lib_rs) ([L1373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1373)), `call_void4` in [lib.rs](clojure-codegen-src-lib_rs) ([L1381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1381)), `call_void` in [lib.rs](clojure-codegen-src-lib_rs) ([L1394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1394)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1980](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1980)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L2012](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2012)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2216))  
**Calls** (1): [`addr_gc_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::addr_gc_sp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 934–939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L934-L939)

```rust
fn addr_gc_sp(&mut self) -> CValue
```

Address of the runtime global `gc_sp`. ABI: `gc_sp` in runtime/10_gc.c.

**Used by** (4): `ensure_sp_var` in [lib.rs](clojure-codegen-src-lib_rs) ([L890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L890)), `flush_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L914)), `sync_sp` in [lib.rs](clojure-codegen-src-lib_rs) ([L924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L924)), `inline_gc_leave` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L74))  

### `FnGen::addr_gc_stack`

**method** · `pub(crate)` · in `impl FnGen` · [lines 941–946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L941-L946)

```rust
fn addr_gc_stack(&mut self) -> CValue
```

Address of the runtime array `gc_stack`. ABI: `gc_stack` in runtime/10_gc.c.

**Used by** (1): `slot_addr` in [lib.rs](clojure-codegen-src-lib_rs) ([L949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L949))  

### `FnGen::slot_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 948–952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L948-L952)

```rust
fn slot_addr(&mut self, idx: CValue) -> CValue
```

Computes the address of `gc_stack`idx``.

**Used by** (4): `gc_push_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L957)), `gc_set_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L986)), `clear_slots` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L63)), `inline_argv` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L82))  
**Calls** (1): [`addr_gc_stack`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_push_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 955–961](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L955-L961)

```rust
fn gc_push_val(&mut self, v: CValue)
```

Pushes one root: stores `v` at `gc_stack`gc_sp`` and increments the
cached sp.  The global is not written until the next `flush_sp`.

**Used by** (14): `gen_fn_ref` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L26)), `spill_call_arg` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L45)), `spill_arg` in [lib.rs](clojure-codegen-src-lib_rs) ([L877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L877)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1429](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1429)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1644)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1663)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1682)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1894)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1923](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1923)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1949)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2072)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3177)) and 2 more  
**Calls** (3): [`read_sp`](clojure-codegen-src-lib_rs), [`slot_addr`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_popn`

**method** · `pub(crate)` · in `impl FnGen` · [lines 964–970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L964-L970)

```rust
fn gc_popn(&mut self, n: usize)
```

Pops `n` roots pushed by this function by lowering the cached pointer; no
code is emitted for `n == 0`.

**Used by** (33): `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1314)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1445)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1647)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1666)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1685)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1701)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1719)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1876)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1898)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1927)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1948)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1982](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1982)) and 21 more  
**Calls** (2): [`read_sp`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_popn_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 972–976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L972-L976)

```rust
fn gc_popn_val(&mut self, n: CValue)
```

Pops a root count computed at runtime.

**Used by** (1): `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L2017](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2017))  
**Calls** (2): [`read_sp`](clojure-codegen-src-lib_rs), [`write_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::gc_set_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 978–989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L978-L989)

```rust
fn gc_set_local(&mut self, slot: u32, v: CValue)
```

Writes a local root slot as `gc_stack[base + slot] = v`.

**Used by** (1): `bind_local_kind` in [lib.rs](clojure-codegen-src-lib_rs) ([L1008](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1008))  
**Calls** (1): [`slot_addr`](clojure-codegen-src-lib_rs)  

### `FnGen::bind_local`

**method** · `pub(crate)` · in `impl FnGen` · [lines 991–993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L991-L993)

```rust
fn bind_local(&mut self, slot: u32, v: CValue)
```

Binds a heap-capable local and mirrors it into its root slot.

**Used by** (1): `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1267))  
**Calls** (2): [`bind_local_kind`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::bind_local_kind`

**method** · `pub(crate)` · in `impl FnGen` · [lines 999–1010](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L999-L1010)

```rust
fn bind_local_kind(&mut self, slot: u32, v: CValue, kind: VKind)
```

Binds a local whose static value kind is known.

An immediate updates only the Cranelift variable; its frame slot safely
remains NIL.

**Used by** (5): `bind_local` in [lib.rs](clojure-codegen-src-lib_rs) ([L992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L992)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1260)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1496)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2123)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2177))  
**Calls** (3): [`gc_set_local`](clojure-codegen-src-lib_rs), [`new_var`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::bind_raw_fixnum`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1013–1022](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1013-L1022)

```rust
fn bind_raw_fixnum(&mut self, slot: u32, raw: CValue)
```

Binds one local as an untagged fixnum payload.

**Used by** (4): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1180)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1492)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2119)), `gen_recur` in [lib.rs](clojure-codegen-src-lib_rs) ([L2174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2174))  
**Calls** (2): [`new_var`](clojure-codegen-src-lib_rs), [`VKind`](clojure-codegen-src-value_rs)  

### `FnGen::enter_planned_frame`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1035–1046](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1035-L1046)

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

**Used by** (3): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1111)), `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1175)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1310))  
**Calls** (3): [`needs_gc_frame`](clojure-codegen-src-gc_frame_rs), [`ensure_sp_var`](clojure-codegen-src-lib_rs), [`inline_gc_enter`](clojure-codegen-src-shadow_stack_rs)  

### `FnGen::leave_frame`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1049–1057](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1049-L1057)

```rust
fn leave_frame(&mut self)
```

Restores `gc_sp` to the frame base on exit, releasing every root of the
frame. Does nothing when the function opened no frame.

**Used by** (3): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1197)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1284)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1317))  
**Calls** (1): [`inline_gc_leave`](clojure-codegen-src-shadow_stack_rs)  

### `FnGen::build_entry`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1068–1144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1068-L1144)

```rust
fn build_entry(
    mut self,
    methods: &[FnMethod],
    _local_count: u32,
    dispatch: Dispatch,
) -> Result<(), Diagnostic>
```

Emits the generic entry of a function with signature `(self, argc, argv)`.

The entry selects the method by `argc`, binds parameters and rest
arguments from `argv`, opens the planned frame, lowers the body and returns
its value. An unmatched arity calls the runtime arity error, and multimethod
or protocol `dispatch` routes the call through the runtime instead.

#### Errors

Returns the diagnostic of the first body expression that cannot be lowered.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L322))  
**Calls** (13): [`Dispatch`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call3`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`gen_dispatch`](clojure-codegen-src-lib_rs), [`gen_method_body`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`plan_method_roots`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::build_specialized_fixnum_entry`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1153–1205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1153-L1205)

```rust
fn build_specialized_fixnum_entry(mut self, method: &FnMethod) -> Result<(), Diagnostic>
```

Builds the compiler-private raw-fixnum entry for one closed method.

Parameters and the return value are untagged signed payloads. The
existing body lowering still owns checked arithmetic and semantic slow
paths, so values are tagged once at entry and untagged once at return.
Direct recursive calls use the same specialized ABI and never construct
a generic `argv` array.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L364))  
**Calls** (12): [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`collect_bound_roots`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_dispatch`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1210–1243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1210-L1243)

```rust
fn gen_dispatch(&mut self, mid: i64, argc_v: CValue, argv_v: CValue)
```

Resolves a protocol implementation and forwards the original arguments.

The lookup is `lookup_protocol(mid, type_key(argv[0]))` (Map/Object fallbacks).

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1090))  
**Calls** (9): [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_method_body`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1248–1290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1248-L1290)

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

**Used by** (1): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1131))  
**Calls** (11): [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_local`](clojure-codegen-src-lib_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`call3`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::build_main`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1299–1322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1299-L1322)

```rust
fn build_main(mut self, body: &[Ast], local_count: u32) -> Result<(), Diagnostic>
```

Emits the process entry `main(argc, argv)`: stores the arguments in
`*command-line-args*`, opens a frame with one root slot per top-level local,
evaluates the top-level forms in order and returns 0.

#### Errors

Returns the diagnostic of the first form that cannot be lowered.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L407))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`call_void`](clojure-codegen-src-lib_rs), [`enter_planned_frame`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`leave_frame`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::konst`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1325–1327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1325-L1327)

```rust
fn konst(&mut self, tagged: i64) -> CValue
```

Emits a 64-bit constant holding an already tagged value.

**Used by** (10): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1139)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1223)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1422)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2233)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2825)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2917)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3162)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3169)), `equal_to_fixnum_literal` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L55)), `gen_type_test` in [type_tests.rs](clojure-codegen-src-runtime_calls-type_tests_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/type_tests.rs#L37))  

### `FnGen::call1`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1332–1339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1332-L1339)

```rust
fn call1(&mut self, id: FuncId, a: CValue) -> CValue
```

Calls a one-argument runtime function and returns its result. Like every
`call*` helper, it flushes the cached `gc_sp` before the call, so the
collector sees all roots, and reloads it afterwards.

**Used by** (12): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1212)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1428)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1700)), `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1718)), `gen_call_value` in [lib.rs](clojure-codegen-src-lib_rs) ([L1964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1964)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1998](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1998)), `if_condition` in [lib.rs](clojure-codegen-src-lib_rs) ([L2029](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2029)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2383)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2643)), `una` in [lib.rs](clojure-codegen-src-lib_rs) ([L3133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3133)), `gen_str` in [lib.rs](clojure-codegen-src-lib_rs) ([L3170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3170)), `inline_gc_enter` in [shadow_stack.rs](clojure-codegen-src-shadow_stack_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/shadow_stack.rs#L32))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call2`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1341–1348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1341-L1348)

```rust
fn call2(&mut self, id: FuncId, a: CValue, b: CValue) -> CValue
```

Calls a two-argument runtime function and returns its result.

**Used by** (21): `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1214)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1443)), `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1646)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1665)), `gen_nth_fast` in [lib.rs](clojure-codegen-src-lib_rs) ([L1869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1869)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1926)), `gen_apply` in [lib.rs](clojure-codegen-src-lib_rs) ([L1997](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1997)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2311)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2351)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2445)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2489)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2581)) and 9 more  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call0`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1350–1357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1350-L1357)

```rust
pub(crate) fn call0(&mut self, id: FuncId) -> CValue
```

Calls a runtime function without arguments and returns its result.

**Used by** (6): `gen_vec_build` in [lib.rs](clojure-codegen-src-lib_rs) ([L1643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1643)), `gen_sorted_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1662)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1681)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3020)), `gen_list` in [lib.rs](clojure-codegen-src-lib_rs) ([L3196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3196)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L39))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1359–1366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1359-L1366)

```rust
fn call3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue) -> CValue
```

Calls a three-argument runtime function and returns its result.

**Used by** (7): `build_function` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L70)), `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1096](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1096)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1266)), `gen_sorted_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1684)), `gen_assoc` in [lib.rs](clojure-codegen-src-lib_rs) ([L1897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1897)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1946)), `tern` in [lib.rs](clojure-codegen-src-lib_rs) ([L3116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3116))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call_void3`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1368–1374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1368-L1374)

```rust
fn call_void3(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue)
```

Calls a three-argument runtime function for its effect.

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1538)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1952))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::call_void4`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1376–1382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1376-L1382)

```rust
fn call_void4(&mut self, id: FuncId, a: CValue, b: CValue, c: CValue, d: CValue)
```

Calls a four-argument runtime function for its effect.

**Used by** (1): `gen_map` in [lib.rs](clojure-codegen-src-lib_rs) ([L1722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1722))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::func_addr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1384–1387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1384-L1387)

```rust
fn func_addr(&mut self, id: FuncId) -> CValue
```

Materializes the code address of a declared function.

**Used by** (2): `build_function` in [function_constants.rs](clojure-codegen-src-function_constants_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/function_constants.rs#L67)), `gen_make_fn` in [lib.rs](clojure-codegen-src-lib_rs) ([L1943](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1943))  

### `FnGen::call_void`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1389–1395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1389-L1395)

```rust
fn call_void(&mut self, id: FuncId, args: &[CValue])
```

Calls a runtime function with any number of arguments for its effect.

**Used by** (9): `build_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1138)), `gen_dispatch` in [lib.rs](clojure-codegen-src-lib_rs) ([L1222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1222)), `build_main` in [lib.rs](clojure-codegen-src-lib_rs) ([L1308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1308)), `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1548)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1624)), `gen_set` in [lib.rs](clojure-codegen-src-lib_rs) ([L1703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1703)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2916](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2916)), `gen_print` in [lib.rs](clojure-codegen-src-lib_rs) ([L3146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3146)), `cached_constant` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L69))  
**Calls** (2): [`flush_sp`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs)  

### `FnGen::expr_val`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1400–1408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1400-L1408)

```rust
fn expr_val(&mut self, ast: &Ast) -> Result<CValue, Diagnostic>
```

Evaluates an expression in a non-diverging operand position.

The analyzer guarantees that `recur` occurs only in tail position.

**Used by** (1): `operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L835))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`expr`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::expr`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1417–1583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1417-L1583)

```rust
fn expr(&mut self, ast: &Ast) -> Result<Flow, Diagnostic>
```

Lowers an expression while preserving the root-stack invariant.

INVARIANT: on `Flow::Val(v)`, `v` is at the shadow-stack top exactly when
`expr_pushes(ast)` is true. Heap values other than an already rooted local
push; immediates and local reads do not. Consumers use `operand` or
`spill_arg` to reconcile that state. `Flow::Diverged` has already
terminated its block with the target's expected root depth.

**Used by** (5): `build_specialized_fixnum_entry` in [lib.rs](clojure-codegen-src-lib_rs) ([L1192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1192)), `gen_method_body` in [lib.rs](clojure-codegen-src-lib_rs) ([L1279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1279)), `expr_val` in [lib.rs](clojure-codegen-src-lib_rs) ([L1401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1401)), `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2068](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2068)), `gen_loop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2138))  
**Calls** (35): [`Ast`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`NIL`](clojure-codegen-src-constants_rs), [`NamedKind`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`gen_fn_ref`](clojure-codegen-src-function_constants_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`call_void3`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`gen_apply`](clojure-codegen-src-lib_rs), [`gen_call`](clojure-codegen-src-lib_rs), [`gen_call_value`](clojure-codegen-src-lib_rs), [`gen_if`](clojure-codegen-src-lib_rs), [`gen_loop`](clojure-codegen-src-lib_rs) and 15 more  

### `FnGen::gen_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1588–1601](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1588-L1601)

```rust
fn gen_vec(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a persistent vector through successive net-zero `conj` calls.

GC: the accumulator remains rooted during trie allocation.

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1568)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2992))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gen_const_vec`](clojure-codegen-src-lib_rs), [`gen_vec_build`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_const_vec`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1606–1629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1606-L1629)

```rust
fn gen_const_vec(&mut self, id: u32, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Loads or initializes an immediate-only vector literal cache site.

A newly constructed vector becomes a permanent GC root. The function
does not push its result, matching `gen_vec`.

**Used by** (1): `gen_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1597))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gen_vec_build`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_vec_build`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1635–1652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1635-L1652)

```rust
fn gen_vec_build(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a vector literal with dynamic items.

Up to `VEC_TAIL_WIDTH` items are built in one allocation by `gen_vec_of`.
Larger literals root every item, then `conj` them onto an empty vector while
keeping the accumulator rooted.

**Used by** (2): `gen_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1600)), `gen_const_vec` in [lib.rs](clojure-codegen-src-lib_rs) ([L1622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1622))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`VEC_TAIL_WIDTH`](clojure-codegen-src-vector_literal_rs), [`gen_vec_of`](clojure-codegen-src-vector_literal_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_sorted_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1657–1671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1657-L1671)

```rust
fn gen_sorted_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a sorted set by conjoining each item into an empty tree.

GC: the accumulator remains rooted during LLRB allocation.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3002](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3002))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_sorted_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1674–1690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1674-L1690)

```rust
fn gen_sorted_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

Builds a sorted map by associating each pair into a rooted empty tree.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3008](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3008))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_set`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1694–1706](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1694-L1706)

```rust
fn gen_set(&mut self, items: &[Ast]) -> Result<CValue, Diagnostic>
```

Builds a set literal: evaluates and roots every item, allocates a set sized
for them and adds each item, which removes duplicates.

**Used by** (2): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1573)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2993))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_map`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1710–1725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1710-L1725)

```rust
fn gen_map(&mut self, pairs: &[(Ast, Ast)]) -> Result<CValue, Diagnostic>
```

Builds a map literal: evaluates and roots every key and value, allocates a
map with `n` entries and stores each pair at its index.

**Used by** (3): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1578)), `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1922](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1922)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L3000](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3000))  
**Calls** (6): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call_void4`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_nth_fast`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1732–1878](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1732-L1878)

```rust
fn gen_nth_fast(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits the inline fast path for two-argument `(nth vector index)`.

A `T_VEC` with an in-range fixnum index reads its tail or trie without
dispatch. Every other case calls `cljn_nth` for nil, capability,
sequential, and error semantics from ADR-0008. Neither path allocates.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2985](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2985))  
**Calls** (13): [`Ast`](clojure-analyzer-src-ast_rs), [`PV_COUNT`](clojure-codegen-src-constants_rs), [`PV_ROOT`](clojure-codegen-src-constants_rs), [`PV_SHIFT`](clojure-codegen-src-constants_rs), [`PV_TAIL`](clojure-codegen-src-constants_rs), [`PV_TAILLEN`](clojure-codegen-src-constants_rs), [`T_VEC`](clojure-codegen-src-constants_rs), [`VNODE_SLOTS`](clojure-codegen-src-constants_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_assoc`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1884–1905](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1884-L1905)

```rust
fn gen_assoc(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers variadic assoc by evaluating all operands before a left fold.

GC: heap operands and the current accumulator stay rooted across every
`cljn_assoc` allocation.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2986))  
**Calls** (5): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::make_kw_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1908–1910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1908-L1910)

```rust
fn make_kw_value(&mut self, name: &str) -> CValue
```

Loads the cached keyword `name` without pushing the result (#472).

**Used by** (1): `gen_make_record` in [lib.rs](clojure-codegen-src-lib_rs) ([L1924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1924))  
**Calls** (2): [`NamedKind`](clojure-codegen-src-constants_rs), [`named_value`](clojure-codegen-src-symbols_rs)  

### `FnGen::gen_make_record`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1913–1929](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1913-L1929)

```rust
fn gen_make_record(
    &mut self,
    type_name: &str,
    fields: &[(String, Ast)],
) -> Result<CValue, Diagnostic>
```

Builds a record with net-zero shadow-stack depth.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1526))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`gen_map`](clojure-codegen-src-lib_rs), [`make_kw_value`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_make_fn`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1932–1955](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1932-L1955)

```rust
fn gen_make_fn(
    &mut self,
    lambda: &str,
    arity: usize,
    captures: &[Ast],
) -> Result<Flow, Diagnostic>
```

Evaluates captures, allocates a function object, and fills `freev`.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1564))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`call_void3`](clojure-codegen-src-lib_rs), [`func_addr`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_call_value`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1958–1984](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1958-L1984)

```rust
fn gen_call_value(&mut self, f: &Ast, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Emits an indirect callable invocation with net-zero shadow-stack depth.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1516))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_apply`

**method** · `pub(crate)` · in `impl FnGen` · [lines 1987–2019](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1987-L2019)

```rust
fn gen_apply(&mut self, f: &Ast, fixed: &[Ast], coll: &Ast) -> Result<CValue, Diagnostic>
```

Lowers apply by rooting callable/fixed args and spreading the collection.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1521))  
**Calls** (10): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_popn_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::if_condition`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2023–2043](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2023-L2043)

```rust
fn if_condition(&mut self, test: &Ast) -> Result<CValue, Diagnostic>
```

The branch condition of `(if test ...)`: an inline type test branches on the
type byte (#484); other tests compare with nil/false (`cljn_truthy` if pushed).

**Used by** (1): `gen_if` in [lib.rs](clojure-codegen-src-lib_rs) ([L2057](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2057))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`type_test_condition`](clojure-codegen-src-runtime_calls-type_tests_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_if`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2051–2104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2051-L2104)

```rust
fn gen_if(&mut self, test: &Ast, then: &Ast, els: &Ast) -> Result<Flow, Diagnostic>
```

Lowers `if`: branches on the truthiness of `test` (everything except `nil`
and `false`) and merges the values of the branches that fall through.

When the merged value may be a heap pointer, both branches leave the same
number of pushed roots, so the merge block sees a consistent shadow stack. The
merge block is created only if at least one branch does not diverge.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1504))  
**Calls** (12): [`Ast`](clojure-analyzer-src-ast_rs), [`expr`](clojure-codegen-src-lib_rs), [`expr_pushes`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`if_condition`](clojure-codegen-src-lib_rs), [`kind_of`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs), [`Block`](clojure-ir-src-model_rs)  

### `FnGen::gen_loop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2110–2142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2110-L2142)

```rust
fn gen_loop(&mut self, slots: &[(u32, Ast)], body: &Ast) -> Result<Flow, Diagnostic>
```

Lowers `loop`: binds each slot to its initializer (as a raw fixnum when the
ADR-0015 candidate proves it), creates a loop header and registers it as the
target of `recur`, then lowers the body. Only heap-capable slots get root
stores.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1505))  
**Calls** (13): [`Ast`](clojure-analyzer-src-ast_rs), [`RecurTarget`](clojure-codegen-src-lib_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`expr`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`loop_slot_kinds`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_recur`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2151–2183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2151-L2183)

```rust
fn gen_recur(&mut self, args: &[Ast]) -> Result<Flow, Diagnostic>
```

Lowers `recur`: evaluates every argument before rebinding any slot, so an
argument can read the old values, releases temporary roots, stores the new
values and jumps back to the innermost loop or function header.

#### Errors

Returns `E0113` when there is no target, which the analyzer prevents.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1506))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`bind_local_kind`](clojure-codegen-src-lib_rs), [`bind_raw_fixnum`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Flow`](clojure-codegen-src-value_rs), [`VKind`](clojure-codegen-src-value_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_call`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2190–2243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2190-L2243)

```rust
fn gen_call(&mut self, callee: &Callee, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a function or primitive with net-zero shadow-stack effect.

Arguments are evaluated and temporarily rooted before the call. This
function removes those roots and returns an unpushed result; `expr`
decides whether the result itself needs a root.

**Used by** (1): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1508))  
**Calls** (15): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`spill_call_arg`](clojure-codegen-src-function_constants_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`flush_sp`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_prim`](clojure-codegen-src-lib_rs), [`gen_proven_fixnum_prim`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`sync_sp`](clojure-codegen-src-lib_rs), [`inline_argv`](clojure-codegen-src-shadow_stack_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_both_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2247–2251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2247-L2251)

```rust
fn fix_both_guard(&mut self, a: CValue, b: CValue) -> CValue
```

Tests whether both operands are fixnums with `(a & b & 1) != 0`.

**Used by** (5): `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2288)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2328)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2408)), `gen_fix_cmp` in [lib.rs](clojure-codegen-src-lib_rs) ([L2470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2470)), `gen_extremum` in [extremum.rs](clojure-codegen-src-runtime_calls-extremum_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/extremum.rs#L34))  

### `FnGen::fix_guard`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2253–2256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2253-L2256)

```rust
fn fix_guard(&mut self, a: CValue) -> CValue
```

Tests whether a tagged value is a fixnum (low bit set).

**Used by** (1): `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2365))  

### `FnGen::fix_retag`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2258–2261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2258-L2261)

```rust
fn fix_retag(&mut self, raw: CValue) -> CValue
```

Turns a raw fixnum payload into its tagged form, `(raw << 1) | 1`.

**Used by** (11): `expr` in [lib.rs](clojure-codegen-src-lib_rs) ([L1469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L1469)), `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2219)), `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2306)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2346)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2378)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2428)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2579)), `gen_raw_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2612)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2642)), `gen_raw_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2697)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2775))  

### `FnGen::fix_in_range`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2263–2273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2263-L2273)

```rust
fn fix_in_range(&mut self, raw: CValue) -> CValue
```

Tests whether `raw` is in the representable fixnum range.

**Used by** (8): `gen_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2301)), `gen_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2340)), `gen_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2373)), `gen_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2423)), `gen_raw_fix_arith` in [lib.rs](clojure-codegen-src-lib_rs) ([L2564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2564)), `gen_raw_fix_mul` in [lib.rs](clojure-codegen-src-lib_rs) ([L2598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2598)), `gen_raw_fix_unop` in [lib.rs](clojure-codegen-src-lib_rs) ([L2627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2627)), `gen_raw_fix_div` in [lib.rs](clojure-codegen-src-lib_rs) ([L2674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2674))  
**Calls** (2): [`FIX_MAX`](clojure-codegen-src-constants_rs), [`FIX_MIN`](clojure-codegen-src-constants_rs)  

### `FnGen::gen_fix_arith`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2276–2317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2276-L2317)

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

**Used by** (2): `fold_fix` in [lib.rs](clojure-codegen-src-lib_rs) ([L2514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2514)), `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2826))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2323–2357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2323-L2357)

```rust
fn gen_fix_mul(&mut self, a: CValue, b: CValue, slow: FuncId, guard_types: bool) -> CValue
```

Emits guarded inline multiplication with runtime fallback.

The fast path uses low/high signed products to detect i64 overflow,
checks the narrower fixnum range, and retags the result.

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2843](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2843)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2944](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2944))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2360–2389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2360-L2389)

```rust
fn gen_fix_unop(&mut self, a: CValue, delta: i64, slow: FuncId, guard_type: bool) -> CValue
```

Emits guarded inline increment/decrement with runtime fallback.

**Used by** (1): `fix_una` in [lib.rs](clojure-codegen-src-lib_rs) ([L2545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2545))  
**Calls** (6): [`call1`](clojure-codegen-src-lib_rs), [`fix_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_div`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2396–2451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2396-L2451)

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

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2856)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2958](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2958))  
**Calls** (6): [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_fix_cmp`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2454–2495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2454-L2495)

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

**Used by** (1): `fix_cmp2` in [lib.rs](clojure-codegen-src-lib_rs) ([L2531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2531))  
**Calls** (6): [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`call2`](clojure-codegen-src-lib_rs), [`fix_both_guard`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::fold_fix`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2498–2518](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2498-L2518)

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

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2821)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2922](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2922))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_arith`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_cmp2`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2522–2534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2522-L2534)

```rust
fn fix_cmp2(
    &mut self,
    args: &[Ast],
    cc: IntCC,
    slow: FuncId,
    guard_types: bool,
) -> Result<CValue, Diagnostic>
```

Lowers a two-argument comparison with an inline fixnum fast path and the
runtime function `slow` for other numbers. `guard_types` is false when the
arguments are proven fixnums.

**Used by** (3): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2884](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2884)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2950](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2950)), `gen_equality` in [equality.rs](clojure-codegen-src-runtime_calls-equality_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls/equality.rs#L31))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_cmp`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::fix_una`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2537–2548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2537-L2548)

```rust
fn fix_una(
    &mut self,
    args: &[Ast],
    delta: i64,
    slow: FuncId,
    guard_type: bool,
) -> Result<CValue, Diagnostic>
```

Lowers `inc` or `dec` (`delta` of 1 or -1) with an inline fixnum fast path
and the runtime function `slow` for overflow and non-fixnum arguments.

**Used by** (2): `gen_tagged_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2867)), `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2972))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_unop`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_raw_fix_arith`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2552–2588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2552-L2588)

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

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2725))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_mul`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2593–2621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2593-L2621)

```rust
fn gen_raw_fix_mul(&mut self, left: CValue, right: CValue) -> CValue
```

Multiplies two raw fixnum payloads. The fast path is used when the 128-bit
product fits in 64 bits and in the fixnum range; otherwise the tagged runtime
`*` computes the result, which is returned untagged.

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2743))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_unop`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2625–2650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2625-L2650)

```rust
fn gen_raw_fix_unop(&mut self, value: CValue, delta: i64, slow: FuncId) -> CValue
```

Adds `delta` to a raw fixnum payload, falling back to the tagged runtime
function `slow` when the result leaves the fixnum range.

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2749))  
**Calls** (5): [`call1`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fix_div`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2656–2706](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2656-L2706)

```rust
fn gen_raw_fix_div(
    &mut self,
    left: CValue,
    right: CValue,
    quotient: bool,
    slow: FuncId,
) -> CValue
```

Divides raw fixnum payloads: `quotient` selects truncating `quot`, otherwise
`mod` with the sign of the divisor. Division by zero and an out-of-range
quotient go to the tagged runtime function `slow`, which raises or computes
the exact result.

**Used by** (1): `gen_raw_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2747](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2747))  
**Calls** (5): [`call2`](clojure-codegen-src-lib_rs), [`fix_in_range`](clojure-codegen-src-lib_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`create_block`](clojure-ir-src-builder_rs), [`switch_to_block`](clojure-ir-src-builder_rs)  

### `FnGen::gen_raw_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2709–2759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2709-L2759)

```rust
fn gen_raw_fixnum_prim(
    &mut self,
    primitive: Prim,
    arguments: &[Ast],
) -> Result<(CValue, usize), Diagnostic>
```

Lowers one proven arithmetic island entirely in raw fixnum form.

**Used by** (2): `raw_fixnum_operand` in [lib.rs](clojure-codegen-src-lib_rs) ([L861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L861)), `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2774))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`gen_raw_fix_arith`](clojure-codegen-src-lib_rs), [`gen_raw_fix_div`](clojure-codegen-src-lib_rs), [`gen_raw_fix_mul`](clojure-codegen-src-lib_rs), [`gen_raw_fix_unop`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_proven_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2766–2812](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2766-L2812)

```rust
fn gen_proven_fixnum_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers an IR-proven fixnum primitive without redundant tag guards.

Overflow, division by zero, and fixnum-range failures still branch to
the original runtime slow path. Only the operand type checks are
removed, because `clojure-ir` proved their tagged representation.

**Used by** (1): `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2193))  
**Calls** (11): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`fix_retag`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_raw_fixnum_prim`](clojure-codegen-src-lib_rs), [`gen_tagged_proven_fixnum_prim`](clojure-codegen-src-lib_rs), [`raw_fixnum_operand`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_tagged_proven_fixnum_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2815–2901](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2815-L2901)

```rust
fn gen_tagged_proven_fixnum_prim(
    &mut self,
    prim: Prim,
    args: &[Ast],
) -> Result<CValue, Diagnostic>
```

Preserves the admitted ADR-0014 tagged lowering when ADR-0015 is off.

**Used by** (1): `gen_proven_fixnum_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2768))  
**Calls** (14): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`FALSEV`](clojure-codegen-src-constants_rs), [`TRUEV`](clojure-codegen-src-constants_rs), [`fix_cmp2`](clojure-codegen-src-lib_rs), [`fix_una`](clojure-codegen-src-lib_rs), [`fold_fix`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_fix_arith`](clojure-codegen-src-lib_rs), [`gen_fix_div`](clojure-codegen-src-lib_rs), [`gen_fix_mul`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_prim`

**method** · `pub(crate)` · in `impl FnGen` · [lines 2912–3107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2912-L3107)

```rust
fn gen_prim(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a call of a known primitive.

Arithmetic and comparisons use inline fixnum fast paths, type tests and
simple accessors are inlined, and every other primitive becomes a call of its
`cljn_*` runtime function with rooted operands.

#### Errors

Returns the diagnostic of the first argument that cannot be lowered.

**Used by** (1): `gen_call` in [lib.rs](clojure-codegen-src-lib_rs) ([L2192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2192))  
**Calls** (34): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`StringOp`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`char_literal`](clojure-codegen-src-constants_rs), [`bin`](clojure-codegen-src-lib_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`call_void`](clojure-codegen-src-lib_rs), [`fix_cmp2`](clojure-codegen-src-lib_rs), [`fix_una`](clojure-codegen-src-lib_rs), [`fold_fix`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gen_assoc`](clojure-codegen-src-lib_rs), [`gen_fix_div`](clojure-codegen-src-lib_rs), [`gen_fix_mul`](clojure-codegen-src-lib_rs), [`gen_list`](clojure-codegen-src-lib_rs), [`gen_map`](clojure-codegen-src-lib_rs), [`gen_nth_fast`](clojure-codegen-src-lib_rs), [`gen_print`](clojure-codegen-src-lib_rs) and 14 more  

### `FnGen::tern`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3112–3119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3112-L3119)

```rust
pub(crate) fn tern(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Calls a ternary primitive with net-zero root-stack effect.

Only heap-capable operands are rooted and subsequently removed.

**Used by** (3): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2982](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2982)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L49)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L23))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call3`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::bin`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3123–3129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3123-L3129)

```rust
pub(crate) fn bin(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a two-argument primitive as a direct call of runtime function `id`,
rooting the operands during the call.

**Used by** (5): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2970)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L38)), `gen_builder_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L97)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L24)), `gen_symbol_prim` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L103))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::una`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3131–3136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3131-L3136)

```rust
pub(crate) fn una(&mut self, id: FuncId, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers a one-argument primitive as a direct call of runtime function `id`.

**Used by** (5): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2974](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2974)), `gen_runtime_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L35)), `gen_builder_call` in [runtime_calls.rs](clojure-codegen-src-runtime_calls_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/runtime_calls.rs#L96)), `gen_string_prim` in [strings.rs](clojure-codegen-src-strings_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/strings.rs#L27)), `gen_symbol_prim` in [symbols.rs](clojure-codegen-src-symbols_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/symbols.rs#L102))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`call1`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_print`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3141–3163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3141-L3163)

```rust
fn gen_print(&mut self, prim: Prim, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers `print`, `println`, `pr` and `prn`: prints each argument with a
separating space, then a newline for the `ln` forms, and returns `nil`.
`pr`/`prn` print readably and first check that `*out*` is open.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2914))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call_void`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_str`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3167–3187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3167-L3187)

```rust
fn gen_str(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers `str`: converts each argument to a string and concatenates them left
to right, keeping arguments and the accumulator rooted. `(str)` is `""`.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2919))  
**Calls** (9): [`Ast`](clojure-analyzer-src-ast_rs), [`NIL`](clojure-codegen-src-constants_rs), [`call1`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`konst`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)  

### `FnGen::gen_list`

**method** · `pub(crate)` · in `impl FnGen` · [lines 3191–3205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L3191-L3205)

```rust
fn gen_list(&mut self, args: &[Ast]) -> Result<CValue, Diagnostic>
```

Lowers `list`: conses the arguments onto the empty list from last to first,
keeping the arguments and the accumulator rooted.

**Used by** (1): `gen_prim` in [lib.rs](clojure-codegen-src-lib_rs) ([L2920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L2920))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`call0`](clojure-codegen-src-lib_rs), [`call2`](clojure-codegen-src-lib_rs), [`gc_popn`](clojure-codegen-src-lib_rs), [`gc_push_val`](clojure-codegen-src-lib_rs), [`spill_arg`](clojure-codegen-src-lib_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs)
