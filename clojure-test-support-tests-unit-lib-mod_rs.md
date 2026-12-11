# `src/compiler/clojure-test-support/tests/unit/lib/mod.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/tests/unit/lib](clojure-test-support-tests-unit-lib) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs) · **Language:** Rust · **Lines:** 825 · **Functions:** 6 (0 documented)

## Overview

Unit tests for lib.rs.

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

### `manifest_with_id`

**fn** · `private` · [lines 17–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L17-L31)

```rust
fn manifest_with_id(id: &str, status: &str, target: &str) -> String
```

*undocumented.*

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

### `executable`

**fn** · `private` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L54-L60)

```rust
fn executable(path: &Path, source: &str)
```

*undocumented.*

### `parses_filters_and_rejects_invalid_values`

**test** · `private` · [lines 63–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L63-L69)

```rust
fn parses_filters_and_rejects_invalid_values()
```

*test; its name states the checked behavior.*

### `discovers_and_sorts_valid_cases`

**test** · `private` · [lines 72–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L72-L85)

```rust
fn discovers_and_sorts_valid_cases()
```

*test; its name states the checked behavior.*

### `rejects_duplicate_ids_and_missing_required_files`

**test** · `private` · [lines 88–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L88-L98)

```rust
fn rejects_duplicate_ids_and_missing_required_files()
```

*test; its name states the checked behavior.*

### `rejects_unknown_toml_fields_and_wrong_level_directories`

**test** · `private` · [lines 101–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L101-L119)

```rust
fn rejects_unknown_toml_fields_and_wrong_level_directories()
```

*test; its name states the checked behavior.*

### `validates_process_contract_schema_and_rejects_unsafe_paths`

**test** · `private` · [lines 122–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L122-L160)

```rust
fn validates_process_contract_schema_and_rejects_unsafe_paths()
```

*test; its name states the checked behavior.*

### `compares_binary_stream_expectations`

**test** · `private` · [lines 163–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L163-L191)

```rust
fn compares_binary_stream_expectations()
```

*test; its name states the checked behavior.*

### `filters_by_level_area_status_and_namespace`

**test** · `private` · [lines 194–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L194-L226)

```rust
fn filters_by_level_area_status_and_namespace()
```

*test; its name states the checked behavior.*

### `tracked_levels_d_and_e_are_not_pending_only`

**test** · `private` · [lines 229–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L229-L259)

```rust
fn tracked_levels_d_and_e_are_not_pending_only()
```

*test; its name states the checked behavior.*

### `tracked_pedestal_target_has_an_http_project_contract`

**test** · `private` · [lines 262–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L262-L287)

```rust
fn tracked_pedestal_target_has_an_http_project_contract()
```

*test; its name states the checked behavior.*

### `tracked_io_gate_has_three_scenarios_per_native_api`

**test** · `private` · [lines 290–341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L290-L341)

```rust
fn tracked_io_gate_has_three_scenarios_per_native_api()
```

*test; its name states the checked behavior.*

### `normalizes_newline_styles`

**test** · `private` · [lines 344–346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L344-L346)

```rust
fn normalizes_newline_styles()
```

*test; its name states the checked behavior.*

### `compares_maps_and_sets_structurally`

**test** · `private` · [lines 349–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L349-L352)

```rust
fn compares_maps_and_sets_structurally()
```

*test; its name states the checked behavior.*

### `identifies_diagnostic_and_timeout_categories`

**test** · `private` · [lines 355–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L355-L363)

```rust
fn identifies_diagnostic_and_timeout_categories()
```

*test; its name states the checked behavior.*

### `detects_checksum_changes`

**test** · `private` · [lines 366–378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L366-L378)

```rust
fn detects_checksum_changes()
```

*test; its name states the checked behavior.*

### `rejects_invalid_checksum_syntax`

**test** · `private` · [lines 381–386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L381-L386)

```rust
fn rejects_invalid_checksum_syntax()
```

*test; its name states the checked behavior.*

### `process_timeout_is_enforced`

**test** · `private` · [lines 389–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L389-L402)

```rust
fn process_timeout_is_enforced()
```

*test; its name states the checked behavior.*

### `build_run_applies_stdin_args_env_exit_and_filesystem_contract`

**test** · `private` · [lines 406–457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L406-L457)

```rust
fn build_run_applies_stdin_args_env_exit_and_filesystem_contract()
```

*test; its name states the checked behavior.*

### `symlink_setup_and_expected_snapshot_are_declarative`

**test** · `private` · [lines 461–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L461-L825)

```rust
fn symlink_setup_and_expected_snapshot_are_declarative()
```

*test; its name states the checked behavior.*

### `status_transitions_are_counted`

**test** · `private` · [lines 483–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L483-L499)

```rust
fn status_transitions_are_counted()
```

*test; its name states the checked behavior.*

### `verify_executes_all_targets_and_writes_reports`

**test** · `private` · [lines 503–603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L503-L603)

```rust
fn verify_executes_all_targets_and_writes_reports()
```

*test; its name states the checked behavior.*

### `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets`

**test** · `private` · [lines 607–653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L607-L653)

```rust
fn verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets()
```

*test; its name states the checked behavior.*

### `xfail_that_passes_fails_the_suite`

**test** · `private` · [lines 657–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L657-L684)

```rust
fn xfail_that_passes_fails_the_suite()
```

*test; its name states the checked behavior.*

### `manual_oracle_checks_version_and_can_bless`

**test** · `private` · [lines 688–739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L688-L739)

```rust
fn manual_oracle_checks_version_and_can_bless()
```

*test; its name states the checked behavior.*

### `report`

**fn** · `private` · [lines 741–752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L741-L752)

```rust
fn report(status: CaseStatus, result: ResultKind) -> CaseReport
```

*undocumented.*

### `source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths`

**test** · `private` · [lines 755–778](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L755-L778)

```rust
fn source_roots_resolve_below_the_suite_parent_and_reject_unsafe_paths()
```

*test; its name states the checked behavior.*

### `build_run_passes_each_source_root_to_the_compiler`

**test** · `private` · [lines 782–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L782-L825)

```rust
fn build_run_passes_each_source_root_to_the_compiler()
```

*test; its name states the checked behavior.*
