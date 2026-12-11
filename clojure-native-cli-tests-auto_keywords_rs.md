# `src/compiler/clojure-native-cli/tests/auto_keywords.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [auto_keywords.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs) · **Language:** Rust · **Lines:** 120 · **Functions:** 5 (0 documented)

## Overview

CLI contracts for static-source auto-keywords and per-file namespace isolation.

## At a glance

- **Defines:** 5 fn, 5 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L10) | fn | `new` | *undocumented* |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L21) | fn | `write` | *undocumented* |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L25) | fn | `command` | *undocumented* |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L38) | fn | `run` | *undocumented* |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L56) | fn | `drop` | *undocumented* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L62) | test | `read_resolves_namespace_and_both_alias_kinds_without_loading_libraries` | *test; its name states the checked behavior* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L77) | test | `build_alias_only_declaration_needs_no_dependency_file` | *test; its name states the checked behavior* |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L87) | test | `build_dependency_and_entry_resolve_their_own_namespaces` | *test; its name states the checked behavior* |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L98) | test | `unknown_alias_reports_the_keyword_source_location` | *test; its name states the checked behavior* |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L110) | test | `read_without_namespace_uses_explicit_user_default` | *test; its name states the checked behavior* |

## Items

### `new`

**fn** · `private` · [lines 10–19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L10-L19)

```rust
fn new() -> Self
```

*undocumented.*

### `write`

**fn** · `private` · [lines 21–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L21-L23)

```rust
fn write(&self, file: &str, source: &str)
```

*undocumented.*

### `command`

**fn** · `private` · [lines 25–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L25-L36)

```rust
fn command(&self, mode: &str) -> Output
```

*undocumented.*

### `run`

**fn** · `private` · [lines 38–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L38-L52)

```rust
fn run(&self) -> String
```

*undocumented.*

### `drop`

**fn** · `private` · [lines 56–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L56-L58)

```rust
fn drop(&mut self)
```

*undocumented.*

### `read_resolves_namespace_and_both_alias_kinds_without_loading_libraries`

**test** · `private` · [lines 62–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L62-L74)

```rust
fn read_resolves_namespace_and_both_alias_kinds_without_loading_libraries()
```

*test; its name states the checked behavior.*

### `build_alias_only_declaration_needs_no_dependency_file`

**test** · `private` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L77-L84)

```rust
fn build_alias_only_declaration_needs_no_dependency_file()
```

*test; its name states the checked behavior.*

### `build_dependency_and_entry_resolve_their_own_namespaces`

**test** · `private` · [lines 87–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L87-L95)

```rust
fn build_dependency_and_entry_resolve_their_own_namespaces()
```

*test; its name states the checked behavior.*

### `unknown_alias_reports_the_keyword_source_location`

**test** · `private` · [lines 98–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L98-L107)

```rust
fn unknown_alias_reports_the_keyword_source_location()
```

*test; its name states the checked behavior.*

### `read_without_namespace_uses_explicit_user_default`

**test** · `private` · [lines 110–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/auto_keywords.rs#L110-L120)

```rust
fn read_without_namespace_uses_explicit_user_default()
```

*test; its name states the checked behavior.*
