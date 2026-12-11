# `src/compiler/clojure-codegen/src/ir_adapter/facts.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [facts.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs) · **Language:** Rust · **Lines:** 447 · **Functions:** 5 (5 documented)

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
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L17) | type | `MethodId` | A method of a top-level function: the function name and the index of the method (arity) in `Function::methods`. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L22) | struct | `IncomingFacts` | Argument representations observed at the direct call sites of one method during a fixed-point iteration, and whether any direct call was seen. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L39) | fn | `infer_parameter_facts` | Proves which method parameters always receive a tagged fixnum. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L151) | fn | `method_environment` | Builds the slot environment of a method body from its parameter facts: parameter `i` is local slot `i`. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L167) | fn | `direct_method_signatures` | Maps `(function name, argument count)` to the method a direct call with that many arguments selects, for non-dispatching functions and fixed-arity methods. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L191) | fn | `collect_incoming_facts` | Walks `ast` and records, for each direct call or self `recur`, the representation of every argument in `incoming`. |
| [438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L438) | fn | `join_arguments` | Joins the representation of each argument into the matching accumulated parameter fact. |

## Items

### `MethodId`

**type** · `pub(crate)` · [lines 17–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L17)

```rust
pub(crate) type MethodId = (String, usize);
```

A method of a top-level function: the function name and the index of the
method (arity) in `Function::methods`.

**Used by** (4): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L41)), `method_environment` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L152)), `direct_method_signatures` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L167)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L194))  

### `IncomingFacts`

**struct** · `pub(in ::ir_adapter::facts)` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L22-L25)

```rust
struct IncomingFacts
```

Argument representations observed at the direct call sites of one method
during a fixed-point iteration, and whether any direct call was seen.

**Used by** (2): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L86)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L197))  
**Calls** (1): [`Representation`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `arguments` | — |
| `direct_call_seen` | — |

### `infer_parameter_facts`

**fn** · `pub(crate)` · [lines 39–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L39-L147)

```rust
pub(crate) fn infer_parameter_facts(
    program: &Program,
) -> (HashMap<MethodId, Vec<Representation>>, HashSet<MethodId>)
```

Proves which method parameters always receive a tagged fixnum.

A method is eligible when its function has no dispatch, it has no rest
parameter, and the function does not escape. Eligible methods start with every
parameter `FixnumTagged`; others start and stay `UnknownTagged`. Each
iteration joins the representations of the arguments passed at every direct
call and `recur` site, using the current facts as the callers' environments,
until nothing changes. An eligible method that is never called directly falls
back to `UnknownTagged`.

Returns the facts per method and the set of eligible methods that have at
least one direct call. The lattice only descends, so the loop terminates.

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L52))  
**Calls** (9): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`escaped_functions`](clojure-codegen-src-ir_adapter-escape_rs), [`IncomingFacts`](clojure-codegen-src-ir_adapter-facts_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`collect_incoming_facts`](clojure-codegen-src-ir_adapter-facts_rs), [`direct_method_signatures`](clojure-codegen-src-ir_adapter-facts_rs), [`method_environment`](clojure-codegen-src-ir_adapter-facts_rs), [`Representation`](clojure-ir-src-model_rs)  

### `method_environment`

**fn** · `pub(crate)` · [lines 151–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L151-L163)

```rust
pub(crate) fn method_environment(
    facts: &HashMap<MethodId, Vec<Representation>>,
    function: &str,
    method_index: usize,
) -> HashMap<u32, Representation>
```

Builds the slot environment of a method body from its parameter facts:
parameter `i` is local slot `i`. Unknown methods yield an empty environment.

**Used by** (2): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L56)), `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L97))  
**Calls** (2): [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`Representation`](clojure-ir-src-model_rs)  

### `direct_method_signatures`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 167–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L167-L183)

```rust
fn direct_method_signatures(program: &Program) -> HashMap<(String, usize), MethodId>
```

Maps `(function name, argument count)` to the method a direct call with that
many arguments selects, for non-dispatching functions and fixed-arity methods.

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L43))  
**Calls** (3): [`Dispatch`](clojure-analyzer-src-ast_rs), [`Program`](clojure-analyzer-src-ast_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs)  

### `collect_incoming_facts`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 191–434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L191-L434)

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

Walks `ast` and records, for each direct call or self `recur`, the
representation of every argument in `incoming`.

`environment` gives the representation of in-scope locals. `recur` counts as a
call of `current_method` only when `method_recur_allowed` holds, that is, when
it targets the method itself rather than an enclosing `loop`.

**Used by** (1): `infer_parameter_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L98))  
**Calls** (8): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`IncomingFacts`](clojure-codegen-src-ir_adapter-facts_rs), [`MethodId`](clojure-codegen-src-ir_adapter-facts_rs), [`join_arguments`](clojure-codegen-src-ir_adapter-facts_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `join_arguments`

**fn** · `pub(in ::ir_adapter::facts)` · [lines 438–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L438-L446)

```rust
fn join_arguments(
    accumulated: &mut [Representation],
    arguments: &[Ast],
    environment: &HashMap<u32, Representation>,
)
```

Joins the representation of each argument into the matching accumulated
parameter fact.

**Used by** (1): `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L217))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)
