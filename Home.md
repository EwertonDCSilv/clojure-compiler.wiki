# clojure-compiler wiki

> Audited at commit [`732efac`](https://github.com/EwertonDCSilv/clojure-compiler/tree/732efac24c90762393915ae18d768f57f940c19e) (2026-12-11).

This wiki is the **internals guide** to `clojure-compiler`, an ahead-of-time
compiler from Clojure to native executables. It is built with Rust, Cranelift and
a C runtime. The wiki explains how the reader, analyzer, optimization IR, code
generator, runtime, compiled core and test infrastructure work together. It links
to the specifications, ADRs and rustdoc rather than repeating them.

The wiki has two layers:

- **[Code Reference](Code-Reference)**: generated from the source. It has one page
  for every folder and every code file. Each page lists every function, method,
  type, macro and test, with its signature, visibility, a permalink to its exact
  lines and the documentation comment written in the source. Start with the
  [folder tree](Code-Reference#folder-tree), a compiler crate in the sidebar, or the
  [C runtime](clojure-codegen-runtime).
- **Narrative guides**: architecture, the end-to-end compilation walkthrough and
  per-component internals. These are written under epic
  [#685](https://github.com/EwertonDCSilv/clojure-compiler/issues/685); see the
  [Documentation Plan](Documentation-Plan) for scope, page standard and status.

## Other entry points

- Users: [README](https://github.com/EwertonDCSilv/clojure-compiler#readme) and
  [`docs/usage.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/docs/usage.md).
- Contributors: [`CONTRIBUTING.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/CONTRIBUTING.md),
  [`docs/architecture.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/docs/architecture.md),
  [`specs/COMPILER_PIPELINE.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/specs/COMPILER_PIPELINE.md)
  and the [specification index](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/specs/README.md).

Reference pages are regenerated with `make wiki-reference WIKI_DIR=<wiki clone>`.
Guide pages are maintained through the repository workflow. Do not edit either
kind directly in the wiki: generated pages are overwritten.
