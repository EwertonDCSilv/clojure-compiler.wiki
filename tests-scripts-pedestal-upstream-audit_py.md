# `tests/scripts/pedestal-upstream-audit.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [tests/scripts](tests-scripts) · **Source:** [pedestal-upstream-audit.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py) · **Language:** Python · **Lines:** 469 · **Functions:** 5 (5 documented)

## Overview

Offline integrity contracts for the Pedestal source/dependency inventory.

## At a glance

- **Defines:** 5 py function, 36 test
- **Entry points** (public or exported): `digest`, `write`, `dependency_lock`, `fake_run`, `hygiene`
- **Depends on:** [pre-release-check.py](scripts-pre-release-check_py) (4), [xref.py](scripts-wiki_reference-xref_py) (3), [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L25) | test | `Integrity` | *test; its name states the checked behavior* |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L26) | test | `setUp` | *test; its name states the checked behavior* |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L43) | py function | `digest` | SHA-256 of the fixture source. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L47) | py function | `write` | Write the fixture manifest. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L51) | test | `test_valid_lock_and_source` | *test; its name states the checked behavior* |
| [55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L55) | test | `test_changed_source_is_rejected` | *test; its name states the checked behavior* |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L61) | test | `test_unpinned_artifact_dependency_is_rejected` | *test; its name states the checked behavior* |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L67) | test | `test_unsafe_source_path_is_rejected` | *test; its name states the checked behavior* |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L73) | test | `test_duplicate_coordinates_are_rejected` | *test; its name states the checked behavior* |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L79) | test | `test_unrecorded_namespace_edge_is_rejected` | *test; its name states the checked behavior* |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L85) | test | `test_missing_source_is_rejected` | *test; its name states the checked behavior* |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L91) | test | `test_cached_archive_and_its_source_are_verified` | *test; its name states the checked behavior* |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L109) | test | `test_gap_diagnostic_is_preserved_and_path_normalized` | *test; its name states the checked behavior* |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L117) | test | `test_crash_and_timeout_are_tool_failures` | *test; its name states the checked behavior* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L128) | test | `test_versioned_corpus_integrity_and_baseline` | *test; its name states the checked behavior* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L160) | test | `test_ring_artifacts_are_pinned_with_their_mit_licenses` | *test; its name states the checked behavior* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L167) | py function | `dependency_lock` | A manifest whose entry requires one Pedestal and one external namespace. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L198) | test | `test_pin_sources_extracts_only_verified_pedestal_dependencies` | *test; its name states the checked behavior* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L207) | test | `test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest` | *test; its name states the checked behavior* |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L213) | test | `test_boundaries_classify_unpinned_reachable_namespaces` | *test; its name states the checked behavior* |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L220) | test | `test_native_java_io_is_not_a_platform_boundary` | *test; its name states the checked behavior* |
| [229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L229) | test | `test_build_uses_the_corpus_as_source_root` | *test; its name states the checked behavior* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L231) | py function | `fake_run` | Record `command` instead of running it. |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L239) | py function | `hygiene` | Write `text` at `relative` and run the file hygiene check on it. |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L247) | test | `test_pinned_source_keeps_its_original_whitespace` | *test; its name states the checked behavior* |
| [251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L251) | test | `test_pinned_ring_source_keeps_its_original_whitespace` | *test; its name states the checked behavior* |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L255) | test | `test_pinned_source_still_rejects_conflict_markers` | *test; its name states the checked behavior* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L260) | test | `test_corpus_documentation_still_checks_whitespace` | *test; its name states the checked behavior* |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L309) | test | `GapInventory` | *test; its name states the checked behavior* |
| [310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L310) | test | `test_every_error_is_extracted_with_the_subject_at_its_span` | *test; its name states the checked behavior* |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L324) | test | `test_missing_namespaces_are_classified_by_their_boundary` | *test; its name states the checked behavior* |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L333) | test | `test_repeated_errors_are_counted_once_per_subject` | *test; its name states the checked behavior* |
| [338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L338) | test | `test_interop_types_and_regex_helpers_are_not_language_gaps` | *test; its name states the checked behavior* |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L357) | test | `test_host_registry_diagnostics_are_host_gaps_named_as_written` | *test; its name states the checked behavior* |
| [382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L382) | test | `test_summary_counts_sources_per_subject_and_lists_language_first` | *test; its name states the checked behavior* |
| [400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L400) | test | `test_measure_records_gaps_from_the_untruncated_diagnostic` | *test; its name states the checked behavior* |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L409) | test | `LicensedPins` | Third-party sources are pinned only together with their license text. |
| [412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L412) | test | `setUp` | *test; its name states the checked behavior* |
| [441](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L441) | test | `test_licensed_external_sources_are_pinned_with_their_license` | *test; its name states the checked behavior* |
| [455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L455) | test | `test_a_licensed_artifact_without_its_license_file_is_not_pinned` | *test; its name states the checked behavior* |
| [461](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L461) | test | `test_unlisted_external_artifacts_stay_external` | *test; its name states the checked behavior* |

## Items

### `Integrity`

**test** · `public` · [lines 25–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L25-L263)

```python
class Integrity(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `setUp`

**test** · `public` · [lines 26–41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L26-L41)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `digest`

**py function** · `public` · [lines 43–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L43-L45)

```python
def digest(self):
```

SHA-256 of the fixture source.

### `write`

**py function** · `public` · [lines 47–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L47-L49)

```python
def write(self):
```

Write the fixture manifest.

### `test_valid_lock_and_source`

**test** · `public` · [lines 51–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L51-L53)

```python
def test_valid_lock_and_source(self):
```

*test; its name states the checked behavior.*

### `test_changed_source_is_rejected`

**test** · `public` · [lines 55–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L55-L59)

```python
def test_changed_source_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_unpinned_artifact_dependency_is_rejected`

**test** · `public` · [lines 61–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L61-L65)

```python
def test_unpinned_artifact_dependency_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_unsafe_source_path_is_rejected`

**test** · `public` · [lines 67–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L67-L71)

```python
def test_unsafe_source_path_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_duplicate_coordinates_are_rejected`

**test** · `public` · [lines 73–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L73-L77)

```python
def test_duplicate_coordinates_are_rejected(self):
```

*test; its name states the checked behavior.*

### `test_unrecorded_namespace_edge_is_rejected`

**test** · `public` · [lines 79–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L79-L83)

```python
def test_unrecorded_namespace_edge_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_missing_source_is_rejected`

**test** · `public` · [lines 85–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L85-L89)

```python
def test_missing_source_is_rejected(self):
```

*test; its name states the checked behavior.*

### `test_cached_archive_and_its_source_are_verified`

**test** · `public` · [lines 91–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L91-L107)

```python
def test_cached_archive_and_its_source_are_verified(self):
```

*test; its name states the checked behavior.*

### `test_gap_diagnostic_is_preserved_and_path_normalized`

**test** · `public` · [lines 109–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L109-L115)

```python
def test_gap_diagnostic_is_preserved_and_path_normalized(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`run`](scripts-pre-release-check_py)  

### `test_crash_and_timeout_are_tool_failures`

**test** · `public` · [lines 117–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L117-L126)

```python
def test_crash_and_timeout_are_tool_failures(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`run`](scripts-pre-release-check_py), [`build`](scripts-wiki_reference-xref_py)  

### `test_versioned_corpus_integrity_and_baseline`

**test** · `public` · [lines 128–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L128-L158)

```python
def test_versioned_corpus_integrity_and_baseline(self):
```

*test; its name states the checked behavior.*

**Calls** (1): [`boundaries`](scripts-pedestal-upstream-audit_py)  

### `test_ring_artifacts_are_pinned_with_their_mit_licenses`

**test** · `public` · [lines 160–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L160-L165)

```python
def test_ring_artifacts_are_pinned_with_their_mit_licenses(self):
```

*test; its name states the checked behavior.*

### `dependency_lock`

**py function** · `public` · [lines 167–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L167-L196)

```python
def dependency_lock(self, dependency_source):
```

A manifest whose entry requires one Pedestal and one external namespace.

### `test_pin_sources_extracts_only_verified_pedestal_dependencies`

**test** · `public` · [lines 198–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L198-L205)

```python
def test_pin_sources_extracts_only_verified_pedestal_dependencies(self):
```

*test; its name states the checked behavior.*

### `test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest`

**test** · `public` · [lines 207–211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L207-L211)

```python
def test_pin_sources_rejects_archive_bytes_that_differ_from_the_manifest(self):
```

*test; its name states the checked behavior.*

### `test_boundaries_classify_unpinned_reachable_namespaces`

**test** · `public` · [lines 213–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L213-L218)

```python
def test_boundaries_classify_unpinned_reachable_namespaces(self):
```

*test; its name states the checked behavior.*

### `test_native_java_io_is_not_a_platform_boundary`

**test** · `public` · [lines 220–227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L220-L227)

```python
def test_native_java_io_is_not_a_platform_boundary(self):
```

*test; its name states the checked behavior.*

### `test_build_uses_the_corpus_as_source_root`

**test** · `public` · [lines 229–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L229-L237)

```python
def test_build_uses_the_corpus_as_source_root(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`run`](scripts-pre-release-check_py), [`build`](scripts-wiki_reference-xref_py)  

### `fake_run`

**py function** · `public` · [lines 231–234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L231-L234)

```python
def fake_run(command, **_):
```

Record `command` instead of running it.

### `hygiene`

**py function** · `public` · [lines 239–245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L239-L245)

```python
def hygiene(self, relative, text):
```

Write `text` at `relative` and run the file hygiene check on it.

### `test_pinned_source_keeps_its_original_whitespace`

**test** · `public` · [lines 247–249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L247-L249)

```python
def test_pinned_source_keeps_its_original_whitespace(self):
```

*test; its name states the checked behavior.*

### `test_pinned_ring_source_keeps_its_original_whitespace`

**test** · `public` · [lines 251–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L251-L253)

```python
def test_pinned_ring_source_keeps_its_original_whitespace(self):
```

*test; its name states the checked behavior.*

### `test_pinned_source_still_rejects_conflict_markers`

**test** · `public` · [lines 255–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L255-L258)

```python
def test_pinned_source_still_rejects_conflict_markers(self):
```

*test; its name states the checked behavior.*

### `test_corpus_documentation_still_checks_whitespace`

**test** · `public` · [lines 260–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L260-L263)

```python
def test_corpus_documentation_still_checks_whitespace(self):
```

*test; its name states the checked behavior.*

### `GapInventory`

**test** · `public` · [lines 309–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L309-L406)

```python
class GapInventory(unittest.TestCase):
```

*test; its name states the checked behavior.*

### `test_every_error_is_extracted_with_the_subject_at_its_span`

**test** · `public` · [lines 310–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L310-L322)

```python
def test_every_error_is_extracted_with_the_subject_at_its_span(self):
```

*test; its name states the checked behavior.*

### `test_missing_namespaces_are_classified_by_their_boundary`

**test** · `public` · [lines 324–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L324-L331)

```python
def test_missing_namespaces_are_classified_by_their_boundary(self):
```

*test; its name states the checked behavior.*

### `test_repeated_errors_are_counted_once_per_subject`

**test** · `public` · [lines 333–336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L333-L336)

```python
def test_repeated_errors_are_counted_once_per_subject(self):
```

*test; its name states the checked behavior.*

### `test_interop_types_and_regex_helpers_are_not_language_gaps`

**test** · `public` · [lines 338–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L338-L355)

```python
def test_interop_types_and_regex_helpers_are_not_language_gaps(self):
```

*test; its name states the checked behavior.*

### `test_host_registry_diagnostics_are_host_gaps_named_as_written`

**test** · `public` · [lines 357–380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L357-L380)

```python
def test_host_registry_diagnostics_are_host_gaps_named_as_written(self):
```

*test; its name states the checked behavior.*

### `test_summary_counts_sources_per_subject_and_lists_language_first`

**test** · `public` · [lines 382–398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L382-L398)

```python
def test_summary_counts_sources_per_subject_and_lists_language_first(self):
```

*test; its name states the checked behavior.*

### `test_measure_records_gaps_from_the_untruncated_diagnostic`

**test** · `public` · [lines 400–406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L400-L406)

```python
def test_measure_records_gaps_from_the_untruncated_diagnostic(self):
```

*test; its name states the checked behavior.*

**Calls** (2): [`run`](scripts-pre-release-check_py), [`build`](scripts-wiki_reference-xref_py)  

### `LicensedPins`

**test** · `public` · [lines 409–464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L409-L464)

```python
class LicensedPins(unittest.TestCase):
```

Third-party sources are pinned only together with their license text.

### `setUp`

**test** · `public` · [lines 412–439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L412-L439)

```python
def setUp(self):
```

*test; its name states the checked behavior.*

### `test_licensed_external_sources_are_pinned_with_their_license`

**test** · `public` · [lines 441–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L441-L453)

```python
def test_licensed_external_sources_are_pinned_with_their_license(self):
```

*test; its name states the checked behavior.*

### `test_a_licensed_artifact_without_its_license_file_is_not_pinned`

**test** · `public` · [lines 455–459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L455-L459)

```python
def test_a_licensed_artifact_without_its_license_file_is_not_pinned(self):
```

*test; its name states the checked behavior.*

### `test_unlisted_external_artifacts_stay_external`

**test** · `public` · [lines 461–464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L461-L464)

```python
def test_unlisted_external_artifacts_stay_external(self):
```

*test; its name states the checked behavior.*
