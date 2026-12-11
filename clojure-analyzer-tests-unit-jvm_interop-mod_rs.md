# `src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/jvm_interop](clojure-analyzer-tests-unit-jvm_interop) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs) · **Language:** Rust · **Lines:** 60 · **Functions:** 1 (0 documented)

## Overview

Unit tests for jvm_interop.rs (#459).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L6) | fn | `span` | *undocumented* |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L11) | test | `java_name_defaults_unqualified_classes_to_java_lang` | *test; its name states the checked behavior* |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L20) | test | `bridge_call_carries_opcode_subject_and_payload_vector` | *test; its name states the checked behavior* |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L34) | test | `guarded_call_evaluates_receiver_and_arguments_once` | *test; its name states the checked behavior* |

## Items

### `span`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L6-L8)

```rust
fn span() -> Span
```

*undocumented.*

### `java_name_defaults_unqualified_classes_to_java_lang`

**test** · `private` · [lines 11–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L11-L17)

```rust
fn java_name_defaults_unqualified_classes_to_java_lang()
```

*test; its name states the checked behavior.*

### `bridge_call_carries_opcode_subject_and_payload_vector`

**test** · `private` · [lines 20–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L20-L31)

```rust
fn bridge_call_carries_opcode_subject_and_payload_vector()
```

*test; its name states the checked behavior.*

### `guarded_call_evaluates_receiver_and_arguments_once`

**test** · `private` · [lines 34–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L34-L60)

```rust
fn guarded_call_evaluates_receiver_and_arguments_once()
```

*test; its name states the checked behavior.*
