# `src/compiler/clojure-test-support/src/workspace.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [workspace.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs) · **Language:** Rust · **Lines:** 168 · **Functions:** 7 (0 documented)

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

**Used by** (3): `compare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L108)), `snapshot_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L127)), `collect_snapshot` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L136))  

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

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L388)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L108))  
**Calls** (3): [`Case`](clojure-test-support-src-manifest_rs), [`copy_directory_contents`](clojure-test-support-src-workspace_rs), [`create_fixture_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (3): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L133)), `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L246)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L478))  

### `copy_directory_contents`

**fn** · `pub(crate)` · [lines 31–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L31-L67)

```rust
pub(crate) fn copy_directory_contents(source: &Path, destination: &Path) -> Result<(), String>
```

*undocumented.*

**Used by** (1): `prepare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L23))  
**Calls** (1): [`create_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (2): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L144)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L165))  

### `create_fixture_symlink`

**fn** · `pub(crate)` · [lines 69–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L69-L75)

```rust
pub(crate) fn create_fixture_symlink(root: &Path, fixture: &SymlinkFixture) -> Result<(), String>
```

*undocumented.*

**Used by** (1): `prepare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L26))  
**Calls** (3): [`SymlinkFixture`](clojure-test-support-src-manifest_rs), [`safe_join`](clojure-test-support-src-manifest_rs), [`create_symlink`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L253))  

### `create_symlink`

**fn** · `pub(crate)` · [lines 78–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L78-L81)

```rust
pub(crate) fn create_symlink(target: &Path, link: &Path) -> Result<(), String>
```

*undocumented.*

**Used by** (3): `copy_directory_contents` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L45)), `create_fixture_symlink` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L74)), `(top level)` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L84))  
**Exercised by tests** (1): `workspace_preserves_files_when_directory_or_symlink_creation_fails` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L256))  

### `compare_work_directory`

**fn** · `pub(crate)` · [lines 91–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L91-L125)

```rust
pub(crate) fn compare_work_directory(case: &Case, actual_root: &Path) -> Result<(), String>
```

*undocumented.*

**Used by** (2): `execute_build_run` in [execution.rs](clojure-test-support-src-execution_rs) ([L453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L453)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L167))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Case`](clojure-test-support-src-manifest_rs), [`SnapshotEntry`](clojure-test-support-src-workspace_rs), [`snapshot_directory`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (3): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L137)), `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L158)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L479))  

### `snapshot_directory`

**fn** · `pub(crate)` · [lines 127–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L127-L131)

```rust
pub(crate) fn snapshot_directory(root: &Path) -> Result<BTreeMap<PathBuf, SnapshotEntry>, String>
```

*undocumented.*

**Used by** (1): `compare_work_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L99))  
**Calls** (2): [`SnapshotEntry`](clojure-test-support-src-workspace_rs), [`collect_snapshot`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_rejects_file_destinations_and_missing_snapshot_roots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L140))  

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

**Used by** (1): `snapshot_directory` in [workspace.rs](clojure-test-support-src-workspace_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/workspace.rs#L129))  
**Calls** (1): [`SnapshotEntry`](clojure-test-support-src-workspace_rs)  
**Exercised by tests** (1): `workspace_reports_nested_copy_failures_and_escaped_snapshots` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L174))
