# `src/compiler/clojure-native-cli/src/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [src/compiler/clojure-native-cli](clojure-native-cli) · **Source:** [src/compiler/clojure-native-cli/src](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src) · **Files:** 9 · **Functions:** 503 (489 documented)

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [macroexpand/](clojure-native-cli-src-macroexpand) | 3 | 25 | 22 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) | 3960 | 435 (434 doc) | Compiled portion of clojure.core, preloaded by every `clojure-native build`. |
| [jvm_link.rs](clojure-native-cli-src-jvm_link_rs) | 157 | 6 (6 doc) | Build options and linking of the generic JVM bridge (ADR-0024, #459). |
| [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) | 400 | 14 (12 doc) | Build-time expansion of user macros (ADR-0004, issues #212 and #213). |
| [main.rs](clojure-native-cli-src-main_rs) | 466 | 10 (2 doc) | `clojure-native` command-line frontend. |
| [project.rs](clojure-native-cli-src-project_rs) | 255 | 6 (6 doc) | Offline, deterministic namespace-dependency loading for `build`. |
| [resources.rs](clojure-native-cli-src-resources_rs) | 145 | 7 (7 doc) | Build-time resource roots for `clojure.java.io/resource` (#409). |
