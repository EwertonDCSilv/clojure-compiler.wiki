# Documentation Plan

> Audited at commit [`732efac`](https://github.com/EwertonDCSilv/clojure-compiler/tree/732efac24c90762393915ae18d768f57f940c19e) (2026-12-11).
> Tracking epic: [#685](https://github.com/EwertonDCSilv/clojure-compiler/issues/685).

This page records the discovery and the delivery plan for a detailed **internals
guide** to the compiler, in the spirit of
[GCC Internals](https://gcc.gnu.org/onlinedocs/gccint/). It is a plan, not the
guide itself: pages marked *pending* below do not exist yet.

## Status: generated code reference

The [Code Reference](Code-Reference) is published. It is generated from the source
by `scripts/wiki_reference` and covers every folder, module, file and function:

- 700 pages from 412 code files and 287 folders, at commit `7da6c85`;
- every function, method, type, macro and test, with its signature, visibility,
  line permalink and source documentation;
- items without a doc comment marked *undocumented*.

Missing documentation for undocumented items is added in the source, where the
`docs-check` gate keeps it current. It is not written in the wiki. The narrative
guides below build on this reference.

## Why a wiki guide

The in-code documentation is complete and enforced. `make docs-check`
(`scripts/check-docs.sh`) requires:

- `//!` documentation in every Rust module;
- `cargo doc` with `-D missing-docs`;
- a subsystem header in every C runtime fragment;
- a contract comment on every `cljn_*` function;
- a docstring on every `defn` in the compiled core.

The specifications (`specs/`, 25 ADRs) record contracts and decisions.

What is missing is narrative, cross-cutting documentation that explains **how the
code works together**:

- a file-by-file map of every crate and runtime fragment;
- an end-to-end walkthrough with real outputs;
- value and GC-frame layout diagrams;
- the Rust↔C ABI mirror;
- "how to add X" recipes for contributors.

## Code inventory

Line counts exclude fixtures.

| Component | Rust | C | Clojure | Notes |
| --- | ---: | ---: | ---: | --- |
| `clojure-span` / `clojure-diagnostics` / `clojure-syntax` | 422 / 264 / 605 | | | foundations |
| `clojure-reader` | 7,618 | | 241 | 23 source modules, fuzzing |
| `clojure-value` / `clojure-interp` | 657 / 4,436 | | 102 | build-time macro bootstrap |
| `clojure-analyzer` | 14,059 | | | 43 source modules |
| `clojure-ir` | 2,800 | | | optional optimization IR (ADR-0014) |
| `clojure-codegen` | 7,471 | 12,602 | | Cranelift lowering; 28 runtime fragments plus the JVM bridge |
| `clojure-native-cli` | 8,172 | | 4,445 | includes `core_compiled.clj` (3,959 lines) |
| `clojure-test-support` | 7,430 | | | conformance, oracle, suite generator |
| `src/stdlib` | | | 1,688 | `cljn.*` and `clojure.*` namespaces |

```mermaid
graph LR
  span --> diagnostics --> syntax --> reader --> analyzer --> codegen --> cli[native-cli]
  span --> ir --> codegen
  syntax --> value --> interp --> cli
  reader --> interp
  reader --> testsupport[test-support]
```

## Decisions

1. **Versioned source.** Pages live in `docs/wiki/` in the main repository and
   go through pull requests, the changelog and the gate.
   `scripts/publish-wiki.sh` mirrors them to this wiki, so pages are not edited
   here directly.
2. **English**, as for all technical documentation (see `AGENTS.md`). Portuguese
   diagnostics and CLI output are quoted verbatim.
3. **Explain and link; do not duplicate.** Specifications, ADRs and rustdoc stay
   normative.
4. **Current behavior only.** Future capability is marked **Planned** and linked
   to its specification or ADR.
5. **Traceability.** Every page states `Audited at commit <sha>`, and code links
   are permalinks to that commit.
6. **Mermaid diagrams.**

## Page standard

Every component page contains:

1. purpose and place in the pipeline;
2. a source map, with every file, its size and its responsibility;
3. the key data structures, with diagrams;
4. algorithms, step by step;
5. invariants and contracts (`INVARIANT:`, `GC:`, `ABI:`, `SAFETY:`);
6. errors and diagnostics;
7. a worked example, with the command and its captured output;
8. the tests and fixtures that cover the component;
9. related ADRs and specifications;
10. limitations and **Planned** items.

## Gate: `make wiki-check`

The gate verifies four things:

- referenced repository paths exist;
- links between wiki pages resolve;
- every page has an audit header;
- **source coverage**: every file under `src/compiler/*/src/**`, every runtime
  `*.c` file, `src/stdlib/**` and `scripts/*` appears in some page's source map.

Source coverage starts in report mode and becomes blocking in
[#703](https://github.com/EwertonDCSilv/clojure-compiler/issues/703).

## Tasks

| Phase | Issue | SP | Page(s) |
| ---: | --- | ---: | --- |
| 1 | [#686](https://github.com/EwertonDCSilv/clojure-compiler/issues/686) | 5 | Wiki source, conventions, publishing and `wiki-check` |
| 2 | [#687](https://github.com/EwertonDCSilv/clojure-compiler/issues/687) | 5 | Architecture overview and compilation walkthrough |
| 2 | [#688](https://github.com/EwertonDCSilv/clojure-compiler/issues/688) | 3 | Foundations: span, diagnostics, syntax |
| 3 | [#689](https://github.com/EwertonDCSilv/clojure-compiler/issues/689) | 5 | Reader |
| 3 | [#690](https://github.com/EwertonDCSilv/clojure-compiler/issues/690) | 5 | Bootstrap interpreter |
| 3 | [#691](https://github.com/EwertonDCSilv/clojure-compiler/issues/691) | 8 | Analyzer: AST and core forms |
| 3 | [#692](https://github.com/EwertonDCSilv/clojure-compiler/issues/692) | 8 | Analyzer: types, interop and async |
| 3 | [#693](https://github.com/EwertonDCSilv/clojure-compiler/issues/693) | 5 | Optimization IR |
| 3 | [#694](https://github.com/EwertonDCSilv/clojure-compiler/issues/694) | 8 | Codegen: Cranelift lowering |
| 3 | [#695](https://github.com/EwertonDCSilv/clojure-compiler/issues/695) | 5 | Codegen: GC and ABI |
| 3 | [#696](https://github.com/EwertonDCSilv/clojure-compiler/issues/696) | 8 | Runtime: values, GC and collections |
| 3 | [#697](https://github.com/EwertonDCSilv/clojure-compiler/issues/697) | 8 | Runtime: text, I/O and network |
| 3 | [#698](https://github.com/EwertonDCSilv/clojure-compiler/issues/698) | 5 | Compiled core and stdlib |
| 3 | [#699](https://github.com/EwertonDCSilv/clojure-compiler/issues/699) | 3 | CLI and project build |
| 3 | [#700](https://github.com/EwertonDCSilv/clojure-compiler/issues/700) | 5 | Testing and conformance |
| 3 | [#701](https://github.com/EwertonDCSilv/clojure-compiler/issues/701) | 3 | Development, gates, CI and benchmarks |
| 4 | [#702](https://github.com/EwertonDCSilv/clojure-compiler/issues/702) | 5 | How-to guides and glossary |
| 5 | [#703](https://github.com/EwertonDCSilv/clojure-compiler/issues/703) | 3 | Final publication and blocking coverage |

The tasks total 97 story points, and each task is at most 8. Phase 3 pages are
independent of each other.

## Boundaries

- [#578](https://github.com/EwertonDCSilv/clojure-compiler/issues/578) owns
  synchronization of existing in-repository documents. That includes
  [#352](https://github.com/EwertonDCSilv/clojure-compiler/issues/352), the runtime
  module table.
- Code/documentation divergences found while writing become separate issues.
  They are not fixed silently inside documentation tasks.
- No behavior, fixture, checksum or benchmark changes are part of this epic.
