# `scripts/refresh-http-benchmark-page.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [refresh-http-benchmark-page.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/refresh-http-benchmark-page.sh) · **Language:** Shell · **Lines:** 92 · **Functions:** 0 (0 documented)

## Overview

Measure the Protobuf HTTP server Native × JVM and refresh its published results,
SVG charts and project-page data (#353, epic #333).

Sequence: test the chart renderer, build the compiler and the native server
(`--opt-level speed --ir-opt safe`), prove both runtimes answer identically
(equivalence gate), run paired rounds at 32 connections in alternating order
plus a concurrency sweep, collect rounds.csv (failing on any invalid round),
then publish it with environment metadata and regenerate the charts.

Environment (defaults in brackets):
HTTP_BENCH_ROUNDS [5]  HTTP_BENCH_SECONDS [30]  HTTP_BENCH_SWEEP ["1 8 128"]
HTTP_BENCH_SWEEP_SECONDS [20]  HTTP_BENCH_WORK_DIR [target/http-benchmark-page.*]
SERVER_CPUS, WRK_CPUS, MEMORY_MAX, WARMUP_SECONDS: passed to round.sh
MAKE_BIN, CLI_BINARY, JVM_CLASSPATH, HTTP_BENCH_ROUND, HTTP_BENCH_COLLECTOR,
HTTP_BENCH_GATE, HTTP_BENCH_RESULTS_DIR: overrides used by the script's test.
Requires systemd user scopes (cgroup v2), taskset, wrk, nstat, curl, java, the
Clojure CLI and protoc. Runs on demand, not in CI.
