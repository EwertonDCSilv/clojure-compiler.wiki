# `src/compiler/clojure-value/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-value/src](clojure-value-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs) · **Language:** Rust · **Lines:** 458 · **Functions:** 20 (18 documented)

## Overview

Values owned by the bootstrap interpreter.

`Value` is a safe Rust representation used only while interpreting source
during bootstrap. It is not the tagged 64-bit `Value` ABI used by generated
native code and the C runtime. Sharing uses `Rc`; opaque regex literals retain
the syntax layer's `Arc` identity without an engine. Lists are immutable cons
cells, while vectors, maps, and sets use copy-on-write vectors suitable for
the bootstrap path. Native persistent data structures and garbage collection
belong to `clojure-codegen` and its C runtime.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L21) | enum | `Value` | Runtime value understood by the bootstrap interpreter. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L58) | enum | `List` | Persistent list built from immutable cons cells. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L74) | method | `List::empty` | Creates an empty shared list. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L79) | method | `List::count` | Returns the cached number of elements in `O(1)`. |
| [87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L87) | method | `List::cons` | Prepends `head` to `tail` without modifying the tail. |
| [105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L105) | method | `List::from_vec` | Converts a vector to a list while preserving iteration order. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L114) | method | `List::iter` | Iterates from the list head to its empty tail. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L120) | struct | `ListIter` | Borrowing iterator over an immutable `List`. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L126) | trait impl method | `ListIter::next` | *trait implementation; see the trait's documentation* |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L138) | struct | `FnMethod` | One arity implementation of an interpreted function. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L149) | method | `FnMethod::arity_matches` | Returns whether this method accepts `n` arguments. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L159) | struct | `Closure` | Interpreted function methods and their captured lexical environment. |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L173) | method | `Closure::method_for` | Selects the implementation for `n` arguments. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L186) | type | `NativeCallable` | Callable signature used by Rust bootstrap primitives. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L189) | struct | `NativeFn` | Named primitive implemented in Rust. |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L198) | method | `NativeFn::new` | Wraps a Rust closure as a shared bootstrap primitive. |
| [213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L213) | struct | `Scope` | Immutable lexical frame linked to an optional parent frame. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L220) | method | `Scope::child` | Creates a lexical frame with an optional parent. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L225) | method | `Scope::lookup` | Finds and clones the nearest value bound to `name`. |
| [235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L235) | method | `Value::str` | Creates an immutable string value. |
| [240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L240) | method | `Value::symbol` | Creates a symbol value from a syntax name. |
| [245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L245) | method | `Value::keyword` | Creates a keyword value from a syntax name. |
| [250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L250) | method | `Value::is_truthy` | Returns Clojure truthiness: only `nil` and `false` are false. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L255) | method | `Value::type_name` | Returns the bootstrap category name used in diagnostics. |
| [278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L278) | method | `Value::is_callable` | Returns whether the interpreter can invoke this value. |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L290) | trait impl method | `Value::eq` | *trait implementation; see the trait's documentation* |
| [322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L322) | fn | `pr_str` | Returns deterministic, readable `pr-str`-style text. |
| [331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L331) | fn | `print_str` | Returns deterministic `print`/`str`-style text. |
| [337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L337) | fn | `write_value` | *undocumented* |
| [439](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L439) | fn | `char_name` | *undocumented* |
| [450](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L450) | trait impl method | `Value::fmt` | *trait implementation; see the trait's documentation* |

## Items

### `Value`

**enum** · `pub` · [lines 21–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L21-L55)

```rust
pub enum Value
```

Runtime value understood by the bootstrap interpreter.

| Member | Description |
| --- | --- |
| `Nil` | The singleton `nil` value. |
| `Bool` | A boolean value. |
| `Int` | A signed 64-bit integer. |
| `Float` | An IEEE-754 double-precision number. |
| `Char` | A Unicode scalar value. |
| `Str` | An immutable UTF-8 string. |
| `Regex` | Opaque regex text shared with its source literal; matching is not implemented. |
| `Symbol` | A symbolic name treated as data. |
| `Keyword` | An internable keyword name, stored directly during bootstrap. |
| `List` | An immutable singly linked list. |
| `Vector` | A copy-on-write vector. |
| `Map` | Bootstrap array map whose pairs preserve insertion order. |
| `Set` | Bootstrap set whose elements preserve insertion order. |
| `Fn` | An interpreted closure with one or more arities. |
| `Native` | A primitive implemented in Rust. |

### `List`

**enum** · `pub` · [lines 58–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L58-L70)

```rust
pub enum List
```

Persistent list built from immutable cons cells.

| Member | Description |
| --- | --- |
| `Empty` | Empty list. |
| `Cons` | One head value followed by a shared tail. |

### `List::empty`

**method** · `pub` · in `impl List` · [lines 74–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L74-L76)

```rust
pub fn empty() -> Rc<List>
```

Creates an empty shared list.

### `List::count`

**method** · `pub` · in `impl List` · [lines 79–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L79-L84)

```rust
pub fn count(&self) -> usize
```

Returns the cached number of elements in `O(1)`.

### `List::cons`

**method** · `pub` · in `impl List` · [lines 87–90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L87-L90)

```rust
pub fn cons(head: Value, tail: Rc<List>) -> Rc<List>
```

Prepends `head` to `tail` without modifying the tail.

### `List::from_vec`

**method** · `pub` · in `impl List` · [lines 105–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L105-L111)

```rust
pub fn from_vec(items: Vec<Value>) -> Rc<List>
```

Converts a vector to a list while preserving iteration order.

#### Examples

```rust
use clojure_value::{List, Value};

let list = List::from_vec(vec![Value::Int(1), Value::Int(2)]);
assert_eq!(list.iter().cloned().collect::<Vec<_>>(), vec![
    Value::Int(1),
    Value::Int(2),
]);
```

### `List::iter`

**method** · `pub` · in `impl List` · [lines 114–116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L114-L116)

```rust
pub fn iter(&self) -> ListIter<'_>
```

Iterates from the list head to its empty tail.

### `ListIter`

**struct** · `pub` · [lines 120–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L120-L122)

```rust
pub struct ListIter<'a>
```

Borrowing iterator over an immutable `List`.

| Member | Description |
| --- | --- |
| `cur` | — |

### `ListIter::next`

**trait impl method** · `private` · in `impl Iterator for ListIter` · [lines 126–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L126-L134)

```rust
fn next(&mut self) -> Option<&'a Value>
```

*trait implementation; see the trait's documentation.*

### `FnMethod`

**struct** · `pub` · [lines 138–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L138-L145)

```rust
pub struct FnMethod
```

One arity implementation of an interpreted function.

| Member | Description |
| --- | --- |
| `params` | Fixed parameter names in binding order. |
| `rest` | Optional rest parameter bound to arguments after the fixed parameters. |
| `body` | Function body evaluated in order. |

### `FnMethod::arity_matches`

**method** · `pub` · in `impl FnMethod` · [lines 149–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L149-L155)

```rust
pub fn arity_matches(&self, n: usize) -> bool
```

Returns whether this method accepts `n` arguments.

### `Closure`

**struct** · `pub` · [lines 159–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L159-L166)

```rust
pub struct Closure
```

Interpreted function methods and their captured lexical environment.

| Member | Description |
| --- | --- |
| `name` | Optional name used for self-reference and printed representations. |
| `methods` | Fixed and variadic arity implementations. |
| `env` | Lexical environment captured when the function was created. |

### `Closure::method_for`

**method** · `pub` · in `impl Closure` · [lines 173–179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L173-L179)

```rust
pub fn method_for(&self, n: usize) -> Option<&FnMethod>
```

Selects the implementation for `n` arguments.

Exact fixed arity takes precedence over a matching variadic method,
independent of declaration order.

### `NativeCallable`

**type** · `pub` · [lines 186–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L186)

```rust
pub type NativeCallable = dyn Fn(&[Value]) -> Result<Value, String>;
```

Callable signature used by Rust bootstrap primitives.

Primitive failures use user-facing strings; `clojure-interp` attaches the
call-site span at the interpreter boundary.

### `NativeFn`

**struct** · `pub` · [lines 189–194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L189-L194)

```rust
pub struct NativeFn
```

Named primitive implemented in Rust.

| Member | Description |
| --- | --- |
| `name` | Name used in printed values and error context. |
| `f` | Primitive implementation. |

### `NativeFn::new`

**method** · `pub` · in `impl NativeFn` · [lines 198–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L198-L206)

```rust
pub fn new(
    name: impl Into<String>,
    f: impl Fn(&[Value]) -> Result<Value, String> + 'static,
) -> Rc<NativeFn>
```

Wraps a Rust closure as a shared bootstrap primitive.

### `Scope`

**struct** · `pub` · [lines 213–216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L213-L216)

```rust
pub struct Scope
```

Immutable lexical frame linked to an optional parent frame.

Bindings are searched from the end so a later binding shadows an earlier
binding in the same frame before lookup continues in the parent.

| Member | Description |
| --- | --- |
| `bindings` | — |
| `parent` | — |

### `Scope::child`

**method** · `pub` · in `impl Scope` · [lines 220–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L220-L222)

```rust
pub fn child(parent: Option<Rc<Scope>>, bindings: Vec<(String, Value)>) -> Rc<Scope>
```

Creates a lexical frame with an optional parent.

### `Scope::lookup`

**method** · `pub` · in `impl Scope` · [lines 225–230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L225-L230)

```rust
pub fn lookup(&self, name: &str) -> Option<Value>
```

Finds and clones the nearest value bound to `name`.

### `Value::str`

**method** · `pub` · in `impl Value` · [lines 235–237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L235-L237)

```rust
pub fn str(s: impl Into<Rc<str>>) -> Value
```

Creates an immutable string value.

### `Value::symbol`

**method** · `pub` · in `impl Value` · [lines 240–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L240-L242)

```rust
pub fn symbol(name: Name) -> Value
```

Creates a symbol value from a syntax name.

### `Value::keyword`

**method** · `pub` · in `impl Value` · [lines 245–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L245-L247)

```rust
pub fn keyword(name: Name) -> Value
```

Creates a keyword value from a syntax name.

### `Value::is_truthy`

**method** · `pub` · in `impl Value` · [lines 250–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L250-L252)

```rust
pub fn is_truthy(&self) -> bool
```

Returns Clojure truthiness: only `nil` and `false` are false.

### `Value::type_name`

**method** · `pub` · in `impl Value` · [lines 255–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L255-L273)

```rust
pub fn type_name(&self) -> &'static str
```

Returns the bootstrap category name used in diagnostics.

### `Value::is_callable`

**method** · `pub` · in `impl Value` · [lines 278–280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L278-L280)

```rust
pub fn is_callable(&self) -> bool
```

Returns whether the interpreter can invoke this value.

Interpreted functions, native primitives, and keywords are callable.

### `Value::eq`

**trait impl method** · `private` · in `impl PartialEq for Value` · [lines 290–315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L290-L315)

```rust
fn eq(&self, other: &Value) -> bool
```

*trait implementation; see the trait's documentation.*

### `pr_str`

**fn** · `pub` · [lines 322–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L322-L326)

```rust
pub fn pr_str(v: &Value) -> String
```

Returns deterministic, readable `pr-str`-style text.

Strings and characters include delimiters or names and escape control
characters.

### `print_str`

**fn** · `pub` · [lines 331–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L331-L335)

```rust
pub fn print_str(v: &Value) -> String
```

Returns deterministic `print`/`str`-style text.

Strings and characters are emitted without reader delimiters.

### `write_value`

**fn** · `pub(crate)` · [lines 337–437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L337-L437)

```rust
fn write_value(out: &mut String, v: &Value, readable: bool)
```

*undocumented.*

### `char_name`

**fn** · `pub(crate)` · [lines 439–447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L439-L447)

```rust
fn char_name(c: char) -> String
```

*undocumented.*

### `Value::fmt`

**trait impl method** · `private` · in `impl Debug for Value` · [lines 450–452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/src/lib.rs#L450-L452)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*
