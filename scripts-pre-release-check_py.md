# `scripts/pre-release-check.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pre-release-check.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py) · **Language:** Python · **Lines:** 1238 · **Functions:** 78 (78 documented)

## Overview

Pre-release gate: run every test and benchmark, judge them against production, publish.

Production is the benchmark data published on the reference branch (`origin/master`
by default): the three Native × JVM `extreme.csv` files, their provenance JSON and the
Protobuf HTTP `rounds.csv`/`environment.txt`. The check runs these stages in order and
never overlaps a measurement with a build:

1. tests: `make quality`, `make test-runtime-sanitize`, `make compatibility` and
   `make benchmarks` (native checksums); the first failure stops the run;
2. Exercism compatibility: after `make release`, `benchmarks/exercism/compile-all.sh`
   compiles the `references`, `concepts` and `all` scopes into private TSV reports;
3. measurement: N rounds of `make benchmarks-compare` and the HTTP benchmark through
   `scripts/refresh-http-benchmark-page.sh` with a private results directory; each
   round retains its measured executables under `<work-dir>/artifacts` and the run
   fails unless every measured case has a manifest row and an intact copy (#657);
4. judgment: per-case and per-suite comparison of the candidate medians with the
   production medians, using the noise tolerances in `NATIVE_METRICS` and
   `HTTP_METRICS` scaled by `--tolerance-factor`; an Exercism case that compiled in
   production and fails now is a regression;
5. publication, only when the verdict is APROVADO (or `--force-publish` without a
   test or correctness failure) and exactly ten rounds were measured: published
   CSVs, page data, provenance, charts, the totals tables in the READMEs and the
   Exercism compilation reports.

Stage output goes to `<work-dir>/logs/`, one timestamped line per output line; the
console shows timestamped lines, one per stage, and the verdict. `--color` paints
statuses and the verdict (`auto` colors a terminal unless `NO_COLOR` is set;
`FORCE_COLOR` or `CLICOLOR_FORCE` force it). `report.md`, `verdict.json` and
`state.json` are written to the work directory; `--rejudge DIR` reuses its
measurements to judge (and publish) again.

Exit status: 0 APROVADO, 1 REGRESSAO, 3 FALHA, 4 INCONCLUSIVO (environment differs
from production); 2 is reserved for usage errors.

## At a glance

- **Defines:** 5 class, 78 py function
- **Entry points** (public or exported): `timestamp`, `color_enabled`, `paint`, `format`, `say`, `raw`, `classify`, `relative`, `note_for`, `parse_suite_csv`, `comparable_cases`, `aggregate`, `judge_metric`, `judge_suite`, `parse_http_csv` and 61 more
- **Used by:** [generate.py](scripts-wiki_reference-generate_py) (2), [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) (1)
- **Exercised by tests in:** [pre-release-check.py](tests-scripts-pre-release-check_py) (8), [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) (4), [container_publish.py](tests-scripts-container_publish_py) (3), [wiki_reference.py](tests-scripts-wiki_reference_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L113) | class | `CheckError` | A precondition or input contract that prevents a trustworthy judgment. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L118) | class | `Metric` | A judged column: noise tolerance per case and for the suite aggregate. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L154) | class | `Finding` | One judgment outcome: regression, improvement, failure, new, changed or warning. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L168) | py function | `timestamp` | Local wall-clock time that starts every console and stage-log line. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L173) | py function | `color_enabled` | Whether `--color mode` paints output: `auto` follows NO_COLOR, FORCE_COLOR and the TTY. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L184) | class | `Console` | Prints timestamped lines and, when enabled, ANSI-colored statuses. |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L187) | py function | `__init__` | A console that colors statuses when `color` is true. |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L191) | py function | `paint` | `text` wrapped in the ANSI color of `style` (a key of `ANSI_STYLES`). |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L197) | py function | `format` | One timestamped line per line of `text`; empty lines stay empty. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L202) | py function | `say` | Print `text` as timestamped lines in `style`, to stdout or `stream`. |
| [206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L206) | py function | `raw` | Print lines that already carry their own timestamps, such as a log tail. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L217) | py function | `classify` | Return "regression", "improvement" or None for one reference/candidate pair. |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L231) | py function | `relative` | Signed relative change in percent, or 0 when the reference is zero. |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L236) | py function | `note_for` | Signed percentage change from `reference` to `candidate`. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L241) | py function | `parse_suite_csv` | Map benchmark name to its row; reject an unexpected comparison schema. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L249) | py function | `comparable_cases` | Split cases into findings for structural differences and the comparable names. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L270) | py function | `aggregate` | Median or sum, per `how`, of `column` over the named rows. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L276) | py function | `judge_metric` | Per-case and aggregate findings for one metric over the comparable cases. |
| [292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L292) | py function | `judge_suite` | Compare one suite's candidate medians with production. |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L312) | py function | `parse_http_csv` | Keep-alive rows of a Protobuf HTTP `rounds.csv`; reject an unexpected schema. |
| [326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L326) | py function | `http_medians` | Median of every numeric field per concurrency for one server configuration. |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L337) | py function | `judge_http` | Compare the native server with production at 32 connections and in the sweep. |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L358) | py function | `http_jvm_drift` | A warning when the JVM goodput at the primary concurrency moved more than JVM_DRIFT_LIMIT: the environment changed, not the compiler. |
| [373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L373) | py function | `environment_mismatches` | Differences between the production and candidate machines, as sorted text. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L381) | py function | `decide` | FALHA > INCONCLUSIVO > REGRESSAO > APROVADO. |
| [392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L392) | py function | `median_rounds` | Per-case medians of several rounds that share cases, checksums and statuses. |
| [411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L411) | py function | `parse_exercism_tsv` | Map case to its `compile-all.sh` report row; reject an unexpected schema. |
| [419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L419) | py function | `upstream_commits` | Sorted short upstream commits of an Exercism report. |
| [424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L424) | py function | `judge_exercism` | Compare one scope's compilation statuses with production. |
| [452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L452) | py function | `passes` | Number of PASS rows of an Exercism report. |
| [457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L457) | py function | `exercism_table` | Markdown PASS/FAIL totals per scope, with the production PASS count. |
| [472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L472) | py function | `exercism_blockers` | Markdown table of the most frequent failure categories per scope. |
| [485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L485) | py function | `exercism_detail` | Markdown table with every case of one scope: status, category and first error. |
| [497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L497) | py function | `parse_page_data` | The object assigned to `window.benchmarkPageData` in the generated data.js. |
| [505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L505) | py function | `totals_row` | README totals row of a suite: Native/JVM wall, CPU and memory, with `decimal` as the decimal separator. |
| [515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L515) | py function | `update_totals_rows` | Rewrite the Native/JVM totals rows of a README table from page data. |
| [529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L529) | py function | `git` | Run git in the repository and return its stdout. |
| [539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L539) | py function | `first_line` | First output line of `argv`, or None when it cannot run within 30 seconds. |
| [549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L549) | py function | `sha256` | Hex SHA-256 of the file at `path`. |
| [554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L554) | py function | `run_logged` | Run argv with stdout and stderr merged into `out`, one timestamped line each. |
| [565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L565) | class | `Runner` | Runs make steps sequentially, logging each one and printing one status line. |
| [568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L568) | py function | `__init__` | A runner logging under `work_dir/logs`; with `memory_limit`, commands run in the memory scope when systemd-run exists. |
| [579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L579) | py function | `run` | Run argv under the memory scope; return True on success. |
| [600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L600) | py function | `make_step` | Run `make` with `targets` as one stage. |
| [608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L608) | py function | `read_reference` | A published file from a Git ref, or from a directory with the repository layout. |
| [621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L621) | py function | `load_reference` | Read the production CSVs, provenance and HTTP results from the reference. |
| [638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L638) | py function | `parse_key_values` | The `key: value` lines of `text` as a dict. |
| [644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L644) | py function | `changed_sources` | Cases whose current source hash differs from the measured production input. |
| [658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L658) | py function | `candidate_environment` | The candidate machine and toolchain, in the provenance JSON's vocabulary. |
| [673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L673) | py function | `override_mismatches` | One mismatch per override variable set in the environment. |
| [678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L678) | py function | `round_paths` | The CSV path of every suite for each round. |
| [684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L684) | py function | `measure_suites` | Run every Native × JVM round; return False on the first failing round. |
| [700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L700) | py function | `measured_cases` | Map (round label, suite) to the benchmark names measured in that round. |
| [707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L707) | py function | `compiler_path` | The measured compiler; PRE_RELEASE_COMPILER replaces it in tests. |
| [712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L712) | py function | `read_artifact_manifest` | Rows of `store/manifest.tsv`; CheckError when absent or of another schema. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L724) | py function | `check_retained_executable` | Raise unless the copy retained for `row` exists with its recorded hash. |
| [743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L743) | py function | `verify_artifacts` | Summary of the measured-executable store, or CheckError without provenance. |
| [770](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L770) | py function | `retain_measured_executables` | Verify the executables of every measured round into `state`; False on failure. |
| [783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L783) | py function | `measure_http` | Run the HTTP benchmark refresh into the work directory; True on success. |
| [790](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L790) | py function | `exercism_paths` | The report path of each Exercism scope. |
| [795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L795) | py function | `measure_exercism` | Compile every Exercism scope into a private report; False on the first failure. |
| [806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L806) | py function | `aggregate_suites` | Per-case medians: the official aggregator for ten rounds, Python medians otherwise. |
| [826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L826) | py function | `metric_label` | Display label of a metric column, or the column itself. |
| [834](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L834) | py function | `finding_line` | Markdown bullet describing finding `f`. |
| [842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L842) | py function | `totals_table` | Markdown table of the aggregate metrics of each suite, production versus candidate. |
| [859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L859) | py function | `render_report` | Markdown report with the verdict, stages, totals and every finding. |
| [886](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L886) | py function | `artifacts_section` | Report lines describing the retained measured executables (#657). |
| [897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L897) | py function | `exercism_section` | Report lines for the Exercism totals, blockers and per-case table. |
| [908](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L908) | py function | `print_summary` | Compact console summary: verdict, counts and the first regressions or failures. |
| [934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L934) | py function | `publish` | Copy the candidate results into the published paths and regenerate the page. |
| [960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L960) | py function | `stale_mentions` | Prose that still cites the replaced production commits; reviewed by hand. |
| [971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L971) | py function | `write_metadata` | Provenance JSON for the newly published Native × JVM medians. |
| [1018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1018) | py function | `now_utc` | Current UTC time in ISO 8601, to the second. |
| [1023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1023) | py function | `run_measurements` | Tests then measurements; returns the persisted state of the run. |
| [1062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1062) | py function | `format_affinity` | CPU affinity of this process as `first-last`, or None. |
| [1068](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1068) | py function | `judge_exercism_reports` | Exercism findings and report tables, or ([], None) when the stage did not run. |
| [1084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1084) | py function | `judge` | Findings, environment mismatches and the suite totals table of one run. |
| [1108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1108) | py function | `finish` | Write report.md and verdict.json, print the summary and return the verdict's exit code. |
| [1119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1119) | py function | `base_context` | The initial report context of a run, with a FALHA verdict until judged. |
| [1130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1130) | py function | `publication_blocker` | Why the run cannot be published, or None. |
| [1143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1143) | py function | `parse_args` | Parse the command line. |
| [1176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1176) | py function | `prepare` | Work directory, runner and production data, loaded before any long stage. |
| [1191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1191) | py function | `main` | Run or rejudge the check; return the process exit code. |

## Items

### `CheckError`

**class** · `public` · [lines 113–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L113-L114)

```python
class CheckError(Exception):
```

A precondition or input contract that prevents a trustworthy judgment.

**Used by** (13): `parse_suite_csv` in [pre-release-check.py](scripts-pre-release-check_py) ([L245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L245)), `parse_http_csv` in [pre-release-check.py](scripts-pre-release-check_py) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L322)), `median_rounds` in [pre-release-check.py](scripts-pre-release-check_py) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L399)), `parse_exercism_tsv` in [pre-release-check.py](scripts-pre-release-check_py) ([L415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L415)), `parse_page_data` in [pre-release-check.py](scripts-pre-release-check_py) ([L501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L501)), `git` in [pre-release-check.py](scripts-pre-release-check_py) ([L530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L530)), `read_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L616)), `read_artifact_manifest` in [pre-release-check.py](scripts-pre-release-check_py) ([L713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L713)), `check_retained_executable` in [pre-release-check.py](scripts-pre-release-check_py) ([L734](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L734)), `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L744)), `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L777)), `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L951](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L951)) and 1 more  
**Exercised by tests** (5): `test_unexpected_schema_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L205)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L291)), `test_a_measured_case_without_a_row_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L362)), `test_a_missing_or_corrupt_executable_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L367)), `test_mismatched_metadata_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L377))  

### `Metric`

**class** · `public` · [lines 118–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L118-L130)

```python
class Metric:
```

A judged column: noise tolerance per case and for the suite aggregate.

A change counts when it exceeds `max(rel * |reference|, abs)`, both scaled by the
tolerance factor; `total_rel` replaces `rel` for the suite aggregate.

**Used by** (1): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L134))  

### `Finding`

**class** · `public` · [lines 154–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L154-L162)

```python
class Finding:
```

One judgment outcome: regression, improvement, failure, new, changed or warning.

**Used by** (6): `comparable_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L251)), `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L283)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L307)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L339)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L369)), `judge_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L433))  
**Exercised by tests** (1): `finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L253))  

### `timestamp`

**py function** · `public` · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L168-L170)

```python
def timestamp():
```

Local wall-clock time that starts every console and stage-log line.

**Used by** (2): `format` in [pre-release-check.py](scripts-pre-release-check_py) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L199)), `run_logged` in [pre-release-check.py](scripts-pre-release-check_py) ([L560](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L560))  

### `color_enabled`

**py function** · `public` · [lines 173–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L173-L181)

```python
def color_enabled(mode, is_tty, env):
```

Whether `--color mode` paints output: `auto` follows NO_COLOR, FORCE_COLOR and the TTY.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1194))  

### `Console`

**class** · `public` · [lines 184–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L184-L208)

```python
class Console:
```

Prints timestamped lines and, when enabled, ANSI-colored statuses.

**Used by** (1): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L211))  
**Exercised by tests** (2): `test_every_line_starts_with_a_timestamp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L226)), `test_status_colors_only_when_enabled` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pre-release-check.py#L232))  

### `__init__`

**py function** · `private` · [lines 187–189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L187-L189)

```python
def __init__(self, color=False):
```

A console that colors statuses when `color` is true.

### `paint`

**py function** · `public` · [lines 191–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L191-L195)

```python
def paint(self, text, style):
```

`text` wrapped in the ANSI color of `style` (a key of `ANSI_STYLES`).

### `format`

**py function** · `public` · [lines 197–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L197-L200)

```python
def format(self, text, style=None):
```

One timestamped line per line of `text`; empty lines stay empty.

**Calls** (1): [`timestamp`](scripts-pre-release-check_py)  

### `say`

**py function** · `public` · [lines 202–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L202-L204)

```python
def say(self, text="", style=None, stream=None):
```

Print `text` as timestamped lines in `style`, to stdout or `stream`.

**Exercised by tests** (1): `test_rust_tests_and_shell_functions` in [wiki_reference.py](tests-scripts-wiki_reference_py) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/wiki_reference.py#L85))  

### `raw`

**py function** · `public` · [lines 206–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L206-L208)

```python
def raw(self, text):
```

Print lines that already carry their own timestamps, such as a log tail.

**Used by** (1): `measure_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L786))  

### `classify`

**py function** · `public` · [lines 217–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L217-L228)

```python
def classify(metric, reference, candidate, factor, rel=None):
```

Return "regression", "improvement" or None for one reference/candidate pair.

**Used by** (2): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L281)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L351))  

### `relative`

**py function** · `public` · [lines 231–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L231-L233)

```python
def relative(reference, candidate):
```

Signed relative change in percent, or 0 when the reference is zero.

**Used by** (1): `note_for` in [pre-release-check.py](scripts-pre-release-check_py) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L238))  

### `note_for`

**py function** · `public` · [lines 236–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L236-L238)

```python
def note_for(reference, candidate):
```

Signed percentage change from `reference` to `candidate`.

**Used by** (5): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L283)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L308)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L353)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L370)), `totals_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L855](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L855))  
**Calls** (1): [`relative`](scripts-pre-release-check_py)  

### `parse_suite_csv`

**py function** · `public` · [lines 241–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L241-L246)

```python
def parse_suite_csv(text):
```

Map benchmark name to its row; reject an unexpected comparison schema.

**Used by** (4): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L623)), `measured_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L702](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L702)), `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L817](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L817)), `write_metadata` in [pre-release-check.py](scripts-pre-release-check_py) ([L979](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L979))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `comparable_cases`

**py function** · `public` · [lines 249–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L249-L267)

```python
def comparable_cases(scope, reference, candidate, changed):
```

Split cases into findings for structural differences and the comparable names.

**Used by** (2): `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L299)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1091](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1091))  
**Calls** (1): [`Finding`](scripts-pre-release-check_py)  

### `aggregate`

**py function** · `public` · [lines 270–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L270-L273)

```python
def aggregate(rows, names, column, how):
```

Median or sum, per `how`, of `column` over the named rows.

**Used by** (3): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L284)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L304)), `totals_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L852))  

### `judge_metric`

**py function** · `public` · [lines 276–289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L276-L289)

```python
def judge_metric(scope, metric, reference, candidate, names, factor):
```

Per-case and aggregate findings for one metric over the comparable cases.

**Used by** (1): `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L303))  
**Calls** (4): [`Finding`](scripts-pre-release-check_py), [`aggregate`](scripts-pre-release-check_py), [`classify`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `judge_suite`

**py function** · `public` · [lines 292–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L292-L309)

```python
def judge_suite(scope, reference, candidate, changed, factor):
```

Compare one suite's candidate medians with production.

`changed` names cases whose source differs from the measured production input; they
are reported but not judged. JVM drift above `JVM_DRIFT_LIMIT` is a warning about
the machine, never a compiler regression.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1090))  
**Calls** (5): [`Finding`](scripts-pre-release-check_py), [`aggregate`](scripts-pre-release-check_py), [`comparable_cases`](scripts-pre-release-check_py), [`judge_metric`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `parse_http_csv`

**py function** · `public` · [lines 312–323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L312-L323)

```python
def parse_http_csv(text):
```

Keep-alive rows of a Protobuf HTTP `rounds.csv`; reject an unexpected schema.

Rounds recorded since #679 carry a `connection_mode` column; production measures
with wrk's default keep-alive, so `close` rows are not judged. A file without the
column predates #679 and is all keep-alive.

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L632](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L632)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1098))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `http_medians`

**py function** · `public` · [lines 326–334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L326-L334)

```python
def http_medians(rows, config):
```

Median of every numeric field per concurrency for one server configuration.

**Used by** (2): `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L342)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L362))  

### `judge_http`

**py function** · `public` · [lines 337–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L337-L355)

```python
def judge_http(reference, candidate, factor):
```

Compare the native server with production at 32 connections and in the sweep.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1098))  
**Calls** (5): [`Finding`](scripts-pre-release-check_py), [`classify`](scripts-pre-release-check_py), [`http_jvm_drift`](scripts-pre-release-check_py), [`http_medians`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `http_jvm_drift`

**py function** · `public` · [lines 358–370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L358-L370)

```python
def http_jvm_drift(reference, candidate):
```

A warning when the JVM goodput at the primary concurrency moved more than
JVM_DRIFT_LIMIT: the environment changed, not the compiler.

**Used by** (1): `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L354))  
**Calls** (3): [`Finding`](scripts-pre-release-check_py), [`http_medians`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `environment_mismatches`

**py function** · `public` · [lines 373–378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L373-L378)

```python
def environment_mismatches(reference, candidate, keys=ENVIRONMENT_KEYS, prefix=""):
```

Differences between the production and candidate machines, as sorted text.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1095](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1095))  

### `decide`

**py function** · `public` · [lines 381–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L381-L389)

```python
def decide(findings, mismatches, failed_stages):
```

FALHA > INCONCLUSIVO > REGRESSAO > APROVADO.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1220))  

### `median_rounds`

**py function** · `public` · [lines 392–405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L392-L405)

```python
def median_rounds(rounds):
```

Per-case medians of several rounds that share cases, checksums and statuses.

**Used by** (1): `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L819](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L819))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `parse_exercism_tsv`

**py function** · `public` · [lines 411–416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L411-L416)

```python
def parse_exercism_tsv(text):
```

Map case to its `compile-all.sh` report row; reject an unexpected schema.

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L634)), `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1072))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `upstream_commits`

**py function** · `public` · [lines 419–421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L419-L421)

```python
def upstream_commits(rows):
```

Sorted short upstream commits of an Exercism report.

**Used by** (1): `judge_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L431))  

### `judge_exercism`

**py function** · `public` · [lines 424–449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L424-L449)

```python
def judge_exercism(scope, reference, candidate):
```

Compare one scope's compilation statuses with production.

PASS -> FAIL is a regression and FAIL -> PASS an improvement. Reports taken from
different Exercism checkouts are not comparable case by case: they give a warning.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1077](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1077))  
**Calls** (2): [`Finding`](scripts-pre-release-check_py), [`upstream_commits`](scripts-pre-release-check_py)  

### `passes`

**py function** · `public` · [lines 452–454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L452-L454)

```python
def passes(rows):
```

Number of PASS rows of an Exercism report.

**Used by** (1): `exercism_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L465))  

### `exercism_table`

**py function** · `public` · [lines 457–469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L457-L469)

```python
def exercism_table(reference, candidate):
```

Markdown PASS/FAIL totals per scope, with the production PASS count.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1078))  
**Calls** (1): [`passes`](scripts-pre-release-check_py)  

### `exercism_blockers`

**py function** · `public` · [lines 472–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L472-L482)

```python
def exercism_blockers(candidate):
```

Markdown table of the most frequent failure categories per scope.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1079](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1079))  

### `exercism_detail`

**py function** · `public` · [lines 485–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L485-L491)

```python
def exercism_detail(rows):
```

Markdown table with every case of one scope: status, category and first error.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1080))  

### `parse_page_data`

**py function** · `public` · [lines 497–502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L497-L502)

```python
def parse_page_data(script):
```

The object assigned to `window.benchmarkPageData` in the generated data.js.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L952))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `totals_row`

**py function** · `public` · [lines 505–512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L505-L512)

```python
def totals_row(title, values, decimal):
```

README totals row of a suite: Native/JVM wall, CPU and memory, with `decimal`
as the decimal separator.

**Used by** (1): `update_totals_rows` in [pre-release-check.py](scripts-pre-release-check_py) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L521))  

### `update_totals_rows`

**py function** · `public` · [lines 515–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L515-L523)

```python
def update_totals_rows(text, data, decimal):
```

Rewrite the Native/JVM totals rows of a README table from page data.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L956))  
**Calls** (1): [`totals_row`](scripts-pre-release-check_py)  

### `git`

**py function** · `public` · [lines 529–536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L529-L536)

```python
def git(*args, check=True):
```

Run git in the repository and return its stdout. A failure raises CheckError
when `check`, and returns None otherwise.

**Used by** (8): `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L372)), `read_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L618)), `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L628)), `stale_mentions` in [pre-release-check.py](scripts-pre-release-check_py) ([L966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L966)), `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1028](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1028)), `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1184)), `tracked_files` in [generate.py](scripts-wiki_reference-generate_py) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L47)), `main` in [generate.py](scripts-wiki_reference-generate_py) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/wiki_reference/generate.py#L264))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  
**Exercised by tests** (3): `setUp` in [container_publish.py](tests-scripts-container_publish_py) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L67)), `tag_revision` in [container_publish.py](tests-scripts-container_publish_py) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L132)), `test_git_hook_environment_cannot_redirect_fixture_or_publisher` in [container_publish.py](tests-scripts-container_publish_py) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/container_publish.py#L160))  

### `first_line`

**py function** · `public` · [lines 539–546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L539-L546)

```python
def first_line(argv):
```

First output line of `argv`, or None when it cannot run within 30 seconds.

**Used by** (1): `candidate_environment` in [pre-release-check.py](scripts-pre-release-check_py) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L662))  

### `sha256`

**py function** · `public` · [lines 549–551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L549-L551)

```python
def sha256(path):
```

Hex SHA-256 of the file at `path`.

### `run_logged`

**py function** · `public` · [lines 554–562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L554-L562)

```python
def run_logged(argv, env, out):
```

Run argv with stdout and stderr merged into `out`, one timestamped line each.

**Used by** (1): `run` in [pre-release-check.py](scripts-pre-release-check_py) ([L590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L590))  
**Calls** (1): [`timestamp`](scripts-pre-release-check_py)  

### `Runner`

**class** · `public` · [lines 565–602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L565-L602)

```python
class Runner:
```

Runs make steps sequentially, logging each one and printing one status line.

**Used by** (1): `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1181))  

### `__init__`

**py function** · `private` · [lines 568–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L568-L577)

```python
def __init__(self, work_dir, make, memory_limit):
```

A runner logging under `work_dir/logs`; with `memory_limit`, commands run in
the memory scope when systemd-run exists.

### `run`

**py function** · `public` · [lines 579–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L579-L598)

```python
def run(self, name, argv, extra_env=None):
```

Run argv under the memory scope; return True on success.

**Calls** (1): [`run_logged`](scripts-pre-release-check_py)  
**Exercised by tests** (4): `test_gap_diagnostic_is_preserved_and_path_normalized` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L111)), `test_crash_and_timeout_are_tool_failures` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L118)), `test_build_uses_the_corpus_as_source_root` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L235)), `test_measure_records_gaps_from_the_untruncated_diagnostic` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L403))  

### `make_step`

**py function** · `public` · [lines 600–602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L600-L602)

```python
def make_step(self, name, *targets, extra_env=None):
```

Run `make` with `targets` as one stage.

### `read_reference`

**py function** · `public` · [lines 608–618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L608-L618)

```python
def read_reference(ref, path, required=True):
```

A published file from a Git ref, or from a directory with the repository layout.

**Used by** (1): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L623](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L623))  
**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py)  

### `load_reference`

**py function** · `public` · [lines 621–635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L621-L635)

```python
def load_reference(ref):
```

Read the production CSVs, provenance and HTTP results from the reference.

**Used by** (1): `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1185))  
**Calls** (6): [`git`](scripts-pre-release-check_py), [`parse_exercism_tsv`](scripts-pre-release-check_py), [`parse_http_csv`](scripts-pre-release-check_py), [`parse_key_values`](scripts-pre-release-check_py), [`parse_suite_csv`](scripts-pre-release-check_py), [`read_reference`](scripts-pre-release-check_py)  

### `parse_key_values`

**py function** · `public` · [lines 638–641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L638-L641)

```python
def parse_key_values(text):
```

The `key: value` lines of `text` as a dict.

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L633)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1102))  

### `changed_sources`

**py function** · `public` · [lines 644–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L644-L652)

```python
def changed_sources(metadata, suite, names):
```

Cases whose current source hash differs from the measured production input.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1089](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1089))  

### `candidate_environment`

**py function** · `public` · [lines 658–670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L658-L670)

```python
def candidate_environment(rows):
```

The candidate machine and toolchain, in the provenance JSON's vocabulary.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1093))  
**Calls** (1): [`first_line`](scripts-pre-release-check_py)  

### `override_mismatches`

**py function** · `public` · [lines 673–675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L673-L675)

```python
def override_mismatches():
```

One mismatch per override variable set in the environment.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1095](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1095))  

### `round_paths`

**py function** · `public` · [lines 678–681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L678-L681)

```python
def round_paths(work_dir, rounds):
```

The CSV path of every suite for each round.

**Used by** (4): `measure_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L689)), `measured_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L703)), `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L808](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L808)), `write_metadata` in [pre-release-check.py](scripts-pre-release-check_py) ([L976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L976))  

### `measure_suites`

**py function** · `public` · [lines 684–697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L684-L697)

```python
def measure_suites(runner, work_dir, rounds):
```

Run every Native × JVM round; return False on the first failing round.

Each round retains its measured executables under `work_dir/artifacts` (#657).

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1047](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1047))  
**Calls** (1): [`round_paths`](scripts-pre-release-check_py)  

### `measured_cases`

**py function** · `public` · [lines 700–704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L700-L704)

```python
def measured_cases(work_dir, rounds):
```

Map (round label, suite) to the benchmark names measured in that round.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L775))  
**Calls** (2): [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `compiler_path`

**py function** · `public` · [lines 707–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L707-L709)

```python
def compiler_path():
```

The measured compiler; PRE_RELEASE_COMPILER replaces it in tests.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L772](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L772))  

### `read_artifact_manifest`

**py function** · `public` · [lines 712–721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L712-L721)

```python
def read_artifact_manifest(store):
```

Rows of `store/manifest.tsv`; CheckError when absent or of another schema.

**Used by** (1): `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L750))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `check_retained_executable`

**py function** · `public` · [lines 724–740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L724-L740)

```python
def check_retained_executable(store, row, verified):
```

Raise unless the copy retained for `row` exists with its recorded hash.

`verified` maps each already checked hash to its size, so a deduplicated
executable is hashed once.

**Used by** (1): `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L763](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L763))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `verify_artifacts`

**py function** · `public` · [lines 743–767](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L743-L767)

```python
def verify_artifacts(store, measured, compiler_sha):
```

Summary of the measured-executable store, or CheckError without provenance.

Every benchmark of `measured` ((round, suite) to names) needs exactly one
manifest row built by `compiler_sha` whose retained copy, unless omitted by the
storage budget, still has its recorded SHA-256.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L774))  
**Calls** (3): [`CheckError`](scripts-pre-release-check_py), [`check_retained_executable`](scripts-pre-release-check_py), [`read_artifact_manifest`](scripts-pre-release-check_py)  

### `retain_measured_executables`

**py function** · `public` · [lines 770–780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L770-L780)

```python
def retain_measured_executables(state, work_dir):
```

Verify the executables of every measured round into `state`; False on failure.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1050](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1050))  
**Calls** (4): [`CheckError`](scripts-pre-release-check_py), [`compiler_path`](scripts-pre-release-check_py), [`measured_cases`](scripts-pre-release-check_py), [`verify_artifacts`](scripts-pre-release-check_py)  

### `measure_http`

**py function** · `public` · [lines 783–787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L783-L787)

```python
def measure_http(runner, work_dir):
```

Run the HTTP benchmark refresh into the work directory; True on success.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1054))  
**Calls** (1): [`raw`](scripts-pre-release-check_py)  

### `exercism_paths`

**py function** · `public` · [lines 790–792](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L790-L792)

```python
def exercism_paths(work_dir):
```

The report path of each Exercism scope.

**Used by** (3): `measure_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L799)), `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L943](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L943)), `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1073))  

### `measure_exercism`

**py function** · `public` · [lines 795–803](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L795-L803)

```python
def measure_exercism(runner, work_dir):
```

Compile every Exercism scope into a private report; False on the first failure.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1040](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1040))  
**Calls** (1): [`exercism_paths`](scripts-pre-release-check_py)  

### `aggregate_suites`

**py function** · `public` · [lines 806–820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L806-L820)

```python
def aggregate_suites(work_dir, rounds):
```

Per-case medians: the official aggregator for ten rounds, Python medians otherwise.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1086](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1086))  
**Calls** (3): [`median_rounds`](scripts-pre-release-check_py), [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `metric_label`

**py function** · `public` · [lines 826–831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L826-L831)

```python
def metric_label(column):
```

Display label of a metric column, or the column itself.

**Used by** (1): `finding_line` in [pre-release-check.py](scripts-pre-release-check_py) ([L837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L837))  

### `finding_line`

**py function** · `public` · [lines 834–839](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L834-L839)

```python
def finding_line(f):
```

Markdown bullet describing finding `f`.

**Used by** (1): `print_summary` in [pre-release-check.py](scripts-pre-release-check_py) ([L927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L927))  
**Calls** (1): [`metric_label`](scripts-pre-release-check_py)  

### `totals_table`

**py function** · `public` · [lines 842–856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L842-L856)

```python
def totals_table(reference, candidate, names_by_suite):
```

Markdown table of the aggregate metrics of each suite, production versus
candidate.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1104))  
**Calls** (2): [`aggregate`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `render_report`

**py function** · `public` · [lines 859–883](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L859-L883)

```python
def render_report(context):
```

Markdown report with the verdict, stages, totals and every finding.

**Used by** (1): `finish` in [pre-release-check.py](scripts-pre-release-check_py) ([L1112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1112))  
**Calls** (2): [`artifacts_section`](scripts-pre-release-check_py), [`exercism_section`](scripts-pre-release-check_py)  

### `artifacts_section`

**py function** · `public` · [lines 886–894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L886-L894)

```python
def artifacts_section(artifacts):
```

Report lines describing the retained measured executables (#657).

**Used by** (1): `render_report` in [pre-release-check.py](scripts-pre-release-check_py) ([L875](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L875))  

### `exercism_section`

**py function** · `public` · [lines 897–905](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L897-L905)

```python
def exercism_section(exercism):
```

Report lines for the Exercism totals, blockers and per-case table.

**Used by** (1): `render_report` in [pre-release-check.py](scripts-pre-release-check_py) ([L874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L874))  

### `print_summary`

**py function** · `public` · [lines 908–928](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L908-L928)

```python
def print_summary(context, work_dir):
```

Compact console summary: verdict, counts and the first regressions or failures.

**Used by** (1): `finish` in [pre-release-check.py](scripts-pre-release-check_py) ([L1115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1115))  
**Calls** (1): [`finding_line`](scripts-pre-release-check_py)  

### `publish`

**py function** · `public` · [lines 934–957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L934-L957)

```python
def publish(work_dir, state, reference, runner):
```

Copy the candidate results into the published paths and regenerate the page.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1226))  
**Calls** (6): [`CheckError`](scripts-pre-release-check_py), [`exercism_paths`](scripts-pre-release-check_py), [`parse_page_data`](scripts-pre-release-check_py), [`stale_mentions`](scripts-pre-release-check_py), [`update_totals_rows`](scripts-pre-release-check_py), [`write_metadata`](scripts-pre-release-check_py)  

### `stale_mentions`

**py function** · `public` · [lines 960–968](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L960-L968)

```python
def stale_mentions(reference):
```

Prose that still cites the replaced production commits; reviewed by hand.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L957))  
**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `write_metadata`

**py function** · `public` · [lines 971–1012](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L971-L1012)

```python
def write_metadata(work_dir, state, reference):
```

Provenance JSON for the newly published Native × JVM medians.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L941))  
**Calls** (2): [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `now_utc`

**py function** · `public` · [lines 1018–1020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1018-L1020)

```python
def now_utc():
```

Current UTC time in ISO 8601, to the second.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1027](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1027))  

### `run_measurements`

**py function** · `public` · [lines 1023–1059](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1023-L1059)

```python
def run_measurements(args, runner, work_dir):
```

Tests then measurements; returns the persisted state of the run.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1203))  
**Calls** (7): [`format_affinity`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py), [`measure_exercism`](scripts-pre-release-check_py), [`measure_http`](scripts-pre-release-check_py), [`measure_suites`](scripts-pre-release-check_py), [`now_utc`](scripts-pre-release-check_py), [`retain_measured_executables`](scripts-pre-release-check_py)  

### `format_affinity`

**py function** · `public` · [lines 1062–1065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1062-L1065)

```python
def format_affinity():
```

CPU affinity of this process as `first-last`, or None.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1030](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1030))  

### `judge_exercism_reports`

**py function** · `public` · [lines 1068–1081](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1068-L1081)

```python
def judge_exercism_reports(state, reference, work_dir):
```

Exercism findings and report tables, or ([], None) when the stage did not run.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1211))  
**Calls** (6): [`exercism_blockers`](scripts-pre-release-check_py), [`exercism_detail`](scripts-pre-release-check_py), [`exercism_paths`](scripts-pre-release-check_py), [`exercism_table`](scripts-pre-release-check_py), [`judge_exercism`](scripts-pre-release-check_py), [`parse_exercism_tsv`](scripts-pre-release-check_py)  

### `judge`

**py function** · `public` · [lines 1084–1105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1084-L1105)

```python
def judge(state, reference, work_dir, factor):
```

Findings, environment mismatches and the suite totals table of one run.

**Used by** (2): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L31)), `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1210))  
**Calls** (11): [`aggregate_suites`](scripts-pre-release-check_py), [`candidate_environment`](scripts-pre-release-check_py), [`changed_sources`](scripts-pre-release-check_py), [`comparable_cases`](scripts-pre-release-check_py), [`environment_mismatches`](scripts-pre-release-check_py), [`judge_http`](scripts-pre-release-check_py), [`judge_suite`](scripts-pre-release-check_py), [`override_mismatches`](scripts-pre-release-check_py), [`parse_http_csv`](scripts-pre-release-check_py), [`parse_key_values`](scripts-pre-release-check_py), [`totals_table`](scripts-pre-release-check_py)  

### `finish`

**py function** · `public` · [lines 1108–1116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1108-L1116)

```python
def finish(context, work_dir):
```

Write report.md and verdict.json, print the summary and return the verdict's
exit code.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1208))  
**Calls** (2): [`print_summary`](scripts-pre-release-check_py), [`render_report`](scripts-pre-release-check_py)  

### `base_context`

**py function** · `public` · [lines 1119–1127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1119-L1127)

```python
def base_context(args, state, reference):
```

The initial report context of a run, with a FALHA verdict until judged.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1206))  

### `publication_blocker`

**py function** · `public` · [lines 1130–1140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1130-L1140)

```python
def publication_blocker(args, context, state):
```

Why the run cannot be published, or None.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1221))  

### `parse_args`

**py function** · `public` · [lines 1143–1173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1143-L1173)

```python
def parse_args(argv):
```

Parse the command line.

### `prepare`

**py function** · `public` · [lines 1176–1188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1176-L1188)

```python
def prepare(args):
```

Work directory, runner and production data, loaded before any long stage.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1196))  
**Calls** (3): [`Runner`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py), [`load_reference`](scripts-pre-release-check_py)  

### `main`

**py function** · `public` · [lines 1191–1233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pre-release-check.py#L1191-L1233)

```python
def main(argv):
```

Run or rejudge the check; return the process exit code.

**Calls** (11): [`CheckError`](scripts-pre-release-check_py), [`base_context`](scripts-pre-release-check_py), [`color_enabled`](scripts-pre-release-check_py), [`decide`](scripts-pre-release-check_py), [`finish`](scripts-pre-release-check_py), [`judge`](scripts-pre-release-check_py), [`judge_exercism_reports`](scripts-pre-release-check_py), [`prepare`](scripts-pre-release-check_py), [`publication_blocker`](scripts-pre-release-check_py), [`publish`](scripts-pre-release-check_py), [`run_measurements`](scripts-pre-release-check_py)
