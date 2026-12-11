# `src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/tests/unit/host_classes](clojure-analyzer-tests-unit-host_classes) · **Source:** [mod.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs) · **Language:** Rust · **Lines:** 384 · **Functions:** 0 (0 documented)

## Overview

Unit tests for host_classes.rs.

## At a glance

- **Defines:** 21 test
- **Depends on:** [host_classes.rs](clojure-analyzer-src-host_classes_rs) (41), [lib.rs](clojure-span-src-lib_rs) (4), [associative.rs](clojure-analyzer-src-destructure-associative_rs) (1), [interop.rs](clojure-analyzer-src-interop_rs) (1), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L9) | test | `string_resolves_by_short_and_qualified_name_only` | *test; its name states the checked behavior* |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L23) | test | `string_builder_is_registered_with_both_constructors` | *test; its name states the checked behavior* |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L31) | test | `instance_methods_are_matched_by_name_and_arity` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L43) | test | `every_registered_member_has_a_compiled_core_function` | *test; its name states the checked behavior* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L72) | test | `throwable_hierarchy_resolves_short_names_in_java_lang_only` | *test; its name states the checked behavior* |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L96) | test | `subclasses_follow_the_registered_superclass_chain` | *test; its name states the checked behavior* |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L124) | test | `throwable_constructors_share_a_family_and_members_are_inherited` | *test; its name states the checked behavior* |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L140) | test | `every_throwable_class_is_known_to_the_compiled_core` | *test; its name states the checked behavior* |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L152) | test | `class_object_and_thread_members_are_registered` | *test; its name states the checked behavior* |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L166) | test | `compiler_is_a_default_import_with_its_char_map_field` | *test; its name states the checked behavior* |
| [181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L181) | test | `persistent_queue_needs_import_and_has_its_empty_field` | *test; its name states the checked behavior* |
| [191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L191) | test | `slf4j_classes_need_import_and_cover_the_pedestal_log_members` | *test; its name states the checked behavior* |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L211) | test | `pattern_registers_the_adr_0022_members_and_its_exception` | *test; its name states the checked behavior* |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L224) | test | `writer_registers_write_flush_close_and_needs_an_import` | *test; its name states the checked behavior* |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L236) | test | `java_io_views_extend_their_stream_roots` | *test; its name states the checked behavior* |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L258) | test | `java_nio_buffers_and_channels_are_registered` | *test; its name states the checked behavior* |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L277) | test | `ring_string_members_and_long_value_of_are_registered` | *test; its name states the checked behavior* |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L291) | test | `piped_streams_get_bytes_and_execution_exception_are_registered` | *test; its name states the checked behavior* |
| [307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L307) | test | `java_io_file_has_the_ring_members_and_separator_fields` | *test; its name states the checked behavior* |
| [325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L325) | test | `ring_codec_byte_and_charset_members_are_registered` | *test; its name states the checked behavior* |
| [364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L364) | test | `ring_codec_base64_tokenizer_and_map_entry_are_registered` | *test; its name states the checked behavior* |

## Items

### `string_resolves_by_short_and_qualified_name_only`

**test** · `private` · [lines 9–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L9-L20)

```rust
fn string_resolves_by_short_and_qualified_name_only()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`short_name`](clojure-analyzer-src-host_classes_rs), [`map`](clojure-span-src-lib_rs)  

### `string_builder_is_registered_with_both_constructors`

**test** · `private` · [lines 23–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L23-L28)

```rust
fn string_builder_is_registered_with_both_constructors()
```

*test; its name states the checked behavior.*

**Calls** (1): [`find_class`](clojure-analyzer-src-host_classes_rs)  

### `instance_methods_are_matched_by_name_and_arity`

**test** · `private` · [lines 31–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L31-L40)

```rust
fn instance_methods_are_matched_by_name_and_arity()
```

*test; its name states the checked behavior.*

**Calls** (2): [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`member_function`](clojure-analyzer-src-host_classes_rs)  

### `every_registered_member_has_a_compiled_core_function`

**test** · `private` · [lines 43–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L43-L69)

```rust
fn every_registered_member_has_a_compiled_core_function()
```

*test; its name states the checked behavior.*

**Calls** (4): [`member_function`](clojure-analyzer-src-host_classes_rs), [`registry`](clojure-analyzer-src-host_classes_rs), [`short_name`](clojure-analyzer-src-host_classes_rs), [`static_field_function`](clojure-analyzer-src-interop_rs)  

### `throwable_hierarchy_resolves_short_names_in_java_lang_only`

**test** · `private` · [lines 72–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L72-L93)

```rust
fn throwable_hierarchy_resolves_short_names_in_java_lang_only()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`map`](clojure-span-src-lib_rs)  

### `subclasses_follow_the_registered_superclass_chain`

**test** · `private` · [lines 96–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L96-L121)

```rust
fn subclasses_follow_the_registered_superclass_chain()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`subclasses_of`](clojure-analyzer-src-host_classes_rs)  

### `throwable_constructors_share_a_family_and_members_are_inherited`

**test** · `private` · [lines 124–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L124-L137)

```rust
fn throwable_constructors_share_a_family_and_members_are_inherited()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`map`](clojure-span-src-lib_rs)  

### `every_throwable_class_is_known_to_the_compiled_core`

**test** · `private` · [lines 140–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L140-L149)

```rust
fn every_throwable_class_is_known_to_the_compiled_core()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`subclasses_of`](clojure-analyzer-src-host_classes_rs)  

### `class_object_and_thread_members_are_registered`

**test** · `private` · [lines 152–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L152-L163)

```rust
fn class_object_and_thread_members_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`map`](clojure-span-src-lib_rs)  

### `compiler_is_a_default_import_with_its_char_map_field`

**test** · `private` · [lines 166–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L166-L178)

```rust
fn compiler_is_a_default_import_with_its_char_map_field()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `persistent_queue_needs_import_and_has_its_empty_field`

**test** · `private` · [lines 181–188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L181-L188)

```rust
fn persistent_queue_needs_import_and_has_its_empty_field()
```

*test; its name states the checked behavior.*

**Calls** (1): [`find_class`](clojure-analyzer-src-host_classes_rs)  

### `slf4j_classes_need_import_and_cover_the_pedestal_log_members`

**test** · `private` · [lines 191–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L191-L208)

```rust
fn slf4j_classes_need_import_and_cover_the_pedestal_log_members()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`error`](clojure-diagnostics-src-lib_rs)  

### `pattern_registers_the_adr_0022_members_and_its_exception`

**test** · `private` · [lines 211–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L211-L221)

```rust
fn pattern_registers_the_adr_0022_members_and_its_exception()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs)  

### `writer_registers_write_flush_close_and_needs_an_import`

**test** · `private` · [lines 224–233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L224-L233)

```rust
fn writer_registers_write_flush_close_and_needs_an_import()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `java_io_views_extend_their_stream_roots`

**test** · `private` · [lines 236–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L236-L255)

```rust
fn java_io_views_extend_their_stream_roots()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`subclasses_of`](clojure-analyzer-src-host_classes_rs)  

### `java_nio_buffers_and_channels_are_registered`

**test** · `private` · [lines 258–274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L258-L274)

```rust
fn java_nio_buffers_and_channels_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (3): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs), [`subclasses_of`](clojure-analyzer-src-host_classes_rs)  

### `ring_string_members_and_long_value_of_are_registered`

**test** · `private` · [lines 277–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L277-L288)

```rust
fn ring_string_members_and_long_value_of_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `piped_streams_get_bytes_and_execution_exception_are_registered`

**test** · `private` · [lines 291–304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L291-L304)

```rust
fn piped_streams_get_bytes_and_execution_exception_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `java_io_file_has_the_ring_members_and_separator_fields`

**test** · `private` · [lines 307–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L307-L322)

```rust
fn java_io_file_has_the_ring_members_and_separator_fields()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `ring_codec_byte_and_charset_members_are_registered`

**test** · `private` · [lines 325–361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L325-L361)

```rust
fn ring_codec_byte_and_charset_members_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (2): [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  

### `ring_codec_base64_tokenizer_and_map_entry_are_registered`

**test** · `private` · [lines 364–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L364-L384)

```rust
fn ring_codec_base64_tokenizer_and_map_entry_are_registered()
```

*test; its name states the checked behavior.*

**Calls** (3): [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`find_class`](clojure-analyzer-src-host_classes_rs), [`has_instance_method`](clojure-analyzer-src-host_classes_rs)
