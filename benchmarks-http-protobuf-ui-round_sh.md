# `benchmarks/http/protobuf-ui/round.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/http/protobuf-ui](benchmarks-http-protobuf-ui) · **Source:** [round.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh) · **Language:** Shell · **Lines:** 148 · **Functions:** 3 (3 documented)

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
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L65) | shell function | `stop_server` | Stops the server's systemd scope and waits for its launcher. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L98) | shell function | `snapshot` | Memory and process snapshot `$1` of the scope. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L136) | shell function | `sha_ok` | Prints true when file $1 has the reference screen's SHA-256, else false. |

## Items

### `stop_server`

**shell function** · [lines 65–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L65-L68)

```bash
stop_server()
```

Stops the server's systemd scope and waits for its launcher.

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L69))  

### `snapshot`

**shell function** · [lines 98–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L98-L108)

```bash
snapshot()
```

Memory and process snapshot `$1` of the scope.

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L110))  

### `sha_ok`

**shell function** · [lines 136–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L136)

```bash
sha_ok() { [[ "$(sha256sum <"$1" | cut -d' ' -f1)" == "${reference_sha}" ]] && echo true || echo false; }
```

Prints true when file $1 has the reference screen's SHA-256, else false.

**Used by** (1): `(top level)` in [round.sh](benchmarks-http-protobuf-ui-round_sh) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/round.sh#L145))
