# `benchmarks/http/protobuf-ui/round.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/http/protobuf-ui](benchmarks-http-protobuf-ui) · **Source:** [round.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh) · **Language:** Shell · **Lines:** 146 · **Functions:** 3 (1 documented)

## Overview

One measured round of the Protobuf HTTP server benchmark (#353, epic #333).

Starts one server in its own `systemd-run --user` scope (MemoryMax, no swap,
pinned CPUs), waits for /health, warms up, measures `GET /v2/screen` with wrk
and records memory, CPU, TCP counters and payload integrity in
<out>/<runtime>/c<concurrency>-r<round>/. The server is stopped on exit.
`collect-rounds.py` turns the round directories into rounds.csv.

Usage: round.sh RUNTIME ROUND OUT_DIR CONCURRENCY SECONDS
RUNTIME is `native` or `jvm-512`.
Environment:
NATIVE_BIN        native server binary (required for `native`)
JVM_CLASSPATH     classpath with Clojure and examples/protobuffer/jvm (`jvm-512`)
REFERENCE_SHA256  expected SHA-256 of the /v2/screen body (required)
SERVER_CPUS=2,3  WRK_CPUS=4,5,10,11  MEMORY_MAX=1G  WARMUP_SECONDS=10
CONNECTION_MODE=keep-alive (wrk reuses its connections) or close (every
request carries `Connection: close`, ADR-0025 §7, #679)
Exit status: 0 after a measured round (validity is decided by the collector),
2 for usage errors, 3 when the port is busy, 4 when the server never answers.

## At a glance

- **Defines:** 3 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L64) | shell function | `stop_server` | *undocumented* |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L97) | shell function | `snapshot` | Memory and process snapshot `$1` of the scope. |
| [134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L134) | shell function | `sha_ok` | *undocumented* |

## Items

### `stop_server`

**shell function** · [lines 64–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L64-L67)

```bash
stop_server()
```

*undocumented.*

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L68))  

### `snapshot`

**shell function** · [lines 97–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L97-L107)

```bash
snapshot()
```

Memory and process snapshot `$1` of the scope.

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L109))  

### `sha_ok`

**shell function** · [lines 134–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L134)

```bash
sha_ok() { [[ "$(sha256sum <"$1" | cut -d' ' -f1)" == "${reference_sha}" ]] && echo true || echo false; }
```

*undocumented.*

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/protobuf-ui/round.sh#L143))
