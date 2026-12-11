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

## At a glance

- **Defines:** 2 const
- **Used by:** [checksum.rs](clojure-test-support-src-checksum_rs) (4), [execution.rs](clojure-test-support-src-execution_rs) (2), [main.rs](clojure-test-support-src-main_rs) (2)
- **Exercised by tests in:** [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (1)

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

**Used by** (4): `(top level)` in [execution.rs](clojure-test-support-src-execution_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L8)), `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L136)), `(top level)` in [main.rs](clojure-test-support-src-main_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L12)), `parse_common` in [main.rs](clojure-test-support-src-main_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/main.rs#L188))  
**Exercised by tests** (1): `verification_rejects_invalid_worker_counts_and_missing_compilers` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L275))  

### `CHECKSUM_FILE`

**const** · `pub` · [lines 51–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/lib.rs#L51)

```rust
pub const CHECKSUM_FILE: &str
```

Name of the fixture-integrity manifest stored at the suite root.

**Used by** (4): `(top level)` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L4](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L4)), `update_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L70)), `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L84)), `parse_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L123))
