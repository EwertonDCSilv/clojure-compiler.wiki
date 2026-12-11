# `src/compiler/clojure-reader/tests/fuzz.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests](clojure-reader-tests) · **Source:** [fuzz.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs) · **Language:** Rust · **Lines:** 126 · **Functions:** 4 (4 documented)

## Overview

Lexical, Unicode and structural fuzzing of the reader (#89).

Every input, valid or not, must be read without a panic, within
`invariants::READ_TIMEOUT`, with spans inside the input and inside their
parent forms, and with the same result through the incremental API.

- `regression_corpus_replays_cleanly` replays every file under
  `tests/fuzz-corpus/`. Add an input there when the fuzzer finds a bug.
- `generated_and_mutated_inputs_keep_the_reader_invariants` runs
  `CLJN_READER_FUZZ_ITERATIONS` cases (default 2000) from
  `CLJN_READER_FUZZ_SEED` (default fixed). Each case derives its own seed,
  so a reported seed reproduces one failure with
  `CLJN_READER_FUZZ_SEED=<seed> CLJN_READER_FUZZ_ITERATIONS=1`.

Half of the cases come from the grammar generator; the other half mutate a
level-A conformance input. The reader takes `&str`: invalid UTF-8 is
rejected before reading, where the CLI loads a file with `read_to_string`,
so byte-level fuzzing applies to the C runtime reader instead
(`make fuzz-runtime-reader`).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L37) | fn | `setting` | Reads a numeric environment setting, accepting decimal or `0x` hexadecimal. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L49) | fn | `files` | Lists the files of `dir` whose names end with `suffix`, sorted, recursively. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L67) | fn | `crate_dir` | Directory of the crate, the root of the corpus paths. |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L72) | test | `regression_corpus_replays_cleanly` | *test; its name states the checked behavior* |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L84) | test | `generated_and_mutated_inputs_keep_the_reader_invariants` | *test; its name states the checked behavior* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L117) | fn | `assert_balanced` | Requires both accepted and rejected inputs once a run is large enough, so the fuzzer keeps exercising the reading and the diagnostic paths. |

## Items

### `setting`

**fn** · `private` · [lines 37–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L37-L46)

```rust
fn setting(name: &str, default: u64) -> u64
```

Reads a numeric environment setting, accepting decimal or `0x` hexadecimal.

### `files`

**fn** · `private` · [lines 49–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L49-L64)

```rust
fn files(dir: &Path, suffix: &str) -> Vec<PathBuf>
```

Lists the files of `dir` whose names end with `suffix`, sorted, recursively.

### `crate_dir`

**fn** · `private` · [lines 67–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L67-L69)

```rust
fn crate_dir() -> PathBuf
```

Directory of the crate, the root of the corpus paths.

### `regression_corpus_replays_cleanly`

**test** · `private` · [lines 72–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L72-L81)

```rust
fn regression_corpus_replays_cleanly()
```

*test; its name states the checked behavior.*

### `generated_and_mutated_inputs_keep_the_reader_invariants`

**test** · `private` · [lines 84–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L84-L113)

```rust
fn generated_and_mutated_inputs_keep_the_reader_invariants()
```

*test; its name states the checked behavior.*

### `assert_balanced`

**fn** · `private` · [lines 117–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/fuzz.rs#L117-L126)

```rust
fn assert_balanced(read: u64, iterations: u64)
```

Requires both accepted and rejected inputs once a run is large enough, so
the fuzzer keeps exercising the reading and the diagnostic paths.
