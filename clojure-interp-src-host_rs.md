# `src/compiler/clojure-interp/src/host.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [host.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs) · **Language:** Rust · **Lines:** 109 · **Functions:** 4 (4 documented)

## Overview

Build-time host functions and macros for user macros (issue #268).

User macros and the definitions they read run in this interpreter while the
build expands. Pedestal reads configuration there (`System/getProperty`,
`System/getenv`, classpath resources). The interpreter resolves a qualified
call by its name, so these natives are installed under their simple names:

- `getProperty`: nil, since the build has no JVM system properties;
- `getenv`: the build process's environment variable, or nil;
- `resource`: nil, since no classpath resources are bundled;
- `valueOf`: `Boolean/valueOf`, true only for `"true"` ignoring case.

Configuration is therefore read at build time, once, from the build environment.
The module also provides `boolean?`, `qualified-symbol?` and the `when-let` macro.

## At a glance

- **Defines:** 4 fn
- **Used by:** [lib.rs](clojure-interp-src-lib_rs) (1)
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (7), [lib.rs](clojure-span-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (3), [lib.rs](clojure-interp-src-lib_rs) (2), [strings.rs](clojure-interp-src-strings_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L22) | fn | `install` | Defines the native `name` in `it`. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L31) | fn | `one` | The single argument of `name`, or an arity error. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L42) | fn | `install_natives` | Installs the build-time host natives into `it`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L79) | fn | `expand_macro` | Expands the build-time macros this module owns, or returns `None`. |

## Items

### `install`

**fn** · `pub(in ::host)` · [lines 22–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L22-L28)

```rust
fn install(
    it: &mut Interp,
    name: &'static str,
    f: impl Fn(&[Value]) -> Result<Value, String> + 'static,
)
```

Defines the native `name` in `it`.

**Calls** (4): [`Interp`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `one`

**fn** · `pub(in ::host)` · [lines 31–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L31-L39)

```rust
fn one<'a>(name: &str, args: &'a [Value]) -> Result<&'a Value, String>
```

The single argument of `name`, or an arity error.

**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `install_natives`

**fn** · `pub(crate)` · [lines 42–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L42-L74)

```rust
pub(crate) fn install_natives(it: &mut Interp)
```

Installs the build-time host natives into `it`.

**Used by** (1): `with_gensym` in [lib.rs](clojure-interp-src-lib_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L124))  
**Calls** (5): [`Interp`](clojure-interp-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `expand_macro`

**fn** · `pub(crate)` · [lines 79–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L79-L108)

```rust
pub(crate) fn expand_macro(name: &str, args: &[SForm], span: Span, temp: String) -> Option<SForm>
```

Expands the build-time macros this module owns, or returns `None`.

`(when-let [b v] body...)` becomes `(let* [t v] (if t (let [b t] body...) nil))`.

**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
