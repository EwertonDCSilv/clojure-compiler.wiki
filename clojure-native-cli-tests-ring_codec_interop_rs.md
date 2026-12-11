# `src/compiler/clojure-native-cli/tests/ring_codec_interop.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [ring_codec_interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs) · **Language:** Rust · **Lines:** 78 · **Functions:** 1 (1 documented)

## Overview

Native-only contracts of the ring.util.codec host members (#452, #453).

The JVM-matched results are covered by the conformance cases
`e.java_interop.ring_codec_bytes` and `e.java_interop.ring_codec_tokens`;
these tests cover where the native registry deliberately differs from the
JVM: only UTF-8 is a supported charset, the Charset value prints without an
identity hash, and byte arrays are the only native arrays.

## At a glance

- **Defines:** 1 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L14) | fn | `run` | Builds `source` in an isolated directory and runs it, returning whether it succeeded with its stdout and stderr. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L41) | test | `only_utf_8_is_a_supported_charset` | *test; its name states the checked behavior* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L66) | test | `byte_arrays_are_the_only_native_arrays` | *test; its name states the checked behavior* |

## Items

### `run`

**fn** · `private` · [lines 14–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L14-L38)

```rust
fn run(name: &str, source: &str) -> (bool, String, String)
```

Builds `source` in an isolated directory and runs it, returning whether it
succeeded with its stdout and stderr.

### `only_utf_8_is_a_supported_charset`

**test** · `private` · [lines 41–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L41-L63)

```rust
fn only_utf_8_is_a_supported_charset()
```

*test; its name states the checked behavior.*

### `byte_arrays_are_the_only_native_arrays`

**test** · `private` · [lines 66–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/ring_codec_interop.rs#L66-L78)

```rust
fn byte_arrays_are_the_only_native_arrays()
```

*test; its name states the checked behavior.*
