# `scripts/analyze-osaca.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [analyze-osaca.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh) · **Language:** Shell · **Lines:** 571 · **Functions:** 10 (0 documented)

## Overview

*This file has no file-level documentation comment.*

## At a glance

- **Defines:** 10 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L72) | shell function | `usage` | *undocumented* |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L144) | shell function | `die` | *undocumented* |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L149) | shell function | `warn` | *undocumented* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L153) | shell function | `info` | *undocumented* |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L158) | shell function | `require_command` | *undocumented* |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L162) | shell function | `sanitize_name` | *undocumented* |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L166) | shell function | `cleanup_objdump_to_att` | *undocumented* |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L179) | shell function | `extract_function` | *undocumented* |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L192) | shell function | `extract_addresses` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L207) | shell function | `extract_common_callees` | *undocumented* |

## Items

### `usage`

**shell function** · [lines 72–142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L72-L142)

```bash
usage()
```

*undocumented.*

### `die`

**shell function** · [lines 144–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L144-L147)

```bash
die()
```

*undocumented.*

### `warn`

**shell function** · [lines 149–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L149-L151)

```bash
warn()
```

*undocumented.*

### `info`

**shell function** · [lines 153–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L153-L156)

```bash
info()
```

*undocumented.*

### `require_command`

**shell function** · [lines 158–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L158-L160)

```bash
require_command()
```

*undocumented.*

### `sanitize_name`

**shell function** · [lines 162–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L162-L164)

```bash
sanitize_name()
```

*undocumented.*

### `cleanup_objdump_to_att`

**shell function** · [lines 166–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L166-L177)

```bash
cleanup_objdump_to_att()
```

*undocumented.*

### `extract_function`

**shell function** · [lines 179–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L179-L190)

```bash
extract_function()
```

*undocumented.*

### `extract_addresses`

**shell function** · [lines 192–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L192-L205)

```bash
extract_addresses()
```

*undocumented.*

### `extract_common_callees`

**shell function** · [lines 207–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/analyze-osaca.sh#L207-L229)

```bash
extract_common_callees()
```

*undocumented.*
