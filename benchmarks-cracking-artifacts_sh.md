# `benchmarks/cracking/artifacts.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [benchmarks/cracking](benchmarks-cracking) · **Source:** [artifacts.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh) · **Language:** Shell · **Lines:** 98 · **Functions:** 6 (6 documented)

## Overview

Retention of measured native executables for run.sh (#657).

Sourced by run.sh, which serves the cracking, Cormen and Exercism suites. When
CLJN_BENCHMARK_ARTIFACT_DIR is set, each executable is hashed after its build
and before it runs, copied once into $dir/elf/<sha256> (identical bytes from
other cases or rounds are deduplicated), and described by one row of
$dir/manifest.tsv. Without that variable nothing is hashed or retained.

CLJN_BENCHMARK_ARTIFACT_ROUND labels the rows (default `-`).
CLJN_BENCHMARK_ARTIFACT_MAX_MB bounds $dir/elf (default 2048). A copy that would
exceed it is not made and its row says `omitted-budget`; it never fails a case.
A stored copy whose bytes no longer match its name fails the case instead.
The store has no expiry of its own: it lives as long as its directory.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L25) | shell function | `artifact_sha256` | SHA-256 of file $1 in lowercase hex. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L30) | shell function | `artifact_build_id` | GNU build ID of ELF $1, or `unavailable` when the linker emitted none. |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L39) | shell function | `artifact_init` | Prepares the store and the run-wide columns: $1 is the compiler, $2 the suite name, $3 the mode, $4 the scale, $5 the Cranelift level, $6 the IR mode, $7 the e… |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L56) | shell function | `artifact_retain` | Copies executable $1 with hash $2 into the store unless present or over budget. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L77) | shell function | `artifact_record` | Appends one tab-separated manifest row made of the arguments, writing the header first when the manifest is new. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L87) | shell function | `artifact_capture` | Retains executable $2 of benchmark $1 built from $3 (scaled input $4) by the command in the remaining arguments, before it runs. |

## Items

### `artifact_sha256`

**shell function** · [lines 25–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L25-L27)

```bash
artifact_sha256()
```

SHA-256 of file $1 in lowercase hex.

### `artifact_build_id`

**shell function** · [lines 30–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L30-L34)

```bash
artifact_build_id()
```

GNU build ID of ELF $1, or `unavailable` when the linker emitted none.

### `artifact_init`

**shell function** · [lines 39–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L39-L52)

```bash
artifact_init()
```

Prepares the store and the run-wide columns: $1 is the compiler, $2 the suite name,
$3 the mode, $4 the scale, $5 the Cranelift level, $6 the IR mode, $7 the experiment.
Returns 1 when the store cannot be created or the limit is invalid.

### `artifact_retain`

**shell function** · [lines 56–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L56-L73)

```bash
artifact_retain()
```

Copies executable $1 with hash $2 into the store unless present or over budget.
Prints retained, deduplicated or omitted-budget; returns 1 on a corrupt copy.

### `artifact_record`

**shell function** · [lines 77–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L77-L83)

```bash
artifact_record()
```

Appends one tab-separated manifest row made of the arguments, writing the
header first when the manifest is new.

### `artifact_capture`

**shell function** · [lines 87–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/benchmarks/cracking/artifacts.sh#L87-L98)

```bash
artifact_capture()
```

Retains executable $2 of benchmark $1 built from $3 (scaled input $4) by the
command in the remaining arguments, before it runs. Returns 1 on failure.
