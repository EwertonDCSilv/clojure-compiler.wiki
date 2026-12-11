# `scripts/analyze-osaca-v2.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [analyze-osaca-v2.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh) · **Language:** Shell · **Lines:** 574 · **Functions:** 10 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 10 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L73) | shell function | `usage` | *undocumented* |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L145) | shell function | `die` | *undocumented* |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L150) | shell function | `warn` | *undocumented* |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L154) | shell function | `info` | *undocumented* |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L159) | shell function | `require_command` | *undocumented* |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L163) | shell function | `sanitize_name` | *undocumented* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L167) | shell function | `cleanup_objdump_to_att` | *undocumented* |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L180) | shell function | `extract_function` | *undocumented* |
| [193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L193) | shell function | `extract_addresses` | *undocumented* |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L208) | shell function | `extract_common_callees` | *undocumented* |

## Items

### `usage`

**shell function** · [lines 73–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L73-L143)

```bash
usage()
```

*undocumented.*

### `die`

**shell function** · [lines 145–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L145-L148)

```bash
die()
```

*undocumented.*

### `warn`

**shell function** · [lines 150–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L150-L152)

```bash
warn()
```

*undocumented.*

### `info`

**shell function** · [lines 154–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L154-L157)

```bash
info()
```

*undocumented.*

### `require_command`

**shell function** · [lines 159–161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L159-L161)

```bash
require_command()
```

*undocumented.*

### `sanitize_name`

**shell function** · [lines 163–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L163-L165)

```bash
sanitize_name()
```

*undocumented.*

### `cleanup_objdump_to_att`

**shell function** · [lines 167–178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L167-L178)

```bash
cleanup_objdump_to_att()
```

*undocumented.*

### `extract_function`

**shell function** · [lines 180–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L180-L191)

```bash
extract_function()
```

*undocumented.*

### `extract_addresses`

**shell function** · [lines 193–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L193-L206)

```bash
extract_addresses()
```

*undocumented.*

### `extract_common_callees`

**shell function** · [lines 208–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca-v2.sh#L208-L230)

```bash
extract_common_callees()
```

*undocumented.*
