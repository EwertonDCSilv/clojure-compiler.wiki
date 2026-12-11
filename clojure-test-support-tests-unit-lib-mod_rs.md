# `src/compiler/clojure-test-support/tests/unit/lib/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/lib](clojure-test-support-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 832 · **Functions:** 6 (6 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 6 fn, 25 test
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (38), [execution.rs](clojure-test-support-src-execution_rs) (12), [checksum.rs](clojure-test-support-src-checksum_rs) (9), [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (7), [lib.rs](clojure-span-src-lib_rs) (3), [oracle.rs](clojure-test-support-src-oracle_rs) (3), [report.rs](clojure-test-support-src-report_rs) (2), [workspace.rs](clojure-test-support-src-workspace_rs) (2), [comparison.rs](clojure-test-support-src-comparison_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L9) | fn | `write` | Writes `text` to `path`, creating its parents. |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L15) | fn | `manifest` | A level-A manifest with a fixed identifier. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L20) | fn | `manifest_with_id` | A minimal level-A manifest with the given identifier, status and target. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L38) | fn | `create_case` | Creates case `name` under level-a-syntax/literals, with its manifest, input and optional expected file. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L60) | fn | `executable` | Writes `source` to `path` as an executable script, used as a fake compiler. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L69) | test | `parses_filters_and_rejects_invalid_values` | *test; its name states the checked behavior* |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L78) | test | `discovers_and_sorts_valid_cases` | *test; its name states the checked behavior* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L94) | test | `rejects_duplicate_ids_and_missing_required_files` | *test; its name states the checked behavior* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L107) | test | `rejects_unknown_toml_fields_and_wrong_level_directories` | *test; its name states the checked behavior* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L128) | test | `validates_process_contract_schema_and_rejects_unsafe_paths` | *test; its name states the checked behavior* |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L169) | test | `compares_binary_stream_expectations` | *test; its name states the checked behavior* |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L200) | test | `filters_by_level_area_status_and_namespace` | *test; its name states the checked behavior* |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L235) | test | `tracked_levels_d_and_e_are_not_pending_only` | *test; its name states the checked behavior* |
| [268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L268) | test | `tracked_pedestal_target_has_an_http_project_contract` | *test; its name states the checked behavior* |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L296) | test | `tracked_io_gate_has_three_scenarios_per_native_api` | *test; its name states the checked behavior* |
| [350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L350) | test | `normalizes_newline_styles` | *test; its name states the checked behavior* |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L355) | test | `compares_maps_and_sets_structurally` | *test; its name states the checked behavior* |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L361) | test | `identifies_diagnostic_and_timeout_categories` | *test; its name states the checked behavior* |
| [372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L372) | test | `detects_checksum_changes` | *test; its name states the checked behavior* |
| [387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L387) | test | `rejects_invalid_checksum_syntax` | *test; its name states the checked behavior* |
| [395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L395) | test | `process_timeout_is_enforced` | *test; its name states the checked behavior* |
| [412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L412) | test | `build_run_applies_stdin_args_env_exit_and_filesystem_contract` | *test; its name states the checked behavior* |
| [467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L467) | test | `symlink_setup_and_expected_snapshot_are_declarative` | *test; its name states the checked behavior* |
| [489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L489) | test | `status_transitions_are_counted` | *test; its name states the checked behavior* |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L509) | test | `verify_executes_all_targets_and_writes_reports` | *test; its name states the checked behavior* |
| [613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L613) | test | `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` | *test; its name states the checked behavior* |
| [663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L663) | test | `xfail_that_passes_fails_the_suite` | *test; its name states the checked behavior* |
| [694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L694) | test | `manual_oracle_checks_version_and_can_bless` | *test; its name states the checked behavior* |
| [748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L748) | fn | `report` | A case report with the given status and result. |
| [762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L762) | test | `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths` | *test; its name states the checked behavior* |
| [789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L789) | test | `build_run_passes_each_source_root_to_the_compiler` | *test; its name states the checked behavior* |

## Items

### `write`

**fn** · `private` · [lines 9–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L9-L12)

```rust
fn write(path: &Path, text: &str)
```

Writes `text` to `path`, creating its parents.

### `manifest`

**fn** · `private` · [lines 15–17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L15-L17)

```rust
fn manifest(status: &str, target: &str) -> String
```

A level-A manifest with a fixed identifier.

**Calls** (1): [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  
**Exercised by tests** (4): `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L84)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L98)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L112)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L375))  

### `manifest_with_id`

**fn** · `private` · [lines 20–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L20-L34)

```rust
fn manifest_with_id(id: &str, status: &str, target: &str) -> String
```

A minimal level-A manifest with the given identifier, status and target.

**Exercised by tests** (8): `manifest` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L16)), `create_case` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L50)), `validates_process_contract_schema_and_rejects_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L133)), `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L174)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L418)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L472)), `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L771)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L797](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L797))  

### `create_case`

**fn** · `private` · [lines 38–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L38-L56)

```rust
fn create_case(
    root: &Path,
    name: &str,
    status: &str,
    target: &str,
    input: &str,
    expected_name: Option<&str>,
    expected: &str,
)
```

Creates case `name` under level-a-syntax/literals, with its manifest, input
and optional expected file.

**Calls** (1): [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  
**Exercised by tests** (4): `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L512)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L616)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L666)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L697))  

### `executable`

**fn** · `private` · [lines 60–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L60-L66)

```rust
fn executable(path: &Path, source: &str)
```

Writes `source` to `path` as an executable script, used as a fake compiler.

**Exercised by tests** (6): `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L439)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L557)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L629)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L677)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L710)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L807))  

### `parses_filters_and_rejects_invalid_values`

**test** · `private` · [lines 69–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L69-L75)

```rust
fn parses_filters_and_rejects_invalid_values()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`parse_level`](clojure-test-support-src-manifest_rs), [`parse_status`](clojure-test-support-src-manifest_rs)  

### `discovers_and_sorts_valid_cases`

**test** · `private` · [lines 78–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L78-L91)

```rust
fn discovers_and_sorts_valid_cases()
```

*test; its name states the checked behavior.*

**Calls** (4): [`len`](clojure-span-src-lib_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_duplicate_ids_and_missing_required_files`

**test** · `private` · [lines 94–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L94-L104)

```rust
fn rejects_duplicate_ids_and_missing_required_files()
```

*test; its name states the checked behavior.*

**Calls** (3): [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_unknown_toml_fields_and_wrong_level_directories`

**test** · `private` · [lines 107–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L107-L125)

```rust
fn rejects_unknown_toml_fields_and_wrong_level_directories()
```

*test; its name states the checked behavior.*

**Calls** (3): [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `validates_process_contract_schema_and_rejects_unsafe_paths`

**test** · `private` · [lines 128–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L128-L166)

```rust
fn validates_process_contract_schema_and_rejects_unsafe_paths()
```

*test; its name states the checked behavior.*

**Calls** (2): [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `compares_binary_stream_expectations`

**test** · `private` · [lines 169–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L169-L197)

```rust
fn compares_binary_stream_expectations()
```

*test; its name states the checked behavior.*

**Calls** (3): [`compare_stream`](clojure-test-support-src-execution_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `filters_by_level_area_status_and_namespace`

**test** · `private` · [lines 200–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L200-L232)

```rust
fn filters_by_level_area_status_and_namespace()
```

*test; its name states the checked behavior.*

**Calls** (9): [`Case`](clojure-test-support-src-manifest_rs), [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs)  

### `tracked_levels_d_and_e_are_not_pending_only`

**test** · `private` · [lines 235–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L235-L265)

```rust
fn tracked_levels_d_and_e_are_not_pending_only()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `tracked_pedestal_target_has_an_http_project_contract`

**test** · `private` · [lines 268–293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L268-L293)

```rust
fn tracked_pedestal_target_has_an_http_project_contract()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `tracked_io_gate_has_three_scenarios_per_native_api`

**test** · `private` · [lines 296–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L296-L347)

```rust
fn tracked_io_gate_has_three_scenarios_per_native_api()
```

*test; its name states the checked behavior.*

**Calls** (4): [`len`](clojure-span-src-lib_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `normalizes_newline_styles`

**test** · `private` · [lines 350–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L350-L352)

```rust
fn normalizes_newline_styles()
```

*test; its name states the checked behavior.*

**Calls** (1): [`normalize_newlines`](clojure-test-support-src-execution_rs)  

### `compares_maps_and_sets_structurally`

**test** · `private` · [lines 355–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L355-L358)

```rust
fn compares_maps_and_sets_structurally()
```

*test; its name states the checked behavior.*

**Calls** (1): [`structurally_equal`](clojure-test-support-src-comparison_rs)  

### `identifies_diagnostic_and_timeout_categories`

**test** · `private` · [lines 361–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L361-L369)

```rust
fn identifies_diagnostic_and_timeout_categories()
```

*test; its name states the checked behavior.*

**Calls** (1): [`error_category`](clojure-test-support-src-execution_rs)  

### `detects_checksum_changes`

**test** · `private` · [lines 372–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L372-L384)

```rust
fn detects_checksum_changes()
```

*test; its name states the checked behavior.*

**Calls** (4): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify_checksums`](clojure-test-support-src-checksum_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_invalid_checksum_syntax`

**test** · `private` · [lines 387–392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L387-L392)

```rust
fn rejects_invalid_checksum_syntax()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_checksums`](clojure-test-support-src-checksum_rs)  

### `process_timeout_is_enforced`

**test** · `private` · [lines 395–408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L395-L408)

```rust
fn process_timeout_is_enforced()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_process`](clojure-test-support-src-execution_rs)  

### `build_run_applies_stdin_args_env_exit_and_filesystem_contract`

**test** · `private` · [lines 412–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L412-L463)

```rust
fn build_run_applies_stdin_args_env_exit_and_filesystem_contract()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `symlink_setup_and_expected_snapshot_are_declarative`

**test** · `private` · [lines 467–832](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L467-L832)

```rust
fn symlink_setup_and_expected_snapshot_are_declarative()
```

*test; its name states the checked behavior.*

**Calls** (4): [`discover_cases`](clojure-test-support-src-manifest_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `status_transitions_are_counted`

**test** · `private` · [lines 489–505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L489-L505)

```rust
fn status_transitions_are_counted()
```

*test; its name states the checked behavior.*

**Calls** (3): [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`summarize`](clojure-test-support-src-report_rs)  

### `verify_executes_all_targets_and_writes_reports`

**test** · `private` · [lines 509–609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L509-L609)

```rust
fn verify_executes_all_targets_and_writes_reports()
```

*test; its name states the checked behavior.*

**Calls** (10): [`len`](clojure-span-src-lib_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`list_cases`](clojure-test-support-src-manifest_rs), [`human_summary`](clojure-test-support-src-report_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets`

**test** · `private` · [lines 613–659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L613-L659)

```rust
fn verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `xfail_that_passes_fails_the_suite`

**test** · `private` · [lines 663–690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L663-L690)

```rust
fn xfail_that_passes_fails_the_suite()
```

*test; its name states the checked behavior.*

**Calls** (6): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `manual_oracle_checks_version_and_can_bless`

**test** · `private` · [lines 694–745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L694-L745)

```rust
fn manual_oracle_checks_version_and_can_bless()
```

*test; its name states the checked behavior.*

**Calls** (8): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs), [`run_oracle`](clojure-test-support-src-oracle_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `report`

**fn** · `private` · [lines 748–759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L748-L759)

```rust
fn report(status: CaseStatus, result: ResultKind) -> CaseReport
```

A case report with the given status and result.

**Calls** (3): [`CaseReport`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  

### `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths`

**test** · `private` · [lines 762–785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L762-L785)

```rust
fn source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths()
```

*test; its name states the checked behavior.*

**Calls** (2): [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `build_run_passes_each_source_root_to_the_compiler`

**test** · `private` · [lines 789–832](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L789-L832)

```rust
fn build_run_passes_each_source_root_to_the_compiler()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)
