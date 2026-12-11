# `tests/scripts/pre-release-check.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [pre-release-check.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py) · **Language:** Python · **Lines:** 534 · **Functions:** 13 (13 documented)

## Overview

Contracts for the pre-release check: judgment, reference loading and orchestration.

## At a glance

- **Defines:** 13 py function, 59 test
- **Entry points** (public or exported): `suite_row`, `suite_csv`, `http_row`, `http_csv`, `exercism_row`, `exercism_tsv`, `kinds`, `reference`, `finding`, `artifact_row`, `write`, `verify`, `run_cli`
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (8)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L31) | py function | `suite_row` | One comparison CSV row with the columns the judgment reads. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L38) | py function | `suite_csv` | Suite comparison CSV text with `rows`. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L43) | py function | `http_row` | One HTTP rounds CSV row with the given measurements. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L53) | py function | `http_csv` | HTTP rounds CSV text with `rows`. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L63) | py function | `exercism_row` | One compile-all.sh report row with the columns the judgment reads. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L69) | py function | `exercism_tsv` | Exercism report TSV text with `rows`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L74) | py function | `kinds` | Sorted (kind, case, metric) triples of `findings`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L79) | test | `SuiteJudgment` | *test; its name states the checked behavior* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L80) | test | `test_equal_measurements_have_no_finding` | *test; its name states the checked behavior* |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L84) | test | `test_case_slower_beyond_tolerance_is_a_regression` | *test; its name states the checked behavior* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L91) | test | `test_noise_within_tolerance_and_timer_resolution_is_accepted` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L98) | test | `test_zero_tolerance_factor_is_strict` | *test; its name states the checked behavior* |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L104) | test | `test_faster_case_is_reported_as_improvement` | *test; its name states the checked behavior* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L111) | test | `test_checksum_change_fails_unless_the_source_changed` | *test; its name states the checked behavior* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L119) | test | `test_missing_failed_and_new_cases` | *test; its name states the checked behavior* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L128) | test | `test_jvm_drift_is_an_environment_warning_not_a_regression` | *test; its name states the checked behavior* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L135) | test | `HttpJudgment` | *test; its name states the checked behavior* |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L136) | py function | `reference` | The production HTTP rounds used as the reference. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L143) | test | `test_lower_throughput_at_32_connections_is_a_regression` | *test; its name states the checked behavior* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L151) | test | `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` | *test; its name states the checked behavior* |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L159) | test | `test_rounds_with_a_connection_mode_judge_only_keep_alive` | *test; its name states the checked behavior* |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L169) | test | `test_missing_concurrency_is_a_failure` | *test; its name states the checked behavior* |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L175) | test | `ExercismJudgment` | *test; its name states the checked behavior* |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L176) | test | `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` | *test; its name states the checked behavior* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L188) | test | `test_equal_reports_have_no_finding` | *test; its name states the checked behavior* |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L192) | test | `test_missing_and_new_cases` | *test; its name states the checked behavior* |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L198) | test | `test_another_upstream_checkout_is_a_warning_without_case_judgment` | *test; its name states the checked behavior* |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L204) | test | `test_unexpected_schema_is_rejected` | *test; its name states the checked behavior* |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L208) | test | `test_summary_table_counts_and_compares_passes` | *test; its name states the checked behavior* |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L216) | test | `test_blockers_are_counted_per_category` | *test; its name states the checked behavior* |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L224) | test | `ConsoleOutput` | *test; its name states the checked behavior* |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L225) | test | `test_every_line_starts_with_a_timestamp` | *test; its name states the checked behavior* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L231) | test | `test_status_colors_only_when_enabled` | *test; its name states the checked behavior* |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L236) | test | `test_color_mode_honors_flags_terminal_and_environment` | *test; its name states the checked behavior* |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L244) | test | `test_verdict_style_follows_its_severity` | *test; its name states the checked behavior* |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L250) | test | `Verdict` | *test; its name states the checked behavior* |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L251) | py function | `finding` | A finding of `kind`. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L255) | test | `test_precedence` | *test; its name states the checked behavior* |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L265) | test | `test_exit_codes_are_distinct` | *test; its name states the checked behavior* |
| [271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L271) | test | `Environment` | *test; its name states the checked behavior* |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L272) | test | `test_mismatches_list_the_differing_keys_only` | *test; its name states the checked behavior* |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L278) | test | `test_missing_reference_keys_are_ignored` | *test; its name states the checked behavior* |
| [282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L282) | test | `Aggregation` | *test; its name states the checked behavior* |
| [283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L283) | test | `test_median_of_rounds_per_case` | *test; its name states the checked behavior* |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L288) | test | `test_rounds_with_different_cases_are_rejected` | *test; its name states the checked behavior* |
| [295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L295) | test | `TotalsTables` | *test; its name states the checked behavior* |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L300) | test | `test_english_rows_are_rewritten` | *test; its name states the checked behavior* |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L306) | test | `test_portuguese_rows_use_decimal_comma` | *test; its name states the checked behavior* |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L311) | test | `test_page_data_is_parsed_from_the_generated_script` | *test; its name states the checked behavior* |
| [317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L317) | py function | `artifact_row` | One measured-executable manifest row with every column of the runner. |
| [326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L326) | test | `MeasuredExecutables` | The retained ELFs must prove which bytes produced every measured case (#657). |
| [329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L329) | test | `setUp` | *test; its name states the checked behavior* |
| [338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L338) | test | `tearDown` | *test; its name states the checked behavior* |
| [341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L341) | py function | `write` | Write the artifact manifest with `rows`. |
| [347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L347) | py function | `verify` | Verify the fixture artifact store. |
| [351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L351) | test | `test_complete_manifest_summarizes_the_retained_bytes` | *test; its name states the checked behavior* |
| [360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L360) | test | `test_a_measured_case_without_a_row_is_rejected` | *test; its name states the checked behavior* |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L365) | test | `test_a_missing_or_corrupt_executable_is_rejected` | *test; its name states the checked behavior* |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L374) | test | `test_mismatched_metadata_is_rejected` | *test; its name states the checked behavior* |
| [391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L391) | test | `test_budget_omissions_are_counted_not_rejected` | *test; its name states the checked behavior* |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L397) | test | `Orchestration` | Runs the CLI against a fake `make` and a reference directory, without Git history. |
| [400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L400) | test | `setUp` | *test; its name states the checked behavior* |
| [442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L442) | test | `tearDown` | *test; its name states the checked behavior* |
| [445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L445) | py function | `run_cli` | Run pre-release-check.py with a fake make in the fixture environment. |
| [460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L460) | test | `test_a_failing_test_stage_stops_before_measurement` | *test; its name states the checked behavior* |
| [468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L468) | test | `test_stages_run_in_order_and_measure_every_round` | *test; its name states the checked behavior* |
| [478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L478) | test | `test_every_round_retains_its_measured_executables` | *test; its name states the checked behavior* |
| [489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L489) | test | `test_a_round_without_retained_executables_fails` | *test; its name states the checked behavior* |
| [497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L497) | test | `test_exercism_scopes_run_after_release_and_enter_the_report` | *test; its name states the checked behavior* |
| [510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L510) | test | `test_skip_exercism_omits_the_scopes` | *test; its name states the checked behavior* |
| [514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L514) | test | `test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal` | *test; its name states the checked behavior* |
| [525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L525) | test | `test_color_always_paints_the_stage_status` | *test; its name states the checked behavior* |

## Items

### `suite_row`

**py function** · `public` · [lines 31–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L31-L35)

```python
def suite_row(name, wall=1.0, cpu=1.0, rss=2000, compile_ms=2400, checksum="42",
jvm_wall=2.0, status="OK"):
```

One comparison CSV row with the columns the judgment reads.

**Exercised by tests** (11): `test_equal_measurements_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L81)), `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L85)), `test_noise_within_tolerance_and_timer_resolution_is_accepted` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L92)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L99)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L105)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L112)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L120)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L129)), `test_median_of_rounds_per_case` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L284)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L289)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L433))  

### `suite_csv`

**py function** · `public` · [lines 38–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L38-L40)

```python
def suite_csv(*rows):
```

Suite comparison CSV text with `rows`.

**Exercised by tests** (11): `test_equal_measurements_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L81)), `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L85)), `test_noise_within_tolerance_and_timer_resolution_is_accepted` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L92)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L99)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L105)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L112)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L120)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L129)), `test_median_of_rounds_per_case` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L284)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L289)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L433))  

### `http_row`

**py function** · `public` · [lines 43–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L43-L50)

```python
def http_row(config, concurrency, round_number, goodput, p99=1.0, cpu=20.0, anon=4.4):
```

One HTTP rounds CSV row with the given measurements.

**Exercised by tests** (5): `reference` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L139)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L145)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L153)), `test_rounds_with_a_connection_mode_judge_only_keep_alive` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L162)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L170))  

### `http_csv`

**py function** · `public` · [lines 53–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L53-L55)

```python
def http_csv(*rows):
```

HTTP rounds CSV text with `rows`.

**Exercised by tests** (4): `reference` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L138)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L144)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L152)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L170))  

### `exercism_row`

**py function** · `public` · [lines 63–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L63-L66)

```python
def exercism_row(case, status="PASS", category="", error="", upstream="u1"):
```

One compile-all.sh report row with the columns the judgment reads.

**Exercised by tests** (7): `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L178)), `test_equal_reports_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L189)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L193)), `test_another_upstream_checkout_is_a_warning_without_case_judgment` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L199)), `test_summary_table_counts_and_compares_passes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L209)), `test_blockers_are_counted_per_category` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L218)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L427))  

### `exercism_tsv`

**py function** · `public` · [lines 69–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L69-L71)

```python
def exercism_tsv(*rows):
```

Exercism report TSV text with `rows`.

**Exercised by tests** (7): `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L177)), `test_equal_reports_have_no_finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L189)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L193)), `test_another_upstream_checkout_is_a_warning_without_case_judgment` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L199)), `test_summary_table_counts_and_compares_passes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L209)), `test_blockers_are_counted_per_category` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L217)), `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L427))  

### `kinds`

**py function** · `public` · [lines 74–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L74-L76)

```python
def kinds(findings):
```

Sorted (kind, case, metric) triples of `findings`.

**Exercised by tests** (13): `test_case_slower_beyond_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L88)), `test_zero_tolerance_factor_is_strict` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L102)), `test_faster_case_is_reported_as_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L108)), `test_checksum_change_fails_unless_the_source_changed` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L115)), `test_missing_failed_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L123)), `test_jvm_drift_is_an_environment_warning_not_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L131)), `test_lower_throughput_at_32_connections_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L148)), `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L156)), `test_rounds_with_a_connection_mode_judge_only_keep_alive` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L167)), `test_missing_concurrency_is_a_failure` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L171)), `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L182)), `test_missing_and_new_cases` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L195)) and 1 more  

### `SuiteJudgment`

**test** · `public` · [lines 79–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L79-L132)

```python
class SuiteJudgment(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_equal_measurements_have_no_finding`

**test** · `public` · [lines 80–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L80-L82)

```python
def test_equal_measurements_have_no_finding(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_case_slower_beyond_tolerance_is_a_regression`

**test** · `public` · [lines 84–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L84-L89)

```python
def test_case_slower_beyond_tolerance_is_a_regression(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_noise_within_tolerance_and_timer_resolution_is_accepted`

**test** · `public` · [lines 91–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L91-L96)

```python
def test_noise_within_tolerance_and_timer_resolution_is_accepted(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_zero_tolerance_factor_is_strict`

**test** · `public` · [lines 98–102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L98-L102)

```python
def test_zero_tolerance_factor_is_strict(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_faster_case_is_reported_as_improvement`

**test** · `public` · [lines 104–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L104-L109)

```python
def test_faster_case_is_reported_as_improvement(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_checksum_change_fails_unless_the_source_changed`

**test** · `public` · [lines 111–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L111-L117)

```python
def test_checksum_change_fails_unless_the_source_changed(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_missing_failed_and_new_cases`

**test** · `public` · [lines 119–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L119-L126)

```python
def test_missing_failed_and_new_cases(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_jvm_drift_is_an_environment_warning_not_a_regression`

**test** · `public` · [lines 128–132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L128-L132)

```python
def test_jvm_drift_is_an_environment_warning_not_a_regression(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`kinds`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `HttpJudgment`

**test** · `public` · [lines 135–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L135-L172)

```python
class HttpJudgment(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `reference`

**py function** · `public` · [lines 136–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L136-L141)

```python
def reference(self):
```

The production HTTP rounds used as the reference.

**Calls** (2): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py)  
**Exercised by tests** (1): `setUp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L434))  

### `test_lower_throughput_at_32_connections_is_a_regression`

**test** · `public` · [lines 143–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L143-L149)

```python
def test_lower_throughput_at_32_connections_is_a_regression(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression`

**test** · `public` · [lines 151–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L151-L157)

```python
def test_higher_p99_in_the_sweep_beyond_its_tolerance_is_a_regression(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_rounds_with_a_connection_mode_judge_only_keep_alive`

**test** · `public` · [lines 159–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L159-L167)

```python
def test_rounds_with_a_connection_mode_judge_only_keep_alive(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_missing_concurrency_is_a_failure`

**test** · `public` · [lines 169–172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L169-L172)

```python
def test_missing_concurrency_is_a_failure(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`http_csv`](tests-scripts-pre-release-check_py), [`http_row`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `ExercismJudgment`

**test** · `public` · [lines 175–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L175-L221)

```python
class ExercismJudgment(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement`

**test** · `public` · [lines 176–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L176-L186)

```python
def test_pass_to_fail_is_a_regression_and_fail_to_pass_an_improvement(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_equal_reports_have_no_finding`

**test** · `public` · [lines 188–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L188-L190)

```python
def test_equal_reports_have_no_finding(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `test_missing_and_new_cases`

**test** · `public` · [lines 192–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L192-L196)

```python
def test_missing_and_new_cases(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_another_upstream_checkout_is_a_warning_without_case_judgment`

**test** · `public` · [lines 198–202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L198-L202)

```python
def test_another_upstream_checkout_is_a_warning_without_case_judgment(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`kinds`](tests-scripts-pre-release-check_py)  

### `test_unexpected_schema_is_rejected`

**test** · `public` · [lines 204–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L204-L206)

```python
def test_unexpected_schema_is_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `test_summary_table_counts_and_compares_passes`

**test** · `public` · [lines 208–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L208-L214)

```python
def test_summary_table_counts_and_compares_passes(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `test_blockers_are_counted_per_category`

**test** · `public` · [lines 216–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L216-L221)

```python
def test_blockers_are_counted_per_category(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py)  

### `ConsoleOutput`

**test** · `public` · [lines 224–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L224-L247)

```python
class ConsoleOutput(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_every_line_starts_with_a_timestamp`

**test** · `public` · [lines 225–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L225-L229)

```python
def test_every_line_starts_with_a_timestamp(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`Console`](scripts-pre-release-check_py)  

### `test_status_colors_only_when_enabled`

**test** · `public` · [lines 231–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L231-L234)

```python
def test_status_colors_only_when_enabled(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`Console`](scripts-pre-release-check_py)  

### `test_color_mode_honors_flags_terminal_and_environment`

**test** · `public` · [lines 236–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L236-L242)

```python
def test_color_mode_honors_flags_terminal_and_environment(self):
```

*test; its name states the checked behavior.*

### `test_verdict_style_follows_its_severity`

**test** · `public` · [lines 244–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L244-L247)

```python
def test_verdict_style_follows_its_severity(self):
```

*test; its name states the checked behavior.*

### `Verdict`

**test** · `public` · [lines 250–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L250-L268)

```python
class Verdict(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `finding`

**py function** · `public` · [lines 251–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L251-L253)

```python
def finding(self, kind):
```

A finding of `kind`.

**Calls** (1): [`Finding`](scripts-pre-release-check_py)  

### `test_precedence`

**test** · `public` · [lines 255–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L255-L263)

```python
def test_precedence(self):
```

*test; its name states the checked behavior.*

### `test_exit_codes_are_distinct`

**test** · `public` · [lines 265–268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L265-L268)

```python
def test_exit_codes_are_distinct(self):
```

*test; its name states the checked behavior.*

### `Environment`

**test** · `public` · [lines 271–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L271-L279)

```python
class Environment(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_mismatches_list_the_differing_keys_only`

**test** · `public` · [lines 272–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L272-L276)

```python
def test_mismatches_list_the_differing_keys_only(self):
```

*test; its name states the checked behavior.*

### `test_missing_reference_keys_are_ignored`

**test** · `public` · [lines 278–279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L278-L279)

```python
def test_missing_reference_keys_are_ignored(self):
```

*test; its name states the checked behavior.*

### `Aggregation`

**test** · `public` · [lines 282–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L282-L292)

```python
class Aggregation(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_median_of_rounds_per_case`

**test** · `public` · [lines 283–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L283-L286)

```python
def test_median_of_rounds_per_case(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `test_rounds_with_different_cases_are_rejected`

**test** · `public` · [lines 288–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L288-L292)

```python
def test_rounds_with_different_cases_are_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (3): [`CheckError`](scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `TotalsTables`

**test** · `public` · [lines 295–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L295-L314)

```python
class TotalsTables(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_english_rows_are_rewritten`

**test** · `public` · [lines 300–304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L300-L304)

```python
def test_english_rows_are_rewritten(self):
```

*test; its name states the checked behavior.*

### `test_portuguese_rows_use_decimal_comma`

**test** · `public` · [lines 306–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L306-L309)

```python
def test_portuguese_rows_use_decimal_comma(self):
```

*test; its name states the checked behavior.*

### `test_page_data_is_parsed_from_the_generated_script`

**test** · `public` · [lines 311–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L311-L314)

```python
def test_page_data_is_parsed_from_the_generated_script(self):
```

*test; its name states the checked behavior.*

### `artifact_row`

**py function** · `public` · [lines 317–323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L317-L323)

```python
def artifact_row(benchmark, digest, round_label="round-01", suite="cracking",
retention="retained", compiler="c" * 64):
```

One measured-executable manifest row with every column of the runner.

**Exercised by tests** (5): `test_complete_manifest_summarizes_the_retained_bytes` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L352)), `test_a_measured_case_without_a_row_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L361)), `test_a_missing_or_corrupt_executable_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L366)), `test_mismatched_metadata_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L375)), `test_budget_omissions_are_counted_not_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L392))  

### `MeasuredExecutables`

**test** · `public` · [lines 326–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L326-L394)

```python
class MeasuredExecutables(unittest.TestCase):
```

The retained ELFs must prove which bytes produced every measured case (#657).

### `setUp`

**test** · `public` · [lines 329–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L329-L336)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `tearDown`

**test** · `public` · [lines 338–339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L338-L339)

```python
def tearDown(self):
```

*test; its name states the checked behavior.*

### `write`

**py function** · `public` · [lines 341–345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L341-L345)

```python
def write(self, *rows, columns=None):
```

Write the artifact manifest with `rows`.

### `verify`

**py function** · `public` · [lines 347–349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L347-L349)

```python
def verify(self):
```

Verify the fixture artifact store.

### `test_complete_manifest_summarizes_the_retained_bytes`

**test** · `public` · [lines 351–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L351-L358)

```python
def test_complete_manifest_summarizes_the_retained_bytes(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_a_measured_case_without_a_row_is_rejected`

**test** · `public` · [lines 360–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L360-L363)

```python
def test_a_measured_case_without_a_row_is_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_a_missing_or_corrupt_executable_is_rejected`

**test** · `public` · [lines 365–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L365-L372)

```python
def test_a_missing_or_corrupt_executable_is_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_mismatched_metadata_is_rejected`

**test** · `public` · [lines 374–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L374-L389)

```python
def test_mismatched_metadata_is_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`artifact_row`](tests-scripts-pre-release-check_py)  

### `test_budget_omissions_are_counted_not_rejected`

**test** · `public` · [lines 391–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L391-L394)

```python
def test_budget_omissions_are_counted_not_rejected(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`artifact_row`](tests-scripts-pre-release-check_py)  

### `Orchestration`

**test** · `public` · [lines 397–529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L397-L529)

```python
class Orchestration(unittest.TestCase):
```

Runs the CLI against a fake `make` and a reference directory, without Git history.

### `setUp`

**test** · `public` · [lines 400–440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L400-L440)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

**Calls** (5): [`exercism_row`](tests-scripts-pre-release-check_py), [`exercism_tsv`](tests-scripts-pre-release-check_py), [`reference`](tests-scripts-pre-release-check_py), [`suite_csv`](tests-scripts-pre-release-check_py), [`suite_row`](tests-scripts-pre-release-check_py)  

### `tearDown`

**test** · `public` · [lines 442–443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L442-L443)

```python
def tearDown(self):
```

*test; its name states the checked behavior.*

### `run_cli`

**py function** · `public` · [lines 445–458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L445-L458)

```python
def run_cli(self, *args, fail="", artifacts=True):
```

Run pre-release-check.py with a fake make in the fixture environment.

### `test_a_failing_test_stage_stops_before_measurement`

**test** · `public` · [lines 460–466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L460-L466)

```python
def test_a_failing_test_stage_stops_before_measurement(self):
```

*test; its name states the checked behavior.*

### `test_stages_run_in_order_and_measure_every_round`

**test** · `public` · [lines 468–476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L468-L476)

```python
def test_stages_run_in_order_and_measure_every_round(self):
```

*test; its name states the checked behavior.*

### `test_every_round_retains_its_measured_executables`

**test** · `public` · [lines 478–487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L478-L487)

```python
def test_every_round_retains_its_measured_executables(self):
```

*test; its name states the checked behavior.*

### `test_a_round_without_retained_executables_fails`

**test** · `public` · [lines 489–495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L489-L495)

```python
def test_a_round_without_retained_executables_fails(self):
```

*test; its name states the checked behavior.*

### `test_exercism_scopes_run_after_release_and_enter_the_report`

**test** · `public` · [lines 497–508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L497-L508)

```python
def test_exercism_scopes_run_after_release_and_enter_the_report(self):
```

*test; its name states the checked behavior.*

### `test_skip_exercism_omits_the_scopes`

**test** · `public` · [lines 510–512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L510-L512)

```python
def test_skip_exercism_omits_the_scopes(self):
```

*test; its name states the checked behavior.*

### `test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal`

**test** · `public` · [lines 514–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L514-L523)

```python
def test_console_and_stage_logs_are_timestamped_without_color_off_a_terminal(self):
```

*test; its name states the checked behavior.*

### `test_color_always_paints_the_stage_status`

**test** · `public` · [lines 525–529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L525-L529)

```python
def test_color_always_paints_the_stage_status(self):
```

*test; its name states the checked behavior.*
