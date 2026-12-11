# `examples/protobuffer/equivalence-gate.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [examples/protobuffer](examples-protobuffer) · **Source:** [equivalence-gate.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh) · **Language:** Shell · **Lines:** 156 · **Functions:** 9 (6 documented)

## Overview

Equivalence gate for the Protobuf server-driven UI example (#334).

Builds examples/protobuffer/server.clj with the native compiler, runs the same
source on Clojure/JVM through the jvm/ adapters, and proves that both runtimes
answer every route identically before any performance comparison:

- /health, /v2/screen and /v2/screen/details: same status, same
Content-Type, CORS, Cache-Control and X-Content-Type-Options headers, and
byte-identical bodies (cmp plus SHA-256);
- both screen payloads decode as native_ui.v2.UiScreen with protoc;
- unknown paths (404) and a wrong method (405): same status and body.

The native server runs under an address-space ulimit and every server under a
hard timeout, so a runaway process cannot exhaust the machine. The script exits
non-zero on the first difference.

Requirements: cargo (or an existing compiler binary), java, the Clojure CLI,
curl and protoc. Runs on demand, not in CI.

Usage: examples/protobuffer/equivalence-gate.sh [--native-bin PATH] [--out DIR]

## At a glance

- **Defines:** 9 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L46) | shell function | `cleanup` | *undocumented* |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L52) | shell function | `port_in_use` | *undocumented* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L58) | shell function | `build_native` | Build the native server. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L68) | shell function | `wait_ready` | Wait until GET /health answers on $1, or fail after about 60 s. |
| [78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L78) | shell function | `start_servers` | *undocumented* |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L94) | shell function | `fetch` | Fetch $3 with method $2 from port $1 into <out>/<port>-<name>.{h,bin}. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L102) | shell function | `normalized_headers` | Print the status line and the compared headers in a case-insensitive, order-independent form. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L110) | shell function | `compare_route` | Compare one route between both runtimes; fail on any difference. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L136) | shell function | `decode_screens` | Both runtimes must emit a payload that decodes with the published schema. |

## Items

### `cleanup`

**shell function** · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L46-L49)

```bash
cleanup()
```

*undocumented.*

### `port_in_use`

**shell function** · [lines 52–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L52-L54)

```bash
port_in_use()
```

*undocumented.*

**Used by** (1): `start_servers` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L81))  

### `build_native`

**shell function** · [lines 58–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L58-L65)

```bash
build_native()
```

Build the native server. The CLI writes its temporary object next to the
output name, so build inside the output directory with a bare name (#339).

**Used by** (1): `(top level)` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L147))  

### `wait_ready`

**shell function** · [lines 68–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L68-L76)

```bash
wait_ready()
```

Wait until GET /health answers on $1, or fail after about 60 s.

### `start_servers`

**shell function** · [lines 78–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L78-L91)

```bash
start_servers()
```

*undocumented.*

**Used by** (1): `(top level)` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L148))  
**Calls** (1): [`port_in_use`](examples-protobuffer-equivalence-gate_sh)  

### `fetch`

**shell function** · [lines 94–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L94-L98)

```bash
fetch()
```

Fetch $3 with method $2 from port $1 into <out>/<port>-<name>.{h,bin}.

**Used by** (1): `compare_route` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L112))  

### `normalized_headers`

**shell function** · [lines 102–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L102-L107)

```bash
normalized_headers()
```

Print the status line and the compared headers in a case-insensitive,
order-independent form.

**Used by** (1): `compare_route` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L115))  

### `compare_route`

**shell function** · [lines 110–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L110-L133)

```bash
compare_route()
```

Compare one route between both runtimes; fail on any difference.

**Used by** (1): `(top level)` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L149))  
**Calls** (2): [`fetch`](examples-protobuffer-equivalence-gate_sh), [`normalized_headers`](examples-protobuffer-equivalence-gate_sh)  

### `decode_screens`

**shell function** · [lines 136–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L136-L145)

```bash
decode_screens()
```

Both runtimes must emit a payload that decodes with the published schema.

**Used by** (1): `(top level)` in [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) ([L152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/equivalence-gate.sh#L152))
