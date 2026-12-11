# `src/compiler/clojure-test-support/src/checksum.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [checksum.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs) · **Language:** Rust · **Lines:** 152 · **Functions:** 6 (3 documented)

## Overview

SHA-256 fixture-integrity manifest (checksums.sha256).

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L19) | fn | `checksum_entries` | Computes SHA-256 entries for every regular file inside discovered cases. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L41) | fn | `collect_case_files` | *undocumented* |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L64) | fn | `update_checksums` | Rewrites `CHECKSUM_FILE` from the current fixture contents. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L83) | fn | `verify_checksums` | Verifies fixture contents against the committed checksum manifest. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L115) | fn | `parse_checksums` | *undocumented* |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L146) | fn | `hex_digest` | *undocumented* |

## Items

### `checksum_entries`

**fn** · `pub` · [lines 19–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L19-L39)

```rust
pub fn checksum_entries(root: &Path) -> Result<BTreeMap<String, String>, String>
```

Computes SHA-256 entries for every regular file inside discovered cases.

Paths use `/` separators and are relative to `root`. The top-level checksum
manifest itself is excluded because it is outside every case directory.

#### Errors

Returns an error when cases are invalid or a fixture file cannot be read.

### `collect_case_files`

**fn** · `pub(crate)` · [lines 41–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L41-L53)

```rust
pub(crate) fn collect_case_files(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

*undocumented.*

### `update_checksums`

**fn** · `pub` · [lines 64–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L64-L73)

```rust
pub fn update_checksums(root: &Path) -> Result<String, String>
```

Rewrites `CHECKSUM_FILE` from the current fixture contents.

The return value is the SHA-256 digest of the serialized checksum manifest.
This mutating operation is intended for explicit fixture maintenance.

#### Errors

Returns an error if cases cannot be discovered, files cannot be hashed, or
the checksum manifest cannot be written.

### `verify_checksums`

**fn** · `pub` · [lines 83–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L83-L113)

```rust
pub fn verify_checksums(root: &Path) -> Result<String, String>
```

Verifies fixture contents against the committed checksum manifest.

The return value is the SHA-256 digest of the manifest text itself.

#### Errors

Returns an error for malformed entries or any missing, stale, or changed
fixture path.

### `parse_checksums`

**fn** · `pub(crate)` · [lines 115–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L115-L144)

```rust
pub(crate) fn parse_checksums(text: &str) -> Result<BTreeMap<String, String>, String>
```

*undocumented.*

### `hex_digest`

**fn** · `pub(crate)` · [lines 146–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L146-L151)

```rust
pub(crate) fn hex_digest(bytes: &[u8]) -> String
```

*undocumented.*
