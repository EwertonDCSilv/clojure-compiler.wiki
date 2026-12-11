# `src/compiler/clojure-codegen/src/ir_adapter/facts.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [facts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs) · **Language:** Rust · **Lines:** 419 · **Functions:** 5 (0 documented)

## Overview

Interprocedural fixnum-parameter fact collection: a fixed-point walk over
every direct call and `recur` site that proves, for each eligible method
(non-multimethod, non-lambda, non-variadic, never taken as a value), which
parameter slots are always called with a `FixnumTagged` argument. `escape`
supplies the set of functions this analysis must treat conservatively;
`specialization::infer_representation` supplies the per-expression
representation judgments the fixed point converges on.

## At a glance

- **Defines:** 5 fn, 1 struct, 1 type
- **Used by:** [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) (2)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (7), [model.rs](clojure-ir-src-model_rs) (5), [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) (3), [escape.rs](clojure-codegen-src-ir_adapter-escape_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L15) | type | `MethodId` | *undocumented* |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L18) | struct | `IncomingFacts` | *undocumented* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L23) | fn | `infer_parameter_facts` | *undocumented* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L133) | fn | `method_environment` | *undocumented* |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L147) | fn | `direct_method_signatures` | *undocumented* |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L165) | fn | `collect_incoming_facts` | *undocumented* |
| [410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L410) | fn | `join_arguments` | *undocumented* |

## Items

### `MethodId`

**type** · `pub(crate)` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L15)

```rust
pub(crate) type MethodId = (String, usize);
```

*undocumented.*

**Used by** (4): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L25)), `method_environment` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L134)), `direct_method_signatures` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L147)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L168))  

### `IncomingFacts`

**struct** · `pub(in ::ir_adapter::facts)` · [lines 18–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L18-L21)

```rust
struct IncomingFacts
```

*undocumented.*

**Used by** (2): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L70)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L171))  
**Calls** (1): [`Representation`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `arguments` | — |
| `direct_call_seen` | — |

### `infer_parameter_facts`

**fn** · `pub(crate)` · [lines 23–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L23-L131)

```rust
pub(crate) fn infer_parameter_facts(
    program: &Program,
) -> (HashMap<MethodId, Vec<Representation>>, HashSet<MethodId>)
```

*undocumented.*

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L52))  
**Calls** (9): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`escaped_functions`](clojure-codegen-src-ir_adapter-escape_rs), [`IncomingFacts`](clojure-codegen-src-ir_adapter-facts_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`collect_incoming_facts`](clojure-codegen-src-ir_adapter-facts_rs), [`direct_method_signatures`](clojure-codegen-src-ir_adapter-facts_rs), [`method_environment`](clojure-codegen-src-ir_adapter-facts_rs), [`Representation`](clojure-ir-src-model_rs)  

### `method_environment`

**fn** · `pub(crate)` · [lines 133–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L133-L145)

```rust
pub(crate) fn method_environment(
    facts: &HashMap<MethodId, Vec<Representation>>,
    function: &str,
    method_index: usize,
) -> HashMap<u32, Representation>
```

*undocumented.*

**Used by** (2): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L56)), `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L81))  
**Calls** (2): [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`Representation`](clojure-ir-src-model_rs)  

### `direct_method_signatures`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 147–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L147-L163)

```rust
fn direct_method_signatures(program: &Program) -> HashMap<(String, usize), MethodId>
```

*undocumented.*

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L27))  
**Calls** (3): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs)  

### `collect_incoming_facts`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 165–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L165-L408)

```rust
fn collect_incoming_facts(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
    current_method: Option<&MethodId>,
    method_recur_allowed: bool,
    signatures: &HashMap<(String, usize), MethodId>,
    incoming: &mut HashMap<MethodId, IncomingFacts>,
)
```

*undocumented.*

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L82))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`IncomingFacts`](clojure-codegen-src-ir_adapter-facts_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`join_arguments`](clojure-codegen-src-ir_adapter-facts_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `join_arguments`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 410–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L410-L418)

```rust
fn join_arguments(
    accumulated: &mut [Representation],
    arguments: &[Ast],
    environment: &HashMap<u32, Representation>,
)
```

*undocumented.*

**Used by** (1): `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L191))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)
