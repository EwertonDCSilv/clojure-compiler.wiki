# `src/compiler/clojure-test-support/src/manifest.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [manifest.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs) · **Language:** Rust · **Lines:** 527 · **Functions:** 12 (6 documented)

## Overview

Manifest schema, path safety, and case discovery.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L11) | enum | `Level` | Progressive conformance tier assigned to a case. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L25) | method | `Level::directory` | *undocumented* |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L39) | enum | `CaseStatus` | Lifecycle state of a conformance case. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L51) | enum | `CaseClass` | Source or intent of a conformance expectation. |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L65) | enum | `Target` | Compiler operation exercised by a case. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L79) | enum | `Oracle` | Relationship between a committed expectation and Clojure/JVM. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L91) | struct | `SymlinkFixture` | A symbolic link to create or require relative to a case sandbox. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L101) | struct | `RunConfig` | Process and filesystem settings for an executable case. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L134) | struct | `CaseManifest` | Validated contents of a fixture's `case.toml`. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L167) | struct | `Case` | A discovered manifest together with its fixture directory. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L178) | struct | `Filters` | Optional selectors applied after fixture discovery and validation. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L191) | method | `Filters::matches` | Returns whether `case` satisfies every configured selector. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L219) | fn | `parse_level` | Parses a conformance level accepted by the command-line interface. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L237) | fn | `parse_status` | Parses a manifest lifecycle status. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L258) | fn | `discover_cases` | Recursively discovers and validates every `case.toml` below `root`. |
| [298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L298) | fn | `collect_manifests` | *undocumented* |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L312) | fn | `load_case` | *undocumented* |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L337) | fn | `resolve_source_roots` | Resolves `run.source_roots` against the parent of the conformance `root`. |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L357) | fn | `validate_manifest` | *undocumented* |
| [489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L489) | fn | `validate_relative_path` | *undocumented* |
| [506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L506) | fn | `safe_join` | *undocumented* |
| [519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519) | fn | `list_cases` | Discovers the complete suite and returns cases selected by `filters`. |

## Items

### `Level`

**enum** · `pub` · [lines 11–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L11-L22)

```rust
pub enum Level
```

Progressive conformance tier assigned to a case.

| Member | Description |
| --- | --- |
| `A` | Reader and surface-syntax behavior. |
| `B` | Core language semantics. |
| `C` | Compiled standard-library behavior. |
| `D` | Pure third-party library behavior. |
| `E` | Ecosystem and application-level behavior. |

### `Level::directory`

**method** · `pub(crate)` · in `impl Level` · [lines 25–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L25-L33)

```rust
pub(crate) fn directory(self) -> &'static str
```

*undocumented.*

### `CaseStatus`

**enum** · `pub` · [lines 39–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L39-L46)

```rust
pub enum CaseStatus
```

Lifecycle state of a conformance case.

| Member | Description |
| --- | --- |
| `Active` | Required behavior that must pass. |
| `Xfail` | Known failure that must continue to fail until explicitly promoted. |
| `Pending` | Declared coverage that is not executed yet. |

### `CaseClass`

**enum** · `pub` · [lines 51–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L51-L60)

```rust
pub enum CaseClass
```

Source or intent of a conformance expectation.

| Member | Description |
| --- | --- |
| `Spec` | Behavior required by the language specification or project contract. |
| `Official` | Behavior copied from an official Clojure test or example. |
| `ExpectedDiff` | Intentional difference from Clojure/JVM. |
| `Unsupported` | Capability outside the native compiler's supported surface. |

### `Target`

**enum** · `pub` · [lines 65–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L65-L74)

```rust
pub enum Target
```

Compiler operation exercised by a case.

| Member | Description |
| --- | --- |
| `Reader` | Parse forms and compare their structural representation. |
| `BuildRun` | Build a native executable, run it, and compare its effects. |
| `BuildError` | Build a source file and compare the expected diagnostic failure. |
| `Project` | Build and run a multi-file project fixture. |

### `Oracle`

**enum** · `pub` · [lines 79–86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L79-L86)

```rust
pub enum Oracle
```

Relationship between a committed expectation and Clojure/JVM.

| Member | Description |
| --- | --- |
| `Equal` | The JVM result must equal the committed expectation. |
| `ExpectedDiff` | A documented JVM/native difference is expected. |
| `NotApplicable` | The case cannot be meaningfully evaluated by the JVM oracle. |

### `SymlinkFixture`

**struct** · `pub` · [lines 91–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L91-L96)

```rust
pub struct SymlinkFixture
```

A symbolic link to create or require relative to a case sandbox.

| Member | Description |
| --- | --- |
| `path` | Relative link path. |
| `target` | Link target as stored in the symbolic link. |

### `RunConfig`

**struct** · `pub` · [lines 101–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L101-L129)

```rust
pub struct RunConfig
```

Process and filesystem settings for an executable case.

| Member | Description |
| --- | --- |
| `args` | Command-line arguments passed after the generated executable path. |
| `env` | Additional environment variables for the generated executable. |
| `stdin` | Optional UTF-8 data written to standard input. |
| `expected_exit` | Expected process exit code. |
| `platforms` | Optional platform allowlist using the suite's platform identifiers. |
| `setup_symlinks` | Symbolic links created before the executable runs. |
| `expected_symlinks` | Symbolic links that must exist after the executable exits. |
| `source_roots` | Extra source roots for namespaces outside the case directory, such as the pinned Pedestal corpus, relative to the directory that contains the conformance root (`tests/`). |

### `CaseManifest`

**struct** · `pub` · [lines 134–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L134-L163)

```rust
pub struct CaseManifest
```

Validated contents of a fixture's `case.toml`.

| Member | Description |
| --- | --- |
| `id` | Globally unique, stable case identifier. |
| `level` | Progressive conformance tier. |
| `area` | Slash-separated feature area used for filtering and reporting. |
| `status` | Lifecycle state controlling pass/fail interpretation. |
| `class` | Provenance or compatibility class. |
| `target` | Compiler operation exercised by the fixture. |
| `oracle` | Required relationship with the optional JVM oracle. |
| `timeout_ms` | Per-process timeout in milliseconds. |
| `gc_stress` | Whether generated programs run with the runtime's GC stress mode enabled. |
| `reason` | Human-readable rationale, required for non-active cases. |
| `tracking` | Issue, specification, or source reference that tracks the case. |
| `namespace` | Optional project namespace used by namespace filters. |
| `run` | Execution settings; defaults are used by non-executable cases. |

### `Case`

**struct** · `pub` · [lines 167–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L167-L174)

```rust
pub struct Case
```

A discovered manifest together with its fixture directory.

| Member | Description |
| --- | --- |
| `manifest` | Parsed and validated manifest. |
| `directory` | Absolute or caller-relative directory containing the fixture. |
| `source_roots` | Resolved `run.source_roots` directories, in manifest order. |

### `Filters`

**struct** · `pub` · [lines 178–187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L178-L187)

```rust
pub struct Filters
```

Optional selectors applied after fixture discovery and validation.

| Member | Description |
| --- | --- |
| `level` | Exact level to retain. |
| `area` | Substring that must occur in the case area. |
| `status` | Exact lifecycle status to retain. |
| `namespace` | Substring that must occur in the optional namespace. |

### `Filters::matches`

**method** · `pub` · in `impl Filters` · [lines 191–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L191-L210)

```rust
pub fn matches(&self, case: &Case) -> bool
```

Returns whether `case` satisfies every configured selector.

### `parse_level`

**fn** · `pub` · [lines 219–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L219-L230)

```rust
pub fn parse_level(value: &str) -> Result<Level, String>
```

Parses a conformance level accepted by the command-line interface.

#### Errors

Returns a message when `value` is not one of `A` through `E`,
case-insensitively.

### `parse_status`

**fn** · `pub` · [lines 237–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L237-L246)

```rust
pub fn parse_status(value: &str) -> Result<CaseStatus, String>
```

Parses a manifest lifecycle status.

#### Errors

Returns a message unless `value` is `active`, `xfail`, or `pending`.

### `discover_cases`

**fn** · `pub` · [lines 258–296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L258-L296)

```rust
pub fn discover_cases(root: &Path) -> Result<Vec<Case>, String>
```

Recursively discovers and validates every `case.toml` below `root`.

Discovery order is deterministic. The function rejects an empty suite,
duplicate identifiers, unknown TOML fields, invalid paths, inconsistent
target files, and manifests stored under the wrong level directory.

#### Errors

Returns all manifest-validation errors joined by newlines, or an I/O error
if the suite cannot be traversed.

### `collect_manifests`

**fn** · `pub(crate)` · [lines 298–310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L298-L310)

```rust
pub(crate) fn collect_manifests(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

*undocumented.*

### `load_case`

**fn** · `pub(crate)` · [lines 312–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L312-L329)

```rust
pub(crate) fn load_case(root: &Path, manifest_path: &Path) -> Result<Case, String>
```

*undocumented.*

### `resolve_source_roots`

**fn** · `pub(crate)` · [lines 337–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L337-L355)

```rust
pub(crate) fn resolve_source_roots(root: &Path, roots: &[String]) -> Result<Vec<PathBuf>, String>
```

Resolves `run.source_roots` against the parent of the conformance `root`.

#### Errors

Returns a message for a path that is not made of relative normal components,
a root without a parent directory, or a path that is not an existing directory.

### `validate_manifest`

**fn** · `pub(crate)` · [lines 357–487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L357-L487)

```rust
pub(crate) fn validate_manifest(
    root: &Path,
    directory: &Path,
    manifest: &CaseManifest,
) -> Result<(), String>
```

*undocumented.*

### `validate_relative_path`

**fn** · `pub(crate)` · [lines 489–504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L489-L504)

```rust
pub(crate) fn validate_relative_path(value: &str) -> Result<(), String>
```

*undocumented.*

### `safe_join`

**fn** · `pub(crate)` · [lines 506–509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L506-L509)

```rust
pub(crate) fn safe_join(base: &Path, relative: &str) -> Result<PathBuf, String>
```

*undocumented.*

### `list_cases`

**fn** · `pub` · [lines 519–526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/manifest.rs#L519-L526)

```rust
pub fn list_cases(root: &Path, filters: &Filters) -> Result<Vec<Case>, String>
```

Discovers the complete suite and returns cases selected by `filters`.

Validation always covers the complete suite, including filtered-out cases.

#### Errors

Propagates discovery and manifest-validation failures from
`discover_cases`.
