# `src/compiler/clojure-test-support/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/lib](clojure-test-support-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 825 · **Functions:** 6 (0 documented)

## Overview

Unit tests for lib.rs.

## At a glance

- **Defines:** 6 fn, 25 test
- **Depends on:** [manifest.rs](clojure-test-support-src-manifest_rs) (38), [execution.rs](clojure-test-support-src-execution_rs) (12), [checksum.rs](clojure-test-support-src-checksum_rs) (9), [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (7), [lib.rs](clojure-span-src-lib_rs) (3), [oracle.rs](clojure-test-support-src-oracle_rs) (3), [report.rs](clojure-test-support-src-report_rs) (2), [workspace.rs](clojure-test-support-src-workspace_rs) (2), [comparison.rs](clojure-test-support-src-comparison_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L8) | fn | `write` | *undocumented* |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L13) | fn | `manifest` | *undocumented* |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L17) | fn | `manifest_with_id` | *undocumented* |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L33) | fn | `create_case` | *undocumented* |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L54) | fn | `executable` | *undocumented* |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L63) | test | `parses_filters_and_rejects_invalid_values` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L72) | test | `discovers_and_sorts_valid_cases` | *test; its name states the checked behavior* |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L88) | test | `rejects_duplicate_ids_and_missing_required_files` | *test; its name states the checked behavior* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L101) | test | `rejects_unknown_toml_fields_and_wrong_level_directories` | *test; its name states the checked behavior* |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L122) | test | `validates_process_contract_schema_and_rejects_unsafe_paths` | *test; its name states the checked behavior* |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L163) | test | `compares_binary_stream_expectations` | *test; its name states the checked behavior* |
| [194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L194) | test | `filters_by_level_area_status_and_namespace` | *test; its name states the checked behavior* |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L229) | test | `tracked_levels_d_and_e_are_not_pending_only` | *test; its name states the checked behavior* |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L262) | test | `tracked_pedestal_target_has_an_http_project_contract` | *test; its name states the checked behavior* |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L290) | test | `tracked_io_gate_has_three_scenarios_per_native_api` | *test; its name states the checked behavior* |
| [344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L344) | test | `normalizes_newline_styles` | *test; its name states the checked behavior* |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L349) | test | `compares_maps_and_sets_structurally` | *test; its name states the checked behavior* |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L355) | test | `identifies_diagnostic_and_timeout_categories` | *test; its name states the checked behavior* |
| [366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L366) | test | `detects_checksum_changes` | *test; its name states the checked behavior* |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L381) | test | `rejects_invalid_checksum_syntax` | *test; its name states the checked behavior* |
| [389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L389) | test | `process_timeout_is_enforced` | *test; its name states the checked behavior* |
| [406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L406) | test | `build_run_applies_stdin_args_env_exit_and_filesystem_contract` | *test; its name states the checked behavior* |
| [461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L461) | test | `symlink_setup_and_expected_snapshot_are_declarative` | *test; its name states the checked behavior* |
| [483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L483) | test | `status_transitions_are_counted` | *test; its name states the checked behavior* |
| [503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L503) | test | `verify_executes_all_targets_and_writes_reports` | *test; its name states the checked behavior* |
| [607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L607) | test | `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` | *test; its name states the checked behavior* |
| [657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L657) | test | `xfail_that_passes_fails_the_suite` | *test; its name states the checked behavior* |
| [688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L688) | test | `manual_oracle_checks_version_and_can_bless` | *test; its name states the checked behavior* |
| [741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741) | fn | `report` | *undocumented* |
| [755](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L755) | test | `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths` | *test; its name states the checked behavior* |
| [782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L782) | test | `build_run_passes_each_source_root_to_the_compiler` | *test; its name states the checked behavior* |

## Items

### `write`

**fn** · `private` · [lines 8–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L8-L11)

```rust
fn write(path: &Path, text: &str)
```

*undocumented.*

### `manifest`

**fn** · `private` · [lines 13–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L13-L15)

```rust
fn manifest(status: &str, target: &str) -> String
```

*undocumented.*

**Calls** (1): [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  
**Exercised by tests** (4): `discovers_and_sorts_valid_cases` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L78)), `rejects_duplicate_ids_and_missing_required_files` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L92)), `rejects_unknown_toml_fields_and_wrong_level_directories` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L106)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L369))  

### `manifest_with_id`

**fn** · `private` · [lines 17–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L17-L31)

```rust
fn manifest_with_id(id: &str, status: &str, target: &str) -> String
```

*undocumented.*

**Exercised by tests** (8): `manifest` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L14)), `create_case` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L45)), `validates_process_contract_schema_and_rejects_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L127)), `compares_binary_stream_expectations` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L168)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L412)), `symlink_setup_and_expected_snapshot_are_declarative` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L466)), `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L764](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L764)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L790](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L790))  

### `create_case`

**fn** · `private` · [lines 33–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L33-L51)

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

*undocumented.*

**Calls** (1): [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  
**Exercised by tests** (4): `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L506)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L610)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L660)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L691))  

### `executable`

**fn** · `private` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L54-L60)

```rust
fn executable(path: &Path, source: &str)
```

*undocumented.*

**Exercised by tests** (6): `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L433)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L551)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L623)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L671)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L704)), `build_run_passes_each_source_root_to_the_compiler` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L800))  

### `parses_filters_and_rejects_invalid_values`

**test** · `private` · [lines 63–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L63-L69)

```rust
fn parses_filters_and_rejects_invalid_values()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`parse_level`](clojure-test-support-src-manifest_rs), [`parse_status`](clojure-test-support-src-manifest_rs)  

### `discovers_and_sorts_valid_cases`

**test** · `private` · [lines 72–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L72-L85)

```rust
fn discovers_and_sorts_valid_cases()
```

*test; its name states the checked behavior.*

**Calls** (4): [`len`](clojure-span-src-lib_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_duplicate_ids_and_missing_required_files`

**test** · `private` · [lines 88–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L88-L98)

```rust
fn rejects_duplicate_ids_and_missing_required_files()
```

*test; its name states the checked behavior.*

**Calls** (3): [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_unknown_toml_fields_and_wrong_level_directories`

**test** · `private` · [lines 101–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L101-L119)

```rust
fn rejects_unknown_toml_fields_and_wrong_level_directories()
```

*test; its name states the checked behavior.*

**Calls** (3): [`reader`](clojure-test-support-examples-generate_suite_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `validates_process_contract_schema_and_rejects_unsafe_paths`

**test** · `private` · [lines 122–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L122-L160)

```rust
fn validates_process_contract_schema_and_rejects_unsafe_paths()
```

*test; its name states the checked behavior.*

**Calls** (2): [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `compares_binary_stream_expectations`

**test** · `private` · [lines 163–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L163-L191)

```rust
fn compares_binary_stream_expectations()
```

*test; its name states the checked behavior.*

**Calls** (3): [`compare_stream`](clojure-test-support-src-execution_rs), [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `filters_by_level_area_status_and_namespace`

**test** · `private` · [lines 194–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L194-L226)

```rust
fn filters_by_level_area_status_and_namespace()
```

*test; its name states the checked behavior.*

**Calls** (9): [`Case`](clojure-test-support-src-manifest_rs), [`CaseClass`](clojure-test-support-src-manifest_rs), [`CaseManifest`](clojure-test-support-src-manifest_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`RunConfig`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`matches`](clojure-test-support-src-manifest_rs)  

### `tracked_levels_d_and_e_are_not_pending_only`

**test** · `private` · [lines 229–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L229-L259)

```rust
fn tracked_levels_d_and_e_are_not_pending_only()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `tracked_pedestal_target_has_an_http_project_contract`

**test** · `private` · [lines 262–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L262-L287)

```rust
fn tracked_pedestal_target_has_an_http_project_contract()
```

*test; its name states the checked behavior.*

**Calls** (3): [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Target`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `tracked_io_gate_has_three_scenarios_per_native_api`

**test** · `private` · [lines 290–341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L290-L341)

```rust
fn tracked_io_gate_has_three_scenarios_per_native_api()
```

*test; its name states the checked behavior.*

**Calls** (4): [`len`](clojure-span-src-lib_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Oracle`](clojure-test-support-src-manifest_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `normalizes_newline_styles`

**test** · `private` · [lines 344–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L344-L346)

```rust
fn normalizes_newline_styles()
```

*test; its name states the checked behavior.*

**Calls** (1): [`normalize_newlines`](clojure-test-support-src-execution_rs)  

### `compares_maps_and_sets_structurally`

**test** · `private` · [lines 349–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L349-L352)

```rust
fn compares_maps_and_sets_structurally()
```

*test; its name states the checked behavior.*

**Calls** (1): [`structurally_equal`](clojure-test-support-src-comparison_rs)  

### `identifies_diagnostic_and_timeout_categories`

**test** · `private` · [lines 355–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L355-L363)

```rust
fn identifies_diagnostic_and_timeout_categories()
```

*test; its name states the checked behavior.*

**Calls** (1): [`error_category`](clojure-test-support-src-execution_rs)  

### `detects_checksum_changes`

**test** · `private` · [lines 366–378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L366-L378)

```rust
fn detects_checksum_changes()
```

*test; its name states the checked behavior.*

**Calls** (4): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify_checksums`](clojure-test-support-src-checksum_rs), [`manifest`](clojure-test-support-tests-unit-lib-mod_rs)  

### `rejects_invalid_checksum_syntax`

**test** · `private` · [lines 381–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L381-L386)

```rust
fn rejects_invalid_checksum_syntax()
```

*test; its name states the checked behavior.*

**Calls** (1): [`parse_checksums`](clojure-test-support-src-checksum_rs)  

### `process_timeout_is_enforced`

**test** · `private` · [lines 389–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L389-L402)

```rust
fn process_timeout_is_enforced()
```

*test; its name states the checked behavior.*

**Calls** (1): [`run_process`](clojure-test-support-src-execution_rs)  

### `build_run_applies_stdin_args_env_exit_and_filesystem_contract`

**test** · `private` · [lines 406–457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L406-L457)

```rust
fn build_run_applies_stdin_args_env_exit_and_filesystem_contract()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `symlink_setup_and_expected_snapshot_are_declarative`

**test** · `private` · [lines 461–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L461-L825)

```rust
fn symlink_setup_and_expected_snapshot_are_declarative()
```

*test; its name states the checked behavior.*

**Calls** (4): [`discover_cases`](clojure-test-support-src-manifest_rs), [`compare_work_directory`](clojure-test-support-src-workspace_rs), [`prepare_work_directory`](clojure-test-support-src-workspace_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `status_transitions_are_counted`

**test** · `private` · [lines 483–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L483-L499)

```rust
fn status_transitions_are_counted()
```

*test; its name states the checked behavior.*

**Calls** (3): [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`summarize`](clojure-test-support-src-report_rs)  

### `verify_executes_all_targets_and_writes_reports`

**test** · `private` · [lines 503–603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L503-L603)

```rust
fn verify_executes_all_targets_and_writes_reports()
```

*test; its name states the checked behavior.*

**Calls** (10): [`len`](clojure-span-src-lib_rs), [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`list_cases`](clojure-test-support-src-manifest_rs), [`human_summary`](clojure-test-support-src-report_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets`

**test** · `private` · [lines 607–653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L607-L653)

```rust
fn verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `xfail_that_passes_fails_the_suite`

**test** · `private` · [lines 657–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L657-L684)

```rust
fn xfail_that_passes_fails_the_suite()
```

*test; its name states the checked behavior.*

**Calls** (6): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `manual_oracle_checks_version_and_can_bless`

**test** · `private` · [lines 688–739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L688-L739)

```rust
fn manual_oracle_checks_version_and_can_bless()
```

*test; its name states the checked behavior.*

**Calls** (8): [`reader`](clojure-test-support-examples-generate_suite_rs), [`update_checksums`](clojure-test-support-src-checksum_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`OracleMode`](clojure-test-support-src-oracle_rs), [`OracleOptions`](clojure-test-support-src-oracle_rs), [`run_oracle`](clojure-test-support-src-oracle_rs), [`create_case`](clojure-test-support-tests-unit-lib-mod_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs)  

### `report`

**fn** · `private` · [lines 741–752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741-L752)

```rust
fn report(status: CaseStatus, result: ResultKind) -> CaseReport
```

*undocumented.*

**Calls** (3): [`CaseReport`](clojure-test-support-src-execution_rs), [`ResultKind`](clojure-test-support-src-execution_rs), [`CaseStatus`](clojure-test-support-src-manifest_rs)  

### `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths`

**test** · `private` · [lines 755–778](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L755-L778)

```rust
fn source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths()
```

*test; its name states the checked behavior.*

**Calls** (2): [`discover_cases`](clojure-test-support-src-manifest_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)  

### `build_run_passes_each_source_root_to_the_compiler`

**test** · `private` · [lines 782–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L782-L825)

```rust
fn build_run_passes_each_source_root_to_the_compiler()
```

*test; its name states the checked behavior.*

**Calls** (5): [`update_checksums`](clojure-test-support-src-checksum_rs), [`verify`](clojure-test-support-src-execution_rs), [`Filters`](clojure-test-support-src-manifest_rs), [`executable`](clojure-test-support-tests-unit-lib-mod_rs), [`manifest_with_id`](clojure-test-support-tests-unit-lib-mod_rs)
