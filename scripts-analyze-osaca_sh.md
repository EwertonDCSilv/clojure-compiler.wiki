# `scripts/analyze-osaca.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [analyze-osaca.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh) · **Language:** Shell · **Lines:** 583 · **Functions:** 10 (10 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 10 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L73) | shell function | `usage` | Prints the Portuguese usage text. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L146) | shell function | `die` | Prints `ERRO:` and the message on stderr, then exits with status 1. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L152) | shell function | `warn` | Prints `AVISO:` and the message on stderr. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L157) | shell function | `info` | Prints a blank line and a `==>` section header. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L163) | shell function | `require_command` | Exits through `die` when command $1 is not on PATH. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L168) | shell function | `sanitize_name` | Prints $1 with each run of characters outside [A-Za-z0-9._-] replaced by `_`. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L174) | shell function | `cleanup_objdump_to_att` | Turns objdump listing $1 into plain AT&T assembly in $2 for OSACA: drops symbol headers, addresses, symbolic targets, comments and blank lines. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L188) | shell function | `extract_function` | Disassembles symbol $1 of $BIN in AT&T syntax into $2. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L202) | shell function | `extract_addresses` | Disassembles $BIN from address $1 to $2 in AT&T syntax into $3. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L219) | shell function | `extract_common_callees` | Disassembles each known runtime helper defined in $BIN into directory $1, as raw and cleaned listings, and lists the missing ones. |

## Items

### `usage`

**shell function** · [lines 73–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L73-L143)

```bash
usage()
```

Prints the Portuguese usage text.

### `die`

**shell function** · [lines 146–149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L146-L149)

```bash
die()
```

Prints `ERRO:` and the message on stderr, then exits with status 1.

### `warn`

**shell function** · [lines 152–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L152-L154)

```bash
warn()
```

Prints `AVISO:` and the message on stderr.

### `info`

**shell function** · [lines 157–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L157-L160)

```bash
info()
```

Prints a blank line and a `==>` section header.

### `require_command`

**shell function** · [lines 163–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L163-L165)

```bash
require_command()
```

Exits through `die` when command $1 is not on PATH.

### `sanitize_name`

**shell function** · [lines 168–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L168-L170)

```bash
sanitize_name()
```

Prints $1 with each run of characters outside [A-Za-z0-9._-] replaced by `_`.

### `cleanup_objdump_to_att`

**shell function** · [lines 174–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L174-L185)

```bash
cleanup_objdump_to_att()
```

Turns objdump listing $1 into plain AT&T assembly in $2 for OSACA: drops
symbol headers, addresses, symbolic targets, comments and blank lines.

### `extract_function`

**shell function** · [lines 188–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L188-L199)

```bash
extract_function()
```

Disassembles symbol $1 of $BIN in AT&T syntax into $2.

### `extract_addresses`

**shell function** · [lines 202–215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L202-L215)

```bash
extract_addresses()
```

Disassembles $BIN from address $1 to $2 in AT&T syntax into $3.

### `extract_common_callees`

**shell function** · [lines 219–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca.sh#L219-L241)

```bash
extract_common_callees()
```

Disassembles each known runtime helper defined in $BIN into directory $1,
as raw and cleaned listings, and lists the missing ones.
