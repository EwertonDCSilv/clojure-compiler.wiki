# `scripts/fuzz-runtime-reader.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [fuzz-runtime-reader.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/fuzz-runtime-reader.sh) · **Language:** Shell · **Lines:** 39 · **Functions:** 0 (0 documented)

## Overview

libFuzzer harness for the runtime EDN reader behind read-string (#89).

Usage: scripts/fuzz-runtime-reader.sh [max_total_time_seconds]
Requires clang with libFuzzer; without it the run is skipped. The harness runs
under ASan and UBSan from a fresh seed corpus in a temporary directory. Set
FUZZ_DETECT_LEAKS=1 to enable LeakSanitizer. A single input that runs longer
than 10 seconds is reported as a hang. New-function symbolization is off
(-print_funcs=0) because it can stall without llvm-symbolizer.
