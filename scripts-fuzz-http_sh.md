# `scripts/fuzz-http.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [fuzz-http.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/fuzz-http.sh) · **Language:** Shell · **Lines:** 35 · **Functions:** 0 (0 documented)

## Overview

libFuzzer harness for the strict HTTP request parser (ADR-0013 Gate 4).

Usage: scripts/fuzz-http.sh [max_total_time_seconds]
Requires clang with libFuzzer. A short run smoke-tests the target; CI runs it
continuously against the persisted corpus under src/compiler/clojure-codegen/fuzz-corpus/.
