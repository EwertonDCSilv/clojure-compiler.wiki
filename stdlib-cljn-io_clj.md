# `src/stdlib/cljn/io.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/stdlib/cljn](stdlib-cljn) · **Source:** [io.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj) · **Language:** Clojure · **Lines:** 419 · **Functions:** 62 (62 documented)

## Overview

Compiler-owned native I/O namespace (issue #103).

`cljn.io` is always-available sugar: referencing a qualified name such as
`cljn.io/exists?` auto-loads this module (no `:require`). Each function
validates its arguments and throws a `cljn.io/IOException`-shaped data map
`{:kind :invalid-input}` on bad input, so error handlers read `(:kind (ex-data e))`.
Paths are plain strings in this subset. Functions delegate to the low-level
ADR-0007 runtime primitives; stream state and byte-stream constructors are
added incrementally.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L12) | defn- | `fail` | Throws the stable invalid-input payload used by this native subset. |
| [17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L17) | defn- | `guard` | Runs thunk `f`, translating any native failure into `:invalid-input`. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L22) | defn- | `a-byte?` | True when `x` is an integer in the inclusive 0..255 byte range. |
| [31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L31) | defn- | `path-value?` | True when `x` is a path value produced by `path`. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L36) | defn- | `path-str` | Returns the underlying string of a path value. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L41) | defn | `bytes` | Builds a new byte array from a vector of 0..255 integers. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L46) | defn | `bytes?` | Returns true when `b` is a byte array. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L51) | defn | `bytes->string` | Decodes a byte array as UTF-8 text, raising on invalid UTF-8. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L56) | defn | `bytes->vector` | Returns a vector of the 0..255 integers in a byte array. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L61) | defn | `string->bytes` | Encodes a string as its UTF-8 byte array. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L66) | defn | `byte-count` | Returns the number of bytes in a byte array. |
| [71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L71) | defn | `path` | Coerces a string into a path value. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L77) | defn | `exists?` | Returns true when the path exists. |
| [82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L82) | defn | `directory?` | Returns true when the path is a directory. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L87) | defn | `file?` | Returns true when the path is a regular file. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L92) | defn | `file-name` | Returns the final segment of a path value. |
| [97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L97) | defn | `parent` | Returns the parent of a path value, or nil at the root. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L102) | defn | `join` | Joins a base path value with additional string segments. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L109) | defn | `create-directory!` | Creates a single directory. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L117) | defn | `create-directories!` | Creates a directory and any missing parents. |
| [123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L123) | defn | `delete!` | Deletes a file or empty directory. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L133) | defn | `list` | Returns the entries of a directory. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L138) | defn | `move!` | Renames a source path to a destination path. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L147) | defn- | `open-reader?` | True when `r` is an open reader handle. |
| [152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L152) | defn- | `open-writer?` | True when `w` is an open writer handle. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L157) | defn- | `open-in` | Opens a file path for reading, raising `:invalid-input` on failure. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L162) | defn- | `open-out` | Opens a file path for writing, raising `:invalid-input` on failure. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L167) | defn | `reader` | Opens a file path as a character reader; trailing options are accepted. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L172) | defn | `input-stream` | Opens a file path as a binary input stream (a reader in this subset). |
| [177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L177) | defn | `writer` | Opens a file path as a character writer; trailing options are accepted. |
| [182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L182) | defn | `output-stream` | Opens a file path as a binary output stream (a writer in this subset). |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L187) | defn | `string-reader` | Returns a reader over an in-memory string. |
| [192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L192) | defn | `string-writer` | Returns an in-memory string writer; an optional non-negative capacity hint is accepted. |
| [200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L200) | defn | `writer-string` | Returns the accumulated text of a string writer. |
| [205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L205) | defn | `read-char` | Reads one character from an open reader, or nil at end of input. |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L210) | defn | `read-line` | Reads one line (without the newline) from an open reader, or nil at end. |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L215) | defn | `unread-char` | Pushes character `ch` back into open reader `r` for the next read, requiring a prior read. |
| [221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L221) | defn | `write!` | Writes string `s` to open writer `w`. |
| [226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L226) | defn | `flush!` | Flushes an open writer. |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L231) | defn | `close!` | Closes a file or string reader/writer handle; closing twice is allowed. |
| [237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L237) | defn | `closed?` | Returns true when the stream handle is closed. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L245) | defn | `byte-input-stream` | Returns a byte input stream over a byte array. |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L250) | defn | `byte-output-stream` | Returns a byte output stream; an optional non-negative capacity hint is accepted. |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L258) | defn | `read-bytes` | Reads up to `n` bytes from an open byte input stream. |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L265) | defn | `write-bytes!` | Writes byte array `b` to an open byte output stream. |
| [272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L272) | defn | `output-bytes` | Returns the accumulated bytes of a byte output stream. |
| [277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L277) | defn | `read-block!` | Reads up to `n` items (characters or bytes) from an open reader. |
| [286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L286) | defn | `seek!` | Seeks an open file reader to absolute byte offset `n`. |
| [293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L293) | defn | `truncate!` | Truncates an open file writer to `n` bytes. |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L300) | defn | `position` | Returns the current byte position of an open file reader. |
| [309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L309) | defn | `create-symlink!` | Creates a symbolic link `linkpath` pointing at `target`. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L316) | defn | `read-link` | Returns the target of a symbolic link. |
| [321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L321) | defn | `symlink?` | Returns true when the path names a symbolic link. |
| [326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L326) | defn | `copy!` | Copies the file at `src` to `dst`. |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L335) | defn | `absolute?` | Returns true when the path value is absolute (leading `/`). |
| [340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L340) | defn | `normalize` | Lexically normalizes a path value, collapsing `.` and `..` without touching the filesystem; returns a path value. |
| [346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L346) | defn | `real-path` | Resolves a path value to its canonical form, following symlinks and requiring every component to exist; returns a path value. |
| [354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L354) | defn | `attributes` | Returns a metadata map for an existing file path (string); raises `:invalid-input` when the path does not exist. |
| [362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L362) | defn- | `copy-tree-into` | Recursively copies directory `src` into freshly-created `dst`, preserving symbolic links as links and streaming regular files through byte arrays. |
| [382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L382) | defn | `copy-tree!` | Recursively copies directory `src` to `dst`, preserving symbolic links. |
| [391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L391) | defn- | `delete-tree-rec` | Recursively removes directory `p` and its contents, unlinking symbolic links without following them. |
| [409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L409) | defn | `delete-tree!` | Recursively deletes directory `p`. |

## Items

### `fail`

**defn-** · `private` · [lines 12–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L12-L15)

```clojure
(defn- fail [])
```

Throws the stable invalid-input payload used by this native subset.

### `guard`

**defn-** · `private` · [lines 17–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L17-L20)

```clojure
(defn- guard [f])
```

Runs thunk `f`, translating any native failure into `:invalid-input`.

### `a-byte?`

**defn-** · `private` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L22-L25)

```clojure
(defn- a-byte? [x])
```

True when `x` is an integer in the inclusive 0..255 byte range.

### `path-value?`

**defn-** · `private` · [lines 31–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L31-L34)

```clojure
(defn- path-value? [x])
```

True when `x` is a path value produced by `path`.

### `path-str`

**defn-** · `private` · [lines 36–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L36-L39)

```clojure
(defn- path-str [p])
```

Returns the underlying string of a path value.

### `bytes`

**defn** · `public` · [lines 41–44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L41-L44)

```clojure
(defn bytes [v])
```

Builds a new byte array from a vector of 0..255 integers.

### `bytes?`

**defn** · `public` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L46-L49)

```clojure
(defn bytes? [b])
```

Returns true when `b` is a byte array.

### `bytes->string`

**defn** · `public` · [lines 51–54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L51-L54)

```clojure
(defn bytes->string [b])
```

Decodes a byte array as UTF-8 text, raising on invalid UTF-8.

### `bytes->vector`

**defn** · `public` · [lines 56–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L56-L59)

```clojure
(defn bytes->vector [b])
```

Returns a vector of the 0..255 integers in a byte array.

### `string->bytes`

**defn** · `public` · [lines 61–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L61-L64)

```clojure
(defn string->bytes [s])
```

Encodes a string as its UTF-8 byte array.

### `byte-count`

**defn** · `public` · [lines 66–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L66-L69)

```clojure
(defn byte-count [b])
```

Returns the number of bytes in a byte array.

### `path`

**defn** · `public` · [lines 71–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L71-L75)

```clojure
(defn path [s])
```

Coerces a string into a path value. Path-algebra functions require a value
produced here rather than a bare string.

### `exists?`

**defn** · `public` · [lines 77–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L77-L80)

```clojure
(defn exists? [p])
```

Returns true when the path exists.

### `directory?`

**defn** · `public` · [lines 82–85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L82-L85)

```clojure
(defn directory? [p])
```

Returns true when the path is a directory.

### `file?`

**defn** · `public` · [lines 87–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L87-L90)

```clojure
(defn file? [p])
```

Returns true when the path is a regular file.

### `file-name`

**defn** · `public` · [lines 92–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L92-L95)

```clojure
(defn file-name [p])
```

Returns the final segment of a path value.

### `parent`

**defn** · `public` · [lines 97–100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L97-L100)

```clojure
(defn parent [p])
```

Returns the parent of a path value, or nil at the root.

### `join`

**defn** · `public` · [lines 102–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L102-L107)

```clojure
(defn join [base & segments])
```

Joins a base path value with additional string segments.

### `create-directory!`

**defn** · `public` · [lines 109–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L109-L115)

```clojure
(defn create-directory! [p & options])
```

Creates a single directory. Optional trailing options are accepted; creating
an existing directory is an error.

### `create-directories!`

**defn** · `public` · [lines 117–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L117-L121)

```clojure
(defn create-directories! [p & options])
```

Creates a directory and any missing parents. Optional trailing options are
accepted.

### `delete!`

**defn** · `public` · [lines 123–131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L123-L131)

```clojure
(defn delete! [p & options])
```

Deletes a file or empty directory. With a trailing option, a missing target
is ignored instead of raising.

### `list`

**defn** · `public` · [lines 133–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L133-L136)

```clojure
(defn list [p])
```

Returns the entries of a directory.

### `move!`

**defn** · `public` · [lines 138–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L138-L143)

```clojure
(defn move! [src dst])
```

Renames a source path to a destination path.

### `open-reader?`

**defn-** · `private` · [lines 147–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L147-L150)

```clojure
(defn- open-reader? [r])
```

True when `r` is an open reader handle.

### `open-writer?`

**defn-** · `private` · [lines 152–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L152-L155)

```clojure
(defn- open-writer? [w])
```

True when `w` is an open writer handle.

### `open-in`

**defn-** · `private` · [lines 157–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L157-L160)

```clojure
(defn- open-in [p])
```

Opens a file path for reading, raising `:invalid-input` on failure.

### `open-out`

**defn-** · `private` · [lines 162–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L162-L165)

```clojure
(defn- open-out [p])
```

Opens a file path for writing, raising `:invalid-input` on failure.

### `reader`

**defn** · `public` · [lines 167–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L167-L170)

```clojure
(defn reader [p & options])
```

Opens a file path as a character reader; trailing options are accepted.

### `input-stream`

**defn** · `public` · [lines 172–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L172-L175)

```clojure
(defn input-stream [p & options])
```

Opens a file path as a binary input stream (a reader in this subset).

### `writer`

**defn** · `public` · [lines 177–180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L177-L180)

```clojure
(defn writer [p & options])
```

Opens a file path as a character writer; trailing options are accepted.

### `output-stream`

**defn** · `public` · [lines 182–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L182-L185)

```clojure
(defn output-stream [p & options])
```

Opens a file path as a binary output stream (a writer in this subset).

### `string-reader`

**defn** · `public` · [lines 187–190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L187-L190)

```clojure
(defn string-reader [s])
```

Returns a reader over an in-memory string.

### `string-writer`

**defn** · `public` · [lines 192–198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L192-L198)

```clojure
(defn string-writer [& options])
```

Returns an in-memory string writer; an optional non-negative capacity hint is
accepted.

### `writer-string`

**defn** · `public` · [lines 200–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L200-L203)

```clojure
(defn writer-string [w])
```

Returns the accumulated text of a string writer.

### `read-char`

**defn** · `public` · [lines 205–208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L205-L208)

```clojure
(defn read-char [r])
```

Reads one character from an open reader, or nil at end of input.

### `read-line`

**defn** · `public` · [lines 210–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L210-L213)

```clojure
(defn read-line [r])
```

Reads one line (without the newline) from an open reader, or nil at end.

### `unread-char`

**defn** · `public` · [lines 215–219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L215-L219)

```clojure
(defn unread-char [r ch])
```

Pushes character `ch` back into open reader `r` for the next read, requiring a
prior read.

### `write!`

**defn** · `public` · [lines 221–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L221-L224)

```clojure
(defn write! [w s])
```

Writes string `s` to open writer `w`.

### `flush!`

**defn** · `public` · [lines 226–229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L226-L229)

```clojure
(defn flush! [w])
```

Flushes an open writer.

### `close!`

**defn** · `public` · [lines 231–235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L231-L235)

```clojure
(defn close! [x])
```

Closes a file or string reader/writer handle; closing twice is allowed.
Standard streams cannot be closed.

### `closed?`

**defn** · `public` · [lines 237–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L237-L241)

```clojure
(defn closed? [x])
```

Returns true when the stream handle is closed.

### `byte-input-stream`

**defn** · `public` · [lines 245–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L245-L248)

```clojure
(defn byte-input-stream [b])
```

Returns a byte input stream over a byte array.

### `byte-output-stream`

**defn** · `public` · [lines 250–256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L250-L256)

```clojure
(defn byte-output-stream [& options])
```

Returns a byte output stream; an optional non-negative capacity hint is
accepted.

### `read-bytes`

**defn** · `public` · [lines 258–263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L258-L263)

```clojure
(defn read-bytes [s n])
```

Reads up to `n` bytes from an open byte input stream.

### `write-bytes!`

**defn** · `public` · [lines 265–270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L265-L270)

```clojure
(defn write-bytes! [s b])
```

Writes byte array `b` to an open byte output stream.

### `output-bytes`

**defn** · `public` · [lines 272–275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L272-L275)

```clojure
(defn output-bytes [s])
```

Returns the accumulated bytes of a byte output stream.

### `read-block!`

**defn** · `public` · [lines 277–282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L277-L282)

```clojure
(defn read-block! [s n])
```

Reads up to `n` items (characters or bytes) from an open reader.

### `seek!`

**defn** · `public` · [lines 286–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L286-L291)

```clojure
(defn seek! [s n])
```

Seeks an open file reader to absolute byte offset `n`.

### `truncate!`

**defn** · `public` · [lines 293–298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L293-L298)

```clojure
(defn truncate! [s n])
```

Truncates an open file writer to `n` bytes.

### `position`

**defn** · `public` · [lines 300–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L300-L305)

```clojure
(defn position [s])
```

Returns the current byte position of an open file reader.

### `create-symlink!`

**defn** · `public` · [lines 309–314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L309-L314)

```clojure
(defn create-symlink! [target linkpath])
```

Creates a symbolic link `linkpath` pointing at `target`.

### `read-link`

**defn** · `public` · [lines 316–319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L316-L319)

```clojure
(defn read-link [p])
```

Returns the target of a symbolic link.

### `symlink?`

**defn** · `public` · [lines 321–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L321-L324)

```clojure
(defn symlink? [p])
```

Returns true when the path names a symbolic link.

### `copy!`

**defn** · `public` · [lines 326–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L326-L331)

```clojure
(defn copy! [src dst])
```

Copies the file at `src` to `dst`.

### `absolute?`

**defn** · `public` · [lines 335–338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L335-L338)

```clojure
(defn absolute? [p])
```

Returns true when the path value is absolute (leading `/`).

### `normalize`

**defn** · `public` · [lines 340–344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L340-L344)

```clojure
(defn normalize [p])
```

Lexically normalizes a path value, collapsing `.` and `..` without touching
the filesystem; returns a path value.

### `real-path`

**defn** · `public` · [lines 346–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L346-L350)

```clojure
(defn real-path [p])
```

Resolves a path value to its canonical form, following symlinks and requiring
every component to exist; returns a path value.

### `attributes`

**defn** · `public` · [lines 354–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L354-L360)

```clojure
(defn attributes [p])
```

Returns a metadata map for an existing file path (string); raises
`:invalid-input` when the path does not exist.

### `copy-tree-into`

**defn-** · `private` · [lines 362–380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L362-L380)

```clojure
(defn- copy-tree-into [src dst])
```

Recursively copies directory `src` into freshly-created `dst`, preserving
symbolic links as links and streaming regular files through byte arrays.
Assumes `src` is a real directory (validated by the caller).

### `copy-tree!`

**defn** · `public` · [lines 382–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L382-L389)

```clojure
(defn copy-tree! [src dst & options])
```

Recursively copies directory `src` to `dst`, preserving symbolic links.
Trailing options are accepted. Copying the filesystem root is rejected without
touching the filesystem.

### `delete-tree-rec`

**defn-** · `private` · [lines 391–407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L391-L407)

```clojure
(defn- delete-tree-rec [p])
```

Recursively removes directory `p` and its contents, unlinking symbolic links
without following them. Assumes `p` exists (validated by the caller).

### `delete-tree!`

**defn** · `public` · [lines 409–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/stdlib/cljn/io.clj#L409-L418)

```clojure
(defn delete-tree! [p & options])
```

Recursively deletes directory `p`. With a trailing option, a missing target is
ignored instead of raising. Deleting the filesystem root is rejected without
touching the filesystem.
