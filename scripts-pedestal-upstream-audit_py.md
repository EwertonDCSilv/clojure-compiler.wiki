# `scripts/pedestal-upstream-audit.py`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [pedestal-upstream-audit.py](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py) · **Language:** Python · **Lines:** 422 · **Functions:** 19 (14 documented)

## Overview

Verify and measure the pinned Pedestal corpus without resolving dependencies.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L36) | py function | `digest` | *undocumented* |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L40) | py function | `safe_path` | *undocumented* |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L47) | py function | `verify` | Return the pinned manifest after checking its integrity contracts. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L97) | py function | `pin` | Normalize an existing JVM basis; no resolution, downloads or source evaluation. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L148) | py function | `reachable` | Namespaces required, transitively, by the native-source-candidate entries. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L161) | py function | `pin_policy` | Return (pinnable, license path or None) for an artifact coordinate. |
| [169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L169) | py function | `pin_sources` | Pin reachable Pedestal sources from verified archives as `pinned-dependency` entries. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L211) | py function | `boundaries` | Classify reachable namespaces that are not pinned: native-stdlib, platform or external. |
| [241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L241) | py function | `span_token` | The symbol starting at 1-based `column` of a source line, skipping one `(`. |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L247) | py function | `gap_subject` | The construct a diagnostic is about: the unresolved name, qualified as written at the span (for example `Math/floorDiv`), an unknown `extend-type` type, the ho… |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L267) | py function | `is_host_subject` | Whether a symbol names Java interop: `.`, `..`, `.method`, `Class.`, `Class/member` or `Class`. |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L279) | py function | `classify_gap` | Classify one gap as language, host, regex, async or external. |
| [291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L291) | py function | `diagnostic_gaps` | Every error of a full compiler diagnostic as `{code, class, subject, count}`, one entry per distinct construct, sorted by code, class and subject. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L309) | py function | `gap_inventory` | Per gap class, the number of pinned sources whose last step reports each subject. |
| [320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L320) | py function | `summary_markdown` | A readable gap inventory: one table per class, language gaps first. |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L331) | py function | `measure` | Record diagnostics; tool crashes/timeouts cannot masquerade as language gaps. |
| [353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L353) | py function | `audit` | *undocumented* |
| [374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L374) | py function | `main` | *undocumented* |
| [402](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L402) | py function | `outcomes` | *undocumented* |

## Items

### `digest`

**py function** · `public` · [lines 36–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L36-L37)

```python
def digest(data):
```

*undocumented.*

### `safe_path`

**py function** · `public` · [lines 40–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L40-L44)

```python
def safe_path(root, relative):
```

*undocumented.*

### `verify`

**py function** · `public` · [lines 47–94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L47-L94)

```python
def verify(lock_path, m2=None):
```

Return the pinned manifest after checking its integrity contracts.

### `pin`

**py function** · `public` · [lines 97–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L97-L145)

```python
def pin(basis, m2, lock_path):
```

Normalize an existing JVM basis; no resolution, downloads or source evaluation.

### `reachable`

**py function** · `public` · [lines 148–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L148-L158)

```python
def reachable(lock):
```

Namespaces required, transitively, by the native-source-candidate entries.

### `pin_policy`

**py function** · `public` · [lines 161–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L161-L166)

```python
def pin_policy(coordinate):
```

Return (pinnable, license path or None) for an artifact coordinate.

### `pin_sources`

**py function** · `public` · [lines 169–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L169-L208)

```python
def pin_sources(lock_path, m2):
```

Pin reachable Pedestal sources from verified archives as `pinned-dependency` entries.

Every source is extracted from its locked JAR and must match the manifest hash
before anything is written; existing pinned bytes are never replaced.

### `boundaries`

**py function** · `public` · [lines 211–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L211-L223)

```python
def boundaries(lock):
```

Classify reachable namespaces that are not pinned: native-stdlib, platform or external.

### `span_token`

**py function** · `public` · [lines 241–244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L241-L244)

```python
def span_token(text, column):
```

The symbol starting at 1-based `column` of a source line, skipping one `(`.

### `gap_subject`

**py function** · `public` · [lines 247–264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L247-L264)

```python
def gap_subject(message, token):
```

The construct a diagnostic is about: the unresolved name, qualified as written
at the span (for example `Math/floorDiv`), an unknown `extend-type` type, the
host class or member of E0140/E0141 as written (`StringBuilder.`), or the
message itself.

### `is_host_subject`

**py function** · `public` · [lines 267–276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L267-L276)

```python
def is_host_subject(subject):
```

Whether a symbol names Java interop: `.`, `..`, `.method`, `Class.`,
`Class/member` or `Class`.

### `classify_gap`

**py function** · `public` · [lines 279–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L279-L288)

```python
def classify_gap(message, subject, boundaries):
```

Classify one gap as language, host, regex, async or external.

### `diagnostic_gaps`

**py function** · `public` · [lines 291–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L291-L306)

```python
def diagnostic_gaps(diagnostic, boundaries):
```

Every error of a full compiler diagnostic as `{code, class, subject, count}`,
one entry per distinct construct, sorted by code, class and subject.

### `gap_inventory`

**py function** · `public` · [lines 309–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L309-L317)

```python
def gap_inventory(observations):
```

Per gap class, the number of pinned sources whose last step reports each subject.

### `summary_markdown`

**py function** · `public` · [lines 320–328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L320-L328)

```python
def summary_markdown(inventory):
```

A readable gap inventory: one table per class, language gaps first.

### `measure`

**py function** · `public` · [lines 331–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L331-L350)

```python
def measure(compiler, phase, source, output, source_root=None, boundaries=None):
```

Record diagnostics; tool crashes/timeouts cannot masquerade as language gaps.

### `audit`

**py function** · `public` · [lines 353–371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L353-L371)

```python
def audit(lock_path, compiler):
```

*undocumented.*

### `main`

**py function** · `public` · [lines 374–414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L374-L414)

```python
def main():
```

*undocumented.*

### `outcomes`

**py function** · `public` · [lines 402–405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/pedestal-upstream-audit.py#L402-L405)

```python
def outcomes(value):
```

*undocumented.*
