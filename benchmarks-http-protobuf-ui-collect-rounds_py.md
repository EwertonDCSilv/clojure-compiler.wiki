# `benchmarks/http/protobuf-ui/collect-rounds.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/http/protobuf-ui](benchmarks-http-protobuf-ui) · **Source:** [collect-rounds.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py) · **Language:** Python · **Lines:** 133 · **Functions:** 7 (7 documented)

## Overview

Collect the round directories written by round.sh into rounds.csv (#353).

Usage: collect-rounds.py RESULTS_DIR OUTPUT_CSV

Each `<runtime>/c<connections>-r<round>/` directory holds `round.json`, the wrk
report (`http.txt`), cgroup `cpu.stat` before/after the window and memory
snapshots. A round is valid when the scope saw no OOM kill, no `memory.max`
event and no swap, ran exactly one server process and served the reference
payload before and after the load. `connection_mode` is the client mode
(`keep-alive` or `close`, #679); rounds recorded before the field used wrk's
default keep-alive requests. Exits with status 1 when the directory has
no rounds or any round is invalid, so a refresh never publishes a bad run.

## At a glance

- **Defines:** 7 py function
- **Entry points** (public or exported): `latency_ms`, `parse_wrk`, `key_values`, `invalid_reasons`, `round_row`, `csv_value`, `main`

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L31) | py function | `latency_ms` | A wrk latency token such as `4.08ms` in milliseconds, or None. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L37) | py function | `parse_wrk` | Request count, duration, percentiles and error counters of a wrk report. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L54) | py function | `key_values` | `name value` (or `Name: value kB`) integer pairs of a snapshot file. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L64) | py function | `invalid_reasons` | Why a round must not be published; empty for a valid round. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L72) | py function | `round_row` | The CSV row of one round directory. |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L101) | py function | `csv_value` | Format one CSV cell: floats rounded to three decimals. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L106) | py function | `main` | Write every round under `results_dir` to `output_csv`, sorted by connection mode, concurrency, configuration and round; return 1 when there is no round or any… |

## Items

### `latency_ms`

**py function** · `public` · [lines 31–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L31-L34)

```python
def latency_ms(token):
```

A wrk latency token such as `4.08ms` in milliseconds, or None.

**Used by** (1): `parse_wrk` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L44))  

### `parse_wrk`

**py function** · `public` · [lines 37–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L37-L51)

```python
def parse_wrk(text):
```

Request count, duration, percentiles and error counters of a wrk report.

**Used by** (1): `round_row` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L75))  
**Calls** (1): [`latency_ms`](benchmarks-http-protobuf-ui-collect-rounds_py)  

### `key_values`

**py function** · `public` · [lines 54–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L54-L61)

```python
def key_values(path):
```

`name value` (or `Name: value kB`) integer pairs of a snapshot file.

**Used by** (1): `round_row` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L76))  

### `invalid_reasons`

**py function** · `public` · [lines 64–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L64-L69)

```python
def invalid_reasons(meta, swap_max):
```

Why a round must not be published; empty for a valid round.

**Used by** (2): `round_row` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L84)), `main` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L120))  

### `round_row`

**py function** · `public` · [lines 72–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L72-L98)

```python
def round_row(directory):
```

The CSV row of one round directory.

**Used by** (1): `main` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L111))  
**Calls** (3): [`invalid_reasons`](benchmarks-http-protobuf-ui-collect-rounds_py), [`key_values`](benchmarks-http-protobuf-ui-collect-rounds_py), [`parse_wrk`](benchmarks-http-protobuf-ui-collect-rounds_py)  

### `csv_value`

**py function** · `public` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L101-L103)

```python
def csv_value(value):
```

Format one CSV cell: floats rounded to three decimals.

**Used by** (1): `main` in [collect-rounds.py](benchmarks-http-protobuf-ui-collect-rounds_py) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L119))  

### `main`

**py function** · `public` · [lines 106–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/benchmarks/http/protobuf-ui/collect-rounds.py#L106-L125)

```python
def main(results_dir, output_csv):
```

Write every round under `results_dir` to `output_csv`, sorted by connection
mode, concurrency, configuration and round; return 1 when there is no round
or any round is invalid.

**Calls** (3): [`csv_value`](benchmarks-http-protobuf-ui-collect-rounds_py), [`invalid_reasons`](benchmarks-http-protobuf-ui-collect-rounds_py), [`round_row`](benchmarks-http-protobuf-ui-collect-rounds_py)
