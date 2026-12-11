# `src/compiler/clojure-native-cli/tests/gc_frames.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [gc_frames.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs) · **Language:** Rust · **Lines:** 107 · **Functions:** 4 (1 documented)

## Overview

End-to-end contracts for generated shadow-stack frame restoration.

## At a glance

- **Defines:** 4 fn, 2 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L6) | fn | `cli` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L10) | fn | `have_cc` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L19) | fn | `build_native` | Compiles `source` into a fresh temporary directory and returns that directory together with the native executable path. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L41) | fn | `build_and_run` | *undocumented* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L52) | test | `rootless_allocating_function_releases_its_gc_frame` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L72) | test | `inline_frame_entry_still_reports_shadow_stack_overflow` | *test; its name states the checked behavior* |

## Items

### `cli`

**fn** · `private` · [lines 6–8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L6-L8)

```rust
fn cli() -> PathBuf
```

*undocumented.*

### `have_cc`

**fn** · `private` · [lines 10–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L10-L15)

```rust
fn have_cc() -> bool
```

*undocumented.*

### `build_native`

**fn** · `private` · [lines 19–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L19-L39)

```rust
fn build_native(name: &str, source: &str) -> (PathBuf, PathBuf)
```

Compiles `source` into a fresh temporary directory and returns that
directory together with the native executable path.

**Exercised by tests** (2): `build_and_run` in [gc_frames.rs](clojure-native-cli-tests-gc_frames_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L42)), `inline_frame_entry_still_reports_shadow_stack_overflow` in [gc_frames.rs](clojure-native-cli-tests-gc_frames_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L85))  

### `build_and_run`

**fn** · `private` · [lines 41–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L41-L49)

```rust
fn build_and_run(name: &str, source: &str) -> String
```

*undocumented.*

**Calls** (1): [`build_native`](clojure-native-cli-tests-gc_frames_rs)  

### `rootless_allocating_function_releases_its_gc_frame`

**test** · `private` · [lines 52–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L52-L69)

```rust
fn rootless_allocating_function_releases_its_gc_frame()
```

*test; its name states the checked behavior.*

### `inline_frame_entry_still_reports_shadow_stack_overflow`

**test** · `private` · [lines 72–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/gc_frames.rs#L72-L107)

```rust
fn inline_frame_entry_still_reports_shadow_stack_overflow()
```

*test; its name states the checked behavior.*

**Calls** (1): [`build_native`](clojure-native-cli-tests-gc_frames_rs)
