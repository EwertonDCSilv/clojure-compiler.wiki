# `src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [http_multi_value_headers.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs) · **Language:** Rust · **Lines:** 71 · **Functions:** 1 (1 documented)

## Overview

Multi-value response headers (#646).

A response header whose value is a vector of strings, such as several
`set-cookie` values, emits one `name: value` line per element, in vector
order and at the name's lexical position. An empty vector, a non-string
element or an element with CR, LF or NUL throws `:invalid-header`.

## At a glance

- **Defines:** 1 fn, 2 test
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L32) | fn | `run` | Builds `source` in an isolated directory, runs it with `env` and returns its stdout; the build and the run must both succeed. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L64) | test | `vector_header_values_emit_one_line_per_element` | *test; its name states the checked behavior* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L69) | test | `vector_header_values_survive_gc_stress` | *test; its name states the checked behavior* |

## Items

### `run`

**fn** · `private` · [lines 32–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L32-L61)

```rust
fn run(name: &str, source: &str, env: &[(&str, &str)]) -> String
```

Builds `source` in an isolated directory, runs it with `env` and returns its
stdout; the build and the run must both succeed.

**Calls** (1): [`iter`](clojure-value-src-lib_rs)  

### `vector_header_values_emit_one_line_per_element`

**test** · `private` · [lines 64–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L64-L66)

```rust
fn vector_header_values_emit_one_line_per_element()
```

*test; its name states the checked behavior.*

### `vector_header_values_survive_gc_stress`

**test** · `private` · [lines 69–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/http_multi_value_headers.rs#L69-L71)

```rust
fn vector_header_values_survive_gc_stress()
```

*test; its name states the checked behavior.*
