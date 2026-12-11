# `src/compiler/clojure-codegen/runtime/runtime_all.c`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/runtime](clojure-codegen-runtime) · **Source:** [runtime_all.c](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/runtime/runtime_all.c) · **Language:** C · **Lines:** 35 · **Functions:** 0 (0 documented)

## Overview

Ordered native runtime amalgamation.

ABI: include order must match RUNTIME_MODULES in clojure-codegen/src/lib.rs.
Fragments depend on prior internal declarations and are not compiled as
independent translation units.
