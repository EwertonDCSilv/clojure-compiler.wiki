# `src/compiler/clojure-analyzer/src/ast.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [ast.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs) · **Language:** Rust · **Lines:** 781 · **Functions:** 9 (9 documented)

## Overview

Backend-oriented AST, primitive table, and closure-related structures
produced by `crate::analyze`. Contains no source spans; user-facing
diagnostics are emitted while `analysis` still owns the spanned forms.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L11) | enum | `Ast` | Backend-oriented expression in the compilable subset. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L126) | enum | `Callee` | Statically resolved target of a direct call. |
| [145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L145) | enum | `Prim` | Built-in operation recognized by semantic analysis. |
| [468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L468) | fn | `dyn_var_id` | Maps built-in dynamic Vars to the C runtime's stable IDs. |
| [481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L481) | struct | `FnMethod` | One fixed or variadic arity of a function. |
| [494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L494) | struct | `MethodOptimization` | Proven method facts consumed only by optional native optimization. |
| [509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L509) | method | `FnMethod::nslots` | Returns the parameter slots occupied by this arity. |
| [516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L516) | struct | `Function` | Top-level code-generation unit. |
| [531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L531) | enum | `Dispatch` | Runtime dispatch strategy for a top-level symbol. |
| [542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L542) | struct | `Program` | Complete analyzer output consumed by native code generation. |
| [558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L558) | enum | `StringOp` | Internal string operations behind the native `clojure.string` (issue #230). |
| [581](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L581) | enum | `QueryOp` | Runtime type queries and the `gensym` counter (issue #290). |
| [611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L611) | enum | `RefOp` | Operations on the runtime's mutable references (issue #280). |
| [628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L628) | enum | `BuilderOp` | Operations on native string builders, `java.lang.StringBuilder` (#324). |
| [645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L645) | method | `BuilderOp::arity` | The fixed number of arguments the operation takes. |
| [659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L659) | enum | `HostObjectOp` | Operations on instances of registered host classes without their own runtime type: the Throwable family and `java.lang.StackTraceElement` (#325). |
| [680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L680) | enum | `RegexOp` | The regular-expression engine of `runtime/99_regex_*.c` (ADR-0022, #371). |
| [701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L701) | enum | `PrintOp` | The native printer's link to the compiled-core `print-method` (#391). |
| [714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L714) | method | `PrintOp::arity` | The fixed number of arguments the operation takes. |
| [724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L724) | method | `RegexOp::arity` | The fixed number of arguments the operation takes. |
| [735](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L735) | method | `HostObjectOp::arity` | The fixed number of arguments the operation takes. |
| [746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L746) | method | `RefOp::arity` | The fixed number of arguments the operation takes. |
| [757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L757) | method | `QueryOp::arity` | The fixed number of arguments the operation takes. |
| [773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L773) | method | `StringOp::arity` | The fixed number of arguments the operation takes. |

## Items

### `Ast`

**enum** · `pub` · [lines 11–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L11-L122)

```rust
pub enum Ast
```

Backend-oriented expression in the compilable subset.

Local and capture names have already been resolved to numeric slots. The AST
intentionally contains no source spans; all user-facing errors are emitted
while analysis still owns the spanned source forms.

| Member | Description |
| --- | --- |
| `Int` | Signed 64-bit integer literal. |
| `Float` | IEEE-754 double literal (boxed at runtime). |
| `Bool` | Boolean literal. |
| `Nil` | The `nil` literal. |
| `Str` | Owned UTF-8 string literal. |
| `Keyword` | Keyword encoded without the leading colon. |
| `Symbol` | Symbol encoded as its `ns/name` or `name` text (issue #214). |
| `VecLit` | Vector literal whose elements evaluate left to right. |
| `SetLit` | Set literal whose elements evaluate left to right. |
| `MapLit` | Map literal whose key/value pairs preserve source order. |
| `GlobalRef` | Read a top-level `def` global by its permanent-root index (ADR-0013). |
| `DefGlobal` | Initialize a top-level `def` global once, in source order (ADR-0013). |
| `Local` | Local slot in the current function or lambda frame. |
| `Capture` | Captured value read from `self->freev[index]`. |
| `FnRef` | Top-level function used as a value; lowering creates a zero-capture closure. |
| `MakeFn` | Closure construction with captures evaluated in the enclosing context. |
| `If` | Conditional expression: test, then branch, else branch. |
| `Do` | Ordered expression sequence whose last value is returned. |
| `Let` | Lexical bindings followed by their body. |
| `Loop` | Recur target with mutable iteration slots. |
| `Recur` | Tail transfer to the nearest loop or function method. |
| `Call` | Direct call to a primitive or known top-level function. |
| `CallValue` | Indirect invocation of a first-class callable value. |
| `Apply` | `(apply f a b ... |
| `MakeRecord` | Record construction from a type name and field expressions. |
| `RegisterMethod` | Runtime registration of a protocol or multimethod implementation. |
| `RegisterMulti` | Runtime registration of a multimethod dispatch function. |

### `Callee`

**enum** · `pub` · [lines 126–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L126-L137)

```rust
pub enum Callee
```

Statically resolved target of a direct call.

| Member | Description |
| --- | --- |
| `Prim` | Built-in operation lowered through a known runtime or fast path. |
| `ProvenFixnumPrim` | Built-in operation whose operands are proven fixnums by optimization IR. |
| `Fn` | Top-level function symbol. |

### `Prim`

**enum** · `pub` · [lines 145–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L145-L463)

```rust
pub enum Prim
```

Built-in operation recognized by semantic analysis.

Variants are an internal Rust/backend contract. `clojure-codegen` maps each
operation to inline lowering, a C ABI symbol, or a synthesized control-flow
sequence.

| Member | Description |
| --- | --- |
| `Add` | Numeric addition. |
| `Sub` | Numeric subtraction. |
| `Mul` | Numeric multiplication. |
| `Quot` | Truncating integer quotient. |
| `Mod` | Euclidean integer remainder. |
| `Inc` | Increment an integer. |
| `Dec` | Decrement an integer. |
| `Eq` | Structural equality. |
| `Lt` | Numeric less-than comparison. |
| `Le` | Numeric less-than-or-equal comparison. |
| `Gt` | Numeric greater-than comparison. |
| `Ge` | Numeric greater-than-or-equal comparison. |
| `Max` | Binary `clojure.core/max` in call position (#471); other arities and value uses call the core function. |
| `Min` | Binary `clojure.core/min` in call position (#471). |
| `Not` | Clojure logical negation. |
| `NilP` | Test for `nil`. |
| `EmptyP` | Test whether a supported collection is empty. |
| `Cons` | Prepend an item to a sequence. |
| `First` | Return the first sequence item. |
| `Rest` | Return the sequence after its first item. |
| `Count` | Count a supported collection. |
| `List` | Construct a list. |
| `Str` | Concatenate printable values as a string. |
| `Println` | Print values followed by a newline. |
| `Print` | Print values without a newline. |
| `Pr` | Print values in read syntax without a newline. |
| `Prn` | Print values in read syntax followed by a newline. |
| `Newline` | Write a single newline to the current output writer. |
| `Get` | Perform associative lookup. |
| `Nth` | Perform indexed lookup. |
| `Assoc` | Associate one or more key/value pairs. |
| `Dissoc` | Remove an associative key. |
| `Contains` | Test for an associative key or set member. |
| `Keys` | Return map keys. |
| `Vals` | Return map values. |
| `Conj` | Add an item to a persistent collection. |
| `Vector` | Construct a vector. |
| `HashMap` | Construct a hash map. |
| `HashSet` | Construct a hash set. |
| `SortedMap` | Construct a sorted map. |
| `SortedSet` | Construct a sorted set. |
| `Compare` | Compare two supported values. |
| `Throw` | Throw a native exception value. |
| `Try` | Synthesized try/catch/finally operation. |
| `Transient` | Convert a persistent collection to a transient. |
| `PersistentBang` | Freeze a transient collection. |
| `ConjBang` | Add an item to a transient collection. |
| `AssocBang` | Associate a key/value pair in a transient collection. |
| `DissocBang` | Remove a key from a transient collection. |
| `Slurp` | Read a UTF-8 file as a string. |
| `Spit` | Write a string to a file. |
| `FileExists` | Test whether a filesystem path exists. |
| `Getenv` | Read a process environment variable. |
| `WithOutStr` | Synthesized output capture operation. |
| `VarGet` | Read a built-in dynamic Var. |
| `WithBinding` | Invoke a thunk with one built-in dynamic Var rebound. |
| `ReadLine` | Read one line from the current input stream. |
| `StringReader` | Create an in-memory string reader. |
| `StringWriter` | Create an in-memory string writer. |
| `WriterToString` | Return the accumulated text of a string writer. |
| `StreamClosed` | Return nil for a non-stream, else the stream's closed flag. |
| `StreamReaderP` | Predicate: value is a reader. |
| `StreamWriterP` | Predicate: value is a writer. |
| `CloseableP` | Predicate: value is a closeable file/string stream. |
| `ReadCharFrom` | Read one character from an explicit reader handle. |
| `ReadLineFrom` | Read one line from an explicit reader handle. |
| `UnreadCharTo` | Push one character back into an explicit reader handle. |
| `WriteTo` | Write a string to an explicit writer handle. |
| `FlushWriter` | Flush an explicit writer handle. |
| `CharOf` | Convert an integer to a character. |
| `IntOf` | Convert a character to its integer code point. |
| `CharP` | Test whether a value is a character. |
| `ReadChar` | Read one character from the current input stream. |
| `PathJoin` | Join two path components. |
| `FileName` | Return the final component of a path. |
| `Parent` | Return the parent of a path. |
| `Bytes` | Encode a string as bytes. |
| `BytesToString` | Decode bytes as a string. |
| `Bget` | Read one byte by index. |
| `Bset` | `__cljn-bset!`: store an octet at an index of a byte array in place (#452). |
| `BytesOfVec` | Builds an immutable byte array from a vector of 0..255 fixnums. |
| `BytesToVec` | Converts an immutable byte array to a vector of 0..255 fixnums. |
| `ValidUtf8` | Returns whether an immutable byte array holds well-formed UTF-8. |
| `ByteInputStream` | Byte input stream over an immutable byte array. |
| `ByteOutputStream` | Byte output stream accumulating bytes. |
| `ReadBytes` | Read up to n bytes from a byte-input stream. |
| `WriteBytes` | Write a byte array to a byte-output stream. |
| `OutputBytes` | Return the accumulated bytes of a byte-output stream. |
| `ReadBlock` | Read a block of items from a reader. |
| `ByteInputP` | Predicate: value is a byte-input stream. |
| `ByteOutputP` | Predicate: value is a byte-output stream. |
| `SeekFile` | Seek a file reader to an absolute offset. |
| `TruncateFile` | Truncate a file writer to a length. |
| `PositionFile` | Return the byte position of a file reader. |
| `FileReaderP` | Predicate: value is a file-backed reader. |
| `FileWriterP` | Predicate: value is a file-backed writer. |
| `CreateSymlink` | Create a symbolic link. |
| `ReadLink` | Read a symbolic link's target. |
| `NativeSymlinkP` | Predicate: path names a symbolic link. |
| `PathAbsolute` | Predicate: path string is absolute (leading '/'). |
| `PathNormalize` | Lexically normalize a path string. |
| `RealPath` | Resolve a path to its canonical form (realpath). |
| `ProcessCwd` | Process working directory as a string. |
| `ProcessEnvironment` | Snapshot of the process environment as a map. |
| `ProcessStopHandler` | Install the SIGINT/SIGTERM stop-request handler (#647). |
| `ProcessStopRequested` | Whether a stop signal or `http-server-stop` was received (#647). |
| `SlurpBytes` | Read a file as bytes. |
| `SpitBytes` | Write bytes to a file. |
| `ReadString` | Parse one string at native runtime. |
| `ReadFrom` | Read one form from a string reader, advancing its position. |
| `ReaderEof` | Predicate: a string reader has only whitespace left. |
| `WriterOpen` | Open a file-backed writer. |
| `ReaderOpen` | Open a file-backed reader. |
| `Close` | Close a closeable stream. |
| `Flush` | Flush the current output stream. |
| `Mkdir` | Create one directory. |
| `Mkdirs` | Create a directory hierarchy. |
| `ListDir` | List directory entries. |
| `DeleteFile` | Delete a file. |
| `Rename` | Rename a filesystem entry. |
| `DirectoryP` | Test whether a path names a directory. |
| `FileP` | Test whether a path names a regular file. |
| `FileSize` | File size in bytes. |
| `FileModified` | File last-modified time in seconds. |
| `Div` | Division (`/`): exact fixnum quotient when divisible, otherwise a double. |
| `FloatP` | Test whether a value is a boxed float. |
| `DoubleOf` | Coerce a number to a boxed double. |
| `UncheckedByte` | `unchecked-byte`: the immediate Byte of a number's low 8 bits (#461). |
| `StringP` | Test whether a value is a string. |
| `IntP` | Test whether a value is a fixnum integer. |
| `KeywordP` | Test whether a value is a keyword. |
| `SymbolP` | Test whether a value is a symbol. |
| `SeqP` | Test whether a value is a native seq (cons cell or empty list). |
| `StringOp` | Internal string operation of the native `clojure.string` (issue #230). |
| `Query` | Runtime type query or counter (issue #290). |
| `Ref` | Mutable reference operation behind atoms, volatiles and delays (#280). |
| `Builder` | Mutable string builder behind `java.lang.StringBuilder` (#324). |
| `HostObject` | Instances of registered host classes such as the Throwable family (#325). |
| `Regex` | Regular-expression engine entry points (ADR-0022, #371). |
| `PrintMethod` | User `print-method` support in the native printer (#391). |
| `Symbol` | `(symbol x)` or `(symbol ns name)`: build a symbol. |
| `Keyword` | `(keyword x)` or `(keyword ns name)`: build a keyword (issue #229). |
| `Name` | `(name x)`: the name string of a keyword, symbol or string. |
| `Namespace` | `(namespace x)`: the namespace string of a keyword or symbol, or nil. |
| `VectorP` | Test whether a value is a vector. |
| `MapP` | Test whether a value is a map. |
| `BytesP` | Test whether a value is a byte array. |
| `StrSplit` | Split a string on an ASCII separator char into a vector of strings. |
| `Jvm` | `__cljn-jvm`: one generic JVM-bridge operation (ADR-0024, #459): opcode fixnum, subject (class name string or receiver) and a payload vector. |
| `ParseHttpRequest` | Parse raw HTTP request bytes into a request map (ADR-0013 Gate 4). |
| `SerializeHttpResponse` | Serialize a response map into raw HTTP/1.1 response bytes (ADR-0013 Gate 4). |
| `HttpServerOpen` | Open a loopback HTTP server on a port (ADR-0013 Gate 4). |
| `HttpServerPort` | The bound port of an HTTP server handle. |
| `HttpServerAccept` | Block for and parse one request from an HTTP server handle. |
| `HttpServerRespond` | Serialize/write a response and close the current connection. |
| `HttpServerClose` | Close an HTTP server handle (idempotent). |
| `HttpServerStop` | Request a graceful stop of the HTTP service loop. |

### `dyn_var_id`

**fn** · `pub(crate)` · [lines 468–477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L468-L477)

```rust
pub(crate) fn dyn_var_id(name: &str) -> Option<i64>
```

Maps built-in dynamic Vars to the C runtime's stable IDs.

ABI: values must match `enum DynVarId` in `runtime/85_writers.c`.

### `FnMethod`

**struct** · `pub` · [lines 481–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L481-L490)

```rust
pub struct FnMethod
```

One fixed or variadic arity of a function.

| Member | Description |
| --- | --- |
| `params` | Fixed parameter names in source order. |
| `rest` | Optional variadic rest parameter. |
| `body` | Analyzed method body. |
| `optimization` | Optimizer-only facts; the analyzer initializes this conservatively. |

### `MethodOptimization`

**struct** · `pub` · [lines 494–505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L494-L505)

```rust
pub struct MethodOptimization
```

Proven method facts consumed only by optional native optimization.

| Member | Description |
| --- | --- |
| `proven_fixnum_params` | Parameters proven fixnums at every non-escaping direct call site. |
| `proven_fixnum_return` | Whether every normal return from the method is a fixnum. |
| `specialized_fixnum_abi` | Whether the method may use the isolated raw-fixnum direct-call ABI. |

### `FnMethod::nslots`

**method** · `pub` · in `impl FnMethod` · [lines 509–511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L509-L511)

```rust
pub fn nslots(&self) -> usize
```

Returns the parameter slots occupied by this arity.

### `Function`

**struct** · `pub` · [lines 516–527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L516-L527)

```rust
pub struct Function
```

Top-level code-generation unit.

| Member | Description |
| --- | --- |
| `name` | Linkage symbol, including generated lambda names. |
| `methods` | One or more arities; at most one is variadic and it has greatest arity. |
| `local_count` | Maximum local slots over all arities, excluding the implicit `self`. |
| `is_lambda` | Whether the function reads captures through the implicit `self`. |
| `dispatch` | Dispatch strategy; dispatch stubs have no method bodies. |

### `Dispatch`

**enum** · `pub` · [lines 531–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L531-L538)

```rust
pub enum Dispatch
```

Runtime dispatch strategy for a top-level symbol.

| Member | Description |
| --- | --- |
| `None` | Ordinary function with directly compiled methods. |
| `Protocol` | Protocol dispatch via `lookup(method_id, type_key(arg0))`. |
| `Multi` | Multimethod dispatch via a registered dispatch function and `:default`. |

### `Program`

**struct** · `pub` · [lines 542–551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L542-L551)

```rust
pub struct Program
```

Complete analyzer output consumed by native code generation.

| Member | Description |
| --- | --- |
| `functions` | Top-level definitions and generated lambda functions. |
| `main_body` | Initialization and top-level expressions, in source order. |
| `main_local_count` | Local slots required by the synthesized native entry point. |
| `global_count` | Number of top-level `def` globals; each owns a permanent GC root slot. |

### `StringOp`

**enum** · `pub` · [lines 558–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L558-L577)

```rust
pub enum StringOp
```

Internal string operations behind the native `clojure.string` (issue #230).

Each is reachable only through its `__cljn-str-*` primitive name and maps to
one entry of `runtime/95_strings.c`.

| Member | Description |
| --- | --- |
| `IndexOf` | `__cljn-str-index-of`: byte offset of a substring from an index, or nil. |
| `StartsWith` | `__cljn-str-starts-with?`. |
| `EndsWith` | `__cljn-str-ends-with?`. |
| `Replace` | `__cljn-str-replace`: replace every occurrence of a string. |
| `Upper` | `__cljn-str-upper`: ASCII upper case. |
| `Lower` | `__cljn-str-lower`: ASCII lower case. |
| `Trim` | `__cljn-str-trim`: trim ASCII whitespace by side mode (1, 2 or 3). |
| `Sub` | `__cljn-str-sub`: substring between two byte offsets (issue #229). |
| `Capitalize` | `__cljn-str-capitalize`: ASCII capitalization (issue #229). |

### `QueryOp`

**enum** · `pub` · [lines 581–607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L581-L607)

```rust
pub enum QueryOp
```

Runtime type queries and the `gensym` counter (issue #290).

| Member | Description |
| --- | --- |
| `FnP` | `(fn? |
| `SortedP` | `(sorted? |
| `SetP` | `(set? |
| `Satisfies` | `(satisfies? |
| `GensymNext` | `__cljn-gensym-next`: the next number of the program-wide gensym counter. |
| `TypeKey` | `__cljn-type-key`: the runtime dispatch key of a value, the record name keyword for records and a fixnum for built-in types (issue #313). |
| `ClassCode` | `__cljn-class-code`: the type key, but with distinct codes for hash and sorted maps and sorted sets, so `type` can name their JVM classes (#417). |
| `ClassIsa` | `__cljn-class-isa?`: whether one class name symbol is another or one of its JVM superclasses or interfaces (#417). |
| `Identical` | `(identical? |
| `PersistentVectorP` | `__cljn-persistent-vector?`: whether a value is a persistent vector, not a transient one; `reduce` dispatches on it once per call (#484). |

### `RefOp`

**enum** · `pub` · [lines 611–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L611-L620)

```rust
pub enum RefOp
```

Operations on the runtime's mutable references (issue #280).

| Member | Description |
| --- | --- |
| `New` | `__cljn-ref-new`: a fresh reference of a kind holding a value. |
| `Get` | `__cljn-ref-get`: the held value. |
| `Put` | `__cljn-ref-put`: store a kind and a value. |
| `Kind` | `__cljn-ref-kind`: the kind, or -1 for a non-reference. |

### `BuilderOp`

**enum** · `pub` · [lines 628–641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L628-L641)

```rust
pub enum BuilderOp
```

Operations on native string builders, `java.lang.StringBuilder` (#324).

Each is reachable only through its `__cljn-sb-*` primitive name, called by the
compiled core's host-interop functions, and maps to one entry of
`runtime/97_string_builder.c`.

| Member | Description |
| --- | --- |
| `New` | `__cljn-sb-new`: an empty builder with a logical capacity (fixnum >= 0). |
| `Append` | `__cljn-sb-append`: append a string's text; returns the builder. |
| `ToString` | `__cljn-sb-to-string`: a fresh string with the current content. |
| `Length` | `__cljn-sb-length`: the content length in UTF-16 units. |
| `Capacity` | `__cljn-sb-capacity`: the JVM logical capacity. |
| `BuilderP` | `__cljn-sb?`: whether a value is a builder. |

### `BuilderOp::arity`

**method** · `pub` · in `impl BuilderOp` · [lines 645–650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L645-L650)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `HostObjectOp`

**enum** · `pub` · [lines 659–673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L659-L673)

```rust
pub enum HostObjectOp
```

Operations on instances of registered host classes without their own runtime
type: the Throwable family and `java.lang.StackTraceElement` (#325).

Each is reachable only through its `__cljn-host-object*` primitive name, called
by the compiled core, and maps to one entry of `runtime/98_host_objects.c`.

| Member | Description |
| --- | --- |
| `New` | `__cljn-host-object`: a new instance of a class symbol with a vector of at most four slot values. |
| `Class` | `__cljn-host-object-class`: the class symbol of an instance, or nil. |
| `IsHost` | `__cljn-host-object?`: whether a value is a host object; an inline type test that `reduce` runs on every call (#484). |
| `Slot` | `__cljn-host-object-slot`: one slot of an instance, by index. |
| `Set` | `__cljn-host-object-set!`: store a slot of a mutable instance such as an `AtomicLong` (#326); returns the stored value. |

### `RegexOp`

**enum** · `pub` · [lines 680–694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L680-L694)

```rust
pub enum RegexOp
```

The regular-expression engine of `runtime/99_regex_*.c` (ADR-0022, #371).

Each is reachable only through its `__cljn-regex-*` primitive name, called by
the compiled core, which builds `java.util.regex.Pattern` values on top.

| Member | Description |
| --- | --- |
| `Compile` | `__cljn-regex-compile`: the program bytes of a pattern string, or the Portuguese error message string when it is invalid or outside the dialect. |
| `Find` | `__cljn-regex-find`: the leftmost-first match of a program in a string from a byte offset, as nil or `[start end group0 group1 ...]` (byte offsets). |
| `Matches` | `__cljn-regex-matches`: a match of the whole string, in the same shape. |
| `Slice` | `__cljn-regex-slice`: the substring between two byte cursors (#372). |
| `Next` | `__cljn-regex-next`: the byte cursor after the code point at a cursor, or nil at the end (#372). |

### `PrintOp`

**enum** · `pub` · [lines 701–710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L701-L710)

```rust
pub enum PrintOp
```

The native printer's link to the compiled-core `print-method` (#391).

Each is reachable only through its `__cljn-print-*` primitive name, called by
the compiled core when it defines `print-method`.

| Member | Description |
| --- | --- |
| `SetHook` | `__cljn-print-hook!`: installs the one-argument function that the printer calls for each record and host object, whose string result replaces the native form; returns nil. |
| `Native` | `__cljn-print-native`: writes the native form of a value to a writer, without the hook for that value itself (its elements still use it); returns nil. |

### `PrintOp::arity`

**method** · `pub` · in `impl PrintOp` · [lines 714–719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L714-L719)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `RegexOp::arity`

**method** · `pub` · in `impl RegexOp` · [lines 724–730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L724-L730)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `HostObjectOp::arity`

**method** · `pub` · in `impl HostObjectOp` · [lines 735–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L735-L741)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `RefOp::arity`

**method** · `pub` · in `impl RefOp` · [lines 746–752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L746-L752)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `QueryOp::arity`

**method** · `pub` · in `impl QueryOp` · [lines 757–768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L757-L768)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.

### `StringOp::arity`

**method** · `pub` · in `impl StringOp` · [lines 773–779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L773-L779)

```rust
pub fn arity(self) -> usize
```

The fixed number of arguments the operation takes.
