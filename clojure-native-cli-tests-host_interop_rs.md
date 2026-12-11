# `src/compiler/clojure-native-cli/tests/host_interop.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/tests](clojure-native-cli-tests) · **Source:** [host_interop.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs) · **Language:** Rust · **Lines:** 384 · **Functions:** 3 (3 documented)

## Overview

Java interop through the closed host-class registry (ADR-0021, #323).

The JVM-matched member results are covered by the conformance case
`e.java_interop.string_members`; these tests cover the native-only contracts:
E0140/E0141 build diagnostics and the catchable `:unsupported-host-call` error.

## At a glance

- **Defines:** 3 fn, 16 test

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L11) | fn | `build` | Writes `source` to an isolated directory and builds it into `app`. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L27) | fn | `build_error` | The build's stderr, which must report a failure. |
| [34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L34) | test | `an_unregistered_class_is_e0140_with_its_span` | *test; its name states the checked behavior* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L49) | test | `an_unregistered_catch_class_is_e0140_at_the_class` | *test; its name states the checked behavior* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L62) | test | `an_unregistered_member_is_e0141` | *test; its name states the checked behavior* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L73) | test | `an_unsupported_receiver_throws_a_catchable_host_error` | *test; its name states the checked behavior* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L95) | test | `string_builder_errors_are_catchable_host_errors` | *test; its name states the checked behavior* |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L123) | fn | `run` | Builds and runs `source`, returning its stdout and stderr; the build must succeed. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L139) | test | `throwables_print_without_native_frames` | *test; its name states the checked behavior* |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L159) | test | `native_exception_rules_hold_for_plain_values_and_unregistered_names` | *test; its name states the checked behavior* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L181) | test | `statics_and_atomic_long_follow_native_ranges_and_forms` | *test; its name states the checked behavior* |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L205) | test | `record_fields_writers_and_print_methods_have_native_error_contracts` | *test; its name states the checked behavior* |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L224) | test | `url_codecs_support_only_utf_8` | *test; its name states the checked behavior* |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L240) | test | `an_infinite_repeat_rejects_count_and_printing` | *test; its name states the checked behavior* |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L255) | test | `string_affix_tests_reject_non_string_arguments` | *test; its name states the checked behavior* |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L278) | test | `unrelated_class_methods_make_dispatch_ambiguous` | *test; its name states the checked behavior* |
| [302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L302) | test | `java_io_views_reject_other_charsets_and_a_second_unread` | *test; its name states the checked behavior* |
| [332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L332) | test | `java_nio_channels_need_native_streams_and_buffers` | *test; its name states the checked behavior* |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L361) | test | `string_replace_members_reject_mixed_and_invalid_arguments` | *test; its name states the checked behavior* |

## Items

### `build`

**fn** · `private` · [lines 11–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L11-L24)

```rust
fn build(name: &str, source: &str) -> (PathBuf, Output)
```

Writes `source` to an isolated directory and builds it into `app`.

### `build_error`

**fn** · `private` · [lines 27–31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L27-L31)

```rust
fn build_error(name: &str, source: &str) -> String
```

The build's stderr, which must report a failure.

### `an_unregistered_class_is_e0140_with_its_span`

**test** · `private` · [lines 34–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L34-L46)

```rust
fn an_unregistered_class_is_e0140_with_its_span()
```

*test; its name states the checked behavior.*

### `an_unregistered_catch_class_is_e0140_at_the_class`

**test** · `private` · [lines 49–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L49-L59)

```rust
fn an_unregistered_catch_class_is_e0140_at_the_class()
```

*test; its name states the checked behavior.*

### `an_unregistered_member_is_e0141`

**test** · `private` · [lines 62–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L62-L70)

```rust
fn an_unregistered_member_is_e0141()
```

*test; its name states the checked behavior.*

### `an_unsupported_receiver_throws_a_catchable_host_error`

**test** · `private` · [lines 73–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L73-L92)

```rust
fn an_unsupported_receiver_throws_a_catchable_host_error()
```

*test; its name states the checked behavior.*

### `string_builder_errors_are_catchable_host_errors`

**test** · `private` · [lines 95–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L95-L119)

```rust
fn string_builder_errors_are_catchable_host_errors()
```

*test; its name states the checked behavior.*

### `run`

**fn** · `private` · [lines 123–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L123-L136)

```rust
fn run(name: &str, source: &str) -> (bool, String, String)
```

Builds and runs `source`, returning its stdout and stderr; the build must
succeed.

### `throwables_print_without_native_frames`

**test** · `private` · [lines 139–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L139-L156)

```rust
fn throwables_print_without_native_frames()
```

*test; its name states the checked behavior.*

### `native_exception_rules_hold_for_plain_values_and_unregistered_names`

**test** · `private` · [lines 159–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L159-L178)

```rust
fn native_exception_rules_hold_for_plain_values_and_unregistered_names()
```

*test; its name states the checked behavior.*

### `statics_and_atomic_long_follow_native_ranges_and_forms`

**test** · `private` · [lines 181–202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L181-L202)

```rust
fn statics_and_atomic_long_follow_native_ranges_and_forms()
```

*test; its name states the checked behavior.*

### `record_fields_writers_and_print_methods_have_native_error_contracts`

**test** · `private` · [lines 205–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L205-L221)

```rust
fn record_fields_writers_and_print_methods_have_native_error_contracts()
```

*test; its name states the checked behavior.*

### `url_codecs_support_only_utf_8`

**test** · `private` · [lines 224–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L224-L237)

```rust
fn url_codecs_support_only_utf_8()
```

*test; its name states the checked behavior.*

### `an_infinite_repeat_rejects_count_and_printing`

**test** · `private` · [lines 240–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L240-L252)

```rust
fn an_infinite_repeat_rejects_count_and_printing()
```

*test; its name states the checked behavior.*

### `string_affix_tests_reject_non_string_arguments`

**test** · `private` · [lines 255–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L255-L275)

```rust
fn string_affix_tests_reject_non_string_arguments()
```

*test; its name states the checked behavior.*

### `unrelated_class_methods_make_dispatch_ambiguous`

**test** · `private` · [lines 278–299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L278-L299)

```rust
fn unrelated_class_methods_make_dispatch_ambiguous()
```

*test; its name states the checked behavior.*

### `java_io_views_reject_other_charsets_and_a_second_unread`

**test** · `private` · [lines 302–329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L302-L329)

```rust
fn java_io_views_reject_other_charsets_and_a_second_unread()
```

*test; its name states the checked behavior.*

### `java_nio_channels_need_native_streams_and_buffers`

**test** · `private` · [lines 332–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L332-L358)

```rust
fn java_nio_channels_need_native_streams_and_buffers()
```

*test; its name states the checked behavior.*

### `string_replace_members_reject_mixed_and_invalid_arguments`

**test** · `private` · [lines 361–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/host_interop.rs#L361-L384)

```rust
fn string_replace_members_reject_mixed_and_invalid_arguments()
```

*test; its name states the checked behavior.*
