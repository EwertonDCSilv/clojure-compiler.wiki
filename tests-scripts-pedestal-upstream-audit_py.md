# `tests/scripts/pedestal-upstream-audit.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [pedestal-upstream-audit.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py) · **Language:** Python · **Lines:** 465 · **Functions:** 38 (1 documented)

## Overview

Offline integrity contracts for the Pedestal source/dependency inventory.

## At a glance

- **Defines:** 3 class, 38 py function
- **Entry points** (public or exported): `setUp`, `digest`, `write`, `test_valid_lock_and_source`, `test_changed_source_is_rejected`, `test_unpinned_artifact_dependency_is_rejected`, `test_unsafe_source_path_is_rejected`, `test_duplicate_coordinates_are_rejected`, `test_unrecorded_namespace_edge_is_rejected`, `test_missing_source_is_rejected`, `test_cached_archive_and_its_source_are_verified`, `test_gap_diagnostic_is_preserved_and_path_normalized`, `test_crash_and_timeout_are_tool_failures`, `test_versioned_corpus_integrity_and_baseline`, `test_ring_artifacts_are_pinned_with_their_mit_licenses` and 23 more
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (4), [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L25) | class | `Integrity` | *undocumented* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L26) | py function | `setUp` | *undocumented* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L43) | py function | `digest` | *undocumented* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L46) | py function | `write` | *undocumented* |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L49) | py function | `test_valid_lock_and_source` | *undocumented* |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L53) | py function | `test_changed_source_is_rejected` | *undocumented* |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L59) | py function | `test_unpinned_artifact_dependency_is_rejected` | *undocumented* |
| [65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L65) | py function | `test_unsafe_source_path_is_rejected` | *undocumented* |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L71) | py function | `test_duplicate_coordinates_are_rejected` | *undocumented* |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L77) | py function | `test_unrecorded_namespace_edge_is_rejected` | *undocumented* |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L83) | py function | `test_missing_source_is_rejected` | *undocumented* |
| [89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L89) | py function | `test_cached_archive_and_its_source_are_verified` | *undocumented* |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L107) | py function | `test_gap_diagnostic_is_preserved_and_path_normalized` | *undocumented* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L115) | py function | `test_crash_and_timeout_are_tool_failures` | *undocumented* |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L126) | py function | `test_versioned_corpus_integrity_and_baseline` | *undocumented* |
| [158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L158) | py function | `test_ring_artifacts_are_pinned_with_their_mit_licenses` | *undocumented* |
| [165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L165) | py function | `dependency_lock` | A manifest whose entry requires one Pedestal and one external namespace. |
| [196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L196) | py function | `test_pin_sources_extracts_only_verified_pedestal_dependencies` | *undocumented* |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L205) | py function | `test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest` | *undocumented* |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L211) | py function | `test_boundaries_classify_unpinned_reachable_namespaces` | *undocumented* |
| [218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L218) | py function | `test_native_java_io_is_not_a_platform_boundary` | *undocumented* |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L227) | py function | `test_build_uses_the_corpus_as_source_root` | *undocumented* |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L229) | py function | `fake_run` | *undocumented* |
| [236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L236) | py function | `hygiene` | *undocumented* |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L243) | py function | `test_pinned_source_keeps_its_original_whitespace` | *undocumented* |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L247) | py function | `test_pinned_ring_source_keeps_its_original_whitespace` | *undocumented* |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L251) | py function | `test_pinned_source_still_rejects_conflict_markers` | *undocumented* |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L256) | py function | `test_corpus_documentation_still_checks_whitespace` | *undocumented* |
| [305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L305) | class | `GapInventory` | *undocumented* |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L306) | py function | `test_every_error_is_extracted_with_the_subject_at_its_span` | *undocumented* |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L320) | py function | `test_missing_namespaces_are_classified_by_their_boundary` | *undocumented* |
| [329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L329) | py function | `test_repeated_errors_are_counted_once_per_subject` | *undocumented* |
| [334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L334) | py function | `test_interop_types_and_regex_helpers_are_not_language_gaps` | *undocumented* |
| [353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L353) | py function | `test_host_registry_diagnostics_are_host_gaps_named_as_written` | *undocumented* |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L378) | py function | `test_summary_counts_sources_per_subject_and_lists_language_first` | *undocumented* |
| [396](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L396) | py function | `test_measure_records_gaps_from_the_untruncated_diagnostic` | *undocumented* |
| [405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L405) | class | `LicensedPins` | Third-party sources are pinned only together with their license text. |
| [408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L408) | py function | `setUp` | *undocumented* |
| [437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L437) | py function | `test_licensed_external_sources_are_pinned_with_their_license` | *undocumented* |
| [451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L451) | py function | `test_a_licensed_artifact_without_its_license_file_is_not_pinned` | *undocumented* |
| [457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L457) | py function | `test_unlisted_external_artifacts_stay_external` | *undocumented* |

## Items

### `Integrity`

**class** · `public` · [lines 25–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L25-L259)

```python
class Integrity(unittest.TestCase):
```

*undocumented.*

### `setUp`

**py function** · `public` · [lines 26–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L26-L41)

```python
def setUp(self):
```

*undocumented.*

### `digest`

**py function** · `public` · [lines 43–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L43-L44)

```python
def digest(self):
```

*undocumented.*

### `write`

**py function** · `public` · [lines 46–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L46-L47)

```python
def write(self):
```

*undocumented.*

### `test_valid_lock_and_source`

**py function** · `public` · [lines 49–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L49-L51)

```python
def test_valid_lock_and_source(self):
```

*undocumented.*

### `test_changed_source_is_rejected`

**py function** · `public` · [lines 53–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L53-L57)

```python
def test_changed_source_is_rejected(self):
```

*undocumented.*

### `test_unpinned_artifact_dependency_is_rejected`

**py function** · `public` · [lines 59–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L59-L63)

```python
def test_unpinned_artifact_dependency_is_rejected(self):
```

*undocumented.*

### `test_unsafe_source_path_is_rejected`

**py function** · `public` · [lines 65–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L65-L69)

```python
def test_unsafe_source_path_is_rejected(self):
```

*undocumented.*

### `test_duplicate_coordinates_are_rejected`

**py function** · `public` · [lines 71–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L71-L75)

```python
def test_duplicate_coordinates_are_rejected(self):
```

*undocumented.*

### `test_unrecorded_namespace_edge_is_rejected`

**py function** · `public` · [lines 77–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L77-L81)

```python
def test_unrecorded_namespace_edge_is_rejected(self):
```

*undocumented.*

### `test_missing_source_is_rejected`

**py function** · `public` · [lines 83–87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L83-L87)

```python
def test_missing_source_is_rejected(self):
```

*undocumented.*

### `test_cached_archive_and_its_source_are_verified`

**py function** · `public` · [lines 89–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L89-L105)

```python
def test_cached_archive_and_its_source_are_verified(self):
```

*undocumented.*

### `test_gap_diagnostic_is_preserved_and_path_normalized`

**py function** · `public` · [lines 107–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L107-L113)

```python
def test_gap_diagnostic_is_preserved_and_path_normalized(self):
```

*undocumented.*

**Calls** (1): [`run`](scripts-pre-release-check_py)  

### `test_crash_and_timeout_are_tool_failures`

**py function** · `public` · [lines 115–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L115-L124)

```python
def test_crash_and_timeout_are_tool_failures(self):
```

*undocumented.*

**Calls** (1): [`run`](scripts-pre-release-check_py)  

### `test_versioned_corpus_integrity_and_baseline`

**py function** · `public` · [lines 126–156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L126-L156)

```python
def test_versioned_corpus_integrity_and_baseline(self):
```

*undocumented.*

**Calls** (1): [`boundaries`](scripts-pedestal-upstream-audit_py)  

### `test_ring_artifacts_are_pinned_with_their_mit_licenses`

**py function** · `public` · [lines 158–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L158-L163)

```python
def test_ring_artifacts_are_pinned_with_their_mit_licenses(self):
```

*undocumented.*

### `dependency_lock`

**py function** · `public` · [lines 165–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L165-L194)

```python
def dependency_lock(self, dependency_source):
```

A manifest whose entry requires one Pedestal and one external namespace.

### `test_pin_sources_extracts_only_verified_pedestal_dependencies`

**py function** · `public` · [lines 196–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L196-L203)

```python
def test_pin_sources_extracts_only_verified_pedestal_dependencies(self):
```

*undocumented.*

### `test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest`

**py function** · `public` · [lines 205–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L205-L209)

```python
def test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest(self):
```

*undocumented.*

### `test_boundaries_classify_unpinned_reachable_namespaces`

**py function** · `public` · [lines 211–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L211-L216)

```python
def test_boundaries_classify_unpinned_reachable_namespaces(self):
```

*undocumented.*

### `test_native_java_io_is_not_a_platform_boundary`

**py function** · `public` · [lines 218–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L218-L225)

```python
def test_native_java_io_is_not_a_platform_boundary(self):
```

*undocumented.*

### `test_build_uses_the_corpus_as_source_root`

**py function** · `public` · [lines 227–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L227-L234)

```python
def test_build_uses_the_corpus_as_source_root(self):
```

*undocumented.*

**Calls** (1): [`run`](scripts-pre-release-check_py)  

### `fake_run`

**py function** · `public` · [lines 229–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L229-L231)

```python
def fake_run(command, **_):
```

*undocumented.*

### `hygiene`

**py function** · `public` · [lines 236–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L236-L241)

```python
def hygiene(self, relative, text):
```

*undocumented.*

### `test_pinned_source_keeps_its_original_whitespace`

**py function** · `public` · [lines 243–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L243-L245)

```python
def test_pinned_source_keeps_its_original_whitespace(self):
```

*undocumented.*

### `test_pinned_ring_source_keeps_its_original_whitespace`

**py function** · `public` · [lines 247–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L247-L249)

```python
def test_pinned_ring_source_keeps_its_original_whitespace(self):
```

*undocumented.*

### `test_pinned_source_still_rejects_conflict_markers`

**py function** · `public` · [lines 251–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L251-L254)

```python
def test_pinned_source_still_rejects_conflict_markers(self):
```

*undocumented.*

### `test_corpus_documentation_still_checks_whitespace`

**py function** · `public` · [lines 256–259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L256-L259)

```python
def test_corpus_documentation_still_checks_whitespace(self):
```

*undocumented.*

### `GapInventory`

**class** · `public` · [lines 305–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L305-L402)

```python
class GapInventory(unittest.TestCase):
```

*undocumented.*

### `test_every_error_is_extracted_with_the_subject_at_its_span`

**py function** · `public` · [lines 306–318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L306-L318)

```python
def test_every_error_is_extracted_with_the_subject_at_its_span(self):
```

*undocumented.*

### `test_missing_namespaces_are_classified_by_their_boundary`

**py function** · `public` · [lines 320–327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L320-L327)

```python
def test_missing_namespaces_are_classified_by_their_boundary(self):
```

*undocumented.*

### `test_repeated_errors_are_counted_once_per_subject`

**py function** · `public` · [lines 329–332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L329-L332)

```python
def test_repeated_errors_are_counted_once_per_subject(self):
```

*undocumented.*

### `test_interop_types_and_regex_helpers_are_not_language_gaps`

**py function** · `public` · [lines 334–351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L334-L351)

```python
def test_interop_types_and_regex_helpers_are_not_language_gaps(self):
```

*undocumented.*

### `test_host_registry_diagnostics_are_host_gaps_named_as_written`

**py function** · `public` · [lines 353–376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L353-L376)

```python
def test_host_registry_diagnostics_are_host_gaps_named_as_written(self):
```

*undocumented.*

### `test_summary_counts_sources_per_subject_and_lists_language_first`

**py function** · `public` · [lines 378–394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L378-L394)

```python
def test_summary_counts_sources_per_subject_and_lists_language_first(self):
```

*undocumented.*

### `test_measure_records_gaps_from_the_untruncated_diagnostic`

**py function** · `public` · [lines 396–402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L396-L402)

```python
def test_measure_records_gaps_from_the_untruncated_diagnostic(self):
```

*undocumented.*

**Calls** (1): [`run`](scripts-pre-release-check_py)  

### `LicensedPins`

**class** · `public` · [lines 405–460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L405-L460)

```python
class LicensedPins(unittest.TestCase):
```

Third-party sources are pinned only together with their license text.

### `setUp`

**py function** · `public` · [lines 408–435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L408-L435)

```python
def setUp(self):
```

*undocumented.*

### `test_licensed_external_sources_are_pinned_with_their_license`

**py function** · `public` · [lines 437–449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L437-L449)

```python
def test_licensed_external_sources_are_pinned_with_their_license(self):
```

*undocumented.*

### `test_a_licensed_artifact_without_its_license_file_is_not_pinned`

**py function** · `public` · [lines 451–455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L451-L455)

```python
def test_a_licensed_artifact_without_its_license_file_is_not_pinned(self):
```

*undocumented.*

### `test_unlisted_external_artifacts_stay_external`

**py function** · `public` · [lines 457–460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/tests/scripts/pedestal-upstream-audit.py#L457-L460)

```python
def test_unlisted_external_artifacts_stay_external(self):
```

*undocumented.*
