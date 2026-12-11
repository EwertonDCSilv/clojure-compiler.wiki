# `src/compiler/clojure-native-cli/src/resources.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [resources.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs) · **Language:** Rust · **Lines:** 145 · **Functions:** 7 (7 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L23) | type | `Resources` | Embedded resource names mapped to their UTF-8 contents, ordered by name so the generated form is deterministic. |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L33) | fn | `resource_forms` | Reads every declared root and returns the initialization form, or no form when no resource was found. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L53) | fn | `read_root` | The resources below `root`, named relative to it. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L74) | fn | `collect_files` | Appends the regular files below `dir` to `files`, recursively. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L98) | fn | `resource_name` | The resource name of `file` below `root`: its relative path with `/` separators. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L109) | fn | `read_text` | The content of resource `name` stored at `file`, which must be UTF-8. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L116) | fn | `init_source` | The Clojure source of the form that installs `resources` in the core. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L129) | fn | `string_literal` | `text` as a Clojure string literal. |

## Items

### `Resources`

**type** · `pub(in ::resources)` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L23)

```rust
type Resources = BTreeMap<String, String>;
```

Embedded resource names mapped to their UTF-8 contents, ordered by name so
the generated form is deterministic.

### `resource_forms`

**fn** · `pub(crate)` · [lines 33–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L33-L50)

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

### `read_root`

**fn** · `pub(in ::resources)` · [lines 53–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L53-L70)

```rust
fn read_root(root: &Path) -> Result<Vec<(String, String)>, String>
```

The resources below `root`, named relative to it.

### `collect_files`

**fn** · `pub(in ::resources)` · [lines 74–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L74-L90)

```rust
fn collect_files(dir: &Path, files: &mut Vec<PathBuf>) -> Result<(), String>
```

Appends the regular files below `dir` to `files`, recursively. Symbolic
links are kept only when they point to a regular file.

### `resource_name`

**fn** · `pub(in ::resources)` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L98-L106)

```rust
fn resource_name(root: &Path, file: &Path) -> Result<String, String>
```

The resource name of `file` below `root`: its relative path with `/`
separators.

#### Errors

When a path component is not valid UTF-8 or `file` is not below `root`.

### `read_text`

**fn** · `pub(in ::resources)` · [lines 109–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L109-L113)

```rust
fn read_text(file: &Path, name: &str) -> Result<String, String>
```

The content of resource `name` stored at `file`, which must be UTF-8.

### `init_source`

**fn** · `pub(in ::resources)` · [lines 116–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L116-L125)

```rust
fn init_source(resources: &Resources) -> String
```

The Clojure source of the form that installs `resources` in the core.

### `string_literal`

**fn** · `pub(in ::resources)` · [lines 129–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/resources.rs#L129-L140)

```rust
fn string_literal(text: &str) -> String
```

`text` as a Clojure string literal. Only `\` and `"` need escapes: the reader
keeps every other character of a string literal, line breaks included.
