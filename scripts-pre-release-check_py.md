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

## At a glance

- **Defines:** 5 class, 78 py function
- **Entry points** (public or exported): `timestamp`, `color_enabled`, `paint`, `format`, `say`, `raw`, `classify`, `relative`, `note_for`, `parse_suite_csv`, `comparable_cases`, `aggregate`, `judge_metric`, `judge_suite`, `parse_http_csv` and 61 more
- **Used by:** [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) (1)
- **Exercised by tests in:** [pre-release-check.py](tests-scripts-pre-release-check_py) (8), [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) (4), [container_publish.py](tests-scripts-container_publish_py) (3)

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

**Used by** (13): `parse_suite_csv` in [pre-release-check.py](scripts-pre-release-check_py) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L242)), `parse_http_csv` in [pre-release-check.py](scripts-pre-release-check_py) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L318)), `median_rounds` in [pre-release-check.py](scripts-pre-release-check_py) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L392)), `parse_exercism_tsv` in [pre-release-check.py](scripts-pre-release-check_py) ([L408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L408)), `parse_page_data` in [pre-release-check.py](scripts-pre-release-check_py) ([L492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L492)), `git` in [pre-release-check.py](scripts-pre-release-check_py) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L520)), `read_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L595)), `read_artifact_manifest` in [pre-release-check.py](scripts-pre-release-check_py) ([L689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L689)), `check_retained_executable` in [pre-release-check.py](scripts-pre-release-check_py) ([L710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L710)), `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L720)), `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L753)), `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L920)) and 1 more  
**Exercised by tests** (5): `test_unexpected_schema_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L199)), `test_rounds_with_different_cases_are_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L284)), `test_a_measured_case_without_a_row_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L353)), `test_a_missing_or_corrupt_executable_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L358)), `test_mismatched_metadata_is_rejected` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L368))  

### `Metric`

**class** · `public` · [lines 118–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L118-L130)

```python
class Metric:
```

A judged column: noise tolerance per case and for the suite aggregate.

A change counts when it exceeds `max(rel * |reference|, abs)`, both scaled by the
tolerance factor; `total_rel` replaces `rel` for the suite aggregate.

**Used by** (1): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L134))  

### `Finding`

**class** · `public` · [lines 154–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L154-L162)

```python
class Finding:
```

One judgment outcome: regression, improvement, failure, new, changed or warning.

**Used by** (6): `comparable_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L248)), `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L279)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L303)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L335)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L362)), `judge_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L425))  
**Exercised by tests** (1): `finding` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L246))  

### `timestamp`

**py function** · `public` · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L168-L170)

```python
def timestamp():
```

Local wall-clock time that starts every console and stage-log line.

**Used by** (2): `format` in [pre-release-check.py](scripts-pre-release-check_py) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L198)), `run_logged` in [pre-release-check.py](scripts-pre-release-check_py) ([L543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L543))  

### `color_enabled`

**py function** · `public` · [lines 173–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L173-L181)

```python
def color_enabled(mode, is_tty, env):
```

Whether `--color mode` paints output: `auto` follows NO_COLOR, FORCE_COLOR and the TTY.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1155))  

### `Console`

**class** · `public` · [lines 184–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L184-L206)

```python
class Console:
```

Prints timestamped lines and, when enabled, ANSI-colored statuses.

**Used by** (1): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L209))  
**Exercised by tests** (2): `test_every_line_starts_with_a_timestamp` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L220)), `test_status_colors_only_when_enabled` in [pre-release-check.py](tests-scripts-pre-release-check_py) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pre-release-check.py#L226))  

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

**Calls** (1): [`timestamp`](scripts-pre-release-check_py)  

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

**Used by** (1): `measure_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L761](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L761))  

### `classify`

**py function** · `public` · [lines 215–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L215-L226)

```python
def classify(metric, reference, candidate, factor, rel=None):
```

Return "regression", "improvement" or None for one reference/candidate pair.

**Used by** (2): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L277)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L347))  

### `relative`

**py function** · `public` · [lines 229–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L229-L231)

```python
def relative(reference, candidate):
```

Signed relative change in percent, or 0 when the reference is zero.

**Used by** (1): `note_for` in [pre-release-check.py](scripts-pre-release-check_py) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L235))  

### `note_for`

**py function** · `public` · [lines 234–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L234-L235)

```python
def note_for(reference, candidate):
```

*undocumented.*

**Used by** (5): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L279)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L304)), `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L349)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L363)), `totals_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L824))  
**Calls** (1): [`relative`](scripts-pre-release-check_py)  

### `parse_suite_csv`

**py function** · `public` · [lines 238–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L238-L243)

```python
def parse_suite_csv(text):
```

Map benchmark name to its row; reject an unexpected comparison schema.

**Used by** (4): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L602)), `measured_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L678](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L678)), `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L791)), `write_metadata` in [pre-release-check.py](scripts-pre-release-check_py) ([L948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L948))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `comparable_cases`

**py function** · `public` · [lines 246–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L246-L264)

```python
def comparable_cases(scope, reference, candidate, changed):
```

Split cases into findings for structural differences and the comparable names.

**Used by** (2): `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L295)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1058](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1058))  
**Calls** (1): [`Finding`](scripts-pre-release-check_py)  

### `aggregate`

**py function** · `public` · [lines 267–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L267-L269)

```python
def aggregate(rows, names, column, how):
```

*undocumented.*

**Used by** (3): `judge_metric` in [pre-release-check.py](scripts-pre-release-check_py) ([L280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L280)), `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L300)), `totals_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L821))  

### `judge_metric`

**py function** · `public` · [lines 272–285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L272-L285)

```python
def judge_metric(scope, metric, reference, candidate, names, factor):
```

Per-case and aggregate findings for one metric over the comparable cases.

**Used by** (1): `judge_suite` in [pre-release-check.py](scripts-pre-release-check_py) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L299))  
**Calls** (4): [`Finding`](scripts-pre-release-check_py), [`aggregate`](scripts-pre-release-check_py), [`classify`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `judge_suite`

**py function** · `public` · [lines 288–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L288-L305)

```python
def judge_suite(scope, reference, candidate, changed, factor):
```

Compare one suite's candidate medians with production.

`changed` names cases whose source differs from the measured production input; they
are reported but not judged. JVM drift above `JVM_DRIFT_LIMIT` is a warning about
the machine, never a compiler regression.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1057](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1057))  
**Calls** (5): [`Finding`](scripts-pre-release-check_py), [`aggregate`](scripts-pre-release-check_py), [`comparable_cases`](scripts-pre-release-check_py), [`judge_metric`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `parse_http_csv`

**py function** · `public` · [lines 308–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L308-L319)

```python
def parse_http_csv(text):
```

Keep-alive rows of a Protobuf HTTP `rounds.csv`; reject an unexpected schema.

Rounds recorded since #679 carry a `connection_mode` column; production measures
with wrk's default keep-alive, so `close` rows are not judged. A file without the
column predates #679 and is all keep-alive.

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L611)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1065))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `http_medians`

**py function** · `public` · [lines 322–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L322-L330)

```python
def http_medians(rows, config):
```

Median of every numeric field per concurrency for one server configuration.

**Used by** (2): `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L338)), `http_jvm_drift` in [pre-release-check.py](scripts-pre-release-check_py) ([L355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L355))  

### `judge_http`

**py function** · `public` · [lines 333–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L333-L351)

```python
def judge_http(reference, candidate, factor):
```

Compare the native server with production at 32 connections and in the sweep.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1065))  
**Calls** (5): [`Finding`](scripts-pre-release-check_py), [`classify`](scripts-pre-release-check_py), [`http_jvm_drift`](scripts-pre-release-check_py), [`http_medians`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `http_jvm_drift`

**py function** · `public` · [lines 354–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L354-L363)

```python
def http_jvm_drift(reference, candidate):
```

*undocumented.*

**Used by** (1): `judge_http` in [pre-release-check.py](scripts-pre-release-check_py) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L350))  
**Calls** (3): [`Finding`](scripts-pre-release-check_py), [`http_medians`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `environment_mismatches`

**py function** · `public` · [lines 366–371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L366-L371)

```python
def environment_mismatches(reference, candidate, keys=ENVIRONMENT_KEYS, prefix=""):
```

Differences between the production and candidate machines, as sorted text.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1062))  

### `decide`

**py function** · `public` · [lines 374–382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L374-L382)

```python
def decide(findings, mismatches, failed_stages):
```

FALHA > INCONCLUSIVO > REGRESSAO > APROVADO.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1181))  

### `median_rounds`

**py function** · `public` · [lines 385–398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L385-L398)

```python
def median_rounds(rounds):
```

Per-case medians of several rounds that share cases, checksums and statuses.

**Used by** (1): `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L793))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `parse_exercism_tsv`

**py function** · `public` · [lines 404–409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L404-L409)

```python
def parse_exercism_tsv(text):
```

Map case to its `compile-all.sh` report row; reject an unexpected schema.

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L613)), `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1039](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1039))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `upstream_commits`

**py function** · `public` · [lines 412–413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L412-L413)

```python
def upstream_commits(rows):
```

*undocumented.*

**Used by** (1): `judge_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L423))  

### `judge_exercism`

**py function** · `public` · [lines 416–441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L416-L441)

```python
def judge_exercism(scope, reference, candidate):
```

Compare one scope's compilation statuses with production.

PASS -> FAIL is a regression and FAIL -> PASS an improvement. Reports taken from
different Exercism checkouts are not comparable case by case: they give a warning.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1044](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1044))  
**Calls** (2): [`Finding`](scripts-pre-release-check_py), [`upstream_commits`](scripts-pre-release-check_py)  

### `passes`

**py function** · `public` · [lines 444–445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L444-L445)

```python
def passes(rows):
```

*undocumented.*

**Used by** (1): `exercism_table` in [pre-release-check.py](scripts-pre-release-check_py) ([L456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L456))  

### `exercism_table`

**py function** · `public` · [lines 448–460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L448-L460)

```python
def exercism_table(reference, candidate):
```

Markdown PASS/FAIL totals per scope, with the production PASS count.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1045))  
**Calls** (1): [`passes`](scripts-pre-release-check_py)  

### `exercism_blockers`

**py function** · `public` · [lines 463–473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L463-L473)

```python
def exercism_blockers(candidate):
```

Markdown table of the most frequent failure categories per scope.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1046](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1046))  

### `exercism_detail`

**py function** · `public` · [lines 476–482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L476-L482)

```python
def exercism_detail(rows):
```

Markdown table with every case of one scope: status, category and first error.

**Used by** (1): `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1047](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1047))  

### `parse_page_data`

**py function** · `public` · [lines 488–493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L488-L493)

```python
def parse_page_data(script):
```

The object assigned to `window.benchmarkPageData` in the generated data.js.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L921](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L921))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `totals_row`

**py function** · `public` · [lines 496–500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L496-L500)

```python
def totals_row(title, values, decimal):
```

*undocumented.*

**Used by** (1): `update_totals_rows` in [pre-release-check.py](scripts-pre-release-check_py) ([L509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L509))  

### `update_totals_rows`

**py function** · `public` · [lines 503–511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L503-L511)

```python
def update_totals_rows(text, data, decimal):
```

Rewrite the Native/JVM totals rows of a README table from page data.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L925))  
**Calls** (1): [`totals_row`](scripts-pre-release-check_py)  

### `git`

**py function** · `public` · [lines 517–521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L517-L521)

```python
def git(*args, check=True):
```

*undocumented.*

**Used by** (6): `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L367)), `read_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L597)), `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L607)), `stale_mentions` in [pre-release-check.py](scripts-pre-release-check_py) ([L935](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L935)), `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L996](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L996)), `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1146))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  
**Exercised by tests** (3): `setUp` in [container_publish.py](tests-scripts-container_publish_py) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L67)), `tag_revision` in [container_publish.py](tests-scripts-container_publish_py) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L132)), `test_git_hook_environment_cannot_redirect_fixture_or_publisher` in [container_publish.py](tests-scripts-container_publish_py) ([L160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/container_publish.py#L160))  

### `first_line`

**py function** · `public` · [lines 524–530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L524-L530)

```python
def first_line(argv):
```

*undocumented.*

**Used by** (1): `candidate_environment` in [pre-release-check.py](scripts-pre-release-check_py) ([L640](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L640))  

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

**Used by** (1): `run` in [pre-release-check.py](scripts-pre-release-check_py) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L570))  
**Calls** (1): [`timestamp`](scripts-pre-release-check_py)  

### `Runner`

**class** · `public` · [lines 548–581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L548-L581)

```python
class Runner:
```

Runs make steps sequentially, logging each one and printing one status line.

**Used by** (1): `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1143))  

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

**Calls** (1): [`run_logged`](scripts-pre-release-check_py)  
**Exercised by tests** (4): `test_gap_diagnostic_is_preserved_and_path_normalized` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L109)), `test_crash_and_timeout_are_tool_failures` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L116)), `test_build_uses_the_corpus_as_source_root` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L232)), `test_measure_records_gaps_from_the_untruncated_diagnostic` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L399))  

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

**Used by** (1): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L602](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L602))  
**Calls** (2): [`CheckError`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py)  

### `load_reference`

**py function** · `public` · [lines 600–614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L600-L614)

```python
def load_reference(ref):
```

Read the production CSVs, provenance and HTTP results from the reference.

**Used by** (1): `prepare` in [pre-release-check.py](scripts-pre-release-check_py) ([L1147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1147))  
**Calls** (6): [`git`](scripts-pre-release-check_py), [`parse_exercism_tsv`](scripts-pre-release-check_py), [`parse_http_csv`](scripts-pre-release-check_py), [`parse_key_values`](scripts-pre-release-check_py), [`parse_suite_csv`](scripts-pre-release-check_py), [`read_reference`](scripts-pre-release-check_py)  

### `parse_key_values`

**py function** · `public` · [lines 617–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L617-L619)

```python
def parse_key_values(text):
```

*undocumented.*

**Used by** (2): `load_reference` in [pre-release-check.py](scripts-pre-release-check_py) ([L612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L612)), `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1069](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1069))  

### `changed_sources`

**py function** · `public` · [lines 622–630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L622-L630)

```python
def changed_sources(metadata, suite, names):
```

Cases whose current source hash differs from the measured production input.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1056](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1056))  

### `candidate_environment`

**py function** · `public` · [lines 636–648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L636-L648)

```python
def candidate_environment(rows):
```

The candidate machine and toolchain, in the provenance JSON's vocabulary.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1060](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1060))  
**Calls** (1): [`first_line`](scripts-pre-release-check_py)  

### `override_mismatches`

**py function** · `public` · [lines 651–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L651-L652)

```python
def override_mismatches():
```

*undocumented.*

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1062))  

### `round_paths`

**py function** · `public` · [lines 655–657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L655-L657)

```python
def round_paths(work_dir, rounds):
```

*undocumented.*

**Used by** (4): `measure_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L665)), `measured_cases` in [pre-release-check.py](scripts-pre-release-check_py) ([L679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L679)), `aggregate_suites` in [pre-release-check.py](scripts-pre-release-check_py) ([L782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L782)), `write_metadata` in [pre-release-check.py](scripts-pre-release-check_py) ([L945](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L945))  

### `measure_suites`

**py function** · `public` · [lines 660–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L660-L673)

```python
def measure_suites(runner, work_dir, rounds):
```

Run every Native × JVM round; return False on the first failing round.

Each round retains its measured executables under `work_dir/artifacts` (#657).

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1015))  
**Calls** (1): [`round_paths`](scripts-pre-release-check_py)  

### `measured_cases`

**py function** · `public` · [lines 676–680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L676-L680)

```python
def measured_cases(work_dir, rounds):
```

Map (round label, suite) to the benchmark names measured in that round.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L751))  
**Calls** (2): [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `compiler_path`

**py function** · `public` · [lines 683–685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L683-L685)

```python
def compiler_path():
```

The measured compiler; PRE_RELEASE_COMPILER replaces it in tests.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L748))  

### `read_artifact_manifest`

**py function** · `public` · [lines 688–697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L688-L697)

```python
def read_artifact_manifest(store):
```

Rows of `store/manifest.tsv`; CheckError when absent or of another schema.

**Used by** (1): `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L726))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `check_retained_executable`

**py function** · `public` · [lines 700–716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L700-L716)

```python
def check_retained_executable(store, row, verified):
```

Raise unless the copy retained for `row` exists with its recorded hash.

`verified` maps each already checked hash to its size, so a deduplicated
executable is hashed once.

**Used by** (1): `verify_artifacts` in [pre-release-check.py](scripts-pre-release-check_py) ([L739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L739))  
**Calls** (1): [`CheckError`](scripts-pre-release-check_py)  

### `verify_artifacts`

**py function** · `public` · [lines 719–743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L719-L743)

```python
def verify_artifacts(store, measured, compiler_sha):
```

Summary of the measured-executable store, or CheckError without provenance.

Every benchmark of `measured` ((round, suite) to names) needs exactly one
manifest row built by `compiler_sha` whose retained copy, unless omitted by the
storage budget, still has its recorded SHA-256.

**Used by** (1): `retain_measured_executables` in [pre-release-check.py](scripts-pre-release-check_py) ([L750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L750))  
**Calls** (3): [`CheckError`](scripts-pre-release-check_py), [`check_retained_executable`](scripts-pre-release-check_py), [`read_artifact_manifest`](scripts-pre-release-check_py)  

### `retain_measured_executables`

**py function** · `public` · [lines 746–756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L746-L756)

```python
def retain_measured_executables(state, work_dir):
```

Verify the executables of every measured round into `state`; False on failure.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1018))  
**Calls** (4): [`CheckError`](scripts-pre-release-check_py), [`compiler_path`](scripts-pre-release-check_py), [`measured_cases`](scripts-pre-release-check_py), [`verify_artifacts`](scripts-pre-release-check_py)  

### `measure_http`

**py function** · `public` · [lines 759–762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L759-L762)

```python
def measure_http(runner, work_dir):
```

*undocumented.*

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1022](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1022))  
**Calls** (1): [`raw`](scripts-pre-release-check_py)  

### `exercism_paths`

**py function** · `public` · [lines 765–766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L765-L766)

```python
def exercism_paths(work_dir):
```

*undocumented.*

**Used by** (3): `measure_exercism` in [pre-release-check.py](scripts-pre-release-check_py) ([L773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L773)), `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L912)), `judge_exercism_reports` in [pre-release-check.py](scripts-pre-release-check_py) ([L1040](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1040))  

### `measure_exercism`

**py function** · `public` · [lines 769–777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L769-L777)

```python
def measure_exercism(runner, work_dir):
```

Compile every Exercism scope into a private report; False on the first failure.

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L1008](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1008))  
**Calls** (1): [`exercism_paths`](scripts-pre-release-check_py)  

### `aggregate_suites`

**py function** · `public` · [lines 780–794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L780-L794)

```python
def aggregate_suites(work_dir, rounds):
```

Per-case medians: the official aggregator for ten rounds, Python medians otherwise.

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1053))  
**Calls** (3): [`median_rounds`](scripts-pre-release-check_py), [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `metric_label`

**py function** · `public` · [lines 800–804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L800-L804)

```python
def metric_label(column):
```

*undocumented.*

**Used by** (1): `finding_line` in [pre-release-check.py](scripts-pre-release-check_py) ([L809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L809))  

### `finding_line`

**py function** · `public` · [lines 807–811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L807-L811)

```python
def finding_line(f):
```

*undocumented.*

**Used by** (1): `print_summary` in [pre-release-check.py](scripts-pre-release-check_py) ([L896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L896))  
**Calls** (1): [`metric_label`](scripts-pre-release-check_py)  

### `totals_table`

**py function** · `public` · [lines 814–825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L814-L825)

```python
def totals_table(reference, candidate, names_by_suite):
```

*undocumented.*

**Used by** (1): `judge` in [pre-release-check.py](scripts-pre-release-check_py) ([L1071](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1071))  
**Calls** (2): [`aggregate`](scripts-pre-release-check_py), [`note_for`](scripts-pre-release-check_py)  

### `render_report`

**py function** · `public` · [lines 828–852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L828-L852)

```python
def render_report(context):
```

Markdown report with the verdict, stages, totals and every finding.

**Used by** (1): `finish` in [pre-release-check.py](scripts-pre-release-check_py) ([L1076](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1076))  
**Calls** (2): [`artifacts_section`](scripts-pre-release-check_py), [`exercism_section`](scripts-pre-release-check_py)  

### `artifacts_section`

**py function** · `public` · [lines 855–863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L855-L863)

```python
def artifacts_section(artifacts):
```

Report lines describing the retained measured executables (#657).

**Used by** (1): `render_report` in [pre-release-check.py](scripts-pre-release-check_py) ([L844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L844))  

### `exercism_section`

**py function** · `public` · [lines 866–874](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L866-L874)

```python
def exercism_section(exercism):
```

Report lines for the Exercism totals, blockers and per-case table.

**Used by** (1): `render_report` in [pre-release-check.py](scripts-pre-release-check_py) ([L843](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L843))  

### `print_summary`

**py function** · `public` · [lines 877–897](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L877-L897)

```python
def print_summary(context, work_dir):
```

Compact console summary: verdict, counts and the first regressions or failures.

**Used by** (1): `finish` in [pre-release-check.py](scripts-pre-release-check_py) ([L1079](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1079))  
**Calls** (1): [`finding_line`](scripts-pre-release-check_py)  

### `publish`

**py function** · `public` · [lines 903–926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L903-L926)

```python
def publish(work_dir, state, reference, runner):
```

Copy the candidate results into the published paths and regenerate the page.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1187))  
**Calls** (6): [`CheckError`](scripts-pre-release-check_py), [`exercism_paths`](scripts-pre-release-check_py), [`parse_page_data`](scripts-pre-release-check_py), [`stale_mentions`](scripts-pre-release-check_py), [`update_totals_rows`](scripts-pre-release-check_py), [`write_metadata`](scripts-pre-release-check_py)  

### `stale_mentions`

**py function** · `public` · [lines 929–937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L929-L937)

```python
def stale_mentions(reference):
```

Prose that still cites the replaced production commits; reviewed by hand.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L926))  
**Calls** (1): [`git`](scripts-pre-release-check_py)  

### `write_metadata`

**py function** · `public` · [lines 940–981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L940-L981)

```python
def write_metadata(work_dir, state, reference):
```

Provenance JSON for the newly published Native × JVM medians.

**Used by** (1): `publish` in [pre-release-check.py](scripts-pre-release-check_py) ([L910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L910))  
**Calls** (2): [`parse_suite_csv`](scripts-pre-release-check_py), [`round_paths`](scripts-pre-release-check_py)  

### `now_utc`

**py function** · `public` · [lines 987–988](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L987-L988)

```python
def now_utc():
```

*undocumented.*

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L995))  

### `run_measurements`

**py function** · `public` · [lines 991–1027](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L991-L1027)

```python
def run_measurements(args, runner, work_dir):
```

Tests then measurements; returns the persisted state of the run.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1164))  
**Calls** (7): [`format_affinity`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py), [`measure_exercism`](scripts-pre-release-check_py), [`measure_http`](scripts-pre-release-check_py), [`measure_suites`](scripts-pre-release-check_py), [`now_utc`](scripts-pre-release-check_py), [`retain_measured_executables`](scripts-pre-release-check_py)  

### `format_affinity`

**py function** · `public` · [lines 1030–1032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1030-L1032)

```python
def format_affinity():
```

*undocumented.*

**Used by** (1): `run_measurements` in [pre-release-check.py](scripts-pre-release-check_py) ([L998](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L998))  

### `judge_exercism_reports`

**py function** · `public` · [lines 1035–1048](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1035-L1048)

```python
def judge_exercism_reports(state, reference, work_dir):
```

Exercism findings and report tables, or ([], None) when the stage did not run.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1172))  
**Calls** (6): [`exercism_blockers`](scripts-pre-release-check_py), [`exercism_detail`](scripts-pre-release-check_py), [`exercism_paths`](scripts-pre-release-check_py), [`exercism_table`](scripts-pre-release-check_py), [`judge_exercism`](scripts-pre-release-check_py), [`parse_exercism_tsv`](scripts-pre-release-check_py)  

### `judge`

**py function** · `public` · [lines 1051–1072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1051-L1072)

```python
def judge(state, reference, work_dir, factor):
```

Findings, environment mismatches and the suite totals table of one run.

**Used by** (2): `(top level)` in [pre-release-check.py](scripts-pre-release-check_py) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L31)), `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1171))  
**Calls** (11): [`aggregate_suites`](scripts-pre-release-check_py), [`candidate_environment`](scripts-pre-release-check_py), [`changed_sources`](scripts-pre-release-check_py), [`comparable_cases`](scripts-pre-release-check_py), [`environment_mismatches`](scripts-pre-release-check_py), [`judge_http`](scripts-pre-release-check_py), [`judge_suite`](scripts-pre-release-check_py), [`override_mismatches`](scripts-pre-release-check_py), [`parse_http_csv`](scripts-pre-release-check_py), [`parse_key_values`](scripts-pre-release-check_py), [`totals_table`](scripts-pre-release-check_py)  

### `finish`

**py function** · `public` · [lines 1075–1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1075-L1080)

```python
def finish(context, work_dir):
```

*undocumented.*

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1169))  
**Calls** (2): [`print_summary`](scripts-pre-release-check_py), [`render_report`](scripts-pre-release-check_py)  

### `base_context`

**py function** · `public` · [lines 1083–1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1083-L1090)

```python
def base_context(args, state, reference):
```

*undocumented.*

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1167))  

### `publication_blocker`

**py function** · `public` · [lines 1093–1103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1093-L1103)

```python
def publication_blocker(args, context, state):
```

Why the run cannot be published, or None.

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1182))  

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

**Used by** (1): `main` in [pre-release-check.py](scripts-pre-release-check_py) ([L1157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1157))  
**Calls** (3): [`Runner`](scripts-pre-release-check_py), [`git`](scripts-pre-release-check_py), [`load_reference`](scripts-pre-release-check_py)  

### `main`

**py function** · `public` · [lines 1153–1194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pre-release-check.py#L1153-L1194)

```python
def main(argv):
```

*undocumented.*

**Calls** (11): [`CheckError`](scripts-pre-release-check_py), [`base_context`](scripts-pre-release-check_py), [`color_enabled`](scripts-pre-release-check_py), [`decide`](scripts-pre-release-check_py), [`finish`](scripts-pre-release-check_py), [`judge`](scripts-pre-release-check_py), [`judge_exercism_reports`](scripts-pre-release-check_py), [`prepare`](scripts-pre-release-check_py), [`publication_blocker`](scripts-pre-release-check_py), [`publish`](scripts-pre-release-check_py), [`run_measurements`](scripts-pre-release-check_py)
