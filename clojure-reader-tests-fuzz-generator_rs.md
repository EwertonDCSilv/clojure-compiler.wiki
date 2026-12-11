# `src/compiler/clojure-reader/tests/fuzz/generator.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/fuzz](clojure-reader-tests-fuzz) · **Source:** [generator.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs) · **Language:** Rust · **Lines:** 293 · **Functions:** 11 (11 documented)

## Overview

Deterministic input generation for the reader fuzzer.

`Rng` is a xorshift64* generator, so one seed always yields the same
inputs on every platform. `generate` composes grammar fragments (tokens,
Unicode trivia, reader macros, nested collections) and `mutate` edits an
existing source at character boundaries. Nesting is bounded by

fuzzing target.

## At a glance

- **Defines:** 11 fn
- **Entry points** (public or exported): `new`, `next`, `below`, `chance`, `pick`, `generate`, `mutate`
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (4), [reader_conditional.rs](clojure-reader-src-reader_conditional_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L180) | fn | `new` | Creates a generator; a zero seed is replaced because xorshift has no zero-state successor. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L189) | fn | `next` | Returns the next 64 pseudo-random bits. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L197) | fn | `below` | Returns a value in `0..bound`; `bound` must be positive. |
| [202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L202) | fn | `chance` | Returns true with probability `percent` / 100. |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L207) | fn | `pick` | Returns one element of `items`, which must not be empty. |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L213) | fn | `generate` | Generates one source text of up to a few hundred characters. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L226) | fn | `push_form` | Appends one generated form, nested at most `MAX_DEPTH` levels below `depth`. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L241) | fn | `push_collection` | Appends a collection with zero to four generated children. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L256) | fn | `random_scalar` | Returns a random Unicode scalar value from any plane. |
| [262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L262) | fn | `truncate_at_char` | Cuts `text` at a random character boundary, like a fragment of a stream. |
| [270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L270) | fn | `mutate` | Applies one to three random edits to `source` at character boundaries. |

## Items

### `new`

**fn** · `pub` · [lines 180–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L180-L186)

```rust
pub fn new(seed: u64) -> Self
```

Creates a generator; a zero seed is replaced because xorshift has no
zero-state successor.

### `next`

**fn** · `pub` · [lines 189–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L189-L194)

```rust
pub fn next(&mut self) -> u64
```

Returns the next 64 pseudo-random bits.

### `below`

**fn** · `pub` · [lines 197–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L197-L199)

```rust
pub fn below(&mut self, bound: usize) -> usize
```

Returns a value in `0..bound`; `bound` must be positive.

### `chance`

**fn** · `pub` · [lines 202–204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L202-L204)

```rust
pub fn chance(&mut self, percent: usize) -> bool
```

Returns true with probability `percent` / 100.

### `pick`

**fn** · `pub` · [lines 207–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L207-L209)

```rust
pub fn pick<'a, T>(&mut self, items: &'a [T]) -> &'a T
```

Returns one element of `items`, which must not be empty.

**Calls** (1): [`len`](clojure-span-src-lib_rs)  

### `generate`

**fn** · `pub` · [lines 213–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L213-L223)

```rust
pub fn generate(rng: &mut Rng) -> String
```

Generates one source text of up to a few hundred characters.

**Calls** (2): [`push_form`](clojure-reader-tests-fuzz-generator_rs), [`truncate_at_char`](clojure-reader-tests-fuzz-generator_rs)  

### `push_form`

**fn** · `private` · [lines 226–238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L226-L238)

```rust
fn push_form(rng: &mut Rng, depth: usize, out: &mut String)
```

Appends one generated form, nested at most `MAX_DEPTH` levels below `depth`.

**Calls** (2): [`push_collection`](clojure-reader-tests-fuzz-generator_rs), [`random_scalar`](clojure-reader-tests-fuzz-generator_rs)  
**Exercised by tests** (3): `generate` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L216)), `push_collection` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L248)), `mutate` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L277))  

### `push_collection`

**fn** · `private` · [lines 241–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L241-L253)

```rust
fn push_collection(rng: &mut Rng, depth: usize, out: &mut String)
```

Appends a collection with zero to four generated children.

**Calls** (1): [`push_form`](clojure-reader-tests-fuzz-generator_rs)  
**Exercised by tests** (1): `push_form` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L234))  

### `random_scalar`

**fn** · `private` · [lines 256–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L256-L259)

```rust
fn random_scalar(rng: &mut Rng) -> char
```

Returns a random Unicode scalar value from any plane.

**Exercised by tests** (1): `push_form` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L236))  

### `truncate_at_char`

**fn** · `private` · [lines 262–267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L262-L267)

```rust
fn truncate_at_char(rng: &mut Rng, text: &mut String)
```

Cuts `text` at a random character boundary, like a fragment of a stream.

**Calls** (2): [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `generate` in [generator.rs](clojure-reader-tests-fuzz-generator_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L220))  

### `mutate`

**fn** · `pub` · [lines 270–293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/generator.rs#L270-L293)

```rust
pub fn mutate(rng: &mut Rng, source: &str) -> String
```

Applies one to three random edits to `source` at character boundaries.

**Calls** (3): [`splice`](clojure-reader-src-reader_conditional_rs), [`push_form`](clojure-reader-tests-fuzz-generator_rs), [`len`](clojure-span-src-lib_rs)
