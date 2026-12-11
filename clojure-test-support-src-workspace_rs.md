# `src/compiler/clojure-test-support/src/workspace.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [workspace.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs) · **Language:** Rust · **Lines:** 168 · **Functions:** 7 (0 documented)

## Overview

Isolated per-case work directories, symlink fixtures, and filesystem snapshots.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L9) | enum | `SnapshotEntry` | *undocumented* |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L15) | fn | `prepare_work_directory` | *undocumented* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L31) | fn | `copy_directory_contents` | *undocumented* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L69) | fn | `create_fixture_symlink` | *undocumented* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L78) | fn | `create_symlink` | *undocumented* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L91) | fn | `compare_work_directory` | *undocumented* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L127) | fn | `snapshot_directory` | *undocumented* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L133) | fn | `collect_snapshot` | *undocumented* |

## Items

### `SnapshotEntry`

**enum** · `pub(crate)` · [lines 9–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L9-L13)

```rust
pub(crate) enum SnapshotEntry
```

*undocumented.*

| Member | Description |
| --- | --- |
| `Directory` | — |
| `File` | — |
| `Symlink` | — |

### `prepare_work_directory`

**fn** · `pub(crate)` · [lines 15–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L15-L29)

```rust
pub(crate) fn prepare_work_directory(case: &Case, destination: &Path) -> Result<(), String>
```

*undocumented.*

### `copy_directory_contents`

**fn** · `pub(crate)` · [lines 31–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L31-L67)

```rust
pub(crate) fn copy_directory_contents(source: &Path, destination: &Path) -> Result<(), String>
```

*undocumented.*

### `create_fixture_symlink`

**fn** · `pub(crate)` · [lines 69–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L69-L75)

```rust
pub(crate) fn create_fixture_symlink(root: &Path, fixture: &SymlinkFixture) -> Result<(), String>
```

*undocumented.*

### `create_symlink`

**fn** · `pub(crate)` · [lines 78–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L78-L81)

```rust
pub(crate) fn create_symlink(target: &Path, link: &Path) -> Result<(), String>
```

*undocumented.*

### `compare_work_directory`

**fn** · `pub(crate)` · [lines 91–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L91-L125)

```rust
pub(crate) fn compare_work_directory(case: &Case, actual_root: &Path) -> Result<(), String>
```

*undocumented.*

### `snapshot_directory`

**fn** · `pub(crate)` · [lines 127–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L127-L131)

```rust
pub(crate) fn snapshot_directory(root: &Path) -> Result<BTreeMap<PathBuf, SnapshotEntry>, String>
```

*undocumented.*

### `collect_snapshot`

**fn** · `pub(crate)` · [lines 133–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L133-L167)

```rust
pub(crate) fn collect_snapshot(
    root: &Path,
    directory: &Path,
    snapshot: &mut BTreeMap<PathBuf, SnapshotEntry>,
) -> Result<(), String>
```

*undocumented.*
