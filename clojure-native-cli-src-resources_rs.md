# `src/compiler/clojure-native-cli/src/resources.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [resources.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs) · **Language:** Rust · **Lines:** 145 · **Functions:** 7 (7 documented)

## Overview

Build-time resource roots for `clojure.java.io/resource` (#409).

`build --resource-path DIR` (repeatable) declares directories whose regular
files become embedded resources. Each file is named by its path relative to
its root, with `/` separators; for a name present in several roots, the first
declared root wins, as on a JVM classpath. The contents must be UTF-8 text and
are read once at build time, so the executable never reads the roots again.

The result is one generated form, `(clojure.core/__cljn-resources-init! {...})`,
which the CLI places right after the compiled core and before every dependency
and the entry namespace, so any top-level lookup already sees the full set.
Without roots, or with roots holding no file, no form is generated and every
lookup returns nil. Symbolic links to files are followed; symbolic links to
directories are skipped, which rules out traversal cycles.

## At a glance

- **Defines:** 7 fn, 1 type
- **Used by:** [main.rs](clojure-native-cli-src-main_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-value-src-lib_rs) (3), [lib.rs](clojure-reader-src-lib_rs) (1), [lib.rs](clojure-syntax-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) (7)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L23) | type | `Resources` | Embedded resource names mapped to their UTF-8 contents, ordered by name so the generated form is deterministic. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L33) | fn | `resource_forms` | Reads every declared root and returns the initialization form, or no form when no resource was found. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L53) | fn | `read_root` | The resources below `root`, named relative to it. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L74) | fn | `collect_files` | Appends the regular files below `dir` to `files`, recursively. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L98) | fn | `resource_name` | The resource name of `file` below `root`: its relative path with `/` separators. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L109) | fn | `read_text` | The content of resource `name` stored at `file`, which must be UTF-8. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L116) | fn | `init_source` | The Clojure source of the form that installs `resources` in the core. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L129) | fn | `string_literal` | `text` as a Clojure string literal. |

## Items

### `Resources`

**type** · `pub(in ::resources)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L23)

```rust
type Resources = BTreeMap<String, String>;
```

Embedded resource names mapped to their UTF-8 contents, ordered by name so
the generated form is deterministic.

**Used by** (2): `resource_forms` in [resources.rs](clojure-native-cli-src-resources_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L37)), `init_source` in [resources.rs](clojure-native-cli-src-resources_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L116))  
**Exercised by tests** (1): `generated_form_reads_back_as_the_resource_map` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L45))  

### `resource_forms`

**fn** · `pub(crate)` · [lines 33–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L33-L50)

```rust
pub(crate) fn resource_forms(
    roots: &[PathBuf],
    sources: &mut SourceMap,
) -> Result<Vec<SForm>, String>
```

Reads every declared root and returns the initialization form, or no form
when no resource was found. The generated source is registered in `sources`
so reader diagnostics can be rendered.

#### Errors

A Portuguese message for a root that is not a directory, an unreadable file
or directory, a non-UTF-8 file name or content, or an internal reader error.

**Used by** (1): `core_forms` in [main.rs](clojure-native-cli-src-main_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L196))  
**Calls** (6): [`Resources`](clojure-native-cli-src-resources_rs), [`init_source`](clojure-native-cli-src-resources_rs), [`read_root`](clojure-native-cli-src-resources_rs), [`read_all`](clojure-reader-src-lib_rs), [`SourceMap`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `the_first_root_wins_and_empty_roots_generate_no_form` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L79))  

### `read_root`

**fn** · `pub(in ::resources)` · [lines 53–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L53-L70)

```rust
fn read_root(root: &Path) -> Result<Vec<(String, String)>, String>
```

The resources below `root`, named relative to it.

**Used by** (1): `resource_forms` in [resources.rs](clojure-native-cli-src-resources_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L39))  
**Calls** (5): [`collect_files`](clojure-native-cli-src-resources_rs), [`read_text`](clojure-native-cli-src-resources_rs), [`resource_name`](clojure-native-cli-src-resources_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `missing_roots_and_binary_files_are_rejected` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L92)), `symlinks_to_files_are_followed_and_to_directories_skipped` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L109))  

### `collect_files`

**fn** · `pub(in ::resources)` · [lines 74–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L74-L90)

```rust
fn collect_files(dir: &Path, files: &mut Vec<PathBuf>) -> Result<(), String>
```

Appends the regular files below `dir` to `files`, recursively. Symbolic
links are kept only when they point to a regular file.

**Used by** (1): `read_root` in [resources.rs](clojure-native-cli-src-resources_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L61))  

### `resource_name`

**fn** · `pub(in ::resources)` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L98-L106)

```rust
fn resource_name(root: &Path, file: &Path) -> Result<String, String>
```

The resource name of `file` below `root`: its relative path with `/`
separators.

#### Errors

When a path component is not valid UTF-8 or `file` is not below `root`.

**Used by** (1): `read_root` in [resources.rs](clojure-native-cli-src-resources_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L65))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `names_are_relative_slash_separated_paths` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L66))  

### `read_text`

**fn** · `pub(in ::resources)` · [lines 109–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L109-L113)

```rust
fn read_text(file: &Path, name: &str) -> Result<String, String>
```

The content of resource `name` stored at `file`, which must be UTF-8.

**Used by** (1): `read_root` in [resources.rs](clojure-native-cli-src-resources_rs) ([L66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L66))  

### `init_source`

**fn** · `pub(in ::resources)` · [lines 116–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L116-L125)

```rust
fn init_source(resources: &Resources) -> String
```

The Clojure source of the form that installs `resources` in the core.

**Used by** (1): `resource_forms` in [resources.rs](clojure-native-cli-src-resources_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L46))  
**Calls** (4): [`Resources`](clojure-native-cli-src-resources_rs), [`string_literal`](clojure-native-cli-src-resources_rs), [`map`](clojure-span-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `generated_form_reads_back_as_the_resource_map` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L52))  

### `string_literal`

**fn** · `pub(in ::resources)` · [lines 129–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L129-L140)

```rust
fn string_literal(text: &str) -> String
```

`text` as a Clojure string literal. Only `\` and `"` need escapes: the reader
keeps every other character of a string literal, line breaks included.

**Used by** (1): `init_source` in [resources.rs](clojure-native-cli-src-resources_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/resources.rs#L119))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `string_literals_escape_only_backslash_and_quote` in [mod.rs](clojure-native-cli-tests-unit-resources-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/resources/mod.rs#L38))
