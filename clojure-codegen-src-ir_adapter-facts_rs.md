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

### `IncomingFacts`

**struct** · `pub(in ::ir_adapter::facts)` · [lines 18–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L18-L21)

```rust
struct IncomingFacts
```

*undocumented.*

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

### `direct_method_signatures`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 147–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L147-L163)

```rust
fn direct_method_signatures(program: &Program) -> HashMap<(String, usize), MethodId>
```

*undocumented.*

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
