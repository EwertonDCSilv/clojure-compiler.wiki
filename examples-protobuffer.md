# `examples/protobuffer/`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Parent:** [examples](examples) · **Source:** [examples/protobuffer](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer) · **Files:** 43 · **Functions:** 35 (7 documented)

## Overview

A single Clojure server, [`server.clj`](server.clj), describes two UI screens as
`native_ui.v2.UiScreen` Protocol Buffers messages ([`widgets.proto`](widgets.proto))
and serves them over HTTP. A Flutter client renders whatever the server sends.

## Folders

| Folder | Files | Functions | Documented |
| --- | ---: | ---: | ---: |
| [dart_client/](examples-protobuffer-dart_client) | 7 | 0 | 0 |
| [flutter_web/](examples-protobuffer-flutter_web) | 28 | 0 | 0 |
| [jvm/](examples-protobuffer-jvm) | 3 | 14 | 0 |

## Files

| File | Lines | Functions | Summary |
| --- | ---: | ---: | --- |
| [.gitignore](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/.gitignore) | 6 | — | data or configuration |
| [README.md](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/README.md) | 141 | — | Protobuf server-driven UI — one source, two runtimes |
| [equivalence-gate.sh](examples-protobuffer-equivalence-gate_sh) | 156 | 9 (6 doc) | Equivalence gate for the Protobuf server-driven UI example (#334). |
| [server.clj](examples-protobuffer-server_clj) | 362 | 12 (1 doc) | Protobuf UI example, loaded as a script on native or JVM with cljn.* providers. |
| [widgets.proto](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/examples/protobuffer/widgets.proto) | 44 | — | data or configuration |
