# `tests/scripts/pre-release-check.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [pre-release-check.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py) · **Language:** Python · **Lines:** 524 · **Functions:** 62 (3 documented)

## Overview

Contracts for the pre-release check: judgment, reference loading and orchestration.

## At a glance

- **Defines:** 10 class, 62 py function
- **Entry points** (public or exported): `suite_row`, `suite_csv`, `http_row`, `http_csv`, `exercism_row`, `exercism_tsv`, `kinds`, `test_equal_measurements_have_no_finding`, `test_case_slower_beyond_tolerance_is_a_regression`, `test_noise_within_tolerance_and_timer_resolution_is_accepted`, `test_zero_tolerance_factor_is_strict`, `test_faster_case_is_reported_as_improvement`, `test_checksum_change_fails_unless_the_source_changed`, `test_missing_failed_and_new_cases`, `test_jvm_drift_is_an_environment_warning_not_a_regression` and 47 more
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (8)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L31) | py function | `suite_row` | One comparison CSV row with the columns the judgment reads. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L38) | py function | `suite_csv` | *undocumented* |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L42) | py function | `http_row` | *undocumented* |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L51) | py function | `http_csv` | *undocumented* |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L60) | py function | `exercism_row` | One compile-all.sh report row with the columns the judgment reads. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L66) | py function | `exercism_tsv` | *undocumented* |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L70) | py function | `kinds` | *undocumented* |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L74) | class | `SuiteJudgment` | *undocumented* |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L75) | py function | `test_equal_measurements_have_no_finding` | *undocumented* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L79) | py function | `test_case_slower_beyond_tolerance_is_a_regression` | *undocumented* |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L86) | py function | `test_noise_within_tolerance_and_timer_resolution_is_accepted` | *undocumented* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L93) | py function | `test_zero_tolerance_factor_is_strict` | *undocumented* |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L99) | py function | `test_faster_case_is_reported_as_improvement` | *undocumented* |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L106) | py function | `test_checksum_change_fails_unless_the_source_changed` | *undocumented* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L114) | py function | `test_missing_failed_and_new_cases` | *undocumented* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L123) | py function | `test_jvm_drift_is_an_environment_warning_not_a_regression` | *undocumented* |
| [130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L130) | class | `HttpJudgment` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L131) | py function | `reference` | *undocumented* |
| [137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L137) | py function | `test_lower_throughput_at_32_connections_is_a_regression` | *undocumented* |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L145) | py function | `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` | *undocumented* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L153) | py function | `test_rounds_with_a_connection_mode_judge_only_keep_alive` | *undocumented* |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L163) | py function | `test_missing_concurrency_is_a_failure` | *undocumented* |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L169) | class | `ExercismJudgment` | *undocumented* |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L170) | py function | `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` | *undocumented* |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L182) | py function | `test_equal_reports_have_no_finding` | *undocumented* |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L186) | py function | `test_missing_and_new_cases` | *undocumented* |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L192) | py function | `test_another_upstream_checkout_is_a_warning_without_case_judgment` | *undocumented* |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L198) | py function | `test_unexpected_schema_is_rejected` | *undocumented* |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L202) | py function | `test_summary_table_counts_and_compares_passes` | *undocumented* |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L210) | py function | `test_blockers_are_counted_per_category` | *undocumented* |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L218) | class | `ConsoleOutput` | *undocumented* |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L219) | py function | `test_every_line_starts_with_a_timestamp` | *undocumented* |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L225) | py function | `test_status_colors_only_when_enabled` | *undocumented* |
| [230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L230) | py function | `test_color_mode_honors_flags_terminal_and_environment` | *undocumented* |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L238) | py function | `test_verdict_style_follows_its_severity` | *undocumented* |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L244) | class | `Verdict` | *undocumented* |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L245) | py function | `finding` | *undocumented* |
| [248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L248) | py function | `test_precedence` | *undocumented* |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L258) | py function | `test_exit_codes_are_distinct` | *undocumented* |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L264) | class | `Environment` | *undocumented* |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L265) | py function | `test_mismatches_list_the_differing_keys_only` | *undocumented* |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L271) | py function | `test_missing_reference_keys_are_ignored` | *undocumented* |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L275) | class | `Aggregation` | *undocumented* |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L276) | py function | `test_median_of_rounds_per_case` | *undocumented* |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L281) | py function | `test_rounds_with_different_cases_are_rejected` | *undocumented* |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L288) | class | `TotalsTables` | *undocumented* |
| [293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L293) | py function | `test_english_rows_are_rewritten` | *undocumented* |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L299) | py function | `test_portuguese_rows_use_decimal_comma` | *undocumented* |
| [304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L304) | py function | `test_page_data_is_parsed_from_the_generated_script` | *undocumented* |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L310) | py function | `artifact_row` | One measured-executable manifest row with every column of the runner. |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L319) | class | `MeasuredExecutables` | The retained ELFs must prove which bytes produced every measured case (#657). |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L322) | py function | `setUp` | *undocumented* |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L331) | py function | `tearDown` | *undocumented* |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L334) | py function | `write` | *undocumented* |
| [339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L339) | py function | `verify` | *undocumented* |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L342) | py function | `test_complete_manifest_summarizes_the_retained_bytes` | *undocumented* |
| [351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L351) | py function | `test_a_measured_case_without_a_row_is_rejected` | *undocumented* |
| [356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L356) | py function | `test_a_missing_or_corrupt_executable_is_rejected` | *undocumented* |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L365) | py function | `test_mismatched_metadata_is_rejected` | *undocumented* |
| [382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L382) | py function | `test_budget_omissions_are_counted_not_rejected` | *undocumented* |
| [388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L388) | class | `Orchestration` | Runs the CLI against a fake `make` and a reference directory, without Git history. |
| [391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L391) | py function | `setUp` | *undocumented* |
| [433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L433) | py function | `tearDown` | *undocumented* |
| [436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L436) | py function | `run_cli` | *undocumented* |
| [450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L450) | py function | `test_a_failing_test_stage_stops_before_measurement` | *undocumented* |
| [458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L458) | py function | `test_stages_run_in_order_and_measure_every_round` | *undocumented* |
| [468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L468) | py function | `test_every_round_retains_its_measured_executables` | *undocumented* |
| [479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L479) | py function | `test_a_round_without_retained_executables_fails` | *undocumented* |
| [487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L487) | py function | `test_exercism_scopes_run_after_release_and_enter_the_report` | *undocumented* |
| [500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L500) | py function | `test_skip_exercism_omits_the_scopes` | *undocumented* |
| [504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L504) | py function | `test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal` | *undocumented* |
| [515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L515) | py function | `test_color_always_paints_the_stage_status` | *undocumented* |

## Items

### `suite_row`

**py function** · `public` · [lines 31–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L31-L35)

```python
def suite_row(name, wall=1.0, cpu=1.0, rss=2000, compile_ms=2400, checksum="42",
jvm_wall=2.0, status="OK"):
```

One comparison CSV row with the columns the judgment reads.

**Exercised by tests** (11): `test_equal_measurements_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L76)), `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L80)), `test_noise_within_tolerance_and_timer_resolution_is_accepted` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L87)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L94)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L100)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L107)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L115)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L124)), `test_median_of_rounds_per_case` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L277)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L282)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L424))  

### `suite_csv`

**py function** · `public` · [lines 38–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L38-L39)

```python
def suite_csv(*rows):
```

*undocumented.*

**Exercised by tests** (11): `test_equal_measurements_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L76)), `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L80)), `test_noise_within_tolerance_and_timer_resolution_is_accepted` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L87)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L94)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L100)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L107)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L115)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L124)), `test_median_of_rounds_per_case` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L277)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L282)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L424))  

### `http_row`

**py function** · `public` · [lines 42–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L42-L48)

```python
def http_row(config, concurrency, round_number, goodput, p99=1.0, cpu=20.0, anon=4.4):
```

*undocumented.*

**Exercised by tests** (5): `reference` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L133)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L139)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L147)), `test_rounds_with_a_connection_mode_judge_only_keep_alive` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L156)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L164))  

### `http_csv`

**py function** · `public` · [lines 51–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L51-L52)

```python
def http_csv(*rows):
```

*undocumented.*

**Exercised by tests** (4): `reference` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L132)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L138)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L146)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L164))  

### `exercism_row`

**py function** · `public` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L60-L63)

```python
def exercism_row(case, status="PASS", category="", error="", upstream="u1"):
```

One compile-all.sh report row with the columns the judgment reads.

**Exercised by tests** (7): `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L172)), `test_equal_reports_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L183)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L187)), `test_another_upstream_checkout_is_a_warning_without_case_judgment` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L193)), `test_summary_table_counts_and_compares_passes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L203)), `test_blockers_are_counted_per_category` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L212)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L418))  

### `exercism_tsv`

**py function** · `public` · [lines 66–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L66-L67)

```python
def exercism_tsv(*rows):
```

*undocumented.*

**Exercised by tests** (7): `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L171)), `test_equal_reports_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L183)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L187)), `test_another_upstream_checkout_is_a_warning_without_case_judgment` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L193)), `test_summary_table_counts_and_compares_passes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L203)), `test_blockers_are_counted_per_category` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L211)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L418))  

### `kinds`

**py function** · `public` · [lines 70–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L70-L71)

```python
def kinds(findings):
```

*undocumented.*

**Exercised by tests** (13): `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L83)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L97)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L103)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L110)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L118)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L126)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L142)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L150)), `test_rounds_with_a_connection_mode_judge_only_keep_alive` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L161)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L165)), `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L176)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L189)) and 1 more  

### `SuiteJudgment`

**class** · `public` · [lines 74–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L74-L127)

```python
class SuiteJudgment(unittest.TestCase):
```

*undocumented.*

### `test_equal_measurements_have_no_finding`

**py function** · `public` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L75-L77)

```python
def test_equal_measurements_have_no_finding(self):
```

*undocumented.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_case_slower_beyond_tolerance_is_a_regression`

**py function** · `public` · [lines 79–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L79-L84)

```python
def test_case_slower_beyond_tolerance_is_a_regression(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_noise_within_tolerance_and_timer_resolution_is_accepted`

**py function** · `public` · [lines 86–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L86-L91)

```python
def test_noise_within_tolerance_and_timer_resolution_is_accepted(self):
```

*undocumented.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_zero_tolerance_factor_is_strict`

**py function** · `public` · [lines 93–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L93-L97)

```python
def test_zero_tolerance_factor_is_strict(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_faster_case_is_reported_as_improvement`

**py function** · `public` · [lines 99–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L99-L104)

```python
def test_faster_case_is_reported_as_improvement(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_checksum_change_fails_unless_the_source_changed`

**py function** · `public` · [lines 106–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L106-L112)

```python
def test_checksum_change_fails_unless_the_source_changed(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_missing_failed_and_new_cases`

**py function** · `public` · [lines 114–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L114-L121)

```python
def test_missing_failed_and_new_cases(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_jvm_drift_is_an_environment_warning_not_a_regression`

**py function** · `public` · [lines 123–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L123-L127)

```python
def test_jvm_drift_is_an_environment_warning_not_a_regression(self):
```

*undocumented.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `HttpJudgment`

**class** · `public` · [lines 130–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L130-L166)

```python
class HttpJudgment(unittest.TestCase):
```

*undocumented.*

### `reference`

**py function** · `public` · [lines 131–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L131-L135)

```python
def reference(self):
```

*undocumented.*

**Calls** (2): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py)  
**Exercised by tests** (1): `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L425))  

### `test_lower_throughput_at_32_connections_is_a_regression`

**py function** · `public` · [lines 137–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L137-L143)

```python
def test_lower_throughput_at_32_connections_is_a_regression(self):
```

*undocumented.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression`

**py function** · `public` · [lines 145–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L145-L151)

```python
def test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression(self):
```

*undocumented.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_rounds_with_a_connection_mode_judge_only_keep_alive`

**py function** · `public` · [lines 153–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L153-L161)

```python
def test_rounds_with_a_connection_mode_judge_only_keep_alive(self):
```

*undocumented.*

**Calls** (2): [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_missing_concurrency_is_a_failure`

**py function** · `public` · [lines 163–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L163-L166)

```python
def test_missing_concurrency_is_a_failure(self):
```

*undocumented.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `ExercismJudgment`

**class** · `public` · [lines 169–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L169-L215)

```python
class ExercismJudgment(unittest.TestCase):
```

*undocumented.*

### `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement`

**py function** · `public` · [lines 170–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L170-L180)

```python
def test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement(self):
```

*undocumented.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_equal_reports_have_no_finding`

**py function** · `public` · [lines 182–184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L182-L184)

```python
def test_equal_reports_have_no_finding(self):
```

*undocumented.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `test_missing_and_new_cases`

**py function** · `public` · [lines 186–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L186-L190)

```python
def test_missing_and_new_cases(self):
```

*undocumented.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_another_upstream_checkout_is_a_warning_without_case_judgment`

**py function** · `public` · [lines 192–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L192-L196)

```python
def test_another_upstream_checkout_is_a_warning_without_case_judgment(self):
```

*undocumented.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_unexpected_schema_is_rejected`

**py function** · `public` · [lines 198–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L198-L200)

```python
def test_unexpected_schema_is_rejected(self):
```

*undocumented.*

**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `test_summary_table_counts_and_compares_passes`

**py function** · `public` · [lines 202–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L202-L208)

```python
def test_summary_table_counts_and_compares_passes(self):
```

*undocumented.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `test_blockers_are_counted_per_category`

**py function** · `public` · [lines 210–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L210-L215)

```python
def test_blockers_are_counted_per_category(self):
```

*undocumented.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `ConsoleOutput`

**class** · `public` · [lines 218–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L218-L241)

```python
class ConsoleOutput(unittest.TestCase):
```

*undocumented.*

### `test_every_line_starts_with_a_timestamp`

**py function** · `public` · [lines 219–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L219-L223)

```python
def test_every_line_starts_with_a_timestamp(self):
```

*undocumented.*

**Calls** (1): [`Console`](scripts-pre-release-check_py)  

### `test_status_colors_only_when_enabled`

**py function** · `public` · [lines 225–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L225-L228)

```python
def test_status_colors_only_when_enabled(self):
```

*undocumented.*

**Calls** (1): [`Console`](scripts-pre-release-check_py)  

### `test_color_mode_honors_flags_terminal_and_environment`

**py function** · `public` · [lines 230–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L230-L236)

```python
def test_color_mode_honors_flags_terminal_and_environment(self):
```

*undocumented.*

### `test_verdict_style_follows_its_severity`

**py function** · `public` · [lines 238–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L238-L241)

```python
def test_verdict_style_follows_its_severity(self):
```

*undocumented.*

### `Verdict`

**class** · `public` · [lines 244–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L244-L261)

```python
class Verdict(unittest.TestCase):
```

*undocumented.*

### `finding`

**py function** · `public` · [lines 245–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L245-L246)

```python
def finding(self, kind):
```

*undocumented.*

**Calls** (1): [`Finding`](scripts-pre-release-check_py)  

### `test_precedence`

**py function** · `public` · [lines 248–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L248-L256)

```python
def test_precedence(self):
```

*undocumented.*

### `test_exit_codes_are_distinct`

**py function** · `public` · [lines 258–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L258-L261)

```python
def test_exit_codes_are_distinct(self):
```

*undocumented.*

### `Environment`

**class** · `public` · [lines 264–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L264-L272)

```python
class Environment(unittest.TestCase):
```

*undocumented.*

### `test_mismatches_list_the_differing_keys_only`

**py function** · `public` · [lines 265–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L265-L269)

```python
def test_mismatches_list_the_differing_keys_only(self):
```

*undocumented.*

### `test_missing_reference_keys_are_ignored`

**py function** · `public` · [lines 271–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L271-L272)

```python
def test_missing_reference_keys_are_ignored(self):
```

*undocumented.*

### `Aggregation`

**class** · `public` · [lines 275–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L275-L285)

```python
class Aggregation(unittest.TestCase):
```

*undocumented.*

### `test_median_of_rounds_per_case`

**py function** · `public` · [lines 276–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L276-L279)

```python
def test_median_of_rounds_per_case(self):
```

*undocumented.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_rounds_with_different_cases_are_rejected`

**py function** · `public` · [lines 281–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L281-L285)

```python
def test_rounds_with_different_cases_are_rejected(self):
```

*undocumented.*

**Calls** (3): [`CheckError`](scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `TotalsTables`

**class** · `public` · [lines 288–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L288-L307)

```python
class TotalsTables(unittest.TestCase):
```

*undocumented.*

### `test_english_rows_are_rewritten`

**py function** · `public` · [lines 293–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L293-L297)

```python
def test_english_rows_are_rewritten(self):
```

*undocumented.*

### `test_portuguese_rows_use_decimal_comma`

**py function** · `public` · [lines 299–302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L299-L302)

```python
def test_portuguese_rows_use_decimal_comma(self):
```

*undocumented.*

### `test_page_data_is_parsed_from_the_generated_script`

**py function** · `public` · [lines 304–307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L304-L307)

```python
def test_page_data_is_parsed_from_the_generated_script(self):
```

*undocumented.*

### `artifact_row`

**py function** · `public` · [lines 310–316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L310-L316)

```python
def artifact_row(benchmark, digest, round_label="round-01", suite="cracking",
retention="retained", compiler="c" * 64):
```

One measured-executable manifest row with every column of the runner.

**Exercised by tests** (5): `test_complete_manifest_summarizes_the_retained_bytes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L343)), `test_a_measured_case_without_a_row_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L352)), `test_a_missing_or_corrupt_executable_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L357)), `test_mismatched_metadata_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L366)), `test_budget_omissions_are_counted_not_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L383))  

### `MeasuredExecutables`

**class** · `public` · [lines 319–385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L319-L385)

```python
class MeasuredExecutables(unittest.TestCase):
```

The retained ELFs must prove which bytes produced every measured case (#657).

### `setUp`

**py function** · `public` · [lines 322–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L322-L329)

```python
def setUp(self):
```

*undocumented.*

### `tearDown`

**py function** · `public` · [lines 331–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L331-L332)

```python
def tearDown(self):
```

*undocumented.*

### `write`

**py function** · `public` · [lines 334–337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L334-L337)

```python
def write(self, *rows, columns=None):
```

*undocumented.*

### `verify`

**py function** · `public` · [lines 339–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L339-L340)

```python
def verify(self):
```

*undocumented.*

### `test_complete_manifest_summarizes_the_retained_bytes`

**py function** · `public` · [lines 342–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L342-L349)

```python
def test_complete_manifest_summarizes_the_retained_bytes(self):
```

*undocumented.*

**Calls** (1): [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_a_measured_case_without_a_row_is_rejected`

**py function** · `public` · [lines 351–354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L351-L354)

```python
def test_a_measured_case_without_a_row_is_rejected(self):
```

*undocumented.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_a_missing_or_corrupt_executable_is_rejected`

**py function** · `public` · [lines 356–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L356-L363)

```python
def test_a_missing_or_corrupt_executable_is_rejected(self):
```

*undocumented.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_mismatched_metadata_is_rejected`

**py function** · `public` · [lines 365–380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L365-L380)

```python
def test_mismatched_metadata_is_rejected(self):
```

*undocumented.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_budget_omissions_are_counted_not_rejected`

**py function** · `public` · [lines 382–385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L382-L385)

```python
def test_budget_omissions_are_counted_not_rejected(self):
```

*undocumented.*

**Calls** (1): [`artifact_row`](tests-scripts-pre-release-check_py)  

### `Orchestration`

**class** · `public` · [lines 388–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L388-L519)

```python
class Orchestration(unittest.TestCase):
```

Runs the CLI against a fake `make` and a reference directory, without Git history.

### `setUp`

**py function** · `public` · [lines 391–431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L391-L431)

```python
def setUp(self):
```

*undocumented.*

**Calls** (5): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`reference`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `tearDown`

**py function** · `public` · [lines 433–434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L433-L434)

```python
def tearDown(self):
```

*undocumented.*

### `run_cli`

**py function** · `public` · [lines 436–448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L436-L448)

```python
def run_cli(self, *args, fail="", artifacts=True):
```

*undocumented.*

### `test_a_failing_test_stage_stops_before_measurement`

**py function** · `public` · [lines 450–456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L450-L456)

```python
def test_a_failing_test_stage_stops_before_measurement(self):
```

*undocumented.*

### `test_stages_run_in_order_and_measure_every_round`

**py function** · `public` · [lines 458–466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L458-L466)

```python
def test_stages_run_in_order_and_measure_every_round(self):
```

*undocumented.*

### `test_every_round_retains_its_measured_executables`

**py function** · `public` · [lines 468–477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L468-L477)

```python
def test_every_round_retains_its_measured_executables(self):
```

*undocumented.*

### `test_a_round_without_retained_executables_fails`

**py function** · `public` · [lines 479–485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L479-L485)

```python
def test_a_round_without_retained_executables_fails(self):
```

*undocumented.*

### `test_exercism_scopes_run_after_release_and_enter_the_report`

**py function** · `public` · [lines 487–498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L487-L498)

```python
def test_exercism_scopes_run_after_release_and_enter_the_report(self):
```

*undocumented.*

### `test_skip_exercism_omits_the_scopes`

**py function** · `public` · [lines 500–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L500-L502)

```python
def test_skip_exercism_omits_the_scopes(self):
```

*undocumented.*

### `test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal`

**py function** · `public` · [lines 504–513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L504-L513)

```python
def test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal(self):
```

*undocumented.*

### `test_color_always_paints_the_stage_status`

**py function** · `public` · [lines 515–519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L515-L519)

```python
def test_color_always_paints_the_stage_status(self):
```

*undocumented.*
