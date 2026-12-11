# `src/compiler/clojure-test-support/src/checksum.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-test-support/src](clojure-test-support-src) · **Source:** [checksum.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs) · **Language:** Rust · **Lines:** 152 · **Functions:** 6 (3 documented)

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

**Used by** (2): `update_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L65)), `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L88))  
**Calls** (3): [`collect_case_files`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`discover_cases`](clojure-test-support-src-manifest_rs)  

### `collect_case_files`

**fn** · `pub(crate)` · [lines 41–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L41-L53)

```rust
pub(crate) fn collect_case_files(directory: &Path, output: &mut Vec<PathBuf>) -> io::Result<()>
```

*undocumented.*

**Used by** (1): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L23))  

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

**Used by** (2): `main` in [generate_suite.rs](clojure-test-support-examples-generate_suite_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/examples/generate_suite.rs#L107)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L188))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`checksum_entries`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (13): `oracle_preserves_binary_streams_nested_files_and_symlinks` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L55)), `oracle_reports_transport_and_snapshot_failures` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L76)), `oracle_expected_differences_are_never_blessed` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L92)), `oracle_rejects_missing_configuration_and_unusable_report_paths` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L119)), `oracle_distinguishes_mismatches_from_unexpected_passes` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L220)), `oracle_timeout_is_a_blocking_case_failure` in [delivery.rs](clojure-test-support-tests-unit-lib-delivery_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/delivery.rs#L291)), `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L372)), `build_run_applies_stdin_args_env_exit_and_filesystem_contract` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L430)), `verify_executes_all_targets_and_writes_reports` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L549)), `verify_forwards_the_optional_ir_profile_and_experiment_to_build_targets` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L619)), `xfail_that_passes_fails_the_suite` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L669)), `manual_oracle_checks_version_and_can_bless` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L700)) and 1 more  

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

**Used by** (2): `verify` in [execution.rs](clojure-test-support-src-execution_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/execution.rs#L148)), `run_oracle` in [oracle.rs](clojure-test-support-src-oracle_rs) ([L196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/oracle.rs#L196))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`checksum_entries`](clojure-test-support-src-checksum_rs), [`hex_digest`](clojure-test-support-src-checksum_rs), [`parse_checksums`](clojure-test-support-src-checksum_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (1): `detects_checksum_changes` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L373))  

### `parse_checksums`

**fn** · `pub(crate)` · [lines 115–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L115-L144)

```rust
pub(crate) fn parse_checksums(text: &str) -> Result<BTreeMap<String, String>, String>
```

*undocumented.*

**Used by** (1): `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L87))  
**Calls** (2): [`len`](clojure-span-src-lib_rs), [`CHECKSUM_FILE`](clojure-test-support-src-lib_rs)  
**Exercised by tests** (1): `rejects_invalid_checksum_syntax` in [mod.rs](clojure-test-support-tests-unit-lib-mod_rs) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/tests/unit/lib/mod.rs#L382))  

### `hex_digest`

**fn** · `pub(crate)` · [lines 146–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L146-L151)

```rust
pub(crate) fn hex_digest(bytes: &[u8]) -> String
```

*undocumented.*

**Used by** (3): `checksum_entries` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L36)), `update_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L72)), `verify_checksums` in [checksum.rs](clojure-test-support-src-checksum_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/checksum.rs#L112))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)
