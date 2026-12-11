# `scripts/test-jvm-bridge.sh`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [scripts](scripts) · **Source:** [test-jvm-bridge.sh](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/scripts/test-jvm-bridge.sh) · **Language:** Shell · **Lines:** 36 · **Functions:** 0 (0 documented)

## Overview

Opt-in gate of the generic JVM bridge (ADR-0024, #459). Needs a JDK: javac,
the JNI headers and libjvm. The default test suite never runs these tests,
because native verification must not require Java.

1. Compiles the bridge fragment's C unit harness with the strict lint flags
and runs it.
2. Runs the ignored E2E tests of clojure-native-cli/tests/jvm_bridge.rs.
