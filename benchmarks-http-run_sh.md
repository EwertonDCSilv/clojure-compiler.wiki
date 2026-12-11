# `benchmarks/http/run.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/http](benchmarks-http) · **Source:** [run.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh) · **Language:** Shell · **Lines:** 245 · **Functions:** 3 (0 documented)

## Overview

ADR-0013 Gate 6 — HTTP benchmark orchestrator (Native vs Clojure/JVM Pedestal).

Drives the compiled cljn.pedestal.* connector and the pinned upstream Pedestal
http-kit connector through one identical load client, proves both serve
byte-identical responses, and records timing over several repetitions. The
benchmark is versioned separately from the language conformance suite and the
Cracking/Cormen/Exercism performance catalog (ADR-0013 §12) and touches no
runtime code, so it cannot affect those results.

It needs a JVM, the Clojure CLI, and network access to Clojars/Maven Central to
resolve Pedestal, so — like the manual JVM conformance oracle — it runs on
demand and not in CI. Results are committed under results/.

Usage: benchmarks/http/run.sh [--reps N] [--requests N] [--warmup N] [--out DIR]

## At a glance

- **Defines:** 3 shell function

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L58) | shell function | `free_port` | *undocumented* |
| [62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L62) | shell function | `wait_ready` | *undocumented* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L85) | shell function | `run_client` | *undocumented* |

## Items

### `free_port`

**shell function** · [lines 58–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L58-L60)

```bash
free_port()
```

*undocumented.*

**Used by** (1): `(top level)` in [run.sh](benchmarks-http-run_sh) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L109))  

### `wait_ready`

**shell function** · [lines 62–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L62-L69)

```bash
wait_ready()
```

*undocumented.*

### `run_client`

**shell function** · [lines 85–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L85-L88)

```bash
run_client()
```

*undocumented.*

**Used by** (1): `(top level)` in [run.sh](benchmarks-http-run_sh) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/http/run.sh#L100))
