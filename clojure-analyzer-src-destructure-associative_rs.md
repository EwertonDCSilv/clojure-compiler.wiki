# `src/compiler/clojure-analyzer/src/destructure/associative.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src/destructure](clojure-analyzer-src-destructure) · **Source:** [associative.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs) · **Language:** Rust · **Lines:** 226 · **Functions:** 10 (10 documented)

## Overview

Associative (map) binding-pattern grammar.

`parse` turns one map pattern into a [`MapPlan`]: the optional `:as` name
and, in source order, every binding target with the key form it reads and
its `:or` default. It follows the Clojure 1.12.5 `destructure` grammar:

- `:keys`, `:strs`, and their namespaced forms (`:x/keys`) take a vector of
  symbols (`:keys` also accepts keywords); each becomes a simple local read
  with a keyword or string key;
- `:as` takes a simple symbol and `:or` a map from simple symbols to default
  forms; each may appear once;
- any other entry is `binding-form key-form`, recursing through the caller.

`:syms` needs native symbol values and is rejected with E0100 until issue
#214. Other keywords on the left side are rejected with E0110, as the JVM
spec rejects them. Defaults are plain forms: the emitter passes them as the
third argument of `get`, so they are evaluated even when the key is present,
exactly as on the JVM.

## At a glance

- **Defines:** 1 enum, 9 fn, 1 method, 2 struct
- **Used by:** [host_classes.rs](clojure-analyzer-src-host_classes_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (26), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (9), [lib.rs](clojure-diagnostics-src-lib_rs) (7), [lib.rs](clojure-span-src-lib_rs) (5), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L27) | struct | `MapPlan` | The resolved reads of one map pattern. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L35) | struct | `MapEntry` | One binding target of a map pattern and the lookup that feeds it. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L46) | enum | `Family` | Which key family a `:keys`-like entry produces. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L57) | fn | `parse` | Parses `entries` of a map pattern into a `MapPlan`. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L86) | method | `MapEntry::with_default` | Attaches the `:or` default named by a simple-symbol target. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L97) | fn | `once` | Rejects a second `:as` or `:or` entry at its key. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L108) | fn | `as_name` | Validates the `:as` operand. |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L119) | fn | `or_map` | Validates the `:or` operand, a map from simple symbols to default forms. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L136) | fn | `family` | Classifies `:keys`/`:strs` (optionally namespaced); `:syms` is unsupported. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L152) | fn | `named_entries` | Expands one `:keys`/`:strs` vector into simple-local entries. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L173) | fn | `named_entry` | Builds the local and key for one `:keys`/`:strs` element. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L211) | fn | `explicit` | An explicit `binding-form key-form` entry; the caller validates the target. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L220) | fn | `local_name` | The simple name of a symbol target, used to match `:or` entries. |

## Items

### `MapPlan`

**struct** · `pub(in ::destructure)` · [lines 27–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L27-L32)

```rust
pub(super) struct MapPlan<'f>
```

The resolved reads of one map pattern.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L57))  
**Calls** (2): [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `whole` | The simple symbol bound to the whole value, from `:as`. |
| `entries` | Binding targets in source order. |

### `MapEntry`

**struct** · `pub(in ::destructure)` · [lines 35–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L35-L42)

```rust
pub(super) struct MapEntry
```

One binding target of a map pattern and the lookup that feeds it.

**Used by** (6): `MapPlan` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L31)), `(top level)` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L84)), `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L152)), `named_entry` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L173)), `explicit` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L211)), `MAP_ENTRY` in [host_classes.rs](clojure-analyzer-src-host_classes_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/host_classes.rs#L213))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `ring_codec_base64_tokenizer_and_map_entry_are_registered` in [mod.rs](clojure-analyzer-tests-unit-host_classes-mod_rs) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/host_classes/mod.rs#L378))  

| Member | Description |
| --- | --- |
| `target` | A simple symbol, or a nested vector/map pattern for explicit entries. |
| `key` | The key form passed to `get`; keywords and strings for `:keys`/`:strs`. |
| `default` | The `:or` default form for a simple-symbol target, if any. |

### `Family`

**enum** · `pub(in ::destructure::associative)` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L46-L49)

```rust
enum Family
```

Which key family a `:keys`-like entry produces.

**Used by** (3): `family` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L136)), `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L152)), `named_entry` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L173))  

| Member | Description |
| --- | --- |
| `Keys` | — |
| `Strs` | — |

### `parse`

**fn** · `pub(in ::destructure)` · [lines 57–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L57-L82)

```rust
pub(super) fn parse(entries: &[(SForm, SForm)]) -> Result<MapPlan<'_>, Diagnostic>
```

Parses `entries` of a map pattern into a `MapPlan`.

#### Errors

Returns E0110 at the offending entry for a malformed pattern and E0100 at
`:syms` entries.

**Calls** (16): [`MapPlan`](clojure-analyzer-src-destructure-associative_rs), [`as_name`](clojure-analyzer-src-destructure-associative_rs), [`explicit`](clojure-analyzer-src-destructure-associative_rs), [`family`](clojure-analyzer-src-destructure-associative_rs), [`named_entries`](clojure-analyzer-src-destructure-associative_rs), [`once`](clojure-analyzer-src-destructure-associative_rs), [`or_map`](clojure-analyzer-src-destructure-associative_rs), [`with_default`](clojure-analyzer-src-destructure-associative_rs), [`is_keyword`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `MapEntry::with_default`

**method** · `pub(in ::destructure::associative)` · in `impl MapEntry` · [lines 86–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L86-L93)

```rust
fn with_default(mut self, defaults: &[(SForm, SForm)]) -> Self
```

Attaches the `:or` default named by a simple-symbol target.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L79))  
**Calls** (3): [`local_name`](clojure-analyzer-src-destructure-associative_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `once`

**fn** · `pub(in ::destructure::associative)` · [lines 97–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L97-L105)

```rust
fn once<T>(key: &SForm, previous: Option<T>, value: T) -> Result<T, Diagnostic>
```

Rejects a second `:as` or `:or` entry at its key.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L63))  
**Calls** (3): [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `as_name`

**fn** · `pub(in ::destructure::associative)` · [lines 108–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L108-L116)

```rust
fn as_name(operand: &SForm) -> Result<&SForm, Diagnostic>
```

Validates the `:as` operand.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L63))  
**Calls** (4): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `or_map`

**fn** · `pub(in ::destructure::associative)` · [lines 119–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L119-L133)

```rust
fn or_map(operand: &SForm) -> Result<&[(SForm, SForm)], Diagnostic>
```

Validates the `:or` operand, a map from simple symbols to default forms.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L65))  
**Calls** (6): [`is_local_name`](clojure-analyzer-src-destructure-pattern_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `family`

**fn** · `pub(in ::destructure::associative)` · [lines 136–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L136-L149)

```rust
fn family(left: &SForm) -> Result<Option<Family>, Diagnostic>
```

Classifies `:keys`/`:strs` (optionally namespaced); `:syms` is unsupported.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L66))  
**Calls** (5): [`Family`](clojure-analyzer-src-destructure-associative_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `named_entries`

**fn** · `pub(in ::destructure::associative)` · [lines 152–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L152-L167)

```rust
fn named_entries(left: &SForm, family: Family, right: &SForm) -> Result<Vec<MapEntry>, Diagnostic>
```

Expands one `:keys`/`:strs` vector into simple-local entries.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L67))  
**Calls** (10): [`Family`](clojure-analyzer-src-destructure-associative_rs), [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`named_entry`](clojure-analyzer-src-destructure-associative_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `named_entry`

**fn** · `pub(in ::destructure::associative)` · [lines 173–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L173-L208)

```rust
fn named_entry(item: &SForm, family: Family, group: Option<&str>) -> Result<MapEntry, Diagnostic>
```

Builds the local and key for one `:keys`/`:strs` element.

A qualified element keeps its own namespace; otherwise a namespaced family
(`:x/keys`) supplies the key namespace. The local is always the simple name.

**Used by** (1): `named_entries` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L165))  
**Calls** (11): [`Family`](clojure-analyzer-src-destructure-associative_rs), [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`malformed`](clojure-analyzer-src-destructure-pattern_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `explicit`

**fn** · `pub(in ::destructure::associative)` · [lines 211–217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L211-L217)

```rust
fn explicit(target: &SForm, key: &SForm) -> MapEntry
```

An explicit `binding-form key-form` entry; the caller validates the target.

**Used by** (1): `parse` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L74))  
**Calls** (2): [`MapEntry`](clojure-analyzer-src-destructure-associative_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `local_name`

**fn** · `pub(in ::destructure::associative)` · [lines 220–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L220-L225)

```rust
fn local_name(form: &SForm) -> Option<&str>
```

The simple name of a symbol target, used to match `:or` entries.

**Used by** (1): `with_default` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/destructure/associative.rs#L87))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)
