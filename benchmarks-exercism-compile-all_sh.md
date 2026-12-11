# `benchmarks/exercism/compile-all.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/exercism](benchmarks-exercism) · **Source:** [compile-all.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh) · **Language:** Shell · **Lines:** 307 · **Functions:** 5 (5 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 5 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L13) | shell function | `usage` | Prints the Portuguese usage text. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L97) | shell function | `cleanup` | Removes the temporary output directory on exit. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L111) | shell function | `categorize` | Prints the failure category of compiler message $1; source line $2 marks a misplaced defn as a destructuring failure. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L159) | shell function | `sanitize_field` | Prints $1 with tabs and line breaks replaced by spaces, as one TSV field. |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L165) | shell function | `source_role` | Prints the role of exercism file $1 from its path: reference, concept, generator, test, source, project or other. |

## Items

### `usage`

**shell function** · [lines 13–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L13-L27)

```bash
usage()
```

Prints the Portuguese usage text.

### `cleanup`

**shell function** · [lines 97–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L97-L101)

```bash
cleanup()
```

Removes the temporary output directory on exit.

### `categorize`

**shell function** · [lines 111–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L111-L156)

```bash
categorize()
```

Prints the failure category of compiler message $1; source line $2 marks a
misplaced defn as a destructuring failure.

**Used by** (1): `(top level)` in [compile-all.sh](benchmarks-exercism-compile-all_sh) ([L285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L285))  

### `sanitize_field`

**shell function** · [lines 159–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L159-L161)

```bash
sanitize_field()
```

Prints $1 with tabs and line breaks replaced by spaces, as one TSV field.

**Used by** (1): `(top level)` in [compile-all.sh](benchmarks-exercism-compile-all_sh) ([L286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L286))  

### `source_role`

**shell function** · [lines 165–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L165-L176)

```bash
source_role()
```

Prints the role of exercism file $1 from its path: reference, concept,
generator, test, source, project or other.

**Used by** (1): `(top level)` in [compile-all.sh](benchmarks-exercism-compile-all_sh) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/exercism/compile-all.sh#L218))
