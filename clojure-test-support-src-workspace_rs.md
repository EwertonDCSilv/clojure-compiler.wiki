# `src/compiler/clojure-test-support/src/workspace.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [workspace.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs) · **Language:** Rust · **Lines:** 215 · **Functions:** 7 (7 documented)

## Overview

Isolated per-case work directories, symlink fixtures, and filesystem snapshots.

## At a glance

- **Defines:** 1 enum, 7 fn
- **Used by:** [execution.rs](clojure-test-support-src-execution_rs) (2), [oracle.rs](clojure-test-support-src-oracle_rs) (2)
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (4), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (10), [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L10) | enum | `SnapshotEntry` | One path of a work directory snapshot. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L25) | fn | `prepare_work_directory` | Creates the program's work directory from `work.before` and the manifest's symlink fixtures. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L47) | fn | `copy_directory_contents` | Copies the directories, files and symlinks below `source` into `destination`. |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L90) | fn | `create_fixture_symlink` | Creates a manifest symlink inside `root`, with its parent directories. |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L104) | fn | `create_symlink` | Creates the symbolic link `link` pointing to `target`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L128) | fn | `compare_work_directory` | Compares the final work directory with `work.after` plus the expected symlinks; passes when the case declares neither. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L169) | fn | `snapshot_directory` | Snapshot of every entry below `root`, keyed by relative path. |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L180) | fn | `collect_snapshot` | Adds the entries below `directory` to `snapshot`, keyed relative to `root`. |

## Items

### `SnapshotEntry`

**enum** · `pub(crate)` · [lines 10–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L10-L17)

```rust
pub(crate) enum SnapshotEntry
```

One path of a work directory snapshot.

**Used by** (3): `compare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L145)), `snapshot_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L169)), `collect_snapshot` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L183))  

| Member | Description |
| --- | --- |
| `Directory` | A directory. |
| `File` | A regular file and its bytes. |
| `Symlink` | A symbolic link and its target. |

### `prepare_work_directory`

**fn** · `pub(crate)` · [lines 25–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L25-L39)

```rust
pub(crate) fn prepare_work_directory(case: &Case, destination: &Path) -> Result<(), String>
```

Creates the program's work directory from `work.before` and the manifest's
symlink fixtures.

#### Errors

Returns a message when a fixture is invalid or cannot be copied.

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L412)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L108))  
**Calls** (3): [`Case`](clojure-test-support-src-manifest_rs), [`copy_directory_contents`](clojure-test-support-src-workspace_rs), [`create_fixture_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (3): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L133)), `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L246)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L484](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L484))  

### `copy_directory_contents`

**fn** · `pub(crate)` · [lines 47–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L47-L83)

```rust
pub(crate) fn copy_directory_contents(source: &Path, destination: &Path) -> Result<(), String>
```

Copies the directories, files and symlinks below `source` into `destination`.

#### Errors

Returns a message for an unreadable entry, an unsupported file type or a
failed copy.

**Used by** (1): `prepare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L33))  
**Calls** (1): [`create_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (2): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L144)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L165))  

### `create_fixture_symlink`

**fn** · `pub(crate)` · [lines 90–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L90-L96)

```rust
pub(crate) fn create_fixture_symlink(root: &Path, fixture: &SymlinkFixture) -> Result<(), String>
```

Creates a manifest symlink inside `root`, with its parent directories.

#### Errors

Returns a message for an unsafe path or a failed creation.

**Used by** (1): `prepare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L36))  
**Calls** (3): [`SymlinkFixture`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`create_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L253))  

### `create_symlink`

**fn** · `pub(crate)` · [lines 104–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L104-L107)

```rust
pub(crate) fn create_symlink(target: &Path, link: &Path) -> Result<(), String>
```

Creates the symbolic link `link` pointing to `target`.

#### Errors

Returns a message naming `link` on failure.

**Used by** (3): `copy_directory_contents` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L61)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L95)), `(top level)` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L115))  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L256))  

### `compare_work_directory`

**fn** · `pub(crate)` · [lines 128–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L128-L162)

```rust
pub(crate) fn compare_work_directory(case: &Case, actual_root: &Path) -> Result<(), String>
```

Compares the final work directory with `work.after` plus the expected
symlinks; passes when the case declares neither.

#### Errors

Returns a message listing the differing paths or contents.

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L477)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L167))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`SnapshotEntry`](clojure-test-support-src-workspace_rs), [`snapshot_directory`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (3): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L137)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L158)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L485))  

### `snapshot_directory`

**fn** · `pub(crate)` · [lines 169–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L169-L173)

```rust
pub(crate) fn snapshot_directory(root: &Path) -> Result<BTreeMap<PathBuf, SnapshotEntry>, String>
```

Snapshot of every entry below `root`, keyed by relative path.

#### Errors

Returns a message for an unreadable entry.

**Used by** (1): `compare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L136))  
**Calls** (2): [`SnapshotEntry`](clojure-test-support-src-workspace_rs), [`collect_snapshot`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L140))  

### `collect_snapshot`

**fn** · `pub(crate)` · [lines 180–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L180-L214)

```rust
pub(crate) fn collect_snapshot(
    root: &Path,
    directory: &Path,
    snapshot: &mut BTreeMap<PathBuf, SnapshotEntry>,
) -> Result<(), String>
```

Adds the entries below `directory` to `snapshot`, keyed relative to `root`.

#### Errors

Returns a message for an unreadable entry or an unsupported file type.

**Used by** (1): `snapshot_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/workspace.rs#L171))  
**Calls** (1): [`SnapshotEntry`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L174))
