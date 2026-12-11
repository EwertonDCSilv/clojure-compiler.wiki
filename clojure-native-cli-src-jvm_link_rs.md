# `src/compiler/clojure-native-cli/src/jvm_link.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [jvm_link.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs) · **Language:** Rust · **Lines:** 157 · **Functions:** 6 (6 documented)

## Overview

Build options and linking of the generic JVM bridge (ADR-0024, #459).

`build --jvm-interop` lowers interop outside the host-class registry to the
JVM bridge. The bridge needs three things at link time:

- the compiled `cljn.bridge.Invoke` class, built with the JDK's `javac` and
  embedded as a C array;
- `clojure_codegen::JVM_BRIDGE_C`, appended to the runtime translation unit;
- the JDK's JNI headers and `-ldl`.

The JDK is `$JAVA_HOME`, else the installation that owns `javac` on `PATH`.
`--jvm-classpath CP` records a classpath in the binary. Without
`--jvm-interop`, the runtime and the link are unchanged, so default builds
never contain the bridge and never need a JDK.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L21) | struct | `JvmOptions` | The JVM-bridge options of one `build`. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L29) | struct | `RuntimeLink` | The runtime source to compile and the extra C compiler arguments. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L43) | fn | `take_options` | Splits the JVM-bridge flags out of `build` arguments `args`, returning the remaining arguments in order and the parsed options. |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L69) | fn | `runtime` | The runtime for this build: `clojure_codegen::RUNTIME_C`, plus the bridge when `options.enabled`. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L92) | fn | `jdk_home` | `$JAVA_HOME`, else the parent of the `bin` directory holding `javac`. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L107) | fn | `compile_invoke` | The bytes of `cljn/bridge/Invoke.class`, compiled with the JDK in `jdk` inside the scratch directory `dir`, which is removed afterwards. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L129) | fn | `bridge_prelude` | The C definitions the bridge fragment expects before it: the class bytes (`cljn_bridge_class`, `cljn_bridge_class_len`) and the recorded classpath (`cljn_jvm_c… |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L143) | fn | `c_string_body` | `text` escaped for a C string literal: backslash, quote and every byte outside printable ASCII as an octal escape. |

## Items

### `JvmOptions`

**struct** · `pub(crate)` · [lines 21–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L21-L26)

```rust
pub(crate) struct JvmOptions
```

The JVM-bridge options of one `build`.

| Member | Description |
| --- | --- |
| `enabled` | `--jvm-interop`: lower unregistered interop to the bridge and link it. |
| `classpath` | `--jvm-classpath CP`: the classpath recorded in the binary. |

### `RuntimeLink`

**struct** · `pub(crate)` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L29-L34)

```rust
pub(crate) struct RuntimeLink
```

The runtime source to compile and the extra C compiler arguments.

| Member | Description |
| --- | --- |
| `source` | The complete C translation unit of the runtime. |
| `cc_args` | Include paths and libraries the bridge needs; empty without it. |

### `take_options`

**fn** · `pub(crate)` · [lines 43–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L43-L61)

```rust
pub(crate) fn take_options(args: &[String]) -> Result<(Vec<String>, JvmOptions), String>
```

Splits the JVM-bridge flags out of `build` arguments `args`, returning the
remaining arguments in order and the parsed options.

#### Errors

A Portuguese message for `--jvm-classpath` without a value or without
`--jvm-interop`.

### `runtime`

**fn** · `pub(crate)` · [lines 69–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L69-L89)

```rust
pub(crate) fn runtime(options: &JvmOptions, scratch: &Path) -> Result<RuntimeLink, String>
```

The runtime for this build: `clojure_codegen::RUNTIME_C`, plus the bridge
when `options.enabled`. `scratch` is a temporary directory for `javac`.

#### Errors

A Portuguese message when the JDK or `javac` is unavailable or fails.

### `jdk_home`

**fn** · `pub(in ::jvm_link)` · [lines 92–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L92-L103)

```rust
fn jdk_home() -> Result<PathBuf, String>
```

`$JAVA_HOME`, else the parent of the `bin` directory holding `javac`.

### `compile_invoke`

**fn** · `pub(in ::jvm_link)` · [lines 107–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L107-L124)

```rust
fn compile_invoke(jdk: &Path, dir: &Path) -> Result<Vec<u8>, String>
```

The bytes of `cljn/bridge/Invoke.class`, compiled with the JDK in `jdk`
inside the scratch directory `dir`, which is removed afterwards.

### `bridge_prelude`

**fn** · `pub(in ::jvm_link)` · [lines 129–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L129-L139)

```rust
fn bridge_prelude(class: &[u8], classpath: Option<&str>) -> String
```

The C definitions the bridge fragment expects before it: the class bytes
(`cljn_bridge_class`, `cljn_bridge_class_len`) and the recorded classpath
(`cljn_jvm_classpath`, empty when none).

### `c_string_body`

**fn** · `pub(in ::jvm_link)` · [lines 143–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/jvm_link.rs#L143-L152)

```rust
fn c_string_body(text: &str) -> String
```

`text` escaped for a C string literal: backslash, quote and every byte
outside printable ASCII as an octal escape.
