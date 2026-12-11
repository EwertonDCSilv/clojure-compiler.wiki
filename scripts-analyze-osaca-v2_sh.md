# `scripts/analyze-osaca-v2.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [analyze-osaca-v2.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh) · **Language:** Shell · **Lines:** 586 · **Functions:** 10 (10 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 10 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L74) | shell function | `usage` | Prints the Portuguese usage text. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L147) | shell function | `die` | Prints `ERRO:` and the message on stderr, then exits with status 1. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L153) | shell function | `warn` | Prints `AVISO:` and the message on stderr. |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L158) | shell function | `info` | Prints a blank line and a `==>` section header. |
| [164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L164) | shell function | `require_command` | Exits through `die` when command $1 is not on PATH. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L169) | shell function | `sanitize_name` | Prints $1 with each run of characters outside [A-Za-z0-9._-] replaced by `_`. |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L175) | shell function | `cleanup_objdump_to_att` | Turns objdump listing $1 into plain AT&T assembly in $2 for OSACA: drops symbol headers, addresses, symbolic targets, comments and blank lines. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L189) | shell function | `extract_function` | Disassembles symbol $1 of $BIN in AT&T syntax into $2. |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L203) | shell function | `extract_addresses` | Disassembles $BIN from address $1 to $2 in AT&T syntax into $3. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L220) | shell function | `extract_common_callees` | Disassembles each known runtime helper defined in $BIN into directory $1, as raw and cleaned listings, and lists the missing ones. |

## Items

### `usage`

**shell function** · [lines 74–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L74-L144)

```bash
usage()
```

Prints the Portuguese usage text.

### `die`

**shell function** · [lines 147–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L147-L150)

```bash
die()
```

Prints `ERRO:` and the message on stderr, then exits with status 1.

### `warn`

**shell function** · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L153-L155)

```bash
warn()
```

Prints `AVISO:` and the message on stderr.

### `info`

**shell function** · [lines 158–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L158-L161)

```bash
info()
```

Prints a blank line and a `==>` section header.

### `require_command`

**shell function** · [lines 164–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L164-L166)

```bash
require_command()
```

Exits through `die` when command $1 is not on PATH.

### `sanitize_name`

**shell function** · [lines 169–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L169-L171)

```bash
sanitize_name()
```

Prints $1 with each run of characters outside [A-Za-z0-9._-] replaced by `_`.

### `cleanup_objdump_to_att`

**shell function** · [lines 175–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L175-L186)

```bash
cleanup_objdump_to_att()
```

Turns objdump listing $1 into plain AT&T assembly in $2 for OSACA: drops
symbol headers, addresses, symbolic targets, comments and blank lines.

### `extract_function`

**shell function** · [lines 189–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L189-L200)

```bash
extract_function()
```

Disassembles symbol $1 of $BIN in AT&T syntax into $2.

### `extract_addresses`

**shell function** · [lines 203–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L203-L216)

```bash
extract_addresses()
```

Disassembles $BIN from address $1 to $2 in AT&T syntax into $3.

### `extract_common_callees`

**shell function** · [lines 220–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/analyze-osaca-v2.sh#L220-L242)

```bash
extract_common_callees()
```

Disassembles each known runtime helper defined in $BIN into directory $1,
as raw and cleaned listings, and lists the missing ones.
