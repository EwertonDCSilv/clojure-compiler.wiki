# `src/compiler/clojure-analyzer/src/record_fields.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [record_fields.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs) · **Language:** Rust · **Lines:** 69 · **Functions:** 3 (3 documented)

## Overview

Record fields read through interop, `(.field r)` (issue #391).

On the JVM a `defrecord` is a class whose fields are public, so code such as
Pedestal's `print-method` for `Interceptor` reads them with `(.name i)`. A
native record keeps its fields in its map, so `Analyzer::analyze_interop`
asks this module first: `(.member target)` with no arguments, where `member`
is not a registered host instance method but is a field of some record of the
program, becomes `(clojure.core/__cljn-record-field target :member)`. That
function returns the field of a record that has it and throws otherwise, so
the read does not depend on a type hint. A registered host member of the same
name keeps the registry lowering.

## At a glance

- **Defines:** 2 fn, 1 method
- **Used by:** [interop.rs](clojure-analyzer-src-interop_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (5), [lib.rs](clojure-span-src-lib_rs) (4), [ast.rs](clojure-analyzer-src-ast_rs) (1), [host_classes.rs](clojure-analyzer-src-host_classes_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) (3)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L22) | fn | `reads_record_field` | Whether `(.member target)` with `arity` arguments reads a record field: no host instance method claims it and `fields` (all record fields) contains it. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L31) | fn | `field_read` | `(clojure.core/__cljn-record-field target :field)` at `span`. |
| [52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L52) | method | `crate::analysis::Analyzer::analyze_record_field_read` | Analyzes `(.member target)` as a read of record field `member`, or returns `None` to leave the form to the host-class registry. |

## Items

### `reads_record_field`

**fn** · `pub(in ::record_fields)` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L22-L28)

```rust
fn reads_record_field(
    member: &str,
    arity: usize,
    fields: &std::collections::HashSet<String>,
) -> bool
```

Whether `(.member target)` with `arity` arguments reads a record field: no
host instance method claims it and `fields` (all record fields) contains it.

**Used by** (1): `analyze_record_field_read` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L59))  
**Calls** (1): [`has_instance_method`](clojure-analyzer-src-host_classes_rs)  
**Exercised by tests** (2): `a_zero_argument_member_named_like_a_record_field_reads_it` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L15)), `other_members_arities_and_host_methods_are_not_field_reads` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L21))  

### `field_read`

**fn** · `pub(in ::record_fields)` · [lines 31–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L31-L42)

```rust
fn field_read(target: &SForm, field: &str, span: Span) -> SForm
```

`(clojure.core/__cljn-record-field target :field)` at `span`.

**Used by** (1): `analyze_record_field_read` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L62))  
**Calls** (6): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `the_read_passes_the_target_and_the_field_keyword` in [mod.rs](clojure-analyzer-tests-unit-record_fields-mod_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/record_fields/mod.rs#L34))  

### `crate::analysis::Analyzer::analyze_record_field_read`

**method** · `pub(crate)` · in `impl crate::analysis::Analyzer` · [lines 52–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/record_fields.rs#L52-L63)

```rust
pub(crate) fn analyze_record_field_read(
    &mut self,
    member: &str,
    args: &[SForm],
    span: Span,
) -> Option<Result<Ast, Diagnostic>>
```

Analyzes `(.member target)` as a read of record field `member`, or returns
`None` to leave the form to the host-class registry. `args` includes the
target.

#### Errors

Analysis errors of the target.

**Used by** (1): `analyze_interop` in [interop.rs](clojure-analyzer-src-interop_rs) ([L370](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/interop.rs#L370))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`field_read`](clojure-analyzer-src-record_fields_rs), [`reads_record_field`](clojure-analyzer-src-record_fields_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
