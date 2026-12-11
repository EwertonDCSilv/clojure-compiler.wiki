# `scripts/pedestal-upstream-audit.py`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pedestal-upstream-audit.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py) · **Language:** Python · **Lines:** 429 · **Functions:** 19 (19 documented)

## Overview

Verify and measure the pinned Pedestal corpus without resolving dependencies.

## At a glance

- **Defines:** 19 py function
- **Entry points** (public or exported): `digest`, `safe_path`, `verify`, `pin`, `reachable`, `pin_policy`, `pin_sources`, `boundaries`, `span_token`, `gap_subject`, `is_host_subject`, `classify_gap`, `diagnostic_gaps`, `gap_inventory`, `summary_markdown` and 4 more
- **Depends on:** [xref.py](scripts-wiki_reference-xref_py) (2), [pre-release-check.py](scripts-pre-release-check_py) (1)
- **Exercised by tests in:** [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L36) | py function | `digest` | Hex SHA-256 of `data`. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L41) | py function | `safe_path` | `root / relative`; raise ValueError for an absolute path or one that leaves `root`. |
| [49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L49) | py function | `verify` | Return the pinned manifest after checking its integrity contracts. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L99) | py function | `pin` | Normalize an existing JVM basis; no resolution, downloads or source evaluation. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L150) | py function | `reachable` | Namespaces required, transitively, by the native-source-candidate entries. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L163) | py function | `pin_policy` | Return (pinnable, license path or None) for an artifact coordinate. |
| [171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L171) | py function | `pin_sources` | Pin reachable Pedestal sources from verified archives as `pinned-dependency` entries. |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L213) | py function | `boundaries` | Classify reachable namespaces that are not pinned: native-stdlib, platform or external. |
| [243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L243) | py function | `span_token` | The symbol starting at 1-based `column` of a source line, skipping one `(`. |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L249) | py function | `gap_subject` | The construct a diagnostic is about: the unresolved name, qualified as written at the span (for example `Math/floorDiv`), an unknown `extend-type` type, the ho… |
| [269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L269) | py function | `is_host_subject` | Whether a symbol names Java interop: `.`, `..`, `.method`, `Class.`, `Class/member` or `Class`. |
| [281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L281) | py function | `classify_gap` | Classify one gap as language, host, regex, async or external. |
| [293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L293) | py function | `diagnostic_gaps` | Every error of a full compiler diagnostic as `{code, class, subject, count}`, one entry per distinct construct, sorted by code, class and subject. |
| [311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L311) | py function | `gap_inventory` | Per gap class, the number of pinned sources whose last step reports each subject. |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L322) | py function | `summary_markdown` | A readable gap inventory: one table per class, language gaps first. |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L333) | py function | `measure` | Record diagnostics; tool crashes/timeouts cannot masquerade as language gaps. |
| [355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L355) | py function | `audit` | Read and build every pinned entry with `compiler`; return the observations and the namespace boundaries. |
| [379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L379) | py function | `main` | Command-line entry point: check, pin, pin-sources, audit or summary. |
| [408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L408) | py function | `outcomes` | The comparable phase, status, code, diagnostic and gaps of each observation. |

## Items

### `digest`

**py function** · `public` · [lines 36–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L36-L38)

```python
def digest(data):
```

Hex SHA-256 of `data`.

### `safe_path`

**py function** · `public` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L41-L46)

```python
def safe_path(root, relative):
```

`root / relative`; raise ValueError for an absolute path or one that leaves `root`.

**Used by** (3): `verify` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L69)), `pin` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L130)), `pin_sources` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L189))  

### `verify`

**py function** · `public` · [lines 49–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L49-L96)

```python
def verify(lock_path, m2=None):
```

Return the pinned manifest after checking its integrity contracts.

**Calls** (1): [`safe_path`](scripts-pedestal-upstream-audit_py)  

### `pin`

**py function** · `public` · [lines 99–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L99-L147)

```python
def pin(basis, m2, lock_path):
```

Normalize an existing JVM basis; no resolution, downloads or source evaluation.

**Used by** (1): `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L382))  
**Calls** (1): [`safe_path`](scripts-pedestal-upstream-audit_py)  

### `reachable`

**py function** · `public` · [lines 150–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L150-L160)

```python
def reachable(lock):
```

Namespaces required, transitively, by the native-source-candidate entries.

**Used by** (2): `pin_sources` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L183)), `boundaries` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L218))  

### `pin_policy`

**py function** · `public` · [lines 163–168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L163-L168)

```python
def pin_policy(coordinate):
```

Return (pinnable, license path or None) for an artifact coordinate.

**Used by** (1): `pin_sources` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L185))  

### `pin_sources`

**py function** · `public` · [lines 171–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L171-L210)

```python
def pin_sources(lock_path, m2):
```

Pin reachable Pedestal sources from verified archives as `pinned-dependency` entries.

Every source is extracted from its locked JAR and must match the manifest hash
before anything is written; existing pinned bytes are never replaced.

**Used by** (1): `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L401))  
**Calls** (3): [`pin_policy`](scripts-pedestal-upstream-audit_py), [`reachable`](scripts-pedestal-upstream-audit_py), [`safe_path`](scripts-pedestal-upstream-audit_py)  

### `boundaries`

**py function** · `public` · [lines 213–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L213-L225)

```python
def boundaries(lock):
```

Classify reachable namespaces that are not pinned: native-stdlib, platform or external.

**Used by** (2): `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L360)), `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L413))  
**Calls** (1): [`reachable`](scripts-pedestal-upstream-audit_py)  
**Exercised by tests** (1): `test_versioned_corpus_integrity_and_baseline` in [pedestal-upstream-audit.py](tests-scripts-pedestal-upstream-audit_py) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/tests/scripts/pedestal-upstream-audit.py#L148))  

### `span_token`

**py function** · `public` · [lines 243–246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L243-L246)

```python
def span_token(text, column):
```

The symbol starting at 1-based `column` of a source line, skipping one `(`.

**Used by** (1): `diagnostic_gaps` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L298))  

### `gap_subject`

**py function** · `public` · [lines 249–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L249-L266)

```python
def gap_subject(message, token):
```

The construct a diagnostic is about: the unresolved name, qualified as written
at the span (for example `Math/floorDiv`), an unknown `extend-type` type, the
host class or member of E0140/E0141 as written (`StringBuilder.`), or the
message itself.

**Used by** (1): `diagnostic_gaps` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L299))  

### `is_host_subject`

**py function** · `public` · [lines 269–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L269-L278)

```python
def is_host_subject(subject):
```

Whether a symbol names Java interop: `.`, `..`, `.method`, `Class.`,
`Class/member` or `Class`.

**Used by** (1): `classify_gap` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L290))  

### `classify_gap`

**py function** · `public` · [lines 281–290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L281-L290)

```python
def classify_gap(message, subject, boundaries):
```

Classify one gap as language, host, regex, async or external.

**Used by** (1): `diagnostic_gaps` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L300))  
**Calls** (1): [`is_host_subject`](scripts-pedestal-upstream-audit_py)  

### `diagnostic_gaps`

**py function** · `public` · [lines 293–308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L293-L308)

```python
def diagnostic_gaps(diagnostic, boundaries):
```

Every error of a full compiler diagnostic as `{code, class, subject, count}`,
one entry per distinct construct, sorted by code, class and subject.

**Used by** (1): `measure` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L352))  
**Calls** (3): [`classify_gap`](scripts-pedestal-upstream-audit_py), [`gap_subject`](scripts-pedestal-upstream-audit_py), [`span_token`](scripts-pedestal-upstream-audit_py)  

### `gap_inventory`

**py function** · `public` · [lines 311–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L311-L319)

```python
def gap_inventory(observations):
```

Per gap class, the number of pinned sources whose last step reports each subject.

**Used by** (1): `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L375))  

### `summary_markdown`

**py function** · `public` · [lines 322–330](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L322-L330)

```python
def summary_markdown(inventory):
```

A readable gap inventory: one table per class, language gaps first.

**Used by** (1): `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L392))  

### `measure`

**py function** · `public` · [lines 333–352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L333-L352)

```python
def measure(compiler, phase, source, output, source_root=None, boundaries=None):
```

Record diagnostics; tool crashes/timeouts cannot masquerade as language gaps.

**Used by** (1): `audit` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L365))  
**Calls** (2): [`diagnostic_gaps`](scripts-pedestal-upstream-audit_py), [`build`](scripts-wiki_reference-xref_py)  

### `audit`

**py function** · `public` · [lines 355–376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L355-L376)

```python
def audit(lock_path, compiler):
```

Read and build every pinned entry with `compiler`; return the observations
and the namespace boundaries.

**Used by** (1): `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L382))  
**Calls** (5): [`boundaries`](scripts-pedestal-upstream-audit_py), [`gap_inventory`](scripts-pedestal-upstream-audit_py), [`measure`](scripts-pedestal-upstream-audit_py), [`git`](scripts-pre-release-check_py), [`build`](scripts-wiki_reference-xref_py)  

### `main`

**py function** · `public` · [lines 379–421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L379-L421)

```python
def main():
```

Command-line entry point: check, pin, pin-sources, audit or summary.

**Calls** (6): [`audit`](scripts-pedestal-upstream-audit_py), [`boundaries`](scripts-pedestal-upstream-audit_py), [`outcomes`](scripts-pedestal-upstream-audit_py), [`pin`](scripts-pedestal-upstream-audit_py), [`pin_sources`](scripts-pedestal-upstream-audit_py), [`summary_markdown`](scripts-pedestal-upstream-audit_py)  

### `outcomes`

**py function** · `public` · [lines 408–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L408-L412)

```python
def outcomes(value):
```

The comparable phase, status, code, diagnostic and gaps of each observation.

**Used by** (1): `main` in [pedestal-upstream-audit.py](scripts-pedestal-upstream-audit_py) ([L413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-audit.py#L413))
