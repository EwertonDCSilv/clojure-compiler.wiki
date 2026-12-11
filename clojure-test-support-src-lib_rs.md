# `src/compiler/clojure-test-support/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs) · **Language:** Rust · **Lines:** 77 · **Functions:** 0 (0 documented)

## Overview

Execution engine and manifest model for the compiler conformance suite.

A conformance case is a directory containing a strict `case.toml` manifest,
source files, and committed expectations. `discover_cases` validates that
schema, while `verify` copies each selected case to an isolated temporary
directory, invokes the native compiler, and compares process output and
filesystem effects with the fixture.

Normal verification is deterministic and has no JVM or network dependency.
`run_oracle` is a separate maintainer operation for checking or refreshing
eligible expectations against the pinned Clojure/JVM implementation.

This crate is split by responsibility: `manifest` (schema, discovery,
filtering), `execution` (process spawning and dispatch), `workspace`
(isolated directories, symlinks, snapshots), `comparison` (structural
source-form equality), `checksum` (fixture-integrity manifest),
`report` (versioned reports), and `oracle` (the optional JVM check).
Submodules share crate-internal helpers freely; only the historical public
surface below is re-exported outside the crate.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L49) | const | `MAX_JOBS` | Maximum number of case workers accepted by `verify`. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L51) | const | `CHECKSUM_FILE` | Name of the fixture-integrity manifest stored at the suite root. |

## Items

### `MAX_JOBS`

**const** · `pub` · [lines 49–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L49)

```rust
pub const MAX_JOBS: usize
```

Maximum number of case workers accepted by `verify`.

### `CHECKSUM_FILE`

**const** · `pub` · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L51)

```rust
pub const CHECKSUM_FILE: &str
```

Name of the fixture-integrity manifest stored at the suite root.
