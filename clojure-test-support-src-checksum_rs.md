# `src/compiler/clojure-test-support/src/checksum.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [checksum.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs) · **Language:** Rust · **Lines:** 167 · **Functions:** 6 (6 documented)

## Overview

SHA-256 fixture-integrity manifest (checksums.sha256).

## At a glance

- **Defines:** 6 fn
- **Entry points** (public or exported): `checksum_entries`, `update_checksums`, `verify_checksums`
- **Used by:** [oracle.rs](clojure-test-support-src-oracle_rs) (2), [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) (1), [execution.rs](clojure-test-support-src-execution_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-test-support-src-lib_rs) (3), [manifest.rs](clojure-test-support-src-manifest_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) (9), [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) (6)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L19) | fn | `checksum_entries` | Computes SHA-256 entries for every regular file inside discovered cases. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L47) | fn | `collect_case_files` | Appends every regular file below `directory` to `output`, depth first in path order, so the checksum input is deterministic. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L70) | fn | `update_checksums` | Rewrites `CHECKSUM_FILE` from the current fixture contents. |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L89) | fn | `verify_checksums` | Verifies fixture contents against the committed checksum manifest. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L129) | fn | `parse_checksums` | Parses the checksum file into a map from relative path to SHA-256 digest. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L161) | fn | `hex_digest` | Lowercase hexadecimal SHA-256 of `bytes`. |

## Items

### `checksum_entries`

**fn** · `pub` · [lines 19–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L19-L39)

```rust
pub fn checksum_entries(root: &Path) -> Result<BTreeMap<String, String>, String>
```

Computes SHA-256 entries for every regular file inside discovered cases.

Paths use `/` separators and are relative to `root`. The top-level checksum
manifest itself is excluded because it is outside every case directory.

#### Errors

Returns an error when cases are invalid or a fixture file cannot be read.

**Used by** (2): `update_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L71)), `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L94))  
**Calls** (3): [`collect_case_files`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `collect_case_files`

**fn** · `pub(crate)` · [lines 47–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L47-L59)

```rust
pub(crate) fn collect_case_files(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

Appends every regular file below `directory` to `output`, depth first in path
order, so the checksum input is deterministic.

#### Errors

Returns the I/O error of the first unreadable directory.

**Used by** (1): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L23))  

### `update_checksums`

**fn** · `pub` · [lines 70–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L70-L79)

```rust
pub fn update_checksums(root: &Path) -> Result<String, String>
```

Rewrites `CHECKSUM_FILE` from the current fixture contents.

The return value is the SHA-256 digest of the serialized checksum manifest.
This mutating operation is intended for explicit fixture maintenance.

#### Errors

Returns an error if cases cannot be discovered, files cannot be hashed, or
the checksum manifest cannot be written.

**Used by** (2): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/examples/generate_suite.rs#L118)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L188))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`checksum_entries`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (13): `oracle_preserves_binary_streams_nested_files_and_symlinks` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L55)), `oracle_reports_transport_and_snapshot_failures` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L76)), `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L92)), `oracle_rejects_missing_configuration_and_unusable_report_paths` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L119)), `oracle_distinguishes_mismatches_from_unexpected_passes` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L220)), `oracle_timeout_is_a_blocking_case_failure` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L291)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L378)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L436)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L555)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L625)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L675)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L706](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L706)) and 1 more  

### `verify_checksums`

**fn** · `pub` · [lines 89–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L89-L119)

```rust
pub fn verify_checksums(root: &Path) -> Result<String, String>
```

Verifies fixture contents against the committed checksum manifest.

The return value is the SHA-256 digest of the manifest text itself.

#### Errors

Returns an error for malformed entries or any missing, stale, or changed
fixture path.

**Used by** (2): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/execution.rs#L156)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/oracle.rs#L196))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`checksum_entries`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`parse_checksums`](clojure-test-support-src-checksum_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (1): `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L379))  

### `parse_checksums`

**fn** · `pub(crate)` · [lines 129–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L129-L158)

```rust
pub(crate) fn parse_checksums(text: &str) -> Result<BTreeMap<String, String>, String>
```

Parses the checksum file into a map from relative path to SHA-256 digest.

Each non-empty line is `<sha256>  <path>`, as written by `sha256sum`.

#### Errors

Returns a message naming the line of a malformed entry, an invalid
digest or a repeated path.

**Used by** (1): `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L93))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (1): `rejects_invalid_checksum_syntax` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L388))  

### `hex_digest`

**fn** · `pub(crate)` · [lines 161–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L161-L166)

```rust
pub(crate) fn hex_digest(bytes: &[u8]) -> String
```

Lowercase hexadecimal SHA-256 of `bytes`.

**Used by** (3): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L36)), `update_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L78)), `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-test-support/src/checksum.rs#L118))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)
