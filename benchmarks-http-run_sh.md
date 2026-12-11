# `benchmarks/http/run.sh`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/http](benchmarks-http) · **Source:** [run.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh) · **Language:** Shell · **Lines:** 248 · **Functions:** 3 (3 documented)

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
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L59) | shell function | `free_port` | Prints a free loopback TCP port. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L64) | shell function | `wait_ready` | Polls /greet on port $1 for up to ten seconds; fails if it never answers. |
| [88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L88) | shell function | `run_client` | Runs the JVM load client against port $1. |

## Items

### `free_port`

**shell function** · [lines 59–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L59-L61)

```bash
free_port()
```

Prints a free loopback TCP port.

**Used by** (1): `(top level)` in [run.sh](benchmarks-http-run_sh) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L112))  

### `wait_ready`

**shell function** · [lines 64–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L64-L71)

```bash
wait_ready()
```

Polls /greet on port $1 for up to ten seconds; fails if it never answers.

### `run_client`

**shell function** · [lines 88–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L88-L91)

```bash
run_client()
```

Runs the JVM load client against port $1.

**Used by** (1): `(top level)` in [run.sh](benchmarks-http-run_sh) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/run.sh#L103))
