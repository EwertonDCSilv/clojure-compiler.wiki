# `src/compiler/clojure-native-cli/tests/diagnostic_lines.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [diagnostic_lines.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs) · **Language:** Rust · **Lines:** 44 · **Functions:** 2 (2 documented)

## Overview

Diagnostics locate lines ended by LF, CR, or CRLF, as Clojure's
`LineNumberingPushbackReader` does.

## At a glance

- **Defines:** 2 fn, 1 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L8) | fn | `write_source` | Writes `source` to a fresh directory and returns the file path. |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L21) | fn | `read_failure` | Reads `path` and returns the diagnostic output of the failed read. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L32) | test | `diagnostics_in_cr_only_and_crlf_sources_point_at_the_right_line` | *test; its name states the checked behavior* |

## Items

### `write_source`

**fn** · `private` · [lines 8–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L8-L18)

```rust
fn write_source(name: &str, source: &str) -> PathBuf
```

Writes `source` to a fresh directory and returns the file path.

### `read_failure`

**fn** · `private` · [lines 21–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L21-L29)

```rust
fn read_failure(path: &PathBuf) -> String
```

Reads `path` and returns the diagnostic output of the failed read.

**Exercised by tests** (1): `diagnostics_in_cr_only_and_crlf_sources_point_at_the_right_line` in [diagnostic_lines.rs](clojure-native-cli-tests-diagnostic_lines_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L36))  

### `diagnostics_in_cr_only_and_crlf_sources_point_at_the_right_line`

**test** · `private` · [lines 32–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/tests/diagnostic_lines.rs#L32-L44)

```rust
fn diagnostics_in_cr_only_and_crlf_sources_point_at_the_right_line()
```

*test; its name states the checked behavior.*

**Calls** (1): [`read_failure`](clojure-native-cli-tests-diagnostic_lines_rs)
