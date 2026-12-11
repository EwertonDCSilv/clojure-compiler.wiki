# `scripts/pre-release-check.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pre-release-check.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py) · **Language:** Python · **Lines:** 1199 · **Functions:** 78 (51 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L113) | class | `CheckError` | A precondition or input contract that prevents a trustworthy judgment. |
| [118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L118) | class | `Metric` | A judged column: noise tolerance per case and for the suite aggregate. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L154) | class | `Finding` | One judgment outcome: regression, improvement, failure, new, changed or warning. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L168) | py function | `timestamp` | Local wall-clock time that starts every console and stage-log line. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L173) | py function | `color_enabled` | Whether `--color mode` paints output: `auto` follows NO_COLOR, FORCE_COLOR and the TTY. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L184) | class | `Console` | Prints timestamped lines and, when enabled, ANSI-colored statuses. |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L187) | py function | `__init__` | *undocumented* |
| [190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L190) | py function | `paint` | `text` wrapped in the ANSI color of `style` (a key of `ANSI_STYLES`). |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L196) | py function | `format` | One timestamped line per line of `text`; empty lines stay empty. |
| [201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L201) | py function | `say` | *undocumented* |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L204) | py function | `raw` | Print lines that already carry their own timestamps, such as a log tail. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L215) | py function | `classify` | Return "regression", "improvement" or None for one reference/candidate pair. |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L229) | py function | `relative` | Signed relative change in percent, or 0 when the reference is zero. |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L234) | py function | `note_for` | *undocumented* |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L238) | py function | `parse_suite_csv` | Map benchmark name to its row; reject an unexpected comparison schema. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L246) | py function | `comparable_cases` | Split cases into findings for structural differences and the comparable names. |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L267) | py function | `aggregate` | *undocumented* |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L272) | py function | `judge_metric` | Per-case and aggregate findings for one metric over the comparable cases. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L288) | py function | `judge_suite` | Compare one suite's candidate medians with production. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L308) | py function | `parse_http_csv` | Keep-alive rows of a Protobuf HTTP `rounds.csv`; reject an unexpected schema. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L322) | py function | `http_medians` | Median of every numeric field per concurrency for one server configuration. |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L333) | py function | `judge_http` | Compare the native server with production at 32 connections and in the sweep. |
| [354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L354) | py function | `http_jvm_drift` | *undocumented* |
| [366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L366) | py function | `environment_mismatches` | Differences between the production and candidate machines, as sorted text. |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L374) | py function | `decide` | FALHA > INCONCLUSIVO > REGRESSAO > APROVADO. |
| [385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L385) | py function | `median_rounds` | Per-case medians of several rounds that share cases, checksums and statuses. |
| [404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L404) | py function | `parse_exercism_tsv` | Map case to its `compile-all.sh` report row; reject an unexpected schema. |
| [412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L412) | py function | `upstream_commits` | *undocumented* |
| [416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L416) | py function | `judge_exercism` | Compare one scope's compilation statuses with production. |
| [444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L444) | py function | `passes` | *undocumented* |
| [448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L448) | py function | `exercism_table` | Markdown PASS/FAIL totals per scope, with the production PASS count. |
| [463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L463) | py function | `exercism_blockers` | Markdown table of the most frequent failure categories per scope. |
| [476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L476) | py function | `exercism_detail` | Markdown table with every case of one scope: status, category and first error. |
| [488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L488) | py function | `parse_page_data` | The object assigned to `window.benchmarkPageData` in the generated data.js. |
| [496](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L496) | py function | `totals_row` | *undocumented* |
| [503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L503) | py function | `update_totals_rows` | Rewrite the Native/JVM totals rows of a README table from page data. |
| [517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L517) | py function | `git` | *undocumented* |
| [524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L524) | py function | `first_line` | *undocumented* |
| [533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L533) | py function | `sha256` | *undocumented* |
| [537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L537) | py function | `run_logged` | Run argv with stdout and stderr merged into `out`, one timestamped line each. |
| [548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L548) | class | `Runner` | Runs make steps sequentially, logging each one and printing one status line. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L551) | py function | `__init__` | *undocumented* |
| [559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L559) | py function | `run` | Run argv under the memory scope; return True on success. |
| [580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L580) | py function | `make_step` | *undocumented* |
| [587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L587) | py function | `read_reference` | A published file from a Git ref, or from a directory with the repository layout. |
| [600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L600) | py function | `load_reference` | Read the production CSVs, provenance and HTTP results from the reference. |
| [617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L617) | py function | `parse_key_values` | *undocumented* |
| [622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L622) | py function | `changed_sources` | Cases whose current source hash differs from the measured production input. |
| [636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L636) | py function | `candidate_environment` | The candidate machine and toolchain, in the provenance JSON's vocabulary. |
| [651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L651) | py function | `override_mismatches` | *undocumented* |
| [655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L655) | py function | `round_paths` | *undocumented* |
| [660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L660) | py function | `measure_suites` | Run every Native × JVM round; return False on the first failing round. |
| [676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L676) | py function | `measured_cases` | Map (round label, suite) to the benchmark names measured in that round. |
| [683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L683) | py function | `compiler_path` | The measured compiler; PRE_RELEASE_COMPILER replaces it in tests. |
| [688](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L688) | py function | `read_artifact_manifest` | Rows of `store/manifest.tsv`; CheckError when absent or of another schema. |
| [700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L700) | py function | `check_retained_executable` | Raise unless the copy retained for `row` exists with its recorded hash. |
| [719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L719) | py function | `verify_artifacts` | Summary of the measured-executable store, or CheckError without provenance. |
| [746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L746) | py function | `retain_measured_executables` | Verify the executables of every measured round into `state`; False on failure. |
| [759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L759) | py function | `measure_http` | *undocumented* |
| [765](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L765) | py function | `exercism_paths` | *undocumented* |
| [769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L769) | py function | `measure_exercism` | Compile every Exercism scope into a private report; False on the first failure. |
| [780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L780) | py function | `aggregate_suites` | Per-case medians: the official aggregator for ten rounds, Python medians otherwise. |
| [800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L800) | py function | `metric_label` | *undocumented* |
| [807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L807) | py function | `finding_line` | *undocumented* |
| [814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L814) | py function | `totals_table` | *undocumented* |
| [828](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L828) | py function | `render_report` | Markdown report with the verdict, stages, totals and every finding. |
| [855](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L855) | py function | `artifacts_section` | Report lines describing the retained measured executables (#657). |
| [866](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L866) | py function | `exercism_section` | Report lines for the Exercism totals, blockers and per-case table. |
| [877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L877) | py function | `print_summary` | Compact console summary: verdict, counts and the first regressions or failures. |
| [903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L903) | py function | `publish` | Copy the candidate results into the published paths and regenerate the page. |
| [929](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L929) | py function | `stale_mentions` | Prose that still cites the replaced production commits; reviewed by hand. |
| [940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L940) | py function | `write_metadata` | Provenance JSON for the newly published Native × JVM medians. |
| [987](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L987) | py function | `now_utc` | *undocumented* |
| [991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L991) | py function | `run_measurements` | Tests then measurements; returns the persisted state of the run. |
| [1030](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1030) | py function | `format_affinity` | *undocumented* |
| [1035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1035) | py function | `judge_exercism_reports` | Exercism findings and report tables, or ([], None) when the stage did not run. |
| [1051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1051) | py function | `judge` | Findings, environment mismatches and the suite totals table of one run. |
| [1075](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1075) | py function | `finish` | *undocumented* |
| [1083](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1083) | py function | `base_context` | *undocumented* |
| [1093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1093) | py function | `publication_blocker` | Why the run cannot be published, or None. |
| [1106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1106) | py function | `parse_args` | *undocumented* |
| [1138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1138) | py function | `prepare` | Work directory, runner and production data, loaded before any long stage. |
| [1153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1153) | py function | `main` | *undocumented* |

## Items

### `CheckError`

**class** · `public` · [lines 113–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L113-L114)

```python
class CheckError(Exception):
```

A precondition or input contract that prevents a trustworthy judgment.

### `Metric`

**class** · `public` · [lines 118–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L118-L130)

```python
class Metric:
```

A judged column: noise tolerance per case and for the suite aggregate.

A change counts when it exceeds `max(rel * |reference|, abs)`, both scaled by the
tolerance factor; `total_rel` replaces `rel` for the suite aggregate.

### `Finding`

**class** · `public` · [lines 154–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L154-L162)

```python
class Finding:
```

One judgment outcome: regression, improvement, failure, new, changed or warning.

### `timestamp`

**py function** · `public` · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L168-L170)

```python
def timestamp():
```

Local wall-clock time that starts every console and stage-log line.

### `color_enabled`

**py function** · `public` · [lines 173–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L173-L181)

```python
def color_enabled(mode, is_tty, env):
```

Whether `--color mode` paints output: `auto` follows NO_COLOR, FORCE_COLOR and the TTY.

### `Console`

**class** · `public` · [lines 184–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L184-L206)

```python
class Console:
```

Prints timestamped lines and, when enabled, ANSI-colored statuses.

### `__init__`

**py function** · `private` · [lines 187–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L187-L188)

```python
def __init__(self, color=False):
```

*undocumented.*

### `paint`

**py function** · `public` · [lines 190–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L190-L194)

```python
def paint(self, text, style):
```

`text` wrapped in the ANSI color of `style` (a key of `ANSI_STYLES`).

### `format`

**py function** · `public` · [lines 196–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L196-L199)

```python
def format(self, text, style=None):
```

One timestamped line per line of `text`; empty lines stay empty.

### `say`

**py function** · `public` · [lines 201–202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L201-L202)

```python
def say(self, text="", style=None, stream=None):
```

*undocumented.*

### `raw`

**py function** · `public` · [lines 204–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L204-L206)

```python
def raw(self, text):
```

Print lines that already carry their own timestamps, such as a log tail.

### `classify`

**py function** · `public` · [lines 215–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L215-L226)

```python
def classify(metric, reference, candidate, factor, rel=None):
```

Return "regression", "improvement" or None for one reference/candidate pair.

### `relative`

**py function** · `public` · [lines 229–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L229-L231)

```python
def relative(reference, candidate):
```

Signed relative change in percent, or 0 when the reference is zero.

### `note_for`

**py function** · `public` · [lines 234–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L234-L235)

```python
def note_for(reference, candidate):
```

*undocumented.*

### `parse_suite_csv`

**py function** · `public` · [lines 238–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L238-L243)

```python
def parse_suite_csv(text):
```

Map benchmark name to its row; reject an unexpected comparison schema.

### `comparable_cases`

**py function** · `public` · [lines 246–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L246-L264)

```python
def comparable_cases(scope, reference, candidate, changed):
```

Split cases into findings for structural differences and the comparable names.

### `aggregate`

**py function** · `public` · [lines 267–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L267-L269)

```python
def aggregate(rows, names, column, how):
```

*undocumented.*

### `judge_metric`

**py function** · `public` · [lines 272–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L272-L285)

```python
def judge_metric(scope, metric, reference, candidate, names, factor):
```

Per-case and aggregate findings for one metric over the comparable cases.

### `judge_suite`

**py function** · `public` · [lines 288–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L288-L305)

```python
def judge_suite(scope, reference, candidate, changed, factor):
```

Compare one suite's candidate medians with production.

`changed` names cases whose source differs from the measured production input; they
are reported but not judged. JVM drift above `JVM_DRIFT_LIMIT` is a warning about
the machine, never a compiler regression.

### `parse_http_csv`

**py function** · `public` · [lines 308–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L308-L319)

```python
def parse_http_csv(text):
```

Keep-alive rows of a Protobuf HTTP `rounds.csv`; reject an unexpected schema.

Rounds recorded since #679 carry a `connection_mode` column; production measures
with wrk's default keep-alive, so `close` rows are not judged. A file without the
column predates #679 and is all keep-alive.

### `http_medians`

**py function** · `public` · [lines 322–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L322-L330)

```python
def http_medians(rows, config):
```

Median of every numeric field per concurrency for one server configuration.

### `judge_http`

**py function** · `public` · [lines 333–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L333-L351)

```python
def judge_http(reference, candidate, factor):
```

Compare the native server with production at 32 connections and in the sweep.

### `http_jvm_drift`

**py function** · `public` · [lines 354–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L354-L363)

```python
def http_jvm_drift(reference, candidate):
```

*undocumented.*

### `environment_mismatches`

**py function** · `public` · [lines 366–371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L366-L371)

```python
def environment_mismatches(reference, candidate, keys=ENVIRONMENT_KEYS, prefix=""):
```

Differences between the production and candidate machines, as sorted text.

### `decide`

**py function** · `public` · [lines 374–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L374-L382)

```python
def decide(findings, mismatches, failed_stages):
```

FALHA > INCONCLUSIVO > REGRESSAO > APROVADO.

### `median_rounds`

**py function** · `public` · [lines 385–398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L385-L398)

```python
def median_rounds(rounds):
```

Per-case medians of several rounds that share cases, checksums and statuses.

### `parse_exercism_tsv`

**py function** · `public` · [lines 404–409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L404-L409)

```python
def parse_exercism_tsv(text):
```

Map case to its `compile-all.sh` report row; reject an unexpected schema.

### `upstream_commits`

**py function** · `public` · [lines 412–413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L412-L413)

```python
def upstream_commits(rows):
```

*undocumented.*

### `judge_exercism`

**py function** · `public` · [lines 416–441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L416-L441)

```python
def judge_exercism(scope, reference, candidate):
```

Compare one scope's compilation statuses with production.

PASS -> FAIL is a regression and FAIL -> PASS an improvement. Reports taken from
different Exercism checkouts are not comparable case by case: they give a warning.

### `passes`

**py function** · `public` · [lines 444–445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L444-L445)

```python
def passes(rows):
```

*undocumented.*

### `exercism_table`

**py function** · `public` · [lines 448–460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L448-L460)

```python
def exercism_table(reference, candidate):
```

Markdown PASS/FAIL totals per scope, with the production PASS count.

### `exercism_blockers`

**py function** · `public` · [lines 463–473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L463-L473)

```python
def exercism_blockers(candidate):
```

Markdown table of the most frequent failure categories per scope.

### `exercism_detail`

**py function** · `public` · [lines 476–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L476-L482)

```python
def exercism_detail(rows):
```

Markdown table with every case of one scope: status, category and first error.

### `parse_page_data`

**py function** · `public` · [lines 488–493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L488-L493)

```python
def parse_page_data(script):
```

The object assigned to `window.benchmarkPageData` in the generated data.js.

### `totals_row`

**py function** · `public` · [lines 496–500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L496-L500)

```python
def totals_row(title, values, decimal):
```

*undocumented.*

### `update_totals_rows`

**py function** · `public` · [lines 503–511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L503-L511)

```python
def update_totals_rows(text, data, decimal):
```

Rewrite the Native/JVM totals rows of a README table from page data.

### `git`

**py function** · `public` · [lines 517–521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L517-L521)

```python
def git(*args, check=True):
```

*undocumented.*

### `first_line`

**py function** · `public` · [lines 524–530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L524-L530)

```python
def first_line(argv):
```

*undocumented.*

### `sha256`

**py function** · `public` · [lines 533–534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L533-L534)

```python
def sha256(path):
```

*undocumented.*

### `run_logged`

**py function** · `public` · [lines 537–545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L537-L545)

```python
def run_logged(argv, env, out):
```

Run argv with stdout and stderr merged into `out`, one timestamped line each.

### `Runner`

**class** · `public` · [lines 548–581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L548-L581)

```python
class Runner:
```

Runs make steps sequentially, logging each one and printing one status line.

### `__init__`

**py function** · `private` · [lines 551–557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L551-L557)

```python
def __init__(self, work_dir, make, memory_limit):
```

*undocumented.*

### `run`

**py function** · `public` · [lines 559–578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L559-L578)

```python
def run(self, name, argv, extra_env=None):
```

Run argv under the memory scope; return True on success.

### `make_step`

**py function** · `public` · [lines 580–581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L580-L581)

```python
def make_step(self, name, *targets, extra_env=None):
```

*undocumented.*

### `read_reference`

**py function** · `public` · [lines 587–597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L587-L597)

```python
def read_reference(ref, path, required=True):
```

A published file from a Git ref, or from a directory with the repository layout.

### `load_reference`

**py function** · `public` · [lines 600–614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L600-L614)

```python
def load_reference(ref):
```

Read the production CSVs, provenance and HTTP results from the reference.

### `parse_key_values`

**py function** · `public` · [lines 617–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L617-L619)

```python
def parse_key_values(text):
```

*undocumented.*

### `changed_sources`

**py function** · `public` · [lines 622–630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L622-L630)

```python
def changed_sources(metadata, suite, names):
```

Cases whose current source hash differs from the measured production input.

### `candidate_environment`

**py function** · `public` · [lines 636–648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L636-L648)

```python
def candidate_environment(rows):
```

The candidate machine and toolchain, in the provenance JSON's vocabulary.

### `override_mismatches`

**py function** · `public` · [lines 651–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L651-L652)

```python
def override_mismatches():
```

*undocumented.*

### `round_paths`

**py function** · `public` · [lines 655–657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L655-L657)

```python
def round_paths(work_dir, rounds):
```

*undocumented.*

### `measure_suites`

**py function** · `public` · [lines 660–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L660-L673)

```python
def measure_suites(runner, work_dir, rounds):
```

Run every Native × JVM round; return False on the first failing round.

Each round retains its measured executables under `work_dir/artifacts` (#657).

### `measured_cases`

**py function** · `public` · [lines 676–680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L676-L680)

```python
def measured_cases(work_dir, rounds):
```

Map (round label, suite) to the benchmark names measured in that round.

### `compiler_path`

**py function** · `public` · [lines 683–685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L683-L685)

```python
def compiler_path():
```

The measured compiler; PRE_RELEASE_COMPILER replaces it in tests.

### `read_artifact_manifest`

**py function** · `public` · [lines 688–697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L688-L697)

```python
def read_artifact_manifest(store):
```

Rows of `store/manifest.tsv`; CheckError when absent or of another schema.

### `check_retained_executable`

**py function** · `public` · [lines 700–716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L700-L716)

```python
def check_retained_executable(store, row, verified):
```

Raise unless the copy retained for `row` exists with its recorded hash.

`verified` maps each already checked hash to its size, so a deduplicated
executable is hashed once.

### `verify_artifacts`

**py function** · `public` · [lines 719–743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L719-L743)

```python
def verify_artifacts(store, measured, compiler_sha):
```

Summary of the measured-executable store, or CheckError without provenance.

Every benchmark of `measured` ((round, suite) to names) needs exactly one
manifest row built by `compiler_sha` whose retained copy, unless omitted by the
storage budget, still has its recorded SHA-256.

### `retain_measured_executables`

**py function** · `public` · [lines 746–756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L746-L756)

```python
def retain_measured_executables(state, work_dir):
```

Verify the executables of every measured round into `state`; False on failure.

### `measure_http`

**py function** · `public` · [lines 759–762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L759-L762)

```python
def measure_http(runner, work_dir):
```

*undocumented.*

### `exercism_paths`

**py function** · `public` · [lines 765–766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L765-L766)

```python
def exercism_paths(work_dir):
```

*undocumented.*

### `measure_exercism`

**py function** · `public` · [lines 769–777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L769-L777)

```python
def measure_exercism(runner, work_dir):
```

Compile every Exercism scope into a private report; False on the first failure.

### `aggregate_suites`

**py function** · `public` · [lines 780–794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L780-L794)

```python
def aggregate_suites(work_dir, rounds):
```

Per-case medians: the official aggregator for ten rounds, Python medians otherwise.

### `metric_label`

**py function** · `public` · [lines 800–804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L800-L804)

```python
def metric_label(column):
```

*undocumented.*

### `finding_line`

**py function** · `public` · [lines 807–811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L807-L811)

```python
def finding_line(f):
```

*undocumented.*

### `totals_table`

**py function** · `public` · [lines 814–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L814-L825)

```python
def totals_table(reference, candidate, names_by_suite):
```

*undocumented.*

### `render_report`

**py function** · `public` · [lines 828–852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L828-L852)

```python
def render_report(context):
```

Markdown report with the verdict, stages, totals and every finding.

### `artifacts_section`

**py function** · `public` · [lines 855–863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L855-L863)

```python
def artifacts_section(artifacts):
```

Report lines describing the retained measured executables (#657).

### `exercism_section`

**py function** · `public` · [lines 866–874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L866-L874)

```python
def exercism_section(exercism):
```

Report lines for the Exercism totals, blockers and per-case table.

### `print_summary`

**py function** · `public` · [lines 877–897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L877-L897)

```python
def print_summary(context, work_dir):
```

Compact console summary: verdict, counts and the first regressions or failures.

### `publish`

**py function** · `public` · [lines 903–926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L903-L926)

```python
def publish(work_dir, state, reference, runner):
```

Copy the candidate results into the published paths and regenerate the page.

### `stale_mentions`

**py function** · `public` · [lines 929–937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L929-L937)

```python
def stale_mentions(reference):
```

Prose that still cites the replaced production commits; reviewed by hand.

### `write_metadata`

**py function** · `public` · [lines 940–981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L940-L981)

```python
def write_metadata(work_dir, state, reference):
```

Provenance JSON for the newly published Native × JVM medians.

### `now_utc`

**py function** · `public` · [lines 987–988](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L987-L988)

```python
def now_utc():
```

*undocumented.*

### `run_measurements`

**py function** · `public` · [lines 991–1027](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L991-L1027)

```python
def run_measurements(args, runner, work_dir):
```

Tests then measurements; returns the persisted state of the run.

### `format_affinity`

**py function** · `public` · [lines 1030–1032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1030-L1032)

```python
def format_affinity():
```

*undocumented.*

### `judge_exercism_reports`

**py function** · `public` · [lines 1035–1048](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1035-L1048)

```python
def judge_exercism_reports(state, reference, work_dir):
```

Exercism findings and report tables, or ([], None) when the stage did not run.

### `judge`

**py function** · `public` · [lines 1051–1072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1051-L1072)

```python
def judge(state, reference, work_dir, factor):
```

Findings, environment mismatches and the suite totals table of one run.

### `finish`

**py function** · `public` · [lines 1075–1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1075-L1080)

```python
def finish(context, work_dir):
```

*undocumented.*

### `base_context`

**py function** · `public` · [lines 1083–1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1083-L1090)

```python
def base_context(args, state, reference):
```

*undocumented.*

### `publication_blocker`

**py function** · `public` · [lines 1093–1103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1093-L1103)

```python
def publication_blocker(args, context, state):
```

Why the run cannot be published, or None.

### `parse_args`

**py function** · `public` · [lines 1106–1135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1106-L1135)

```python
def parse_args(argv):
```

*undocumented.*

### `prepare`

**py function** · `public` · [lines 1138–1150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1138-L1150)

```python
def prepare(args):
```

Work directory, runner and production data, loaded before any long stage.

### `main`

**py function** · `public` · [lines 1153–1194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1153-L1194)

```python
def main(argv):
```

*undocumented.*
