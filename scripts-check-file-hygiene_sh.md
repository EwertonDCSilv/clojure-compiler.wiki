# `scripts/check-file-hygiene.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [check-file-hygiene.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh) · **Language:** Shell · **Lines:** 107 · **Functions:** 3 (3 documented)

## Overview

Check maintained text files without rewriting staged content.

## At a glance

- **Defines:** 3 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L20) | shell function | `is_exact_fixture_or_external` | Whether path $1 is a byte-exact fixture or pinned external source, which keeps its original whitespace. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L41) | shell function | `is_maintained_text` | Whether path $1 is maintained text whose whitespace is checked. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L56) | shell function | `report_matching_lines` | Prints the comma-separated numbers of the lines of $1 matching regex $2. |

## Items

### `is_exact_fixture_or_external`

**shell function** · [lines 20–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L20-L38)

```bash
is_exact_fixture_or_external()
```

Whether path $1 is a byte-exact fixture or pinned external source, which
keeps its original whitespace.

**Used by** (1): `(top level)` in [check-file-hygiene.sh](scripts-check-file-hygiene_sh) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L79))  

### `is_maintained_text`

**shell function** · [lines 41–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L41-L53)

```bash
is_maintained_text()
```

Whether path $1 is maintained text whose whitespace is checked.

**Used by** (1): `(top level)` in [check-file-hygiene.sh](scripts-check-file-hygiene_sh) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L79))  

### `report_matching_lines`

**shell function** · [lines 56–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L56-L60)

```bash
report_matching_lines()
```

Prints the comma-separated numbers of the lines of $1 matching regex $2.

**Used by** (1): `(top level)` in [check-file-hygiene.sh](scripts-check-file-hygiene_sh) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/check-file-hygiene.sh#L72))
