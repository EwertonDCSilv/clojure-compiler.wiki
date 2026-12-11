# `src/compiler/clojure-codegen/runtime.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen](clojure-codegen) · **Source:** [runtime.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime.c) · **Language:** C · **Lines:** 9 · **Functions:** 0 (0 documented)

## Overview

Compatibility entry point for compiling the native runtime directly.

The Rust backend embeds the same ordered fragments into one temporary C file.
Including runtime_all.c here preserves the same translation-unit visibility,
layouts, and ABI for C harnesses.
