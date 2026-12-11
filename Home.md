# clojure-compiler wiki

> Audited at commit [`732efac`](https://github.com/EwertonDCSilv/clojure-compiler/tree/732efac24c90762393915ae18d768f57f940c19e) (2026-12-11).

This wiki is the **internals guide** to `clojure-compiler`, an ahead-of-time
compiler from Clojure to native executables. It is built with Rust, Cranelift and
a C runtime. The wiki explains how the reader, analyzer, optimization IR, code
generator, runtime, compiled core and test infrastructure work together. It links
to the specifications, ADRs and rustdoc rather than repeating them.

The guide is being written under epic
[#685](https://github.com/EwertonDCSilv/clojure-compiler/issues/685). See the
[[Documentation Plan|Documentation-Plan]] for scope, page standard and status.

## Where to start today

- Users: [README](https://github.com/EwertonDCSilv/clojure-compiler#readme) and
  [`docs/usage.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/docs/usage.md).
- Contributors: [`CONTRIBUTING.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/CONTRIBUTING.md),
  [`docs/architecture.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/docs/architecture.md),
  [`specs/COMPILER_PIPELINE.md`](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/specs/COMPILER_PIPELINE.md)
  and the [specification index](https://github.com/EwertonDCSilv/clojure-compiler/blob/master/specs/README.md).

Pages are maintained in the main repository and published here, so do not edit
them in the wiki directly.
