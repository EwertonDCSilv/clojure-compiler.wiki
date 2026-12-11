# `src/compiler/clojure-ir/src/verify.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [verify.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs) · **Language:** Rust · **Lines:** 361 · **Functions:** 9 (1 documented)

## Overview

Structural, dominance, representation, and GC-root verification.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L9) | struct | `VerifyOptions` | Controls stage-specific verification requirements. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L16) | struct | `VerifyError` | Stable verifier failure returned as a compiler diagnostic by callers. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L21) | method | `VerifyError::new` | *undocumented* |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L29) | trait impl method | `VerifyError::fmt` | *trait implementation; see the trait's documentation* |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L37) | fn | `verify_function` | Verifies one function without panicking on malformed user-produced IR. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L129) | fn | `require_representation` | *undocumented* |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L147) | fn | `reachable_blocks` | *undocumented* |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L165) | fn | `predecessors` | *undocumented* |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L187) | fn | `dominators` | *undocumented* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L231) | fn | `verify_use` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L267) | fn | `verify_edges` | *undocumented* |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L319) | fn | `verify_roots` | *undocumented* |

## Items

### `VerifyOptions`

**struct** · `pub` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L9-L12)

```rust
pub struct VerifyOptions
```

Controls stage-specific verification requirements.

| Member | Description |
| --- | --- |
| `require_root_plan` | Require a complete root plan for every safepoint. |

### `VerifyError`

**struct** · `pub` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L16-L18)

```rust
pub struct VerifyError
```

Stable verifier failure returned as a compiler diagnostic by callers.

| Member | Description |
| --- | --- |
| `message` | — |

### `VerifyError::new`

**method** · `pub(in ::verify)` · in `impl VerifyError` · [lines 21–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L21-L25)

```rust
fn new(message: impl Into<String>) -> Self
```

*undocumented.*

### `VerifyError::fmt`

**trait impl method** · `private` · in `impl Display for VerifyError` · [lines 29–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L29-L31)

```rust
fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `verify_function`

**fn** · `pub` · [lines 37–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L37-L127)

```rust
pub fn verify_function(function: &Function, options: VerifyOptions) -> Result<(), VerifyError>
```

Verifies one function without panicking on malformed user-produced IR.

### `require_representation`

**fn** · `pub(in ::verify)` · [lines 129–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L129-L145)

```rust
fn require_representation(
    function: &Function,
    value: ValueId,
    expected: Representation,
) -> Result<(), VerifyError>
```

*undocumented.*

### `reachable_blocks`

**fn** · `pub(in ::verify)` · [lines 147–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L147-L163)

```rust
fn reachable_blocks(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeSet<BlockId>, VerifyError>
```

*undocumented.*

### `predecessors`

**fn** · `pub(in ::verify)` · [lines 165–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L165-L185)

```rust
fn predecessors(
    function: &Function,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<BTreeMap<BlockId, BTreeSet<BlockId>>, VerifyError>
```

*undocumented.*

### `dominators`

**fn** · `pub(in ::verify)` · [lines 187–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L187-L229)

```rust
fn dominators(
    entry: BlockId,
    reachable: &BTreeSet<BlockId>,
    predecessors: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> BTreeMap<BlockId, BTreeSet<BlockId>>
```

*undocumented.*

### `verify_use`

**fn** · `pub(in ::verify)` · [lines 231–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L231-L265)

```rust
fn verify_use(
    value: ValueId,
    use_block: BlockId,
    use_index: Option<usize>,
    definitions: &BTreeMap<ValueId, (BlockId, Option<usize>)>,
    dominators: &BTreeMap<BlockId, BTreeSet<BlockId>>,
) -> Result<(), VerifyError>
```

*undocumented.*

### `verify_edges`

**fn** · `pub(in ::verify)` · [lines 267–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L267-L317)

```rust
fn verify_edges(
    function: &Function,
    source: BlockId,
    terminator: &Terminator,
    blocks: &BTreeMap<BlockId, &crate::Block>,
) -> Result<(), VerifyError>
```

*undocumented.*

### `verify_roots`

**fn** · `pub(in ::verify)` · [lines 319–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/verify.rs#L319-L360)

```rust
fn verify_roots(function: &Function) -> Result<(), VerifyError>
```

*undocumented.*
