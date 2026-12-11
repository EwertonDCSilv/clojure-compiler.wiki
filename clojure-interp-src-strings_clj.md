# `src/compiler/clojure-interp/src/strings.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [strings.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.clj) · **Language:** Clojure · **Lines:** 20 · **Functions:** 0 (0 documented)

## Overview

strings.clj — clojure.string/replace for the bootstrap interpreter (#429).
Loaded by strings::load_bootstrap and stored under its qualified name.
A function replacement receives the match string, or a vector of the match
and its groups when the pattern has groups, as clojure.string/replace on
the JVM; its result is converted with str.
