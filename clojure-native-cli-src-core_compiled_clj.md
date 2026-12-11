# `src/compiler/clojure-native-cli/src/core_compiled.clj`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [core_compiled.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj) · **Language:** Clojure · **Lines:** 3982 · **Functions:** 435 (434 documented)

## Overview

Compiled portion of clojure.core, preloaded by every `clojure-native build`.

This file uses only forms accepted by the native compiler. Functions are
intentionally eager unless their docstring states short-circuit behavior.
Differences from the JVM implementation are part of the current subset
contract rather than promises of future compatibility.

## At a glance

- **Defines:** 17 def, 1 defmethod, 1 defmulti, 300 defn, 133 defn-
- **Entry points** (public or exported): `zero?`, `pos?`, `neg?`, `even?`, `odd?`, `max`, `min`, `reduce`, `reduced`, `reduced?`, `unreduced`, `map`, `filter`, `remove`, `reverse` and 287 more
- **Used by:** [async.clj](stdlib-clojure-core-async_clj) (33), [io.clj](stdlib-cljn-io_clj) (28), [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) (18), [string.clj](stdlib-clojure-string_clj) (18), [walk.clj](stdlib-clojure-walk_clj) (6), [reader-resolution-export.clj](scripts-reader-resolution-export_clj) (5), [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) (4), [io.clj](stdlib-clojure-java-io_clj) (3), [set.clj](stdlib-clojure-set_clj) (3), [demo.clj](examples-demo_clj) (2), [io.clj](examples-protobuffer-jvm-cljn-io_clj) (2), [connector.clj](examples-protobuffer-jvm-cljn-pedestal-connector_clj) (2) and 1 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L10) | defn | `zero?` | Returns true when numeric `n` equals zero. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L13) | defn | `pos?` | Returns true when numeric `n` is greater than zero. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L16) | defn | `neg?` | Returns true when numeric `n` is less than zero. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L19) | defn | `even?` | Returns true when fixnum `n` is evenly divisible by two. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L22) | defn | `odd?` | Returns true when fixnum `n` is not even. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L25) | defn | `max` | Returns the greatest of `x`, `y` and the eagerly reduced `more` arguments. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L36) | defn | `min` | Returns the least of `x`, `y` and the eagerly reduced `more` arguments. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L48) | defn- | `reduce-items` | Folds `f` over the items of sequential `coll` from `acc`, honoring `reduced`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L58) | defn- | `map-entries` | Returns the `[k v]` entries of map `m` as a vector, in its iteration order. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L66) | defn- | `reduce-vector` | Folds `f` over persistent vector `v` from index `i` and `acc`, honoring `reduced`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L77) | defn- | `reduce-init-object?` | Whether `x` is a `(reify clojure.lang.IReduceInit ...)` object (#462): a host object whose slot 0 is its `reduce` method as a function of `[f init]`. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L86) | defn | `reduce` | Eagerly folds `coll` from left to right, starting with `acc`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L128) | defn | `reduced` | Wraps `x` so that `reduce` and `reduce-kv` stop and return `x`. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L136) | defn | `reduced?` | Returns true when `x` was produced by `reduced`. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L141) | defn | `unreduced` | Returns the value wrapped by `reduced`, or `x` itself when it is not reduced. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L146) | defn | `map` | Returns an eagerly realized list containing `(f item)` for each item in `coll`. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L166) | defn | `filter` | Returns an eagerly realized list of items for which `pred` is truthy. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L176) | defn | `remove` | Eagerly returns the items in `coll` for which `pred` is falsey. |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L183) | defn | `reverse` | Eagerly returns a list containing the items of `coll` in reverse order. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L188) | defn | `take` | Eagerly returns a list of at most the first `n` items of `coll`. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L199) | defn | `repeat` | `(repeat x)` returns the infinite seq of `x` (#415), a `clojure.lang.Repeat` that `first`, `rest`, `next`, `seq`, `take`, `interleave`, `map` and `zipmap` cons… |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L215) | defn | `drop` | Traverses at most `n` items and returns the remaining collection. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L225) | defn | `range` | Eagerly returns a list of numbers from `start` (inclusive, default 0) to `end` (exclusive) by `step` (default 1; negative steps count down). |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L247) | defn | `into` | Eagerly conjoins every item from `from` into collection `to`. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L255) | defn | `mapv` | Eagerly applies `f` to every item in `coll`, or to one item of each of several collections up to the shortest, and returns a persistent vector. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L263) | defn | `subvec` | Returns the items of vector `v` from `start` (inclusive) to `end` (exclusive, default `(count v)`) as a new vector. |
| [280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L280) | defn- | `indexed-pairs` | Returns a vector of `[index item]` pairs for the items of `coll`, from 0. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L288) | defn | `map-indexed` | Returns a seq of `(f index item)` for the items of `coll`, with indices from 0. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L296) | defn | `next` | Returns the items of `coll` after the first as a seq, or nil when none remain. |
| [303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L303) | defn- | `seq-of` | Returns the items of `coll` as a seq; an empty or nil `coll` gives `()`. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L308) | defn | `keep` | Returns a seq of the non-nil results of `(f item)` for the items of `coll`. |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L319) | defn | `drop-last` | Returns a seq of the items of `coll` without the last `n` (default 1). |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L324) | defn | `butlast` | Returns a seq of all items of `coll` but the last, or nil when `coll` has at most one item. |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L333) | defn | `drop-while` | Returns a seq of the items of `coll` starting at the first for which `pred` is falsey. |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L342) | defn | `take-while` | Returns a seq of the leading items of `coll` for which `pred` is truthy. |
| [352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L352) | defn | `split-with` | Returns `[(take-while pred coll) (drop-while pred coll)]`. |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L358) | defn | `interleave` | Returns a seq of the first item of each collection, then the second, and so on, stopping at the shortest; `()` with no collections. |
| [371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L371) | defn | `distinct` | Returns a seq of the items of `coll` without duplicates, keeping first occurrences in order. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L381) | defn | `constantly` | Returns a function that accepts any arguments and always returns `x`. |
| [386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L386) | defn- | `or-calls` | `(or (f a) (f b) ...)` over `items`: the first truthy value, else the last value (nil without items). |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L397) | defn | `some-fn` | Returns a function that returns the first truthy value of a predicate of `p`/`ps` applied to its arguments. |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L420) | defn | `every-pred` | Returns a predicate that is true when every one of the given predicates is truthy for every argument, and true with no arguments. |
| [428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L428) | defn | `number?` | Returns true when `x` is a number: natively an integer (a Long or a Byte, #461) or a double, as there are no ratios, bignums or other boxed numeric classes. |
| [435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L435) | defn | `true?` | Returns true when `x` is the value true. |
| [440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L440) | defn | `false?` | Returns true when `x` is the value false. |
| [445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L445) | defn | `every?` | Returns true when `pred` is truthy for every item in `coll`. |
| [455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L455) | defn | `some` | Returns the first truthy value produced by `pred`, or nil. |
| [465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L465) | defn | `some?` | Returns true when `x` is not nil; `false` is a value, so `(some? |
| [487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L487) | defn | `atom` | Returns an atom holding `x`. |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L492) | defn | `volatile!` | Returns a volatile holding `x`. |
| [497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L497) | defn | `volatile?` | Returns true when `x` is a volatile. |
| [502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L502) | defn | `__cljn-delay` | Internal: returns a pending delay that will call `thunk` once; `delay` expands to it. |
| [508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L508) | defn | `delay?` | Returns true when `x` is a delay, realized or not. |
| [516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L516) | defn | `realized?` | Returns true when delay `x` has been forced, or when `x` is a future (#432), whose body has always run. |
| [522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L522) | defn | `var?` | Returns true when `x` is a Var object, as `(var x)` and `#'x` return (#366). |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L527) | defn | `deref` | Returns the value of atom, volatile or delay `r`, forcing a pending delay once, the current value of Var `r`, including a `binding` of a dynamic Var, or the va… |
| [541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L541) | defn | `force` | Returns the value of delay `x`, forcing it once, or `x` when it is not a delay. |
| [546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L546) | defn | `reset!` | Sets atom `a` to `v` and returns `v`. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L551) | defn | `vreset!` | Sets volatile `v` to `x` and returns `x`. |
| [556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L556) | defn | `swap!` | Sets atom `a` to `(apply f @a args)` and returns the new value. |
| [564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L564) | defn | `vswap!` | Sets volatile `v` to `(apply f @v args)` and returns the new value. |
| [569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L569) | defn | `compare-and-set!` | Sets atom `a` to `replacement` when its value equals `old` and returns whether it did. |
| [579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L579) | defn | `memoize` | Returns a function that caches the results of `f` by argument list, eagerly. |
| [590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L590) | def | `*print-length*` | Maximum number of collection items the printer shows; nil (unlimited). |
| [595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L595) | def | `*print-level*` | Maximum nesting depth the printer shows; nil (unlimited). |
| [600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L600) | defn- | `group-digits` | Returns decimal text `digits` with commas between groups of three digits. |
| [610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L610) | defn | `__cljn-byte?` | Whether `x` is a native java.lang.Byte (#461), the immediate value that `byte` and `unchecked-byte` return; its class code 1019 matches cljn_type_key. |
| [616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L616) | defn | `__cljn-long?` | Whether `x` is a java.lang.Long: an integer that is not a Byte (#461). |
| [621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L621) | defn- | `format-integer` | Returns `arg` when it is an integer; otherwise throws `:invalid-input` naming directive `directive`. |
| [630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L630) | defn- | `radix-digit-values` | The digits, most significant first, of the `total-bits` two's complement of integer `v` in base 2^`digit-bits`, as the JVM formats a negative Byte (8 bits) or… |
| [644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L644) | defn- | `radix-text` | Text of integer `arg` in base 2^`digit-bits` (4 hex, 3 octal), lowercase and without leading zeros: a Byte in 8-bit and any other integer in 64-bit two's compl… |
| [654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L654) | defn- | `format-arg` | Returns the unpadded text of `arg` for conversion `conversion` (`s`, `d`, `x`, `X` or `o`), with `d` comma-grouped when `grouped?`. |
| [668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L668) | defn- | `format-flag?` | Whether flag character `flag` occurs in the flags text `flags`. |
| [673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L673) | defn- | `scan-chars` | The index of the first character of `s` at or after `i` outside the string `allowed`. |
| [681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L681) | defn- | `decimal-value` | The value of the decimal digit text `digits`. |
| [686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L686) | defn- | `directive-at` | Returns `[flags width conversion length]` of the format directive at index `i` (a `%`) of `fmt`: the flags text over `-`, `0` and `,`, the width or nil, the on… |
| [700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L700) | defn- | `check-flags` | Throws `:invalid-input` when `flags` do not apply to `conversion`, as `java.util.Formatter` rejects them: `-` and `0` need a width, `0` a numeric conversion an… |
| [711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L711) | defn- | `pad-text` | Pads `text` to `width` (nil for none): left-justified with spaces for flag `-`, with zeros after any sign for flag `0`, and right-justified with spaces otherwi… |
| [725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L725) | defn- | `format-directive` | The text of directive `[flags width conversion]` applied to `arg`. |
| [731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L731) | defn | `format` | Returns `fmt` with each directive replaced by the next argument. |
| [756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L756) | defn | `empty` | Returns an empty collection of the same kind as `coll` (sorted collections stay sorted), or nil for nil and non-collections. |
| [768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L768) | defn | `list?` | Returns true when `x` is a list. |
| [774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L774) | defn | `meta` | Returns nil: native values carry no metadata. |
| [779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L779) | defn | `with-meta` | Returns `x` unchanged: native values carry no metadata. |
| [784](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L784) | defn | `record?` | Returns true when `x` is a record instance created by `defrecord`. |
| [789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L789) | defn- | `builtin-type` | Returns the JVM class name symbol for the built-in class code `k` of `__cljn-class-code`, or `java.lang.Object` for a type without one. |
| [815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L815) | defn | `type` | Returns the type of `x`: for a record, the value its record name evaluates to, so `(= (type r) Name)` holds; nil for nil; otherwise a symbol naming the JVM cla… |
| [837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L837) | defn | `class` | Returns the class of `x` as a fully qualified class name symbol, nil for nil (#358). |
| [851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L851) | defn | `instance?` | Returns true when `x` is an instance of `c`, for a class only known at run time (a local or an expression) or a class of the native value hierarchy (#417): `c`… |
| [863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L863) | defn | `__cljn-instance-map?` | Returns true when `x` is a `clojure.lang.IPersistentMap` on the JVM: a map or a record. |
| [879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L879) | defn- | `host-unsupported` | Throws the error of host member `member` called on `x`, whose type lacks it: `ex-info` with `{:kind :unsupported-host-call :member member :type t}`, where the… |
| [888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L888) | defn- | `host-out-of-bounds` | Throws the error of String index `detail` out of range for `length` units: `ex-info` with `{:kind :index-out-of-bounds}`, where the JVM throws StringIndexOutOf… |
| [898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L898) | defn | `__cljn-host-length-0` | `(.length s)`: the length of string or StringBuilder `s` in UTF-16 units, or the size in bytes of File `s` (#431). |
| [909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L909) | defn | `__cljn-host-charAt-1` | `(.charAt s i)`: UTF-16 unit `i` of string `s` as a char, a surrogate half for a character outside the BMP. |
| [919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L919) | defn- | `host-substring` | Returns UTF-16 units `begin` to `end` of string `s` for `.substring`, or throws `:index-out-of-bounds` for a range the JVM rejects. |
| [927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L927) | defn | `__cljn-host-substring-1` | `(.substring s begin)`: UTF-16 units `begin` to the end of string `s`. |
| [933](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L933) | defn | `__cljn-host-substring-2` | `(.substring s begin end)`: UTF-16 units `begin` (inclusive) to `end` (exclusive) of string `s`; a bound may split a character outside the BMP. |
| [940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L940) | defn | `__cljn-host-contains-1` | `(.contains s sub)`: whether string `sub` occurs in string `s`; the empty string occurs in every string. |
| [949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L949) | defn- | `code-point-text` | The string of code point `cp`, a surrogate pair above U+FFFF, or nil outside 0..U+10FFFF. |
| [959](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L959) | defn | `__cljn-host-indexOf-2` | `(.indexOf s sub from)`: the UTF-16 index of `sub` in string `s` at or after `from` (clamped to `[0, length]`), or -1. |
| [972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L972) | defn | `__cljn-host-indexOf-1` | `(.indexOf s sub)`: the UTF-16 index of string or code point `sub` in string `s`, or -1; see `__cljn-host-indexOf-2`. |
| [978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L978) | defn | `__cljn-host-lastIndexOf-2` | `(.lastIndexOf s sub from)`: the last UTF-16 index of string `sub` in string `s` at or before `from` (capped at the last possible start), or -1; an empty `sub`… |
| [995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L995) | defn | `__cljn-host-lastIndexOf-1` | `(.lastIndexOf s sub)`: the last UTF-16 index of string `sub` in string `s`, or -1; see `__cljn-host-lastIndexOf-2`. |
| [1001](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1001) | defn- | `region-in-bounds?` | Whether `length` units from `offset` fit in string `s`, a negative `length` counting as an empty region, as String.regionMatches checks its offsets. |
| [1007](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1007) | defn | `__cljn-host-regionMatches-4` | `(.regionMatches s offset other other-offset length)`: whether `length` UTF-16 units of string `s` from `offset` equal those of string `other` from `other-offs… |
| [1022](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1022) | defn | `__cljn-host-startsWith-2` | `(.startsWith s prefix offset)`: whether string `s` has string `prefix` at UTF-16 unit `offset`; an offset out of range is false and an empty `prefix` at a val… |
| [1033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1033) | defn | `__cljn-host-startsWith-1` | `(.startsWith s prefix)`: whether string `s` begins with string `prefix`; see `__cljn-host-startsWith-2`. |
| [1039](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1039) | defn | `__cljn-host-endsWith-1` | `(.endsWith s suffix)`: whether string `s` ends with string `suffix`, comparing UTF-16 units; see `__cljn-host-startsWith-2` for the failure behavior. |
| [1053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1053) | defn | `__cljn-host-replace-2` | `(.replace s target replacement)`: string `s` with every non-overlapping `target` replaced by `replacement`, both chars or both strings, left to right. |
| [1069](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1069) | defn | `__cljn-host-replaceAll-2` | `(.replaceAll s regex replacement)`: string `s` with every match of the pattern text `regex` replaced by the Java replacement string `replacement` (`$n` names… |
| [1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1080) | defn | `__cljn-host-toLowerCase-0` | `(.toLowerCase s)`: string `s` with ASCII letters in lower case. |
| [1086](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1086) | defn | `__cljn-host-toUpperCase-0` | `(.toUpperCase s)`: string `s` with ASCII letters in upper case. |
| [1092](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1092) | defn | `__cljn-host-equalsIgnoreCase-1` | `(.equalsIgnoreCase s other)`: whether strings `s` and `other` are equal ignoring ASCII case; a non-string `other`, such as nil, is false, as on the JVM. |
| [1102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1102) | def | `compiler-char-map` | The munged name text of each character that is not valid in a JVM name, as Clojure 1.12.5's `Compiler/CHAR_MAP`. |
| [1111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1111) | defn | `__cljn-host-Compiler-CHAR_MAP` | `Compiler/CHAR_MAP`: the map from characters to the munged name text of Clojure 1.12.5 (#360), with the same 24 entries; its iteration order differs from the J… |
| [1118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1118) | defn | `__cljn-host-toString-0` | `(.toString x)`: the text of any non-nil `x`, which is `(str x)`: a string returns its own text and a StringBuilder a fresh string with its content. |
| [1126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1126) | defn- | `host-negative-size` | Throws the error of negative StringBuilder capacity `n`: `ex-info` with `{:kind :negative-array-size}`, where the JVM throws NegativeArraySizeException. |
| [1132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1132) | defn | `__cljn-host-new-StringBuilder-0` | `(StringBuilder.)`: a new empty mutable builder of capacity 16. |
| [1138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1138) | defn | `__cljn-host-new-StringBuilder-1` | `(StringBuilder. |
| [1151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1151) | defn | `__cljn-host-append-1` | `(.append sb x)`: appends the text of `x` to StringBuilder `sb` and returns `sb`, mutated in place. |
| [1164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1164) | defn | `__cljn-host-capacity-0` | `(.capacity x)`: the logical capacity of StringBuilder `x` under the JVM growth rule, or the size of java.nio.ByteBuffer `x` (#422). |
| [1181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1181) | defn- | `throwable-class?` | Whether class name symbol `c` names a registered Throwable class. |
| [1197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1197) | defn- | `throwable?` | Whether `x` is a native Throwable instance; values thrown directly (data maps, keywords) are not. |
| [1203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1203) | defn- | `host-throwable` | Returns a new instance of Throwable class symbol `cls` with `message`, `cause` and `data` (non-nil only for ExceptionInfo). |
| [1209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1209) | defn | `byte` | Coerces number `x` to a java.lang.Byte (#461): an immediate native value that arithmetic widens to a Long and that `=` and hashed collections treat as the Long… |
| [1222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1222) | defn | `__cljn-host-new-throwable-0` | `(Class.)` for Throwable class symbol `cls`: no message and no cause. |
| [1227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1227) | defn | `__cljn-host-new-throwable-1` | `(Class. |
| [1237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1237) | defn | `__cljn-host-new-throwable-2` | `(Class. |
| [1242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1242) | defn | `__cljn-host-new-ExceptionInfo-2` | `(clojure.lang.ExceptionInfo. |
| [1247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1247) | defn | `__cljn-host-new-ExceptionInfo-3` | `(clojure.lang.ExceptionInfo. |
| [1252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1252) | defn- | `throwable-slot` | Slot `i` of throwable `t` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1258) | defn | `__cljn-host-getMessage-0` | `(.getMessage t)`: the message of throwable `t`, or nil. |
| [1263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1263) | defn | `__cljn-host-getCause-0` | `(.getCause t)`: the cause of throwable `t`, or nil. |
| [1270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1270) | defn | `__cljn-host-getStackTrace-0` | `(.getStackTrace t)` of a Throwable or Thread `t`: an empty vector, since native frames are not reported; the JVM returns an array of StackTraceElement. |
| [1276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1276) | defn | `__cljn-host-getData-0` | `(.getData e)`: the data map of ExceptionInfo `e`. |
| [1283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1283) | defn | `bean` | Returns the JavaBean properties of Throwable `x` as a map (#365): `:cause`, `:class`, `:localizedMessage`, `:message`, `:stackTrace` (empty: native frames are… |
| [1305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1305) | defn- | `future-object?` | Whether `x` is a future from `future-call`. |
| [1310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1310) | defn- | `future-outcome` | `[true v]` when calling `f` returns `v`, `[false e]` when it throws `e`. |
| [1315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1315) | defn | `future-call` | Calls the no-argument function `f` and returns a future holding its value or what it threw; `future` expands to `(future-call (fn [] body...))`. |
| [1327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1327) | defn- | `future-value` | The value of future `fut`, or a java.util.concurrent.ExecutionException over what its body threw, as `deref` of a failed JVM future throws. |
| [1337](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1337) | defn | `future?` | Returns true when `x` is a future from `future` or `future-call`. |
| [1342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1342) | defn | `future-done?` | Returns true for future `fut`, whose body has always run (#432). |
| [1348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1348) | defn | `shutdown-agents` | Returns nil. |
| [1354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1354) | defn | `__cljn-host-new-StackTraceElement-4` | `(StackTraceElement. |
| [1360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1360) | defn- | `frame-slot` | Slot `i` of StackTraceElement `e` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1368) | defn | `__cljn-host-getClassName-0` | `(.getClassName e)`: the class name of StackTraceElement `e`. |
| [1373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1373) | defn | `__cljn-host-getMethodName-0` | `(.getMethodName e)`: the method name of StackTraceElement `e`. |
| [1378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1378) | defn | `__cljn-host-getFileName-0` | `(.getFileName e)`: the file name of StackTraceElement `e`, or nil. |
| [1383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1383) | defn | `__cljn-host-getLineNumber-0` | `(.getLineNumber e)`: the line number of StackTraceElement `e`. |
| [1392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1392) | defn- | `arithmetic-error` | Throws java.lang.ArithmeticException with `message`. |
| [1397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1397) | defn | `__cljn-host-Math-floorDiv-2` | `(Math/floorDiv x y)`: the largest integer not above x / y. |
| [1407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1407) | defn- | `number-format-error` | Throws java.lang.NumberFormatException with `message`. |
| [1412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1412) | defn- | `radix-digit` | The value of char `c` as a digit of `radix` (2..36): ASCII `0`-`9`, then `a`-`z` or `A`-`Z` from 10; nil for any other char or a value not below `radix`. |
| [1424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1424) | defn- | `parse-radix-digits` | Parses string `s`, an optional sign and digits of `radix`, as an integer in [`lo`, `hi`], accumulating negatively as the JVM does so the bound `lo` itself pars… |
| [1448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1448) | defn- | `parse-decimal` | Parses `s` for static `member` within [`lo`, `hi`]: nil throws NumberFormatException "Cannot parse null string", a non-string `:unsupported-host-call`. |
| [1458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1458) | defn | `__cljn-host-Integer-parseInt-1` | `(Integer/parseInt s)`: decimal string `s` as an integer in the 32-bit range; malformed or out-of-range text throws NumberFormatException. |
| [1464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1464) | defn | `__cljn-host-Integer-valueOf-1` | `(Integer/valueOf s)`: decimal string `s` as an integer in the 32-bit range, as `__cljn-host-Integer-parseInt-1` (the JVM boxes the same value). |
| [1470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1470) | defn | `__cljn-host-Integer-valueOf-2` | `(Integer/valueOf s radix)`: string `s` in base `radix` (2..36) as an integer in the 32-bit range, as ring.util.codec parses `%XX` escapes (#452). |
| [1483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1483) | defn | `__cljn-host-byteValue-0` | `(.byteValue n)`: the low 8 bits of integer `n` as a signed Byte (two's complement truncation, as Number.byteValue); a double is first truncated toward zero. |
| [1492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1492) | defn | `__cljn-host-Long-parseLong-1` | `(Long/parseLong s)`: decimal string `s` as an integer. |
| [1499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1499) | defn | `__cljn-host-Long-valueOf-1` | `(Long/valueOf s)`: decimal string `s` as an integer, as `__cljn-host-Long-parseLong-1` (the JVM boxes the same value). |
| [1512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1512) | defn- | `url-between?` | Whether integer `x` lies in [`low`, `high`]; native `<=` takes two arguments. |
| [1517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1517) | defn- | `utf-8-name?` | Whether `charset-name` is a string naming UTF-8: `UTF-8` or `UTF8`, any case. |
| [1525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1525) | def | `utf-8-charset` | The shared UTF-8 Charset host object. |
| [1529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1529) | defn- | `utf-8-charset?` | Whether `charset` is UTF-8: a name accepted by `utf-8-name?` or the Charset value of `Charset/forName`. |
| [1536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1536) | defn | `__cljn-host-Charset-forName-1` | `(Charset/forName charset-name)`: the UTF-8 Charset for `UTF-8` or `UTF8` in any case, whose `str` is `UTF-8`. |
| [1551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1551) | defn- | `url-utf-8!` | Throws `:unsupported-host-call` for `member` unless `charset` is UTF-8, by name (`UTF-8` or `UTF8`, any case) or as the Charset of `Charset/forName`; the JVM s… |
| [1559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1559) | def | `url-hex-digits` | Uppercase hex digits of URLEncoder's `%XX` escapes. |
| [1563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1563) | defn- | `url-unreserved?` | Whether char `c` is left unencoded by URLEncoder: ASCII letters, digits and `.-*_`. |
| [1573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1573) | defn- | `url-append-escaped!` | Appends each byte (0..255) of `bs` to StringBuilder `sb` as `%XX`. |
| [1582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1582) | defn- | `url-encode-step!` | Appends the encoding of the UTF-16 unit at index `i` of `units` (a surrogate pair counts as one character) to `sb` and returns the next index. |
| [1598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1598) | defn | `__cljn-host-URLEncoder-encode-2` | `(URLEncoder/encode s charset)`: `s` in application/x-www-form-urlencoded form: ASCII letters, digits and `.-*_` unchanged, space as `+`, every other character… |
| [1613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1613) | defn- | `url-decoder-error` | An IllegalArgumentException with message `URLDecoder: ` and `detail`. |
| [1618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1618) | defn- | `url-hex-value` | The value of ASCII hex digit char `c`, or nil. |
| [1629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1629) | defn- | `url-escape-byte` | The byte of the escape whose two characters start at index `j` of `units`, parsed as `Integer/parseInt` with radix 16 does (a leading `+` or `-` is a sign). |
| [1650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1650) | def | `utf8-replacement` | UTF-8 bytes of U+FFFD, which URLDecoder substitutes for a malformed sequence. |
| [1654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1654) | defn- | `utf8-continuation?` | Whether byte `b` (nil at the end of input) is a UTF-8 continuation byte. |
| [1659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1659) | defn- | `utf8-step-2` | The [bytes next-index] step for 2-byte lead `b1` at index `i` of `bs`. |
| [1668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1668) | defn- | `utf8-step-3` | The [bytes next-index] step for 3-byte lead `b1` at index `i` of `bs`; an overlong form, a bad continuation or a surrogate is replaced as the JDK does. |
| [1681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1681) | defn- | `utf8-bad-second-of-4?` | Whether `b2` cannot follow 4-byte lead `b1` (out of range or not a continuation byte). |
| [1689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1689) | defn- | `utf8-step-4` | The [bytes next-index] step for 4-byte lead `b1` (240..247) at index `i` of `bs`, following the JDK's replacement lengths. |
| [1703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1703) | defn- | `utf8-step` | Decodes the sequence at index `i` of byte vector `bs` as `new String(bytes, UTF_8)` does: returns [valid-utf8-bytes next-index], with U+FFFD for a malformed se… |
| [1716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1716) | defn- | `utf8-decode-replacing` | The string of byte vector `bs` (0..255), malformed UTF-8 replaced by U+FFFD. |
| [1726](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1726) | defn- | `url-decode-run!` | Decodes the run of `%XX` escapes starting at index `i` of `units`, appends its UTF-8 text to `sb` and returns the index after it. |
| [1741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1741) | defn | `__cljn-host-URLDecoder-decode-2` | `(URLDecoder/decode s charset)`: `s` decoded from application/x-www-form-urlencoded form: `+` as space and each run of `%XX` escapes as UTF-8, malformed bytes… |
| [1761](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1761) | defn | `__cljn-host-Boolean-valueOf-1` | `(Boolean/valueOf x)`: a boolean `x` itself; for a string, true exactly when it equals "true" ignoring case; nil is false. |
| [1771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1771) | defn | `__cljn-host-System-getenv-1` | `(System/getenv variable)`: the process environment variable `variable`, or nil. |
| [1776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1776) | defn | `__cljn-host-System-getenv-0` | `(System/getenv)`: a snapshot of the process environment as a map of strings; the JVM returns an unmodifiable java.util.Map. |
| [1782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1782) | defn | `__cljn-host-System-getProperty-2` | `(System/getProperty property default)`: the native value of system property `property`, else `default`. |
| [1795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1795) | defn | `__cljn-host-System-getProperty-1` | `(System/getProperty property)`: see `__cljn-host-System-getProperty-2`; nil when undefined. |
| [1801](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1801) | defn | `__cljn-host-System-console-0` | `(System/console)`: nil, since the native runtime has no java.io.Console; the JVM also returns nil when the process is not attached to a terminal. |
| [1811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1811) | defn | `__cljn-host-getClass-0` | Eagerly returns the class name of `x`, as `class` does, for one argument. |
| [1818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1818) | defn- | `simple-class-name` | The part of class name string `n` after its last dot. |
| [1827](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1827) | defn | `__cljn-host-getSimpleName-0` | `(.getSimpleName c)`: the name of class `c` without its package. |
| [1837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1837) | def | `main-thread` | The Thread object returned by `Thread/currentThread`. |
| [1841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1841) | defn- | `thread?` | Whether `x` is the native Thread. |
| [1846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1846) | defn | `__cljn-host-getContextClassLoader-0` | `(.getContextClassLoader thread)`: the native class loader of Thread `thread`, which loads no class (#367). |
| [1854](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1854) | defn | `__cljn-host-loadClass-1` | `(.loadClass loader name)`: always throws ClassNotFoundException with message `name`, as compiled programs cannot load classes; the JVM loads the class when it… |
| [1867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1867) | def | `embedded-resources` | Atom of the resources embedded by `--resource-path`, name to content. |
| [1871](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1871) | defn | `__cljn-resources-init!` | Installs the map of embedded resource names to contents `resources`; called once by the form that `clojure-native build` generates for its declared `--resource… |
| [1879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1879) | defn | `__cljn-resource` | The embedded resource named `resource-name` as a `java.net.URL` host object whose slots are the name and its content, which `slurp` returns, or nil when no dec… |
| [1889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1889) | defn | `__cljn-host-getMethod-2` | `(.getMethod class name parameter-types)`: always throws `:unsupported-host-call`; there is no native reflection. |
| [1895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1895) | defn | `__cljn-host-invoke-2` | `(.invoke method target args)`: always throws `:unsupported-host-call`; there is no native reflection. |
| [1901](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1901) | defn | `__cljn-host-Thread-currentThread-0` | `(Thread/currentThread)`: the runtime's single thread, always the same object. |
| [1906](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1906) | defn | `__cljn-host-getName-0` | `(.getName x)`: the fully qualified name of class `x` (a class name symbol, a keyword for a record class), the name of Thread `x`, `main`, the name of slf4j Lo… |
| [1919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1919) | defn- | `atomic-long?` | Whether `x` is a native AtomicLong. |
| [1924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1924) | defn | `__cljn-host-new-AtomicLong-0` | `(AtomicLong.)`: a mutable box holding 0. |
| [1930](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1930) | defn | `__cljn-host-new-AtomicLong-1` | `(AtomicLong. |
| [1937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1937) | defn- | `atomic-value` | The value of AtomicLong `a` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1943](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1943) | defn | `__cljn-host-get-0` | `(.get a)`: the value of AtomicLong `a`. |
| [1948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1948) | defn | `__cljn-host-set-1` | `(.set a n)`: stores `n` in AtomicLong `a`; returns nil, as the JVM's void. |
| [1955](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1955) | defn | `__cljn-host-incrementAndGet-0` | `(.incrementAndGet a)`: adds one to AtomicLong `a` and returns the new value. |
| [1960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1960) | defn | `__cljn-host-decrementAndGet-0` | `(.decrementAndGet a)`: subtracts one from AtomicLong `a` and returns the new value. |
| [1966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1966) | defn | `__cljn-host-getAndIncrement-0` | `(.getAndIncrement a)`: adds one to AtomicLong `a` and returns the old value. |
| [1973](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1973) | defn | `__cljn-host-addAndGet-1` | `(.addAndGet a n)`: adds `n` to AtomicLong `a` and returns the new value. |
| [1978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1978) | defn | `__cljn-host-getAndSet-1` | `(.getAndSet a n)`: stores `n` in AtomicLong `a` and returns the old value. |
| [1985](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1985) | defn | `__cljn-host-compareAndSet-2` | `(.compareAndSet a expected n)`: stores `n` in AtomicLong `a` and returns true when its value equals `expected`; otherwise returns false. |
| [1998](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1998) | def | `empty-queue` | The empty PersistentQueue, `PersistentQueue/EMPTY`. |
| [2002](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2002) | defn | `__cljn-host-PersistentQueue-EMPTY` | `PersistentQueue/EMPTY`: the empty FIFO queue; `conj` adds at the back, `peek` and `pop` work at the front. |
| [2008](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2008) | defn- | `queue?` | Whether `x` is a native PersistentQueue. |
| [2013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2013) | defn- | `illegal-state` | Throws IllegalStateException with `message`. |
| [2018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2018) | defn | `peek` | Returns the item `pop` would remove: the last item of a vector, the first of a list, seq or PersistentQueue, and nil for nil or an empty collection. |
| [2028](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2028) | defn- | `pop-vector` | Vector `v` without its last item; throws IllegalStateException when empty. |
| [2035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2035) | defn- | `pop-queue` | PersistentQueue `q` without its front item; an empty queue is returned as is. |
| [2043](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2043) | defn | `pop` | Returns `coll` without the item `peek` returns: a vector without its last item, a list without its first and a PersistentQueue without its front; nil for nil. |
| [2063](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2063) | def | `var-table` | Atom of the interned Vars, qualified symbol to Var. |
| [2067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2067) | defn | `__cljn-var` | Returns the interned Var of qualified symbol `sym`, creating it on first use with `getter`, a function of no arguments returning the var's value, and `setter`,… |
| [2078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2078) | defn | `make-array` | Always throws: compiled programs have no Java arrays. |
| [2086](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2086) | defn- | `var-setter` | The setter of Var `v`; a non-Var throws `:unsupported-host-call`, and a Var without one (a `defn`) throws IllegalStateException with the JVM's message. |
| [2096](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2096) | defn- | `check-vars` | Throws unless every element of `vars` is a Var that can be bound. |
| [2102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2102) | defn- | `set-vars!` | Stores each value of `values` in the Var with the same index in `vars`. |
| [2108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2108) | defn | `with-bindings*` | Calls `f` with no arguments while each Var key of map `bindings` holds its value, restoring the previous values when `f` returns or throws; returns the result… |
| [2125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2125) | defn | `eval` | Always throws: compiled programs cannot evaluate forms at run time. |
| [2141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2141) | def | `slf4j-level-names` | Printed slf4j level names, indexed by rank. |
| [2145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2145) | defn- | `slf4j-rank` | The rank of level name `text` (trace 0 to error 4, off 5), ignoring case; info (2) for nil or an unknown name, as slf4j-simple falls back to INFO. |
| [2160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2160) | def | `slf4j-threshold` | Delayed rank of the lowest level that is logged, from CLJN_LOG_LEVEL. |
| [2166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2166) | def | `slf4j-loggers` | Atom of the Loggers created so far, name to Logger. |
| [2170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2170) | defn- | `slf4j-logger-name` | The logger name of `x`: a string, or the name of a class value. |
| [2178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2178) | defn | `__cljn-host-LoggerFactory-getLogger-1` | `(LoggerFactory/getLogger name)`: the Logger named by string `name`, or by the name of a class value; the same object for an equal name. |
| [2189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2189) | defn- | `slf4j-enabled?` | Whether Logger `l` writes level rank `rank`; other receivers throw for host member `member`. |
| [2197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2197) | defn- | `slf4j-write!` | Writes the line of `message` at level rank `rank` for Logger `l` to stderr, then the toString of Throwable `t` when non-nil; slf4j-simple prints the full stack… |
| [2207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2207) | defn- | `slf4j-log!` | Logs `args`, `[message]` or `[message throwable]`, at level rank `rank` when Logger `l` enables it, for host member `member`; returns nil. |
| [2220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2220) | defn | `__cljn-host-isTraceEnabled-0` | `(.isTraceEnabled logger)`: whether the threshold is trace. |
| [2225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2225) | defn | `__cljn-host-isDebugEnabled-0` | `(.isDebugEnabled logger)`: whether the threshold is debug or lower. |
| [2230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2230) | defn | `__cljn-host-isInfoEnabled-0` | `(.isInfoEnabled logger)`: whether the threshold is info or lower. |
| [2235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2235) | defn | `__cljn-host-isWarnEnabled-0` | `(.isWarnEnabled logger)`: whether the threshold is warn or lower. |
| [2240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2240) | defn | `__cljn-host-isErrorEnabled-0` | `(.isErrorEnabled logger)`: whether the threshold is error or lower. |
| [2245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2245) | defn | `__cljn-host-trace-1` | `(.trace logger message)`: logs `message` at TRACE; returns nil. |
| [2250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2250) | defn | `__cljn-host-trace-2` | `(.trace logger message throwable)`: logs at TRACE with `throwable`. |
| [2255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2255) | defn | `__cljn-host-debug-1` | `(.debug logger message)`: logs `message` at DEBUG; returns nil. |
| [2260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2260) | defn | `__cljn-host-debug-2` | `(.debug logger message throwable)`: logs at DEBUG with `throwable`. |
| [2265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2265) | defn | `__cljn-host-info-1` | `(.info logger message)`: logs `message` at INFO; returns nil. |
| [2270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2270) | defn | `__cljn-host-info-2` | `(.info logger message throwable)`: logs at INFO with `throwable`. |
| [2275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2275) | defn | `__cljn-host-warn-1` | `(.warn logger message)`: logs `message` at WARN; returns nil. |
| [2280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2280) | defn | `__cljn-host-warn-2` | `(.warn logger message throwable)`: logs at WARN with `throwable`. |
| [2285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2285) | defn | `__cljn-host-error-1` | `(.error logger message)`: logs `message` at ERROR; returns nil. |
| [2290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2290) | defn | `__cljn-host-error-2` | `(.error logger message throwable)`: logs at ERROR with `throwable`. |
| [2297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2297) | def | `slf4j-mdc` | The no-op MDC adapter. |
| [2301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2301) | defn | `__cljn-host-MDC-getMDCAdapter-0` | `(MDC/getMDCAdapter)`: the no-op MDC adapter, always the same object. |
| [2306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2306) | defn- | `mdc-noop` | Returns nil for MDC adapter `a`; other receivers throw for host member `member`. |
| [2313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2313) | defn | `__cljn-host-get-1` | `(.get mdc key)`: nil, as the no-op adapter stores nothing. |
| [2318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2318) | defn | `__cljn-host-put-2` | `(.put mdc key value)`: does nothing; returns nil. |
| [2323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2323) | defn | `__cljn-host-remove-1` | `(.remove mdc key)`: does nothing; returns nil. |
| [2328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2328) | defn | `__cljn-host-clear-0` | `(.clear mdc)`: does nothing; returns nil. |
| [2333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2333) | defn | `__cljn-host-setContextMap-1` | `(.setContextMap mdc m)`: does nothing; returns nil. |
| [2338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2338) | defn | `__cljn-host-getCopyOfContextMap-0` | `(.getCopyOfContextMap mdc)`: nil, as the no-op adapter returns null. |
| [2343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2343) | defn | `filterv` | Eagerly returns a vector of the items of `coll` for which `(pred item)` is truthy, in order; nil gives an empty vector. |
| [2349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2349) | def | `*ns*` | The current namespace at run time: the symbol `user`, as in a JVM program started through `-main`. |
| [2354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2354) | defn | `ns-name` | Returns the name symbol of namespace `n`; natively a namespace is its symbol. |
| [2359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2359) | defn | `gensym` | Returns a fresh symbol named `prefix` (default `G__`) followed by a number unique within the running program. |
| [2367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2367) | defn | `subs` | Returns the substring of string `s` from `start` (inclusive) to `end` (exclusive, default the end of `s`). |
| [2377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2377) | defn | `pr-str` | Returns the `pr` form of the arguments as one string, separated by spaces. |
| [2397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2397) | defmulti | `print-method` | Writes the printed form of `x` to the java.io.Writer `writer`; returns nil. |
| [2408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2408) | defmethod | `print-method :default` | *undocumented* |
| [2411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2411) | defn- | `print-with-method` | Returns the text `(print-method x w)` writes to a fresh string Writer. |
| [2420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2420) | defn | `__cljn-record-field` | `(.field r)` for a field `k` (a keyword) declared by some record of the program: the value of that field of record `r`. |
| [2436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2436) | defn- | `output-stream-write!` | Writes `x` to native byte output stream `out` (#413): byte array `x` as is, an integer as the byte `(mod x 256)` as java.io.OutputStream.write(int) does, and a… |
| [2449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2449) | defn | `__cljn-host-write-1` | `(.write writer x)` on a java.io.Writer: writes string `x`, or the character `x` given as a character or an integer code; returns nil. |
| [2473](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2473) | defn- | `piped-input?` | Whether `x` is a java.io.PipedInputStream host object. |
| [2478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2478) | defn- | `pipe-error` | Throws java.io.IOException with `message`, as the JVM pipe does. |
| [2483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2483) | defn- | `piped-source!` | The byte input stream behind PipedInputStream `in`. |
| [2499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2499) | defn- | `native-input` | The native byte input stream that input stream `in` reads from. |
| [2504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2504) | defn- | `pushback-input?` | Whether `x` is a java.io.PushbackInputStream host object. |
| [2509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2509) | defn- | `input-stream?` | Whether `x` is a java.io.InputStream view: a native byte input stream, a PushbackInputStream or a PipedInputStream. |
| [2515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2515) | defn- | `read-byte!` | The next byte (0..255) of input stream `in`, or -1 at its end; pushed-back bytes come first. |
| [2527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2527) | defn- | `remaining-bytes!` | A vector of the bytes (0..255) left in input stream `in`, consuming them. |
| [2536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2536) | defn | `__cljn-host-new-PipedInputStream-0` | `(PipedInputStream.)`: an unconnected pipe; see `piped-source!` for how it reads without a second thread (#432). |
| [2542](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2542) | defn | `__cljn-host-new-PipedOutputStream-0` | `(PipedOutputStream.)`: a new native byte output stream, without the JVM's 1024-byte pipe buffer, so writes never block (#432). |
| [2548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2548) | defn | `__cljn-host-connect-1` | `(.connect in out)`: connects PipedInputStream `in` to output stream `out` and returns nil. |
| [2558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2558) | defn | `__cljn-host-getBytes-0` | `(.getBytes s)`: the UTF-8 bytes of string `s`, the JVM default charset since JDK 18. |
| [2564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2564) | defn | `__cljn-host-getBytes-1` | `(.getBytes s charset)`: see `__cljn-host-getBytes-0`; `charset` must be UTF-8, by name or as a Charset value (#452); other charsets throw `:unsupported-host-c… |
| [2577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2577) | defn- | `byte-octet` | The octet 0..255 of the low 8 bits of number `x`, as Number.byteValue keeps. |
| [2582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2582) | defn | `byte-array` | Returns a new mutable byte array. |
| [2601](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2601) | defn- | `byte-index!` | Throws ArrayIndexOutOfBoundsException with the JVM's message unless integer `i` indexes byte array `bs`. |
| [2610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2610) | defn | `aget` | Returns item `i` of byte array `array` as a signed java.lang.Byte. |
| [2621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2621) | defn | `aset` | Stores Byte `v` at index `i` of byte array `array` in place and returns `v`. |
| [2633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2633) | defn | `alength` | Returns the number of items of byte array `array`; any other value throws `:unsupported-host-call`. |
| [2639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2639) | defn- | `decode-utf-8` | The string of byte array `bs` decoded as UTF-8, malformed input replaced by U+FFFD as `new String(bytes, UTF_8)` does. |
| [2645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2645) | defn | `__cljn-host-new-String-1` | `(String. |
| [2655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2655) | defn | `__cljn-host-new-String-2` | `(String. |
| [2668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2668) | def | `base64-alphabet` | ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/ |
| [2671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2671) | defn | `__cljn-host-Base64-getEncoder-0` | `(Base64/getEncoder)`: the basic Base64 encoder, with padding (RFC 4648). |
| [2676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2676) | defn | `__cljn-host-Base64-getDecoder-0` | `(Base64/getDecoder)`: the basic Base64 decoder (RFC 4648). |
| [2681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2681) | defn- | `base64-encode-unit` | Appends to vector `out` the four ASCII codes encoding the `k` (1..3) octets of byte array `bs` at index `i`, padded with `=` (61). |
| [2694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2694) | defn | `__cljn-host-encode-1` | `(.encode encoder bs)`: a new byte array with the basic Base64 encoding of byte array `bs`, padded with `=`. |
| [2707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2707) | defn- | `base64-error` | Throws IllegalArgumentException with the JDK Base64 decoder's `message`. |
| [2712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2712) | defn- | `base64-value` | The sextet of ASCII code `b` in the basic alphabet, -2 for `=`, or -1. |
| [2724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2724) | defn- | `base64-illegal` | Throws the error of illegal input byte `b` (0..255), named in signed lowercase hex as the JDK's Integer.toString(b, 16). |
| [2733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2733) | defn- | `base64-padding-end` | The index after the `=` padding that ends a unit at index `sp` (just past the first `=`) with `shift` bits pending, as the JDK decoder accepts it; a lone `=` a… |
| [2744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2744) | defn- | `base64-flush` | Appends to `out` the octets left in `bits` when decoding stops with `shift`; a unit with a single sextet throws. |
| [2754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2754) | defn- | `base64-emit` | Appends the three octets of the 24-bit unit `bits` to `out`. |
| [2759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2759) | defn- | `base64-decode-octets` | Decodes vector `src` of input bytes (0..255) as the JDK basic decoder: returns `[octets end]`, where `end` is the index after the last consumed byte (padding i… |
| [2778](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2778) | defn- | `base64-source` | The input bytes (0..255) of `.decode` argument `x`: a byte array, or a string encoded as ISO-8859-1 (other characters become `?`); nil otherwise. |
| [2786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2786) | defn | `__cljn-host-decode-1` | `(.decode decoder x)`: a new byte array decoded from the basic Base64 byte array or string `x`, padding optional. |
| [2806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2806) | defn | `__cljn-host-new-StringTokenizer-2` | `(StringTokenizer. |
| [2816](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2816) | defn- | `tokenizer-skip` | The first index at or after `i` of string `s` whose unit is (when `in?`) or is not (when not `in?`) in set `delims`, or the length of `s`. |
| [2826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2826) | defn- | `tokenizer-start` | The index of the next token of StringTokenizer `t` for host member `member`, or the length of its string when no token remains; other receivers throw `:unsuppo… |
| [2836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2836) | defn | `__cljn-host-hasMoreTokens-0` | `(.hasMoreTokens t)`: whether StringTokenizer `t` has another token. |
| [2841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2841) | defn | `__cljn-host-nextToken-0` | `(.nextToken t)`: the next token of StringTokenizer `t`, a maximal run of non-delimiter units, advancing past it; with no token left, throws NoSuchElementExcep… |
| [2854](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2854) | defn | `__cljn-host-new-MapEntry-2` | `(MapEntry. |
| [2861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2861) | defn | `__cljn-host-new-ByteArrayInputStream-1` | `(ByteArrayInputStream. |
| [2867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2867) | defn | `__cljn-host-new-ByteArrayOutputStream-0` | `(ByteArrayOutputStream.)`: a new native byte output stream. |
| [2872](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2872) | defn | `__cljn-host-new-ByteArrayOutputStream-1` | `(ByteArrayOutputStream. |
| [2883](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2883) | defn | `__cljn-host-toByteArray-0` | `(.toByteArray out)`: the bytes written so far to byte output stream `out`. |
| [2888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2888) | defn | `__cljn-host-new-PushbackInputStream-1` | `(PushbackInputStream. |
| [2896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2896) | defn | `__cljn-host-read-0` | `(.read in)`: the next byte (0..255) of input stream `in`, or -1 at its end. |
| [2902](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2902) | defn | `__cljn-host-unread-1` | `(.unread in b)`: pushes byte `(mod b 256)` back into PushbackInputStream `in`. |
| [2913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2913) | defn | `__cljn-host-close-0` | `(.close x)`: closes a native stream or writer, or the stream under a PushbackInputStream or a channel (#422); returns nil. |
| [2926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2926) | defn | `__cljn-host-flush-0` | `(.flush w)`: flushes writer or output stream `w`; returns nil. |
| [2931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2931) | defn | `__cljn-host-new-InputStreamReader-2` | `(InputStreamReader. |
| [2942](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2942) | defn | `__cljn-host-new-InputStreamReader-1` | `(InputStreamReader. |
| [2948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2948) | defn | `__cljn-host-new-PushbackReader-1` | `(PushbackReader. |
| [2954](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2954) | defn | `__cljn-host-new-OutputStreamWriter-2` | `(OutputStreamWriter. |
| [2962](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2962) | defn | `__cljn-host-new-OutputStreamWriter-1` | `(OutputStreamWriter. |
| [2973](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2973) | defn- | `byte-buffer?` | Whether `x` is a java.nio.ByteBuffer host object. |
| [2978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2978) | defn- | `writable-channel?` | Whether `x` is a channel from `Channels/newChannel` over an output stream. |
| [2983](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2983) | defn- | `readable-channel?` | Whether `x` is a channel from `Channels/newChannel` over an input stream. |
| [2988](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2988) | defn- | `byte-buffer-of` | A ByteBuffer over byte array `b`, positioned at 0 with its whole size as limit. |
| [2993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2993) | defn- | `buffer-member` | Slot `i` of ByteBuffer `bb` for member `member`; other receivers throw `:unsupported-host-call`. |
| [2999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2999) | defn | `__cljn-host-ByteBuffer-wrap-1` | `(ByteBuffer/wrap b)`: a buffer over byte array `b` (shared, as on the JVM, though native byte arrays are immutable). |
| [3005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3005) | defn | `__cljn-host-ByteBuffer-allocate-1` | `(ByteBuffer/allocate n)`: a buffer of `n` zero bytes. |
| [3015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3015) | defn | `__cljn-host-position-0` | `(.position bb)`: the index of the next byte ByteBuffer `bb` gives. |
| [3020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3020) | defn | `__cljn-host-limit-0` | `(.limit bb)`: the index after the last byte ByteBuffer `bb` gives. |
| [3025](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3025) | defn | `__cljn-host-remaining-0` | `(.remaining bb)`: the bytes left between position and limit of `bb`. |
| [3030](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3030) | defn | `__cljn-host-hasRemaining-0` | `(.hasRemaining bb)`: whether ByteBuffer `bb` has bytes left. |
| [3035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3035) | defn- | `channel-write!` | `(.write channel bb)` on a WritableByteChannel: writes the remaining bytes of ByteBuffer `bb` to the channel's stream, moves `bb`'s position to its limit and r… |
| [3047](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3047) | defn | `__cljn-closeable-instance?` | Internal: `(instance? |
| [3055](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3055) | defn | `__cljn-host-Channels-newChannel-1` | `(Channels/newChannel stream)`: a writable channel over native byte output stream `stream`, or a readable channel over input stream `stream`. |
| [3066](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3066) | defn | `__cljn-host-Channels-newInputStream-1` | `(Channels/newInputStream channel)`: the input stream under a readable channel from `Channels/newChannel`, read from its current position; the JVM returns a ne… |
| [3075](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3075) | defn | `boolean` | Returns true when `x` is truthy and false for nil and false. |
| [3080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3080) | defn | `boolean?` | Returns true when `x` is the boolean `true` or `false`. |
| [3085](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3085) | defn | `simple-keyword?` | Returns true when `x` is a keyword without a namespace. |
| [3090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3090) | defn | `ident?` | Returns true when `x` is a keyword or a symbol. |
| [3095](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3095) | defn | `simple-ident?` | Returns true when `x` is a keyword or symbol without a namespace. |
| [3100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3100) | defn | `qualified-ident?` | Returns true when `x` is a keyword or symbol with a namespace. |
| [3105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3105) | defn | `simple-symbol?` | Returns true when `x` is a symbol without a namespace. |
| [3110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3110) | defn | `qualified-symbol?` | Returns true when `x` is a symbol with a namespace. |
| [3115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3115) | defn | `qualified-keyword?` | Returns true when `x` is a keyword with a namespace. |
| [3120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3120) | defn | `array-map` | Returns a map of the alternating keys and values `kvs`, later keys winning. |
| [3131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3131) | defn | `tap>` | Sends a value to the tap set and returns true. |
| [3137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3137) | defn | `not=` | Returns true when the arguments are not all equal: the negation of `=`. |
| [3151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3151) | defn | `comp` | Returns the composition of `fs`, applied right to left. |
| [3168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3168) | defn | `identity` | Returns `x` unchanged. |
| [3172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3172) | defn | `second` | Returns the second item of `coll`, or nil when it is absent. |
| [3176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3176) | defn | `last` | Eagerly traverses `coll` and returns its final item, or nil when empty. |
| [3183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3183) | defn | `concat` | Returns a seq of the items of every collection in order. |
| [3194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3194) | defn | `mapcat` | Eagerly concatenates the collections returned by applying `f` to `coll`. |
| [3201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3201) | defn | `count-if` | Eagerly counts items in `coll` for which `pred` is truthy. |
| [3206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3206) | defn | `ex-info` | Creates a `clojure.lang.ExceptionInfo` with message `msg`, data map `data` and optional `cause` (#325). |
| [3219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3219) | defn | `ex-data` | Returns the data map of an ExceptionInfo, a data map thrown directly as itself, and nil for other values, including other throwables. |
| [3231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3231) | defn | `ex-message` | Returns the message of throwable `e`, or nil for other values. |
| [3236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3236) | defn | `ex-cause` | Returns the cause of throwable `e`, or nil for other values. |
| [3244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3244) | defn | `read` | Reads one object from a string reader. |
| [3255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3255) | defn | `get-in` | Returns the value at the key path `ks` in nested associative `m`. |
| [3269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3269) | defn | `assoc-in` | Associates `v` at the key path `ks` in nested associative `m`. |
| [3279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3279) | defn | `update` | Returns `m` with the value at `k` replaced by `(apply f old args)`. |
| [3286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3286) | defn | `update-in` | Applies `f` with `args` to the value at the key path `ks` in nested `m`. |
| [3293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3293) | defn | `merge-with` | Returns the maps merged left to right, combining the values of a key present in several maps with `(f earlier later)`; nil when every map is nil or there are n… |
| [3306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3306) | defn | `merge` | Returns a map with the entries of each map in `maps`, later keys winning. |
| [3319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3319) | defn | `select-keys` | Returns a map with the entries of `m` whose keys are in `ks`. |
| [3326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3326) | defn | `zipmap` | Returns a map pairing each key of `ks` with the value at the same position of `vs`. |
| [3336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3336) | defn | `reduce-kv` | Folds `(f acc k v)` over the entries of map `m`, or the index/value pairs of a vector. |
| [3350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3350) | defn | `group-by` | Returns a map from each value of `(f x)` to the vector of items `x` that produced it. |
| [3363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3363) | defn | `sequential?` | Returns true for vectors and native seqs (lists and cons cells). |
| [3367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3367) | defn | `seq` | Returns a seq of `coll`, or nil when it is empty or nil. |
| [3377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3377) | defn | `key` | Returns the key of map entry `e`. |
| [3383](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3383) | defn | `val` | Returns the value of map entry `e`, a `[k v]` vector natively. |
| [3388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3388) | defn | `vec` | Returns a vector with the items of `coll`, or an empty vector for nil. |
| [3392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3392) | defn- | `compare-with` | Applies comparator `c` as the JVM `AFunction.compare` does. |
| [3403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3403) | defn- | `merge-sorted` | Merges sorted vectors `xs` and `ys` under `c`, keeping `xs` first on ties. |
| [3413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3413) | defn- | `merge-sort` | Stable merge sort of vector `v` under comparator `c`. |
| [3421](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3421) | defn | `sort` | Returns the items of `coll` sorted by `compare` or comparator `c`. |
| [3430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3430) | defn | `sort-by` | Returns the items of `coll` sorted by `(keyfn item)`, with `compare` or `c`. |
| [3437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3437) | defn | `list*` | Returns a seq of the leading items followed by the items of the last argument. |
| [3446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3446) | defn- | `flatten-into` | Conjoins the leaves of sequential `x` onto vector `acc`, depth first. |
| [3451](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3451) | defn | `flatten` | Returns the non-sequential leaves of nested vectors and lists, in order. |
| [3459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3459) | defn | `interpose` | Returns the items of `coll` separated by `sep`. |
| [3469](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3469) | defn- | `partition-with` | Collects chunks of `n` items every `step` items of `coll`. |
| [3485](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3485) | defn | `partition` | Returns lists of `n` items taken every `step` items (default `n`) of `coll`. |
| [3493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3493) | defn- | `extend-runs` | Returns `[runs run k]` after adding `x`, whose key is `kx`, to the current run, or after closing the run and starting a new one when the key changes. |
| [3502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3502) | defn | `partition-by` | Returns a seq of lists of consecutive items of `coll` for which `(f item)` returns the same value; a change of value starts a new list. |
| [3511](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3511) | defn | `juxt` | Returns a function that applies each of `fs` to its arguments, collecting a vector. |
| [3516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3516) | defn | `fnil` | Returns `f` with nil leading arguments replaced by the given defaults. |
| [3526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3526) | defn | `partial` | Returns `f` with `args` supplied before the arguments of each later call. |
| [3546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3546) | def | `regex-literals` | Atom of the Pattern of each evaluated regex literal, by literal site. |
| [3550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3550) | defn- | `pattern?` | Whether `x` is a native java.util.regex.Pattern. |
| [3555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3555) | defn- | `compile-pattern` | Returns a new Pattern for pattern string `source`. |
| [3567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3567) | defn | `__cljn-regex-literal` | Internal: the Pattern of the regex literal at site `site` with text `source`, compiled on first evaluation; the analyzer has already validated it. |
| [3576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3576) | defn- | `regex-groups` | The value of an engine match: the matched string without groups, else the vector of the whole match and every group (nil when unset), as re-groups. |
| [3585](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3585) | defn- | `regex-operands` | Throws `:unsupported-host-call` for `fname` unless `re` is a Pattern and `s` a string (the JVM throws ClassCastException or NullPointerException). |
| [3594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3594) | defn- | `regex-search` | The engine match of Pattern `re` in string `s` at or after cursor `from`, or nil, also when `from` is nil (the search is exhausted). |
| [3601](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3601) | defn- | `regex-resume` | The cursor after match `m` of `s` where the next search starts: its end, or one code point further for an empty match (nil at the end of `s`), as Matcher.find… |
| [3610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3610) | defn | `re-pattern` | Returns `s` when it is a Pattern, else a new Pattern compiled from string `s` at run time. |
| [3622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3622) | defn | `re-matches` | Returns the match of Pattern `re` against the whole string `s`: nil, the matched string when `re` has no groups, else a vector of the match and each group (nil… |
| [3631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3631) | defn | `re-find` | Returns the leftmost-first match of Pattern `re` in string `s`, shaped as `re-matches` returns it, or nil. |
| [3638](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3638) | defn- | `regex-matches-from` | The engine matches of `re` in `s` from cursor `from`, in order, with Matcher.find's advance past empty matches. |
| [3648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3648) | defn | `re-seq` | Returns the successive matches of Pattern `re` in string `s`, each shaped as `re-find` returns it, or nil when there is none. |
| [3656](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3656) | defn- | `drop-trailing-empty` | Vector `parts` without its trailing empty strings. |
| [3663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3663) | defn- | `split-taken` | The parts of a split of `s` whose matches were taken up to cursor `index`, with the rest of `s` appended, trailing empty strings removed for limit 0. |
| [3670](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3670) | defn | `__cljn-regex-split` | Internal: `clojure.string/split` of string `s` around Pattern `re` with `limit`, following java.util.regex.Pattern.split: at most `limit` parts when positive,… |
| [3691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3691) | defn- | `replacement-error` | Throws IllegalArgumentException with `message`, as Matcher replacement parsing does on the JVM. |
| [3697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3697) | defn- | `replacement-digit` | The value of decimal digit char `c`, or nil for another char or nil. |
| [3705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3705) | defn- | `replacement-group` | Reads the group number of a `$` reference starting at index `i` of the replacement's UTF-16 units `units`, for engine match `m`: the longest digit run naming a… |
| [3729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3729) | defn- | `append-escaped` | Appends the code point after the backslash at index `i` of `replacement` (UTF-16 units `units`) to `sb`; returns the index after it. |
| [3745](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3745) | defn- | `append-group` | Appends the group named by the `$` reference at index `i` of `units` for engine match `m` to `sb` (nothing for an unset group); returns the index after the ref… |
| [3756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3756) | defn- | `expand-replacement` | Appends replacement string `replacement` for engine match `m` to string builder `sb` with Java's rules: `$n` is group n and a backslash takes the next characte… |
| [3776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3776) | defn- | `replace-match` | Appends the replacement of engine match `m` to `sb`: `replacement` expanded as a Java replacement string, or the string a function returns for the match's grou… |
| [3788](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3788) | defn | `__cljn-regex-replace` | Internal: `clojure.string/replace` (`first?` false) or `replace-first` (`first?` true) of Pattern `re` in string `s` by `replacement`, a Java replacement strin… |
| [3809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3809) | defn | `__cljn-host-pattern-0` | `(.pattern p)`: the source string of Pattern `p`. |
| [3817](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3817) | defn | `__cljn-host-Pattern-compile-1` | `(Pattern/compile s)`: `re-pattern` of string `s` (flags are not supported). |
| [3824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3824) | defn | `__cljn-host-Pattern-quote-1` | `(Pattern/quote s)`: a pattern string matching `s` literally, `\Q…\E` quoted with each `\E` inside `s` escaped as on the JVM. |
| [3838](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3838) | defn- | `file-object?` | Whether `x` is a java.io.File host object. |
| [3843](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3843) | defn- | `file-path` | The path of File `f`, or `:unsupported-host-call` for `member` on another receiver. |
| [3849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3849) | defn- | `file-normalize` | `path` as java.io.File stores it on Unix: repeated slashes collapse into one and a trailing slash is dropped, except for the root itself. |
| [3859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3859) | defn- | `new-file` | A File over `path`, normalized. |
| [3864](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3864) | defn | `__cljn-host-new-File-1` | `(File. |
| [3871](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3871) | defn | `__cljn-host-new-File-2` | `(File. |
| [3884](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3884) | defn- | `file-split` | `[parent name]` of normalized path `path`: parent is nil without a slash, and `/` for a child of the root, as java.io.File reports them. |
| [3895](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3895) | defn | `__cljn-host-getPath-0` | `(.getPath f)`: the normalized path of File `f`. |
| [3900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3900) | defn- | `file-last-name` | The last name of File `f`'s path, `getName` on the JVM. |
| [3905](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3905) | defn | `__cljn-host-getParent-0` | `(.getParent f)`: the path of File `f` without its last name, or nil when it has no parent. |
| [3911](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3911) | defn | `__cljn-host-getAbsolutePath-0` | `(.getAbsolutePath f)`: the path of File `f`, resolved against the process working directory when relative; `..` and `.` are kept, as on the JVM. |
| [3918](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3918) | defn | `__cljn-host-getCanonicalPath-0` | `(.getCanonicalPath f)`: the absolute path of File `f` with symbolic links resolved when it exists. |
| [3926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3926) | defn | `__cljn-host-exists-0` | `(.exists f)`: whether the path of File `f` names an existing file. |
| [3931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3931) | defn | `__cljn-host-isDirectory-0` | `(.isDirectory f)`: whether File `f` names an existing directory. |
| [3936](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3936) | defn | `__cljn-host-isFile-0` | `(.isFile f)`: whether File `f` names an existing regular file. |
| [3941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3941) | defn- | `file-length` | The size in bytes of File `f`, or 0 when it does not exist, as `length` on the JVM. |
| [3948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3948) | defn | `__cljn-host-lastModified-0` | `(.lastModified f)`: the modification time of File `f` in milliseconds since the epoch, or 0 when it does not exist. |
| [3956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3956) | defn | `__cljn-host-delete-0` | `(.delete f)`: deletes the file or empty directory of File `f` and returns whether it did; a missing path or a failure returns false, as on the JVM. |
| [3964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3964) | defn | `__cljn-host-listFiles-0` | `(.listFiles f)`: a vector of Files for the entries of directory `f`, sorted by name, or nil when `f` is not a directory. |
| [3973](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3973) | defn | `__cljn-host-File-separator` | `File/separator`: the name separator, `/` on the supported Unix targets. |
| [3978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3978) | defn | `__cljn-host-File-separatorChar` | `File/separatorChar`: the name separator character, `\/`. |

## Items

### `zero?`

**defn** · `public` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L10-L12)

```clojure
(defn zero? [n])
```

Returns true when numeric `n` equals zero.

**Used by** (9): `write-response!` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/service.clj#L79)), `range` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L238)), `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L651)), `__cljn-host-Math-floorDiv-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1403)), `pop-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2031](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2031)), `pop-queue` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2039](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2039)), `read-byte!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2525)), `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2774)), `split-taken` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3668))  

### `pos?`

**defn** · `public` · [lines 13–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L13-L15)

```clojure
(defn pos? [n])
```

Returns true when numeric `n` is greater than zero.

**Used by** (8): `declaration` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L65)), `repeat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L211)), `range` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L241)), `parse-radix-digits` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1431](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1431)), `peek` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2025](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2025)), `__cljn-host-hasRemaining-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3033)), `__cljn-regex-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3684)), `drop-trailing-empty` in [string.clj](stdlib-clojure-string_clj) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L151))  

### `neg?`

**defn** · `public` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L16-L18)

```clojure
(defn neg? [n])
```

Returns true when numeric `n` is less than zero.

**Used by** (18): `__cljn-host-lastIndexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L990](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L990)), `region-in-bounds?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1005)), `__cljn-host-new-StringBuilder-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1148)), `__cljn-host-Math-floorDiv-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1405)), `url-escape-byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1646)), `simple-class-name` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1823](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1823)), `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2594)), `base64-illegal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2729)), `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2773)), `__cljn-host-new-ByteArrayOutputStream-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2879)), `__cljn-host-ByteBuffer-allocate-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3011](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3011)), `a-byte?` in [io.clj](stdlib-cljn-io_clj) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/cljn/io.clj#L25)) and 6 more  

### `even?`

**defn** · `public` · [lines 19–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L19-L21)

```clojure
(defn even? [n])
```

Returns true when fixnum `n` is evenly divisible by two.

**Used by** (2): `-main` in [demo.clj](examples-demo_clj) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/demo.clj#L15)), `odd?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L24))  

### `odd?`

**defn** · `public` · [lines 22–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L22-L24)

```clojure
(defn odd? [n])
```

Returns true when fixnum `n` is not even.

**Calls** (1): [`even?`](clojure-native-cli-src-core_compiled_clj)  

### `max`

**defn** · `public` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L25-L35)

```clojure
(defn max [x])
(defn max [x y])
(defn max [x y & more])
```

Returns the greatest of `x`, `y` and the eagerly reduced `more` arguments.

The one- and two-argument arities allocate nothing (#470); `more` is folded
pairwise. A call with two arguments compiles to an inline fixnum comparison
(#471). As on the JVM, a NaN operand is returned and the chosen operand is
not converted (`(max 3 2.5)` is 3); there is no numeric tower beyond fixnums
and doubles.

**Used by** (1): `__cljn-host-append-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1155))  
**Calls** (1): [`reduced`](clojure-native-cli-src-core_compiled_clj)  

### `min`

**defn** · `public` · [lines 36–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L36-L46)

```clojure
(defn min [x])
(defn min [x y])
(defn min [x y & more])
```

Returns the least of `x`, `y` and the eagerly reduced `more` arguments.

The one- and two-argument arities allocate nothing (#470); `more` is folded
pairwise. A call with two arguments compiles to an inline fixnum comparison
(#471). As on the JVM, a NaN operand is returned and the chosen operand is
not converted (`(min 1 2.5)` is 1); there is no numeric tower beyond fixnums
and doubles.

**Used by** (3): `radix-digit-values` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L639)), `__cljn-host-lastIndexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L988](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L988)), `__cljn-host-encode-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2703))  
**Calls** (1): [`reduced`](clojure-native-cli-src-core_compiled_clj)  

### `reduce-items`

**defn-** · `private` · [lines 48–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L48-L56)

```clojure
(defn- reduce-items [f acc coll])
```

Folds `f` over the items of sequential `coll` from `acc`, honoring `reduced`.

**Used by** (1): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L115))  
**Calls** (3): [`reduced`](clojure-native-cli-src-core_compiled_clj), [`reduced?`](clojure-native-cli-src-core_compiled_clj), [`unreduced`](clojure-native-cli-src-core_compiled_clj)  

### `map-entries`

**defn-** · `private` · [lines 58–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L58-L61)

```clojure
(defn- map-entries [m])
```

Returns the `[k v]` entries of map `m` as a vector, in its iteration order.

**Used by** (1): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L106))  
**Calls** (1): [`reduce-kv`](clojure-native-cli-src-core_compiled_clj)  

### `reduce-vector`

**defn-** · `private` · [lines 66–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L66-L75)

```clojure
(defn- reduce-vector [f acc v i])
```

Folds `f` over persistent vector `v` from index `i` and `acc`, honoring
`reduced`. Reads items with `nth`, so it allocates no seq of `v` (#484).

**Used by** (1): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L104))  
**Calls** (4): [`reduced`](clojure-native-cli-src-core_compiled_clj), [`reduced?`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`unreduced`](clojure-native-cli-src-core_compiled_clj)  

### `reduce-init-object?`

**defn-** · `private` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L77-L84)

```clojure
(defn- reduce-init-object? [x])
```

Whether `x` is a `(reify clojure.lang.IReduceInit ...)` object (#462): a host
object whose slot 0 is its `reduce` method as a function of `[f init]`.

The quoted class symbol is built on each evaluation, so `reduce` calls this
only for host objects (see `reduce`).

**Used by** (1): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L110))  
**Calls** (1): [`class`](clojure-native-cli-src-core_compiled_clj)  

### `reduce`

**defn** · `public` · [lines 86–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L86-L126)

```clojure
(defn reduce [f coll])
(defn reduce [f acc coll])
```

Eagerly folds `coll` from left to right, starting with `acc`.

Without `acc`, the first item starts the fold, and an empty `coll` returns
`(f)`, as on the JVM. A step returning `(reduced x)` stops the fold with `x`.
A map folds over its `[k v]` entries, as on the JVM. A persistent vector, and
the entry vector of a map, is folded by index without building a seq (#484). A
reified
`clojure.lang.IReduceInit` (#462) folds through its own `reduce` method, whose
result is returned as is; it has no items, so reducing it without `acc` throws
`:unsupported-host-call`, where the JVM fails to make a seq of it.

**Calls** (9): [`empty`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`map-entries`](clojure-native-cli-src-core_compiled_clj), [`reduce-init-object?`](clojure-native-cli-src-core_compiled_clj), [`reduce-items`](clojure-native-cli-src-core_compiled_clj), [`reduce-vector`](clojure-native-cli-src-core_compiled_clj), [`reduced`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `reduced`

**defn** · `public` · [lines 128–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L128-L134)

```clojure
(defn reduced [x])
```

Wraps `x` so that `reduce` and `reduce-kv` stop and return `x`.

Natively a reduced value is the marker map `{:cljn-reduced x}` (the JVM uses a
`clojure.lang.Reduced` box), so such a literal map also counts as reduced.

**Used by** (8): `max` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L26)), `min` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L37)), `reduce-items` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L49)), `reduce-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L68)), `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L90)), `reduced?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L137)), `unreduced` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L142)), `reduce-kv` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3340))  
**Calls** (1): [`reduce-kv`](clojure-native-cli-src-core_compiled_clj)  

### `reduced?`

**defn** · `public` · [lines 136–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L136-L139)

```clojure
(defn reduced? [x])
```

Returns true when `x` was produced by `reduced`.

**Used by** (4): `reduce-items` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L54)), `reduce-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L72)), `unreduced` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L144)), `reduce-kv` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3346))  
**Calls** (1): [`reduced`](clojure-native-cli-src-core_compiled_clj)  

### `unreduced`

**defn** · `public` · [lines 141–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L141-L144)

```clojure
(defn unreduced [x])
```

Returns the value wrapped by `reduced`, or `x` itself when it is not reduced.

**Used by** (3): `reduce-items` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L55)), `reduce-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L73)), `reduce-kv` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3346))  
**Calls** (2): [`reduced`](clojure-native-cli-src-core_compiled_clj), [`reduced?`](clojure-native-cli-src-core_compiled_clj)  

### `map`

**defn** · `public` · [lines 146–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L146-L164)

```clojure
(defn map [f coll])
(defn map [f c1 c2])
(defn map [f c1 c2 & colls])
```

Returns an eagerly realized list containing `(f item)` for each item in `coll`.

Unlike clojure.core/map on the JVM, this implementation is not lazy or chunked.
With several collections `f` receives one item of each and the result stops at
the shortest collection.

### `filter`

**defn** · `public` · [lines 166–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L166-L174)

```clojure
(defn filter [pred coll])
```

Returns an eagerly realized list of items for which `pred` is truthy.

Unlike the JVM function, the result is not lazy or chunked.

### `remove`

**defn** · `public` · [lines 176–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L176-L181)

```clojure
(defn remove [pred coll])
```

Eagerly returns the items in `coll` for which `pred` is falsey.

The result is a realized list because this delegates to the compiled `filter`.

### `reverse`

**defn** · `public` · [lines 183–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L183-L186)

```clojure
(defn reverse [coll])
```

Eagerly returns a list containing the items of `coll` in reverse order.

### `take`

**defn** · `public` · [lines 188–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L188-L195)

```clojure
(defn take [n coll])
```

Eagerly returns a list of at most the first `n` items of `coll`.

Non-positive `n` returns an empty list; this implementation is not lazy.

**Calls** (1): [`empty`](clojure-native-cli-src-core_compiled_clj)  

### `repeat`

**defn** · `public` · [lines 199–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L199-L213)

```clojure
(defn repeat [x])
(defn repeat [n x])
```

`(repeat x)` returns the infinite seq of `x` (#415), a `clojure.lang.Repeat`
that `first`, `rest`, `next`, `seq`, `take`, `interleave`, `map` and `zipmap`
consume item by item; `count`, `str` and printing throw `{:kind
:infinite-sequence}` where the JVM never returns. `(repeat n x)` eagerly
returns a list of `n` copies of `x`; non-positive `n` returns an empty list.
There are no general lazy seqs natively.

**Used by** (3): `pad-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L717)), `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2597)), `__cljn-host-ByteBuffer-allocate-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3013))  
**Calls** (5): [`interleave`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`zipmap`](clojure-native-cli-src-core_compiled_clj)  

### `drop`

**defn** · `public` · [lines 215–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L215-L223)

```clojure
(defn drop [n coll])
```

Traverses at most `n` items and returns the remaining collection.

Non-positive `n` returns `coll` unchanged. Traversal is eager even though the
returned tail may share structure with the input.

### `range`

**defn** · `public` · [lines 225–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L225-L243)

```clojure
(defn range [n])
(defn range [start end])
(defn range [start end step])
```

Eagerly returns a list of numbers from `start` (inclusive, default 0) to `end`
(exclusive) by `step` (default 1; negative steps count down).

The infinite zero-argument form is not available, and a zero `step` (an
infinite sequence on the JVM) throws an `ex-info` with `:kind :invalid-input`.

**Used by** (13): `-main` in [demo.clj](examples-demo_clj) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/demo.clj#L15)), `subvec` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L267)), `host-out-of-bounds` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L889)), `__cljn-host-charAt-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L911](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L911)), `host-substring` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L921](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L921)), `__cljn-host-regionMatches-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1010](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1010)), `byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1213)), `__cljn-host-Integer-parseInt-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1459)), `__cljn-host-Integer-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1465)), `__cljn-host-Integer-valueOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1472)), `__cljn-host-Long-parseLong-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1493)), `utf8-bad-second-of-4?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1682)) and 1 more  
**Calls** (3): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `into`

**defn** · `public` · [lines 247–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L247-L253)

```clojure
(defn into [to from])
```

Eagerly conjoins every item from `from` into collection `to`.

Uses transient mutation internally when supported, but returns a persistent
value and preserves the observable collection semantics.

**Used by** (20): `request-map` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/service.clj#L32)), `owners` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L23)), `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L102)), `interleave` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L368)), `utf8-decode-replacing` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1723)), `remaining-bytes!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2533)), `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2599)), `__cljn-host-new-StringTokenizer-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2813](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2813)), `__cljn-host-unread-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2903)), `__cljn-host-new-InputStreamReader-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2934)), `concat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3187)), `vec` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3390)) and 8 more  

### `mapv`

**defn** · `public` · [lines 255–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L255-L261)

```clojure
(defn mapv [f coll])
(defn mapv [f c1 c2 & colls])
```

Eagerly applies `f` to every item in `coll`, or to one item of each of several
collections up to the shortest, and returns a persistent vector.

**Calls** (1): [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `subvec`

**defn** · `public` · [lines 263–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L263-L278)

```clojure
(defn subvec [v start])
(defn subvec [v start end])
```

Returns the items of vector `v` from `start` (inclusive) to `end` (exclusive,
default `(count v)`) as a new vector.

Eager: the range is copied, where the JVM shares structure with `v`. Throws an
`ex-info` with `:kind :index-out-of-bounds` unless 0 <= start <= end <= count,
where the JVM throws IndexOutOfBoundsException.

**Used by** (5): `pop-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2033)), `pop-queue` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2041](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2041)), `channel-write!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3042](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3042)), `regex-groups` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3583)), `drop-trailing-empty` in [string.clj](stdlib-clojure-string_clj) ([L153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L153))  
**Calls** (2): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `indexed-pairs`

**defn-** · `private` · [lines 280–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L280-L286)

```clojure
(defn- indexed-pairs [coll])
```

Returns a vector of `[index item]` pairs for the items of `coll`, from 0.

**Used by** (1): `map-indexed` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L294))  

### `map-indexed`

**defn** · `public` · [lines 288–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L288-L294)

```clojure
(defn map-indexed [f coll])
```

Returns a seq of `(f index item)` for the items of `coll`, with indices from 0.

Eager, like the native `map` (the JVM's is lazy); nil or an empty collection
yields an empty seq. Only the two-argument arity is provided (no transducer).

**Calls** (3): [`empty`](clojure-native-cli-src-core_compiled_clj), [`indexed-pairs`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `next`

**defn** · `public` · [lines 296–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L296-L301)

```clojure
(defn next [coll])
```

Returns the items of `coll` after the first as a seq, or nil when none remain.

Unlike `rest`, it never returns an empty seq. Eager like the native seqs.

**Used by** (18): `repeat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L201)), `butlast` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L329)), `drop-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L339](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L339)), `take-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L349)), `interleave` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L368](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L368)), `or-calls` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L394](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L394)), `format` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L732)), `__cljn-host-replaceAll-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1072)), `url-encode-step!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1584)), `read-byte!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2516)), `tokenizer-start` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2827](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2827)), `__cljn-host-nextToken-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2842)) and 6 more  
**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `seq-of`

**defn-** · `private` · [lines 303–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L303-L306)

```clojure
(defn- seq-of [coll])
```

Returns the items of `coll` as a seq; an empty or nil `coll` gives `()`.

**Used by** (6): `keep` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L313)), `drop-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L340)), `take-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L350)), `interleave` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L362)), `distinct` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L379)), `partition-by` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3509))  
**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `keep`

**defn** · `public` · [lines 308–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L308-L317)

```clojure
(defn keep [f coll])
```

Returns a seq of the non-nil results of `(f item)` for the items of `coll`.

Eager (the JVM's is lazy); `false` results are kept. No transducer arity.

**Used by** (1): `group-by` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3353))  
**Calls** (2): [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj)  

### `drop-last`

**defn** · `public` · [lines 319–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L319-L322)

```clojure
(defn drop-last [coll])
(defn drop-last [n coll])
```

Returns a seq of the items of `coll` without the last `n` (default 1). Eager.

**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `butlast`

**defn** · `public` · [lines 324–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L324-L331)

```clojure
(defn butlast [coll])
```

Returns a seq of all items of `coll` but the last, or nil when `coll` has at most
one item. Eager, as on the JVM.

**Calls** (2): [`next`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `drop-while`

**defn** · `public` · [lines 333–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L333-L340)

```clojure
(defn drop-while [pred coll])
```

Returns a seq of the items of `coll` starting at the first for which `pred` is
falsey. Eager (the JVM's is lazy); nil gives `()`.

**Used by** (2): `split-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L353)), `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L651))  
**Calls** (3): [`next`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj)  

### `take-while`

**defn** · `public` · [lines 342–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L342-L350)

```clojure
(defn take-while [pred coll])
```

Returns a seq of the leading items of `coll` for which `pred` is truthy.
Eager (the JVM's is lazy); nil or no match gives `()`. No transducer arity.

**Used by** (1): `split-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L353))  
**Calls** (3): [`next`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj)  

### `split-with`

**defn** · `public` · [lines 352–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L352-L356)

```clojure
(defn split-with [pred coll])
```

Returns `[(take-while pred coll) (drop-while pred coll)]`. Eager (the JVM's
halves are lazy); each half is a seq, `()` when empty.

**Calls** (2): [`drop-while`](clojure-native-cli-src-core_compiled_clj), [`take-while`](clojure-native-cli-src-core_compiled_clj)  

### `interleave`

**defn** · `public` · [lines 358–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L358-L369)

```clojure
(defn interleave [])
(defn interleave [c1])
(defn interleave [c1 c2 & colls])
```

Returns a seq of the first item of each collection, then the second, and so
on, stopping at the shortest; `()` with no collections. Eager (the JVM's is
lazy).

**Used by** (1): `repeat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L201))  
**Calls** (5): [`into`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `distinct`

**defn** · `public` · [lines 371–379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L371-L379)

```clojure
(defn distinct [coll])
```

Returns a seq of the items of `coll` without duplicates, keeping first
occurrences in order. Eager (the JVM's is lazy); no transducer arity.

**Used by** (1): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L87))  
**Calls** (2): [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj)  

### `constantly`

**defn** · `public` · [lines 381–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L381-L384)

```clojure
(defn constantly [x])
```

Returns a function that accepts any arguments and always returns `x`.

### `or-calls`

**defn-** · `private` · [lines 386–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L386-L395)

```clojure
(defn- or-calls [f items])
```

`(or (f a) (f b) ...)` over `items`: the first truthy value, else the last
value (nil without items). Short-circuits.

**Used by** (1): `some-fn` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L413](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L413))  
**Calls** (2): [`next`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `some-fn`

**defn** · `public` · [lines 397–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L397-L418)

```clojure
(defn some-fn [p & ps])
```

Returns a function that returns the first truthy value of a predicate of
`p`/`ps` applied to its arguments. Short-circuits. As on the JVM, the first
three arguments are tried predicate by predicate; with at most three
predicates the last falsey value is returned when nothing matches (nil with no
arguments or more than three), and further arguments are tried argument by
argument; with more predicates the result is then nil and further arguments
are tried predicate by predicate.

**Calls** (1): [`or-calls`](clojure-native-cli-src-core_compiled_clj)  

### `every-pred`

**defn** · `public` · [lines 420–426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L420-L426)

```clojure
(defn every-pred [p & ps])
```

Returns a predicate that is true when every one of the given predicates is
truthy for every argument, and true with no arguments. Short-circuits; the
result is a boolean.

### `number?`

**defn** · `public` · [lines 428–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L428-L433)

```clojure
(defn number? [x])
```

Returns true when `x` is a number: natively an integer (a Long or a Byte,
#461) or a double, as there are no ratios, bignums or other boxed numeric
classes.

**Used by** (1): `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2589))  

### `true?`

**defn** · `public` · [lines 435–438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L435-L438)

```clojure
(defn true? [x])
```

Returns true when `x` is the value true.

### `false?`

**defn** · `public` · [lines 440–443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L440-L443)

```clojure
(defn false? [x])
```

Returns true when `x` is the value false.

### `every?`

**defn** · `public` · [lines 445–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L445-L453)

```clojure
(defn every? [pred coll])
```

Returns true when `pred` is truthy for every item in `coll`.

Evaluation stops at the first falsey result.

### `some`

**defn** · `public` · [lines 455–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L455-L463)

```clojure
(defn some [pred coll])
```

Returns the first truthy value produced by `pred`, or nil.

Evaluation stops at the first truthy result.

### `some?`

**defn** · `public` · [lines 465–468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L465-L468)

```clojure
(defn some? [x])
```

Returns true when `x` is not nil; `false` is a value, so `(some? false)` is true.

**Used by** (11): `interleave` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L367)), `format-flag?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L671)), `__cljn-host-contains-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L946)), `slf4j-log!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2214)), `piped-source!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2493)), `__cljn-host-connect-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2555)), `qualified-ident?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3103)), `qualified-symbol?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3113)), `qualified-keyword?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3118)), `merge-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3298)), `__go` in [async.clj](stdlib-clojure-core-async_clj) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L289))  

### `atom`

**defn** · `public` · [lines 487–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L487-L490)

```clojure
(defn atom [x])
```

Returns an atom holding `x`. No validators, metadata or watches natively.

**Used by** (10): `deref` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L528)), `reset!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L547)), `swap!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L557)), `compare-and-set!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L570)), `memoize` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L582](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L582)), `embedded-resources` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1869)), `var-table` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2065)), `slf4j-loggers` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2168)), `regex-literals` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3548)), `dispatch-queue` in [async.clj](stdlib-clojure-core-async_clj) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L36))  

### `volatile!`

**defn** · `public` · [lines 492–495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L492-L495)

```clojure
(defn volatile! [x])
```

Returns a volatile holding `x`.

**Used by** (2): `<!!` in [async.clj](stdlib-clojure-core-async_clj) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L238)), `>!!` in [async.clj](stdlib-clojure-core-async_clj) ([L251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L251))  

### `volatile?`

**defn** · `public` · [lines 497–500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L497-L500)

```clojure
(defn volatile? [x])
```

Returns true when `x` is a volatile.

### `__cljn-delay`

**defn** · `public` · [lines 502–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L502-L506)

```clojure
(defn __cljn-delay [thunk])
```

Internal: returns a pending delay that will call `thunk` once; `delay` expands
to it.

### `delay?`

**defn** · `public` · [lines 508–512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L508-L512)

```clojure
(defn delay? [x])
```

Returns true when `x` is a delay, realized or not.

**Used by** (1): `force` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L544))  

### `realized?`

**defn** · `public` · [lines 516–520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L516-L520)

```clojure
(defn realized? [x])
```

Returns true when delay `x` has been forced, or when `x` is a future (#432),
whose body has always run.

**Calls** (1): [`future-object?`](clojure-native-cli-src-core_compiled_clj)  

### `var?`

**defn** · `public` · [lines 522–525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L522-L525)

```clojure
(defn var? [x])
```

Returns true when `x` is a Var object, as `(var x)` and `#'x` return (#366).

**Used by** (2): `deref` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L536](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L536)), `var-setter` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2091](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2091))  

### `deref`

**defn** · `public` · [lines 527–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L527-L539)

```clojure
(defn deref [r])
```

Returns the value of atom, volatile or delay `r`, forcing a pending delay once,
the current value of Var `r`, including a `binding` of a dynamic Var, or the
value of future `r` (#432), which throws ExecutionException over what its body
threw.

Other values are fatal; there is no blocking deref with a timeout.

**Used by** (11): `force` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L544)), `swap!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L559)), `vswap!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L567)), `compare-and-set!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L575)), `memoize` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L584)), `future-value` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1329)), `__cljn-var` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2073)), `with-bindings*` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2118)), `__cljn-host-LoggerFactory-getLogger-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2184)), `slf4j-enabled?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2194)), `__cljn-regex-literal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3571))  
**Calls** (4): [`atom`](clojure-native-cli-src-core_compiled_clj), [`future-object?`](clojure-native-cli-src-core_compiled_clj), [`future-value`](clojure-native-cli-src-core_compiled_clj), [`var?`](clojure-native-cli-src-core_compiled_clj)  

### `force`

**defn** · `public` · [lines 541–544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L541-L544)

```clojure
(defn force [x])
```

Returns the value of delay `x`, forcing it once, or `x` when it is not a delay.

**Calls** (2): [`delay?`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj)  

### `reset!`

**defn** · `public` · [lines 546–549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L546-L549)

```clojure
(defn reset! [a v])
```

Sets atom `a` to `v` and returns `v`.

**Used by** (4): `swap!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L559)), `compare-and-set!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L576](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L576)), `__cljn-resources-init!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1876)), `run-next!` in [async.clj](stdlib-clojure-core-async_clj) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L59))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `vreset!`

**defn** · `public` · [lines 551–554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L551-L554)

```clojure
(defn vreset! [v x])
```

Sets volatile `v` to `x` and returns `x`.

**Used by** (3): `vswap!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L567)), `<!!` in [async.clj](stdlib-clojure-core-async_clj) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L241)), `>!!` in [async.clj](stdlib-clojure-core-async_clj) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L254))  

### `swap!`

**defn** · `public` · [lines 556–562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L556-L562)

```clojure
(defn swap! [a f])
(defn swap! [a f x])
(defn swap! [a f x y])
(defn swap! [a f x y & more])
```

Sets atom `a` to `(apply f @a args)` and returns the new value. Single-threaded:
`f` runs exactly once.

**Used by** (5): `memoize` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L587)), `__cljn-var` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2075](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2075)), `__cljn-host-LoggerFactory-getLogger-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2186)), `__cljn-regex-literal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3573](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3573)), `dispatch!` in [async.clj](stdlib-clojure-core-async_clj) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L41))  
**Calls** (3): [`atom`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`reset!`](clojure-native-cli-src-core_compiled_clj)  

### `vswap!`

**defn** · `public` · [lines 564–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L564-L567)

```clojure
(defn vswap! [v f & args])
```

Sets volatile `v` to `(apply f @v args)` and returns the new value.

**Calls** (2): [`deref`](clojure-native-cli-src-core_compiled_clj), [`vreset!`](clojure-native-cli-src-core_compiled_clj)  

### `compare-and-set!`

**defn** · `public` · [lines 569–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L569-L577)

```clojure
(defn compare-and-set! [a old replacement])
```

Sets atom `a` to `replacement` when its value equals `old` and returns whether
it did.

Compares with `=`, where the JVM compares identity.

**Calls** (3): [`atom`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`reset!`](clojure-native-cli-src-core_compiled_clj)  

### `memoize`

**defn** · `public` · [lines 579–588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L579-L588)

```clojure
(defn memoize [f])
```

Returns a function that caches the results of `f` by argument list, eagerly.

**Calls** (3): [`atom`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`swap!`](clojure-native-cli-src-core_compiled_clj)  

### `*print-length*`

**def** · `public` · [lines 590–593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L590-L593)

```clojure
(def *print-length* …)
```

Maximum number of collection items the printer shows; nil (unlimited). The
native printer does not consult it; it exists so code can bind it (#293).

### `*print-level*`

**def** · `public` · [lines 595–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L595-L598)

```clojure
(def *print-level* …)
```

Maximum nesting depth the printer shows; nil (unlimited). The native printer
does not consult it; it exists so code can bind it (#293).

### `group-digits`

**defn-** · `private` · [lines 600–608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L600-L608)

```clojure
(defn- group-digits [digits])
```

Returns decimal text `digits` with commas between groups of three digits.

**Used by** (1): `format-arg` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L661](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L661))  
**Calls** (1): [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-byte?`

**defn** · `public` · [lines 610–614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L610-L614)

```clojure
(defn __cljn-byte? [x])
```

Whether `x` is a native java.lang.Byte (#461), the immediate value that `byte`
and `unchecked-byte` return; its class code 1019 matches cljn_type_key.

**Used by** (3): `__cljn-long?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L619)), `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L650)), `aset` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2627))  
**Calls** (1): [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-long?`

**defn** · `public` · [lines 616–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L616-L619)

```clojure
(defn __cljn-long? [x])
```

Whether `x` is a java.lang.Long: an integer that is not a Byte (#461).

**Calls** (1): [`__cljn-byte?`](clojure-native-cli-src-core_compiled_clj)  

### `format-integer`

**defn-** · `private` · [lines 621–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L621-L628)

```clojure
(defn- format-integer [directive arg])
```

Returns `arg` when it is an integer; otherwise throws `:invalid-input` naming
directive `directive`.

**Used by** (2): `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L649)), `format-arg` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L660))  
**Calls** (2): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`format`](clojure-native-cli-src-core_compiled_clj)  

### `radix-digit-values`

**defn-** · `private` · [lines 630–642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L630-L642)

```clojure
(defn- radix-digit-values [v total-bits digit-bits])
```

The digits, most significant first, of the `total-bits` two's complement of
integer `v` in base 2^`digit-bits`, as the JVM formats a negative Byte (8 bits)
or Long (64 bits) in hex or octal; the top digit keeps only the bits left.
Uses floored `mod` and exact `quot`, so negative values shift arithmetically.

**Used by** (1): `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L650))  
**Calls** (1): [`min`](clojure-native-cli-src-core_compiled_clj)  

### `radix-text`

**defn-** · `private` · [lines 644–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L644-L652)

```clojure
(defn- radix-text [directive arg digit-bits])
```

Text of integer `arg` in base 2^`digit-bits` (4 hex, 3 octal), lowercase and
without leading zeros: a Byte in 8-bit and any other integer in 64-bit two's
complement, as `java.util.Formatter` renders Byte and Long values (#461).

**Used by** (1): `format-arg` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L662](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L662))  
**Calls** (7): [`__cljn-byte?`](clojure-native-cli-src-core_compiled_clj), [`drop-while`](clojure-native-cli-src-core_compiled_clj), [`format-integer`](clojure-native-cli-src-core_compiled_clj), [`radix-digit-values`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `format-arg`

**defn-** · `private` · [lines 654–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L654-L666)

```clojure
(defn- format-arg [conversion grouped? arg])
```

Returns the unpadded text of `arg` for conversion `conversion` (`s`, `d`, `x`,
`X` or `o`), with `d` comma-grouped when `grouped?`.

**Used by** (1): `format-directive` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L729))  
**Calls** (5): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`format`](clojure-native-cli-src-core_compiled_clj), [`format-integer`](clojure-native-cli-src-core_compiled_clj), [`group-digits`](clojure-native-cli-src-core_compiled_clj), [`radix-text`](clojure-native-cli-src-core_compiled_clj)  

### `format-flag?`

**defn-** · `private` · [lines 668–671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L668-L671)

```clojure
(defn- format-flag? [flags flag])
```

Whether flag character `flag` occurs in the flags text `flags`.

**Used by** (4): `scan-chars` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L677)), `check-flags` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L707)), `pad-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L720](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L720)), `format-directive` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L729))  
**Calls** (1): [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `scan-chars`

**defn-** · `private` · [lines 673–679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L673-L679)

```clojure
(defn- scan-chars [s i allowed])
```

The index of the first character of `s` at or after `i` outside the string
`allowed`.

**Used by** (1): `directive-at` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L691))  
**Calls** (2): [`format-flag?`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `decimal-value`

**defn-** · `private` · [lines 681–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L681-L684)

```clojure
(defn- decimal-value [digits])
```

The value of the decimal digit text `digits`.

**Used by** (1): `directive-at` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L696))  

### `directive-at`

**defn-** · `private` · [lines 686–698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L686-L698)

```clojure
(defn- directive-at [fmt i])
```

Returns `[flags width conversion length]` of the format directive at index `i`
(a `%`) of `fmt`: the flags text over `-`, `0` and `,`, the width or nil, the
one-character conversion and the directive's length.

**Used by** (1): `format` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L747](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L747))  
**Calls** (5): [`decimal-value`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`format`](clojure-native-cli-src-core_compiled_clj), [`scan-chars`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `check-flags`

**defn-** · `private` · [lines 700–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L700-L709)

```clojure
(defn- check-flags [flags width conversion])
```

Throws `:invalid-input` when `flags` do not apply to `conversion`, as
`java.util.Formatter` rejects them: `-` and `0` need a width, `0` a numeric
conversion and `,` the `d` conversion.

**Used by** (1): `format-directive` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L728](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L728))  
**Calls** (4): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`format`](clojure-native-cli-src-core_compiled_clj), [`format-flag?`](clojure-native-cli-src-core_compiled_clj), [`not=`](clojure-native-cli-src-core_compiled_clj)  

### `pad-text`

**defn-** · `private` · [lines 711–723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L711-L723)

```clojure
(defn- pad-text [text flags width])
```

Pads `text` to `width` (nil for none): left-justified with spaces for flag `-`,
with zeros after any sign for flag `0`, and right-justified with spaces
otherwise.

**Used by** (1): `format-directive` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L729))  
**Calls** (3): [`format-flag?`](clojure-native-cli-src-core_compiled_clj), [`repeat`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `format-directive`

**defn-** · `private` · [lines 725–729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L725-L729)

```clojure
(defn- format-directive [[flags width conversion] arg])
```

The text of directive `[flags width conversion]` applied to `arg`.

**Used by** (1): `format` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L753](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L753))  
**Calls** (4): [`check-flags`](clojure-native-cli-src-core_compiled_clj), [`format-arg`](clojure-native-cli-src-core_compiled_clj), [`format-flag?`](clojure-native-cli-src-core_compiled_clj), [`pad-text`](clojure-native-cli-src-core_compiled_clj)  

### `format`

**defn** · `public` · [lines 731–754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L731-L754)

```clojure
(defn format [fmt & args])
```

Returns `fmt` with each directive replaced by the next argument. Directives are
`%[flags][width]conversion` with conversions `s` (nil as `null`), `d`, `x`,
`X`, `o`, `%` and `n`, and flags `-` (left-justify), `0` (zero-pad) and `,`
(grouping, `d` only). `x`/`X`/`o` render a negative Byte in 8-bit and any
other negative integer in 64-bit two's complement, as the JVM formats Byte and
Long values (#461).

Eager. Other conversions, precision, argument indexes and flags that do not
apply throw `ex-info` with `:kind :invalid-input`; grouping always uses commas,
where the JVM follows the default locale.

**Used by** (7): `sha256` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L31)), `format-integer` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L627)), `format-arg` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L665)), `directive-at` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L687)), `check-flags` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L705)), `slf4j-log!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2210)), `base64-illegal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2731))  
**Calls** (5): [`directive-at`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`format-directive`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `empty`

**defn** · `public` · [lines 756–766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L756-L766)

```clojure
(defn empty [coll])
```

Returns an empty collection of the same kind as `coll` (sorted collections stay
sorted), or nil for nil and non-collections.

**Used by** (33): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L89)), `take` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L191)), `map-indexed` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L292)), `next` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L299)), `region-in-bounds?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1003](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1003)), `__cljn-host-replace-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1056](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1056)), `__cljn-host-new-StringBuilder-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1133)), `__cljn-host-new-StringBuilder-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1139)), `__cljn-host-getStackTrace-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1271)), `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1285)), `empty-queue` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1999)), `__cljn-host-PersistentQueue-EMPTY` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2003](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2003)) and 21 more  

### `list?`

**defn** · `public` · [lines 768–772](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L768-L772)

```clojure
(defn list? [x])
```

Returns true when `x` is a list. Native lists and seqs share one representation,
so a realized seq also counts, unlike the JVM's lazy seqs.

**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `meta`

**defn** · `public` · [lines 774–777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L774-L777)

```clojure
(defn meta [_x])
```

Returns nil: native values carry no metadata.

**Used by** (1): `(top level)` in [reader-resolution-export.clj](scripts-reader-resolution-export_clj) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/reader-resolution-export.clj#L6))  

### `with-meta`

**defn** · `public` · [lines 779–782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L779-L782)

```clojure
(defn with-meta [x _m])
```

Returns `x` unchanged: native values carry no metadata.

### `record?`

**defn** · `public` · [lines 784–787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L784-L787)

```clojure
(defn record? [x])
```

Returns true when `x` is a record instance created by `defrecord`.

**Used by** (3): `__cljn-instance-map?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L868](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L868)), `__cljn-record-field` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2426)), `walk` in [walk.clj](stdlib-clojure-walk_clj) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/walk.clj#L36))  

### `builtin-type`

**defn-** · `private` · [lines 789–813](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L789-L813)

```clojure
(defn- builtin-type [k])
```

Returns the JVM class name symbol for the built-in class code `k` of
`__cljn-class-code`, or `java.lang.Object` for a type without one. Codes 1014
to 1018 match CLASS_CODE_* in runtime/105_class_hierarchy.c (#417, #413), and
1019 is the Byte key of cljn_type_key (#461).

**Used by** (1): `type` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L835))  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`key`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `type`

**defn** · `public` · [lines 815–835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L815-L835)

```clojure
(defn type [x])
```

Returns the type of `x`: for a record, the value its record name evaluates to, so
`(= (type r) Name)` holds; nil for nil; otherwise a symbol naming the JVM class.

Maps and sets name their concrete JVM classes (#417): `PersistentArrayMap` up
to 8 entries and `PersistentHashMap` above, as the native representation
promotes at the same size, `PersistentTreeMap`, `PersistentHashSet` and
`PersistentTreeSet`. Native values carry no metadata, so `:type` metadata is
never consulted, and types are not classes: a record's type prints as `:Name`
rather than `ns.Name`, lists and seqs report `clojure.lang.ISeq`, functions
`clojure.lang.IFn` and subvectors and map entries
`clojure.lang.PersistentVector`. Instances of registered host classes such as
the Throwable family return their class name symbol (#325).

**Used by** (9): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L113)), `builtin-type` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L791](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L791)), `class` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L841)), `instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L854](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L854)), `host-unsupported` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L880](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L880)), `print-method` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2404](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2404)), `not=` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3140)), `ex-info` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3209)), `key` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3379))  
**Calls** (2): [`builtin-type`](clojure-native-cli-src-core_compiled_clj), [`class`](clojure-native-cli-src-core_compiled_clj)  

### `class`

**defn** · `public` · [lines 837–845](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L837-L845)

```clojure
(defn class [x])
```

Returns the class of `x` as a fully qualified class name symbol, nil for nil
(#358). A class name written as a value, such as `String`, evaluates to the same
symbol, so `(= String (class "s"))` holds. Native values have no classes: the
result is the name `type` reports, so maps give `clojure.lang.PersistentArrayMap`
or another concrete map class, seqs `clojure.lang.ISeq`, functions
`clojure.lang.IFn`, and a record its name keyword rather than its JVM class.

**Used by** (25): `(top level)` in [reader-resolution-export.clj](scripts-reader-resolution-export_clj) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/reader-resolution-export.clj#L9)), `reduce-init-object?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L81)), `builtin-type` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L790](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L790)), `type` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L827](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L827)), `instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L852)), `host-unsupported` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L885)), `throwable-class?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1182)), `host-throwable` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1204)), `__cljn-host-new-throwable-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1223)), `__cljn-host-new-throwable-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1228)), `__cljn-host-new-throwable-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1238)), `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1285)) and 13 more  
**Calls** (1): [`type`](clojure-native-cli-src-core_compiled_clj)  

### `instance?`

**defn** · `public` · [lines 851–861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L851-L861)

```clojure
(defn instance? [c x])
```

Returns true when `x` is an instance of `c`, for a class only known at run time
(a local or an expression) or a class of the native value hierarchy (#417):
`c` is `(type x)` (a record's name evaluates to its type) or, for a class name
symbol, one of its JVM superclasses or interfaces, so
`(instance? java.util.Map {})` holds. Registered host classes match only
exactly or as `java.lang.Object` here. A class written literally with a predicate, as in
`(instance? String x)`, is resolved by the compiler instead.

**Used by** (3): `__cljn-instance-map?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L865](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L865)), `__cljn-closeable-instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3048](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3048)), `pattern?` in [string.clj](stdlib-clojure-string_clj) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L23))  
**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-instance-map?`

**defn** · `public` · [lines 863–868](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L863-L868)

```clojure
(defn __cljn-instance-map? [x])
```

Returns true when `x` is a `clojure.lang.IPersistentMap` on the JVM: a map or
a record. Backs `(instance? IPersistentMap x)`; `map?` is false for native
records.

**Calls** (2): [`instance?`](clojure-native-cli-src-core_compiled_clj), [`record?`](clojure-native-cli-src-core_compiled_clj)  

### `host-unsupported`

**defn-** · `private` · [lines 879–886](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L879-L886)

```clojure
(defn- host-unsupported [member x])
```

Throws the error of host member `member` called on `x`, whose type lacks it:
`ex-info` with `{:kind :unsupported-host-call :member member :type t}`, where the
JVM throws IllegalArgumentException.

**Used by** (88): `__cljn-host-length-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L907)), `__cljn-host-charAt-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L915)), `__cljn-host-substring-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L931)), `__cljn-host-substring-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L938)), `__cljn-host-contains-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L947](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L947)), `__cljn-host-indexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L968](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L968)), `__cljn-host-lastIndexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L993)), `__cljn-host-regionMatches-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1015)), `__cljn-host-startsWith-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1031](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1031)), `__cljn-host-endsWith-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1045)), `__cljn-host-replace-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1062)), `__cljn-host-replaceAll-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1078)) and 76 more  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `host-out-of-bounds`

**defn-** · `private` · [lines 888–894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L888-L894)

```clojure
(defn- host-out-of-bounds [detail length])
```

Throws the error of String index `detail` out of range for `length` units:
`ex-info` with `{:kind :index-out-of-bounds}`, where the JVM throws
StringIndexOutOfBoundsException.

**Used by** (2): `__cljn-host-charAt-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L917)), `host-substring` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L925))  
**Calls** (2): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-length-0`

**defn** · `public` · [lines 898–907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L898-L907)

```clojure
(defn __cljn-host-length-0 [s])
```

`(.length s)`: the length of string or StringBuilder `s` in UTF-16 units, or
the size in bytes of File `s` (#431). Other receivers throw
`:unsupported-host-call`.

**Calls** (3): [`file-length`](clojure-native-cli-src-core_compiled_clj), [`file-object?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-charAt-1`

**defn** · `public` · [lines 909–917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L909-L917)

```clojure
(defn __cljn-host-charAt-1 [s i])
```

`(.charAt s i)`: UTF-16 unit `i` of string `s` as a char, a surrogate half for a
character outside the BMP. An index out of range throws `:index-out-of-bounds`;
other receivers throw `:unsupported-host-call`.

**Calls** (3): [`host-out-of-bounds`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `host-substring`

**defn-** · `private` · [lines 919–925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L919-L925)

```clojure
(defn- host-substring [s begin end])
```

Returns UTF-16 units `begin` to `end` of string `s` for `.substring`, or throws
`:index-out-of-bounds` for a range the JVM rejects.

**Used by** (2): `__cljn-host-substring-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L931)), `__cljn-host-substring-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L938))  
**Calls** (3): [`host-out-of-bounds`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-substring-1`

**defn** · `public` · [lines 927–931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L927-L931)

```clojure
(defn __cljn-host-substring-1 [s begin])
```

`(.substring s begin)`: UTF-16 units `begin` to the end of string `s`. A bad
index throws `:index-out-of-bounds`; other receivers `:unsupported-host-call`.

**Calls** (2): [`host-substring`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-substring-2`

**defn** · `public` · [lines 933–938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L933-L938)

```clojure
(defn __cljn-host-substring-2 [s begin end])
```

`(.substring s begin end)`: UTF-16 units `begin` (inclusive) to `end` (exclusive)
of string `s`; a bound may split a character outside the BMP. A bad range throws
`:index-out-of-bounds`; other receivers `:unsupported-host-call`.

**Calls** (2): [`host-substring`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-contains-1`

**defn** · `public` · [lines 940–947](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L940-L947)

```clojure
(defn __cljn-host-contains-1 [s sub])
```

`(.contains s sub)`: whether string `sub` occurs in string `s`; the empty
string occurs in every string. A non-string `sub` throws
`:unsupported-host-call`, where the JVM accepts any CharSequence (#453).

**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `code-point-text`

**defn-** · `private` · [lines 949–957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L949-L957)

```clojure
(defn- code-point-text [cp])
```

The string of code point `cp`, a surrogate pair above U+FFFF, or nil outside
0..U+10FFFF.

**Used by** (1): `__cljn-host-indexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L966))  

### `__cljn-host-indexOf-2`

**defn** · `public` · [lines 959–970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L959-L970)

```clojure
(defn __cljn-host-indexOf-2 [s sub from])
```

`(.indexOf s sub from)`: the UTF-16 index of `sub` in string `s` at or after
`from` (clamped to `[0, length]`), or -1. `sub` is a string or an integer code
point, as `String.indexOf(int)` (ring.util.codec passes `(int \=)`, #453); a
code point outside Unicode is never found. Any other `sub` throws
`:unsupported-host-call`, as the JVM's reflective call does for a char.

**Used by** (1): `__cljn-host-indexOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L976))  
**Calls** (2): [`code-point-text`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-indexOf-1`

**defn** · `public` · [lines 972–976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L972-L976)

```clojure
(defn __cljn-host-indexOf-1 [s sub])
```

`(.indexOf s sub)`: the UTF-16 index of string or code point `sub` in string
`s`, or -1; see `__cljn-host-indexOf-2`.

**Calls** (1): [`__cljn-host-indexOf-2`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-lastIndexOf-2`

**defn** · `public` · [lines 978–993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L978-L993)

```clojure
(defn __cljn-host-lastIndexOf-2 [s sub from])
```

`(.lastIndexOf s sub from)`: the last UTF-16 index of string `sub` in string
`s` at or before `from` (capped at the last possible start), or -1; an empty
`sub` is found at the cap. Scans backward comparing units, O(length * length of
`sub`). A non-string `sub` throws `:unsupported-host-call`, as the JVM's
reflective call does for a char.

**Used by** (1): `__cljn-host-lastIndexOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L999))  
**Calls** (4): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`min`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-lastIndexOf-1`

**defn** · `public` · [lines 995–999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L995-L999)

```clojure
(defn __cljn-host-lastIndexOf-1 [s sub])
```

`(.lastIndexOf s sub)`: the last UTF-16 index of string `sub` in string `s`, or
-1; see `__cljn-host-lastIndexOf-2`.

**Calls** (1): [`__cljn-host-lastIndexOf-2`](clojure-native-cli-src-core_compiled_clj)  

### `region-in-bounds?`

**defn-** · `private` · [lines 1001–1005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1001-L1005)

```clojure
(defn- region-in-bounds? [s offset length])
```

Whether `length` units from `offset` fit in string `s`, a negative `length`
counting as an empty region, as String.regionMatches checks its offsets.

**Used by** (1): `__cljn-host-regionMatches-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1016))  
**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-regionMatches-4`

**defn** · `public` · [lines 1007–1020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1007-L1020)

```clojure
(defn __cljn-host-regionMatches-4 [s offset other other-offset length])
```

`(.regionMatches s offset other other-offset length)`: whether `length` UTF-16
units of string `s` from `offset` equal those of string `other` from
`other-offset`. An offset out of range is false; a non-positive `length` with
valid offsets is true. Five parameters mirror the JVM method and its receiver.
Other receivers throw `:unsupported-host-call`.

**Used by** (1): `__cljn-host-startsWith-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1030](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1030))  
**Calls** (4): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj), [`region-in-bounds?`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-startsWith-2`

**defn** · `public` · [lines 1022–1031](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1022-L1031)

```clojure
(defn __cljn-host-startsWith-2 [s prefix offset])
```

`(.startsWith s prefix offset)`: whether string `s` has string `prefix` at
UTF-16 unit `offset`; an offset out of range is false and an empty `prefix` at
a valid offset is true, as on the JVM. A non-string `s` or `prefix`, or a
non-integer `offset`, throws `:unsupported-host-call` where the JVM throws
NullPointerException or ClassCastException.

**Used by** (2): `__cljn-host-startsWith-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1035](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1035)), `__cljn-host-endsWith-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1044](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1044))  
**Calls** (2): [`__cljn-host-regionMatches-4`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-startsWith-1`

**defn** · `public` · [lines 1033–1037](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1033-L1037)

```clojure
(defn __cljn-host-startsWith-1 [s prefix])
```

`(.startsWith s prefix)`: whether string `s` begins with string `prefix`; see
`__cljn-host-startsWith-2`.

**Calls** (1): [`__cljn-host-startsWith-2`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-endsWith-1`

**defn** · `public` · [lines 1039–1045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1039-L1045)

```clojure
(defn __cljn-host-endsWith-1 [s suffix])
```

`(.endsWith s suffix)`: whether string `s` ends with string `suffix`, comparing
UTF-16 units; see `__cljn-host-startsWith-2` for the failure behavior.

**Calls** (2): [`__cljn-host-startsWith-2`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-replace-2`

**defn** · `public` · [lines 1053–1067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1053-L1067)

```clojure
(defn __cljn-host-replace-2 [s target replacement])
```

`(.replace s target replacement)`: string `s` with every non-overlapping
`target` replaced by `replacement`, both chars or both strings, left to right.
An empty target inserts `replacement` before every unit and at the end; for
non-ASCII text the native unit is a byte, where the JVM's is a UTF-16 unit.
Other argument types throw `:unsupported-host-call`, where the JVM throws
IllegalArgumentException or NullPointerException.

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`empty`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-replaceAll-2`

**defn** · `public` · [lines 1069–1078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1069-L1078)

```clojure
(defn __cljn-host-replaceAll-2 [s regex replacement])
```

`(.replaceAll s regex replacement)`: string `s` with every match of the
pattern text `regex` replaced by the Java replacement string `replacement`
(`$n` names group n, a backslash quotes the next character). Eager. An invalid
pattern throws PatternSyntaxException as `re-pattern`; non-string arguments
throw `:unsupported-host-call`.

**Calls** (4): [`__cljn-regex-replace`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`re-pattern`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-toLowerCase-0`

**defn** · `public` · [lines 1080–1084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1080-L1084)

```clojure
(defn __cljn-host-toLowerCase-0 [s])
```

`(.toLowerCase s)`: string `s` with ASCII letters in lower case. Other
receivers throw `:unsupported-host-call`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-toUpperCase-0`

**defn** · `public` · [lines 1086–1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1086-L1090)

```clojure
(defn __cljn-host-toUpperCase-0 [s])
```

`(.toUpperCase s)`: string `s` with ASCII letters in upper case. Other
receivers throw `:unsupported-host-call`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-equalsIgnoreCase-1`

**defn** · `public` · [lines 1092–1100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1092-L1100)

```clojure
(defn __cljn-host-equalsIgnoreCase-1 [s other])
```

`(.equalsIgnoreCase s other)`: whether strings `s` and `other` are equal
ignoring ASCII case; a non-string `other`, such as nil, is false, as on the JVM.
A non-string receiver throws `:unsupported-host-call`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `compiler-char-map`

**def** · `private` · [lines 1102–1109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1102-L1109)

```clojure
(def compiler-char-map …)
```

The munged name text of each character that is not valid in a JVM name, as
Clojure 1.12.5's `Compiler/CHAR_MAP`.

**Used by** (1): `__cljn-host-Compiler-CHAR_MAP` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1116))  

### `__cljn-host-Compiler-CHAR_MAP`

**defn** · `public` · [lines 1111–1116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1111-L1116)

```clojure
(defn __cljn-host-Compiler-CHAR_MAP [])
```

`Compiler/CHAR_MAP`: the map from characters to the munged name text of
Clojure 1.12.5 (#360), with the same 24 entries; its iteration order differs
from the JVM's hash map.

**Calls** (1): [`compiler-char-map`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-toString-0`

**defn** · `public` · [lines 1118–1124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1118-L1124)

```clojure
(defn __cljn-host-toString-0 [x])
```

`(.toString x)`: the text of any non-nil `x`, which is `(str x)`: a string
returns its own text and a StringBuilder a fresh string with its content. A nil
receiver throws `:unsupported-host-call`, where the JVM throws
NullPointerException.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `host-negative-size`

**defn-** · `private` · [lines 1126–1130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1126-L1130)

```clojure
(defn- host-negative-size [n])
```

Throws the error of negative StringBuilder capacity `n`: `ex-info` with
`{:kind :negative-array-size}`, where the JVM throws NegativeArraySizeException.

**Used by** (1): `__cljn-host-new-StringBuilder-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1148))  
**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-StringBuilder-0`

**defn** · `public` · [lines 1132–1136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1132-L1136)

```clojure
(defn __cljn-host-new-StringBuilder-0 [])
```

`(StringBuilder.)`: a new empty mutable builder of capacity 16. Its content is
native WTF-8 text whose lengths count UTF-16 units.

**Calls** (1): [`empty`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-StringBuilder-1`

**defn** · `public` · [lines 1138–1149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1138-L1149)

```clojure
(defn __cljn-host-new-StringBuilder-1 [x])
```

`(StringBuilder. x)`: for an integer `x`, an empty builder of capacity `x`
(negative throws `:negative-array-size`); for a string or builder, one holding its
text with capacity 16 plus its length. Capacity is bookkeeping only and allocates
nothing up front. Other arguments throw `:unsupported-host-call`.

**Calls** (4): [`empty`](clojure-native-cli-src-core_compiled_clj), [`host-negative-size`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-append-1`

**defn** · `public` · [lines 1151–1160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1151-L1160)

```clojure
(defn __cljn-host-append-1 [sb x])
```

`(.append sb x)`: appends the text of `x` to StringBuilder `sb` and returns
`sb`, mutated in place. The text is `(str x)`, except nil appends "null" as
on the JVM; a high surrogate ending the content joins a low surrogate starting
the text. Grows capacity to max(needed, 2 * old + 2). Amortized O(text). Other
receivers throw `:unsupported-host-call`.

**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`max`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-capacity-0`

**defn** · `public` · [lines 1164–1172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1164-L1172)

```clojure
(defn __cljn-host-capacity-0 [x])
```

`(.capacity x)`: the logical capacity of StringBuilder `x` under the JVM
growth rule, or the size of java.nio.ByteBuffer `x` (#422). Other receivers
throw `:unsupported-host-call`.

**Calls** (2): [`byte-buffer?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `throwable-class?`

**defn-** · `private` · [lines 1181–1195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1181-L1195)

```clojure
(defn- throwable-class? [c])
```

Whether class name symbol `c` names a registered Throwable class. Keep in sync
with the Throwable family of clojure-analyzer/src/host_classes.rs and its
java_io, java_nio and java_util modules.

**Used by** (1): `throwable?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1201))  
**Calls** (1): [`class`](clojure-native-cli-src-core_compiled_clj)  

### `throwable?`

**defn-** · `private` · [lines 1197–1201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1197-L1201)

```clojure
(defn- throwable? [x])
```

Whether `x` is a native Throwable instance; values thrown directly (data maps,
keywords) are not.

**Used by** (7): `__cljn-host-new-throwable-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1234)), `throwable-slot` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1256)), `__cljn-host-getStackTrace-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1274)), `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1290)), `slf4j-log!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2214)), `ex-message` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3234)), `ex-cause` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3239))  
**Calls** (1): [`throwable-class?`](clojure-native-cli-src-core_compiled_clj)  

### `host-throwable`

**defn-** · `private` · [lines 1203–1207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1203-L1207)

```clojure
(defn- host-throwable [cls message cause data])
```

Returns a new instance of Throwable class symbol `cls` with `message`, `cause`
and `data` (non-nil only for ExceptionInfo).

**Used by** (23): `byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1219)), `__cljn-host-new-throwable-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1225)), `__cljn-host-new-throwable-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1233)), `__cljn-host-new-throwable-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1240)), `future-value` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1334)), `arithmetic-error` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1395)), `number-format-error` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1410)), `__cljn-host-Charset-forName-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1546)), `url-decoder-error` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1616)), `__cljn-host-loadClass-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1860](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1860)), `illegal-state` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2016)), `pipe-error` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2481)) and 11 more  
**Calls** (1): [`class`](clojure-native-cli-src-core_compiled_clj)  

### `byte`

**defn** · `public` · [lines 1209–1220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1209-L1220)

```clojure
(defn byte [x])
```

Coerces number `x` to a java.lang.Byte (#461): an immediate native value that
arithmetic widens to a Long and that `=` and hashed collections treat as the
Long of the same value. A double truncates toward zero. Values outside
-128..127 throw IllegalArgumentException `Value out of range for byte: x`, as
on the JVM; `unchecked-byte` truncates instead. A non-number is a fatal
numeric error, where the JVM throws ClassCastException.

**Used by** (61): `__cljn-byte?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L611)), `__cljn-host-replace-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1057](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1057)), `url-append-escaped!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1574)), `url-escape-byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1630)), `utf8-continuation?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1655)), `utf8-step-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1660)), `utf8-step-3` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1669)), `utf8-bad-second-of-4?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1682)), `utf8-step-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1690](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1690)), `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1704](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1704)), `utf8-decode-replacing` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1717)), `output-stream-write!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2437](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2437)) and 49 more  
**Calls** (2): [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-throwable-0`

**defn** · `public` · [lines 1222–1225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1222-L1225)

```clojure
(defn __cljn-host-new-throwable-0 [cls])
```

`(Class.)` for Throwable class symbol `cls`: no message and no cause.

**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-throwable-1`

**defn** · `public` · [lines 1227–1235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1227-L1235)

```clojure
(defn __cljn-host-new-throwable-1 [cls x])
```

`(Class. x)` for Throwable class symbol `cls`: a string or nil `x` is the
message; a throwable `x` is the cause and its `toString` the message, as on the
JVM. Other arguments throw `:unsupported-host-call`.

**Calls** (4): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-throwable-2`

**defn** · `public` · [lines 1237–1240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1237-L1240)

```clojure
(defn __cljn-host-new-throwable-2 [cls message cause])
```

`(Class. message cause)` for Throwable class symbol `cls`.

**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-ExceptionInfo-2`

**defn** · `public` · [lines 1242–1245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1242-L1245)

```clojure
(defn __cljn-host-new-ExceptionInfo-2 [message data])
```

`(clojure.lang.ExceptionInfo. message data)`: the same value as `ex-info`.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-ExceptionInfo-3`

**defn** · `public` · [lines 1247–1250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1247-L1250)

```clojure
(defn __cljn-host-new-ExceptionInfo-3 [message data cause])
```

`(clojure.lang.ExceptionInfo. message data cause)`: the same value as `ex-info`.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `throwable-slot`

**defn-** · `private` · [lines 1252–1256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1252-L1256)

```clojure
(defn- throwable-slot [t i member])
```

Slot `i` of throwable `t` for host member `member`; other receivers throw
`:unsupported-host-call`.

**Used by** (2): `__cljn-host-getMessage-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1261)), `__cljn-host-getCause-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1266))  
**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getMessage-0`

**defn** · `public` · [lines 1258–1261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1258-L1261)

```clojure
(defn __cljn-host-getMessage-0 [t])
```

`(.getMessage t)`: the message of throwable `t`, or nil.

**Used by** (1): `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1291))  
**Calls** (1): [`throwable-slot`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getCause-0`

**defn** · `public` · [lines 1263–1266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1263-L1266)

```clojure
(defn __cljn-host-getCause-0 [t])
```

`(.getCause t)`: the cause of throwable `t`, or nil.

**Used by** (1): `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1292))  
**Calls** (1): [`throwable-slot`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getStackTrace-0`

**defn** · `public` · [lines 1270–1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1270-L1274)

```clojure
(defn __cljn-host-getStackTrace-0 [t])
```

`(.getStackTrace t)` of a Throwable or Thread `t`: an empty vector, since native
frames are not reported; the JVM returns an array of StackTraceElement.

**Calls** (4): [`empty`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`thread?`](clojure-native-cli-src-core_compiled_clj), [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getData-0`

**defn** · `public` · [lines 1276–1281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1276-L1281)

```clojure
(defn __cljn-host-getData-0 [e])
```

`(.getData e)`: the data map of ExceptionInfo `e`.

**Used by** (1): `bean` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1296))  
**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `bean`

**defn** · `public` · [lines 1283–1298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1283-L1298)

```clojure
(defn bean [x])
```

Returns the JavaBean properties of Throwable `x` as a map (#365): `:cause`,
`:class`, `:localizedMessage`, `:message`, `:stackTrace` (empty: native frames
are not reported), `:suppressed` (empty) and, for ExceptionInfo, `:data`. The JVM
returns a live proxy map over any object; natively the map is eager and other
values throw `:unsupported-host-call`.

**Calls** (7): [`__cljn-host-getCause-0`](clojure-native-cli-src-core_compiled_clj), [`__cljn-host-getData-0`](clojure-native-cli-src-core_compiled_clj), [`__cljn-host-getMessage-0`](clojure-native-cli-src-core_compiled_clj), [`class`](clojure-native-cli-src-core_compiled_clj), [`empty`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `future-object?`

**defn-** · `private` · [lines 1305–1308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1305-L1308)

```clojure
(defn- future-object? [x])
```

Whether `x` is a future from `future-call`.

**Used by** (5): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L514)), `realized?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L520)), `deref` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L537)), `future?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1340)), `future-done?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1346))  
**Calls** (1): [`future-call`](clojure-native-cli-src-core_compiled_clj)  

### `future-outcome`

**defn-** · `private` · [lines 1310–1313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1310-L1313)

```clojure
(defn- future-outcome [f])
```

`[true v]` when calling `f` returns `v`, `[false e]` when it throws `e`.

**Used by** (1): `future-call` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1324))  

### `future-call`

**defn** · `public` · [lines 1315–1325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1315-L1325)

```clojure
(defn future-call [f])
```

Calls the no-argument function `f` and returns a future holding its value or
what it threw; `future` expands to `(future-call (fn [] body...))`. Eager: the
body has run when this returns, on the calling thread, where the JVM runs it on
the agent pool; a body that blocks or never ends blocks the caller. A
non-function `f` throws `:unsupported-host-call`, where the JVM fails on deref.
There is no `future-cancel`.

**Used by** (2): `future-object?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1306)), `future?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1338))  
**Calls** (2): [`future-outcome`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `future-value`

**defn-** · `private` · [lines 1327–1335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1327-L1335)

```clojure
(defn- future-value [fut])
```

The value of future `fut`, or a java.util.concurrent.ExecutionException over
what its body threw, as `deref` of a failed JVM future throws.

**Used by** (2): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L514)), `deref` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L537))  
**Calls** (2): [`deref`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `future?`

**defn** · `public` · [lines 1337–1340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1337-L1340)

```clojure
(defn future? [x])
```

Returns true when `x` is a future from `future` or `future-call`.

**Calls** (2): [`future-call`](clojure-native-cli-src-core_compiled_clj), [`future-object?`](clojure-native-cli-src-core_compiled_clj)  

### `future-done?`

**defn** · `public` · [lines 1342–1346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1342-L1346)

```clojure
(defn future-done? [fut])
```

Returns true for future `fut`, whose body has always run (#432). Other values
throw `:unsupported-host-call`, where the JVM throws ClassCastException.

**Calls** (2): [`future-object?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `shutdown-agents`

**defn** · `public` · [lines 1348–1352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1348-L1352)

```clojure
(defn shutdown-agents [])
```

Returns nil. Native programs have no agent thread pool to stop (#432); JVM
programs call it so that pending futures do not delay their exit.

### `__cljn-host-new-StackTraceElement-4`

**defn** · `public` · [lines 1354–1358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1354-L1358)

```clojure
(defn __cljn-host-new-StackTraceElement-4 [class-name method-name file-name line])
```

`(StackTraceElement. class-name method-name file-name line)`: a stack frame
value; `str` gives `class.method(file:line)`.

### `frame-slot`

**defn-** · `private` · [lines 1360–1366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1360-L1366)

```clojure
(defn- frame-slot [e i member])
```

Slot `i` of StackTraceElement `e` for host member `member`; other receivers
throw `:unsupported-host-call`.

**Used by** (4): `__cljn-host-getClassName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1371)), `__cljn-host-getMethodName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1376)), `__cljn-host-getFileName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1381)), `__cljn-host-getLineNumber-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1386))  
**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getClassName-0`

**defn** · `public` · [lines 1368–1371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1368-L1371)

```clojure
(defn __cljn-host-getClassName-0 [e])
```

`(.getClassName e)`: the class name of StackTraceElement `e`.

**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`frame-slot`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getMethodName-0`

**defn** · `public` · [lines 1373–1376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1373-L1376)

```clojure
(defn __cljn-host-getMethodName-0 [e])
```

`(.getMethodName e)`: the method name of StackTraceElement `e`.

**Calls** (1): [`frame-slot`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getFileName-0`

**defn** · `public` · [lines 1378–1381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1378-L1381)

```clojure
(defn __cljn-host-getFileName-0 [e])
```

`(.getFileName e)`: the file name of StackTraceElement `e`, or nil.

**Calls** (1): [`frame-slot`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getLineNumber-0`

**defn** · `public` · [lines 1383–1386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1383-L1386)

```clojure
(defn __cljn-host-getLineNumber-0 [e])
```

`(.getLineNumber e)`: the line number of StackTraceElement `e`.

**Calls** (1): [`frame-slot`](clojure-native-cli-src-core_compiled_clj)  

### `arithmetic-error`

**defn-** · `private` · [lines 1392–1395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1392-L1395)

```clojure
(defn- arithmetic-error [message])
```

Throws java.lang.ArithmeticException with `message`.

**Used by** (1): `__cljn-host-Math-floorDiv-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1403))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Math-floorDiv-2`

**defn** · `public` · [lines 1397–1405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1397-L1405)

```clojure
(defn __cljn-host-Math-floorDiv-2 [x y])
```

`(Math/floorDiv x y)`: the largest integer not above x / y. A zero `y` throws
ArithmeticException "/ by zero"; non-integers throw `:unsupported-host-call`.

**Calls** (5): [`arithmetic-error`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`not=`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `number-format-error`

**defn-** · `private` · [lines 1407–1410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1407-L1410)

```clojure
(defn- number-format-error [message])
```

Throws java.lang.NumberFormatException with `message`.

**Used by** (3): `parse-radix-digits` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1436)), `parse-decimal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1454)), `__cljn-host-Integer-valueOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1477](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1477))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `radix-digit`

**defn-** · `private` · [lines 1412–1422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1412-L1422)

```clojure
(defn- radix-digit [c radix])
```

The value of char `c` as a digit of `radix` (2..36): ASCII `0`-`9`, then `a`-`z`
or `A`-`Z` from 10; nil for any other char or a value not below `radix`. Unlike
the JVM's Character/digit, non-ASCII digits are rejected.

**Used by** (1): `parse-radix-digits` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1442](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1442))  

### `parse-radix-digits`

**defn-** · `private` · [lines 1424–1446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1424-L1446)

```clojure
(defn- parse-radix-digits [s radix lo hi])
```

Parses string `s`, an optional sign and digits of `radix`, as an integer in
[`lo`, `hi`], accumulating negatively as the JVM does so the bound `lo` itself
parses; any other text or a value out of range throws NumberFormatException
`For input string`, suffixed `under radix r` outside radix 10 (JDK 17+).

**Used by** (2): `parse-decimal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1455)), `__cljn-host-Integer-valueOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1481))  
**Calls** (3): [`number-format-error`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj), [`radix-digit`](clojure-native-cli-src-core_compiled_clj)  

### `parse-decimal`

**defn-** · `private` · [lines 1448–1456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1448-L1456)

```clojure
(defn- parse-decimal [member s lo hi])
```

Parses `s` for static `member` within [`lo`, `hi`]: nil throws
NumberFormatException "Cannot parse null string", a non-string
`:unsupported-host-call`.

**Used by** (4): `__cljn-host-Integer-parseInt-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1462)), `__cljn-host-Integer-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1468)), `__cljn-host-Long-parseLong-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1497)), `__cljn-host-Long-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1503))  
**Calls** (3): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`number-format-error`](clojure-native-cli-src-core_compiled_clj), [`parse-radix-digits`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Integer-parseInt-1`

**defn** · `public` · [lines 1458–1462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1458-L1462)

```clojure
(defn __cljn-host-Integer-parseInt-1 [s])
```

`(Integer/parseInt s)`: decimal string `s` as an integer in the 32-bit range;
malformed or out-of-range text throws NumberFormatException.

**Used by** (1): `__cljn-host-Integer-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1466))  
**Calls** (2): [`parse-decimal`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Integer-valueOf-1`

**defn** · `public` · [lines 1464–1468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1464-L1468)

```clojure
(defn __cljn-host-Integer-valueOf-1 [s])
```

`(Integer/valueOf s)`: decimal string `s` as an integer in the 32-bit range, as
`__cljn-host-Integer-parseInt-1` (the JVM boxes the same value).

**Calls** (3): [`__cljn-host-Integer-parseInt-1`](clojure-native-cli-src-core_compiled_clj), [`parse-decimal`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Integer-valueOf-2`

**defn** · `public` · [lines 1470–1481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1470-L1481)

```clojure
(defn __cljn-host-Integer-valueOf-2 [s radix])
```

`(Integer/valueOf s radix)`: string `s` in base `radix` (2..36) as an integer
in the 32-bit range, as ring.util.codec parses `%XX` escapes (#452). Malformed
or out-of-range text, nil, or a radix outside 2..36 throws NumberFormatException
with the JVM's message; a non-string `s` throws `:unsupported-host-call`.

**Calls** (4): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`number-format-error`](clojure-native-cli-src-core_compiled_clj), [`parse-radix-digits`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-byteValue-0`

**defn** · `public` · [lines 1483–1490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1483-L1490)

```clojure
(defn __cljn-host-byteValue-0 [n])
```

`(.byteValue n)`: the low 8 bits of integer `n` as a signed Byte (two's
complement truncation, as Number.byteValue); a double is first truncated toward
zero. Other receivers throw `:unsupported-host-call`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Long-parseLong-1`

**defn** · `public` · [lines 1492–1497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1492-L1497)

```clojure
(defn __cljn-host-Long-parseLong-1 [s])
```

`(Long/parseLong s)`: decimal string `s` as an integer. The range is the
runtime's 63-bit fixnums, narrower than the JVM's 64-bit long; text outside it
throws NumberFormatException.

**Used by** (1): `__cljn-host-Long-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1501))  
**Calls** (2): [`parse-decimal`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Long-valueOf-1`

**defn** · `public` · [lines 1499–1503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1499-L1503)

```clojure
(defn __cljn-host-Long-valueOf-1 [s])
```

`(Long/valueOf s)`: decimal string `s` as an integer, as
`__cljn-host-Long-parseLong-1` (the JVM boxes the same value).

**Calls** (2): [`__cljn-host-Long-parseLong-1`](clojure-native-cli-src-core_compiled_clj), [`parse-decimal`](clojure-native-cli-src-core_compiled_clj)  

### `url-between?`

**defn-** · `private` · [lines 1512–1515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1512-L1515)

```clojure
(defn- url-between? [low x high])
```

Whether integer `x` lies in [`low`, `high`]; native `<=` takes two arguments.

**Used by** (5): `url-unreserved?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1568)), `url-encode-step!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1593)), `url-hex-value` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1624)), `utf8-continuation?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1657)), `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1711))  

### `utf-8-name?`

**defn-** · `private` · [lines 1517–1521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1517-L1521)

```clojure
(defn- utf-8-name? [charset-name])
```

Whether `charset-name` is a string naming UTF-8: `UTF-8` or `UTF8`, any case.

**Used by** (2): `utf-8-charset?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1530)), `__cljn-host-Charset-forName-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1544))  

### `utf-8-charset`

**def** · `private` · [lines 1525–1527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1525-L1527)

```clojure
(def utf-8-charset …)
```

The shared UTF-8 Charset host object.

**Used by** (1): `__cljn-host-Charset-forName-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1544))  

### `utf-8-charset?`

**defn-** · `private` · [lines 1529–1534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1529-L1534)

```clojure
(defn- utf-8-charset? [charset])
```

Whether `charset` is UTF-8: a name accepted by `utf-8-name?` or the Charset
value of `Charset/forName`.

**Used by** (2): `url-utf-8!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1556)), `__cljn-host-new-String-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2663))  
**Calls** (1): [`utf-8-name?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Charset-forName-1`

**defn** · `public` · [lines 1536–1549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1536-L1549)

```clojure
(defn __cljn-host-Charset-forName-1 [charset-name])
```

`(Charset/forName charset-name)`: the UTF-8 Charset for `UTF-8` or `UTF8` in
any case, whose `str` is `UTF-8`. Any other name throws UnsupportedCharsetException with
the name as message, where the JVM supports every installed charset and throws
IllegalCharsetNameException for a malformed name; nil throws
IllegalArgumentException `Null charset name`.

**Calls** (4): [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`utf-8-charset`](clojure-native-cli-src-core_compiled_clj), [`utf-8-name?`](clojure-native-cli-src-core_compiled_clj)  

### `url-utf-8!`

**defn-** · `private` · [lines 1551–1557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1551-L1557)

```clojure
(defn- url-utf-8! [member charset])
```

Throws `:unsupported-host-call` for `member` unless `charset` is UTF-8, by name
(`UTF-8` or `UTF8`, any case) or as the Charset of `Charset/forName`; the JVM
supports every installed charset.

**Used by** (5): `__cljn-host-URLEncoder-encode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1604)), `__cljn-host-URLDecoder-decode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1748)), `__cljn-host-getBytes-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2569)), `__cljn-host-new-InputStreamReader-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2937](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2937)), `__cljn-host-new-OutputStreamWriter-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2959](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2959))  
**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`utf-8-charset?`](clojure-native-cli-src-core_compiled_clj)  

### `url-hex-digits`

**def** · `private` · [lines 1559–1561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1559-L1561)

```clojure
(def url-hex-digits …)
```

Uppercase hex digits of URLEncoder's `%XX` escapes.

**Used by** (1): `url-append-escaped!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1579))  

### `url-unreserved?`

**defn-** · `private` · [lines 1563–1571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1563-L1571)

```clojure
(defn- url-unreserved? [c])
```

Whether char `c` is left unencoded by URLEncoder: ASCII letters, digits and
`.-*_`.

**Used by** (1): `url-encode-step!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1591))  
**Calls** (1): [`url-between?`](clojure-native-cli-src-core_compiled_clj)  

### `url-append-escaped!`

**defn-** · `private` · [lines 1573–1580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1573-L1580)

```clojure
(defn- url-append-escaped! [sb bs])
```

Appends each byte (0..255) of `bs` to StringBuilder `sb` as `%XX`.

**Used by** (1): `url-encode-step!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1594](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1594))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`url-hex-digits`](clojure-native-cli-src-core_compiled_clj)  

### `url-encode-step!`

**defn-** · `private` · [lines 1582–1596](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1582-L1596)

```clojure
(defn- url-encode-step! [sb units i])
```

Appends the encoding of the UTF-16 unit at index `i` of `units` (a surrogate
pair counts as one character) to `sb` and returns the next index. A lone
surrogate encodes as `%3F`, as the JVM's replacement `?`.

**Used by** (1): `__cljn-host-URLEncoder-encode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1610))  
**Calls** (4): [`next`](clojure-native-cli-src-core_compiled_clj), [`url-append-escaped!`](clojure-native-cli-src-core_compiled_clj), [`url-between?`](clojure-native-cli-src-core_compiled_clj), [`url-unreserved?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-URLEncoder-encode-2`

**defn** · `public` · [lines 1598–1611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1598-L1611)

```clojure
(defn __cljn-host-URLEncoder-encode-2 [s charset])
```

`(URLEncoder/encode s charset)`: `s` in application/x-www-form-urlencoded form:
ASCII letters, digits and `.-*_` unchanged, space as `+`, every other
character as `%XX` of its UTF-8 bytes (uppercase hex). Eager, O(n). Only UTF-8
is supported; another charset throws `:unsupported-host-call`.

**Calls** (3): [`url-encode-step!`](clojure-native-cli-src-core_compiled_clj), [`url-utf-8!`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `url-decoder-error`

**defn-** · `private` · [lines 1613–1616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1613-L1616)

```clojure
(defn- url-decoder-error [detail])
```

An IllegalArgumentException with message `URLDecoder: ` and `detail`.

**Used by** (2): `url-escape-byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1637)), `url-decode-run!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1738](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1738))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `url-hex-value`

**defn-** · `private` · [lines 1618–1627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1618-L1627)

```clojure
(defn- url-hex-value [c])
```

The value of ASCII hex digit char `c`, or nil. Unlike the JVM's
Character/digit, non-ASCII digits are not accepted.

**Used by** (1): `url-escape-byte` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1642))  
**Calls** (1): [`url-between?`](clojure-native-cli-src-core_compiled_clj)  

### `url-escape-byte`

**defn-** · `private` · [lines 1629–1648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1629-L1648)

```clojure
(defn- url-escape-byte [units j])
```

The byte of the escape whose two characters start at index `j` of `units`,
parsed as `Integer/parseInt` with radix 16 does (a leading `+` or `-` is a
sign). Throws URLDecoder's IllegalArgumentException for a non-hex character
(with the JVM's NumberFormatException text) or a negative value.

**Used by** (1): `url-decode-run!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1736](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1736))  
**Calls** (4): [`byte`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`url-decoder-error`](clojure-native-cli-src-core_compiled_clj), [`url-hex-value`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-replacement`

**def** · `private` · [lines 1650–1652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1650-L1652)

```clojure
(def utf8-replacement …)
```

UTF-8 bytes of U+FFFD, which URLDecoder substitutes for a malformed sequence.

**Used by** (4): `utf8-step-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1664](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1664)), `utf8-step-3` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1676](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1676)), `utf8-step-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1697)), `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1714))  

### `utf8-continuation?`

**defn-** · `private` · [lines 1654–1657](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1654-L1657)

```clojure
(defn- utf8-continuation? [b])
```

Whether byte `b` (nil at the end of input) is a UTF-8 continuation byte.

**Used by** (4): `utf8-step-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1665)), `utf8-step-3` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1674)), `utf8-bad-second-of-4?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1685](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1685)), `utf8-step-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1696))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`url-between?`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-step-2`

**defn-** · `private` · [lines 1659–1666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1659-L1666)

```clojure
(defn- utf8-step-2 [bs i b1])
```

The [bytes next-index] step for 2-byte lead `b1` at index `i` of `bs`.

**Used by** (1): `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1711))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`utf8-continuation?`](clojure-native-cli-src-core_compiled_clj), [`utf8-replacement`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-step-3`

**defn-** · `private` · [lines 1668–1679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1668-L1679)

```clojure
(defn- utf8-step-3 [bs i b1])
```

The [bytes next-index] step for 3-byte lead `b1` at index `i` of `bs`; an
overlong form, a bad continuation or a surrogate is replaced as the JDK does.

**Used by** (1): `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1712))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`utf8-continuation?`](clojure-native-cli-src-core_compiled_clj), [`utf8-replacement`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-bad-second-of-4?`

**defn-** · `private` · [lines 1681–1687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1681-L1687)

```clojure
(defn- utf8-bad-second-of-4? [b1 b2])
```

Whether `b2` cannot follow 4-byte lead `b1` (out of range or not a
continuation byte).

**Used by** (1): `utf8-step-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1694))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`range`](clojure-native-cli-src-core_compiled_clj), [`utf8-continuation?`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-step-4`

**defn-** · `private` · [lines 1689–1701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1689-L1701)

```clojure
(defn- utf8-step-4 [bs i b1])
```

The [bytes next-index] step for 4-byte lead `b1` (240..247) at index `i` of
`bs`, following the JDK's replacement lengths.

**Used by** (1): `utf8-step` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1713](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1713))  
**Calls** (4): [`byte`](clojure-native-cli-src-core_compiled_clj), [`utf8-bad-second-of-4?`](clojure-native-cli-src-core_compiled_clj), [`utf8-continuation?`](clojure-native-cli-src-core_compiled_clj), [`utf8-replacement`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-step`

**defn-** · `private` · [lines 1703–1714](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1703-L1714)

```clojure
(defn- utf8-step [bs i])
```

Decodes the sequence at index `i` of byte vector `bs` as `new String(bytes,
UTF_8)` does: returns [valid-utf8-bytes next-index], with U+FFFD for a
malformed sequence and a nil index when decoding stops at a truncated end.

**Used by** (1): `utf8-decode-replacing` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1722))  
**Calls** (6): [`byte`](clojure-native-cli-src-core_compiled_clj), [`url-between?`](clojure-native-cli-src-core_compiled_clj), [`utf8-replacement`](clojure-native-cli-src-core_compiled_clj), [`utf8-step-2`](clojure-native-cli-src-core_compiled_clj), [`utf8-step-3`](clojure-native-cli-src-core_compiled_clj), [`utf8-step-4`](clojure-native-cli-src-core_compiled_clj)  

### `utf8-decode-replacing`

**defn-** · `private` · [lines 1716–1724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1716-L1724)

```clojure
(defn- utf8-decode-replacing [bs])
```

The string of byte vector `bs` (0..255), malformed UTF-8 replaced by U+FFFD.

**Used by** (3): `url-decode-run!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1739)), `decode-utf-8` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2643)), `__cljn-host-new-InputStreamReader-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2939))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`utf8-step`](clojure-native-cli-src-core_compiled_clj)  

### `url-decode-run!`

**defn-** · `private` · [lines 1726–1739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1726-L1739)

```clojure
(defn- url-decode-run! [sb units i])
```

Decodes the run of `%XX` escapes starting at index `i` of `units`, appends its
UTF-8 text to `sb` and returns the index after it. Throws IllegalArgumentException
for an escape with fewer than two characters left.

**Used by** (1): `__cljn-host-URLDecoder-decode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1757))  
**Calls** (3): [`url-decoder-error`](clojure-native-cli-src-core_compiled_clj), [`url-escape-byte`](clojure-native-cli-src-core_compiled_clj), [`utf8-decode-replacing`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-URLDecoder-decode-2`

**defn** · `public` · [lines 1741–1759](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1741-L1759)

```clojure
(defn __cljn-host-URLDecoder-decode-2 [s charset])
```

`(URLDecoder/decode s charset)`: `s` decoded from application/x-www-form-urlencoded
form: `+` as space and each run of `%XX` escapes as UTF-8, malformed bytes
replaced by U+FFFD. An illegal or incomplete escape throws IllegalArgumentException
with the JVM's message. Eager, O(n). Only UTF-8 is supported; another charset
throws `:unsupported-host-call`.

**Calls** (3): [`url-decode-run!`](clojure-native-cli-src-core_compiled_clj), [`url-utf-8!`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Boolean-valueOf-1`

**defn** · `public` · [lines 1761–1769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1761-L1769)

```clojure
(defn __cljn-host-Boolean-valueOf-1 [x])
```

`(Boolean/valueOf x)`: a boolean `x` itself; for a string, true exactly when it
equals "true" ignoring case; nil is false.

**Calls** (3): [`boolean`](clojure-native-cli-src-core_compiled_clj), [`boolean?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-System-getenv-1`

**defn** · `public` · [lines 1771–1774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1771-L1774)

```clojure
(defn __cljn-host-System-getenv-1 [variable])
```

`(System/getenv variable)`: the process environment variable `variable`, or nil.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-System-getenv-0`

**defn** · `public` · [lines 1776–1780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1776-L1780)

```clojure
(defn __cljn-host-System-getenv-0 [])
```

`(System/getenv)`: a snapshot of the process environment as a map of strings;
the JVM returns an unmodifiable java.util.Map.

### `__cljn-host-System-getProperty-2`

**defn** · `public` · [lines 1782–1793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1782-L1793)

```clojure
(defn __cljn-host-System-getProperty-2 [property default])
```

`(System/getProperty property default)`: the native value of system property
`property`, else `default`. Natively only `user.dir` (the working directory),
`line.separator`, `file.separator` and `path.separator` are defined; there is
no `-D` option.

**Used by** (1): `__cljn-host-System-getProperty-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1796](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1796))  

### `__cljn-host-System-getProperty-1`

**defn** · `public` · [lines 1795–1799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1795-L1799)

```clojure
(defn __cljn-host-System-getProperty-1 [property])
```

`(System/getProperty property)`: see `__cljn-host-System-getProperty-2`; nil
when undefined.

**Calls** (1): [`__cljn-host-System-getProperty-2`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-System-console-0`

**defn** · `public` · [lines 1801–1805](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1801-L1805)

```clojure
(defn __cljn-host-System-console-0 [])
```

`(System/console)`: nil, since the native runtime has no java.io.Console; the
JVM also returns nil when the process is not attached to a terminal.

### `__cljn-host-getClass-0`

**defn** · `public` · [lines 1811–1816](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1811-L1816)

```clojure
(defn __cljn-host-getClass-0 [x])
```

Eagerly returns the class name of `x`, as `class` does, for one argument.
Native class values are names rather than JVM Class objects; nil returns nil
instead of throwing the JVM's NullPointerException.

**Calls** (1): [`class`](clojure-native-cli-src-core_compiled_clj)  

### `simple-class-name`

**defn-** · `private` · [lines 1818–1825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1818-L1825)

```clojure
(defn- simple-class-name [n])
```

The part of class name string `n` after its last dot.

**Used by** (1): `__cljn-host-getSimpleName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1832](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1832))  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getSimpleName-0`

**defn** · `public` · [lines 1827–1833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1827-L1833)

```clojure
(defn __cljn-host-getSimpleName-0 [c])
```

`(.getSimpleName c)`: the name of class `c` without its package. Receivers
other than a class name symbol throw `:unsupported-host-call`.

**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`simple-class-name`](clojure-native-cli-src-core_compiled_clj)  

### `main-thread`

**def** · `private` · [lines 1837–1839](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1837-L1839)

```clojure
(def main-thread …)
```

The Thread object returned by `Thread/currentThread`.

**Used by** (1): `__cljn-host-Thread-currentThread-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1904](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1904))  

### `thread?`

**defn-** · `private` · [lines 1841–1844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1841-L1844)

```clojure
(defn- thread? [x])
```

Whether `x` is the native Thread.

**Used by** (4): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1268)), `__cljn-host-getStackTrace-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1274)), `__cljn-host-getContextClassLoader-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1850)), `__cljn-host-getName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1914))  

### `__cljn-host-getContextClassLoader-0`

**defn** · `public` · [lines 1846–1852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1846-L1852)

```clojure
(defn __cljn-host-getContextClassLoader-0 [t])
```

`(.getContextClassLoader thread)`: the native class loader of Thread `thread`,
which loads no class (#367). Other receivers throw `:unsupported-host-call`.

**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`thread?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-loadClass-1`

**defn** · `public` · [lines 1854–1861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1854-L1861)

```clojure
(defn __cljn-host-loadClass-1 [loader class-name])
```

`(.loadClass loader name)`: always throws ClassNotFoundException with message
`name`, as compiled programs cannot load classes; the JVM loads the class when
it is on the classpath.

**Calls** (2): [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `embedded-resources`

**def** · `private` · [lines 1867–1869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1867-L1869)

```clojure
(def embedded-resources …)
```

Atom of the resources embedded by `--resource-path`, name to content.

**Used by** (2): `__cljn-resources-init!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1876)), `__cljn-resource` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1886](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1886))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-resources-init!`

**defn** · `public` · [lines 1871–1877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1871-L1877)

```clojure
(defn __cljn-resources-init! [resources])
```

Installs the map of embedded resource names to contents `resources`; called
once by the form that `clojure-native build` generates for its declared
`--resource-path` roots, never by user code (#409). Returns nil.

**Calls** (2): [`embedded-resources`](clojure-native-cli-src-core_compiled_clj), [`reset!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-resource`

**defn** · `public` · [lines 1879–1887](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1879-L1887)

```clojure
(defn __cljn-resource [resource-name])
```

The embedded resource named `resource-name` as a `java.net.URL` host object
whose slots are the name and its content, which `slurp` returns, or nil when no
declared root holds that name (#409). Names are relative paths with `/`
separators, compared verbatim: unlike the JVM, a directory or a leading `/` is
never found, and the classpath is not searched.

**Used by** (1): `resource` in [io.clj](stdlib-clojure-java-io_clj) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/java/io.clj#L76))  
**Calls** (1): [`embedded-resources`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getMethod-2`

**defn** · `public` · [lines 1889–1893](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1889-L1893)

```clojure
(defn __cljn-host-getMethod-2 [c _method-name _parameter-types])
```

`(.getMethod class name parameter-types)`: always throws
`:unsupported-host-call`; there is no native reflection.

**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-invoke-2`

**defn** · `public` · [lines 1895–1899](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1895-L1899)

```clojure
(defn __cljn-host-invoke-2 [m _target _args])
```

`(.invoke method target args)`: always throws `:unsupported-host-call`; there
is no native reflection.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Thread-currentThread-0`

**defn** · `public` · [lines 1901–1904](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1901-L1904)

```clojure
(defn __cljn-host-Thread-currentThread-0 [])
```

`(Thread/currentThread)`: the runtime's single thread, always the same object.

**Calls** (1): [`main-thread`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getName-0`

**defn** · `public` · [lines 1906–1917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1906-L1917)

```clojure
(defn __cljn-host-getName-0 [x])
```

`(.getName x)`: the fully qualified name of class `x` (a class name symbol, a
keyword for a record class), the name of Thread `x`, `main`, the name of
slf4j Logger `x` (#367), or the last name of File `x` (#431). Other receivers
throw `:unsupported-host-call`.

**Calls** (6): [`class`](clojure-native-cli-src-core_compiled_clj), [`file-last-name`](clojure-native-cli-src-core_compiled_clj), [`file-object?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`ident?`](clojure-native-cli-src-core_compiled_clj), [`thread?`](clojure-native-cli-src-core_compiled_clj)  

### `atomic-long?`

**defn-** · `private` · [lines 1919–1922](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1919-L1922)

```clojure
(defn- atomic-long? [x])
```

Whether `x` is a native AtomicLong.

**Used by** (1): `atomic-value` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1941))  

### `__cljn-host-new-AtomicLong-0`

**defn** · `public` · [lines 1924–1928](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1924-L1928)

```clojure
(defn __cljn-host-new-AtomicLong-0 [])
```

`(AtomicLong.)`: a mutable box holding 0. `str` gives its value. The runtime is
single-threaded, so every update is trivially atomic.

**Calls** (1): [`update`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-AtomicLong-1`

**defn** · `public` · [lines 1930–1935](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1930-L1935)

```clojure
(defn __cljn-host-new-AtomicLong-1 [n])
```

`(AtomicLong. n)`: a mutable box holding integer `n`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `atomic-value`

**defn-** · `private` · [lines 1937–1941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1937-L1941)

```clojure
(defn- atomic-value [a member])
```

The value of AtomicLong `a` for host member `member`; other receivers throw
`:unsupported-host-call`.

**Used by** (8): `__cljn-host-get-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1946)), `__cljn-host-set-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1951](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1951)), `__cljn-host-incrementAndGet-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1958](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1958)), `__cljn-host-decrementAndGet-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1964)), `__cljn-host-getAndIncrement-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1969](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1969)), `__cljn-host-addAndGet-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1976)), `__cljn-host-getAndSet-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1981)), `__cljn-host-compareAndSet-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1989))  
**Calls** (2): [`atomic-long?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-get-0`

**defn** · `public` · [lines 1943–1946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1943-L1946)

```clojure
(defn __cljn-host-get-0 [a])
```

`(.get a)`: the value of AtomicLong `a`.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-set-1`

**defn** · `public` · [lines 1948–1953](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1948-L1953)

```clojure
(defn __cljn-host-set-1 [a n])
```

`(.set a n)`: stores `n` in AtomicLong `a`; returns nil, as the JVM's void.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-incrementAndGet-0`

**defn** · `public` · [lines 1955–1958](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1955-L1958)

```clojure
(defn __cljn-host-incrementAndGet-0 [a])
```

`(.incrementAndGet a)`: adds one to AtomicLong `a` and returns the new value.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-decrementAndGet-0`

**defn** · `public` · [lines 1960–1964](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1960-L1964)

```clojure
(defn __cljn-host-decrementAndGet-0 [a])
```

`(.decrementAndGet a)`: subtracts one from AtomicLong `a` and returns the new
value.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getAndIncrement-0`

**defn** · `public` · [lines 1966–1971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1966-L1971)

```clojure
(defn __cljn-host-getAndIncrement-0 [a])
```

`(.getAndIncrement a)`: adds one to AtomicLong `a` and returns the old value.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-addAndGet-1`

**defn** · `public` · [lines 1973–1976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1973-L1976)

```clojure
(defn __cljn-host-addAndGet-1 [a n])
```

`(.addAndGet a n)`: adds `n` to AtomicLong `a` and returns the new value.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getAndSet-1`

**defn** · `public` · [lines 1978–1983](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1978-L1983)

```clojure
(defn __cljn-host-getAndSet-1 [a n])
```

`(.getAndSet a n)`: stores `n` in AtomicLong `a` and returns the old value.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-compareAndSet-2`

**defn** · `public` · [lines 1985–1991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1985-L1991)

```clojure
(defn __cljn-host-compareAndSet-2 [a expected n])
```

`(.compareAndSet a expected n)`: stores `n` in AtomicLong `a` and returns true
when its value equals `expected`; otherwise returns false.

**Calls** (1): [`atomic-value`](clojure-native-cli-src-core_compiled_clj)  

### `empty-queue`

**def** · `private` · [lines 1998–2000](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1998-L2000)

```clojure
(def empty-queue …)
```

The empty PersistentQueue, `PersistentQueue/EMPTY`.

**Used by** (1): `__cljn-host-PersistentQueue-EMPTY` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2006](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2006))  
**Calls** (1): [`empty`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-PersistentQueue-EMPTY`

**defn** · `public` · [lines 2002–2006](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2002-L2006)

```clojure
(defn __cljn-host-PersistentQueue-EMPTY [])
```

`PersistentQueue/EMPTY`: the empty FIFO queue; `conj` adds at the back, `peek`
and `pop` work at the front.

**Calls** (3): [`empty`](clojure-native-cli-src-core_compiled_clj), [`empty-queue`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj)  

### `queue?`

**defn-** · `private` · [lines 2008–2011](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2008-L2011)

```clojure
(defn- queue? [x])
```

Whether `x` is a native PersistentQueue.

**Used by** (1): `pop` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2054))  

### `illegal-state`

**defn-** · `private` · [lines 2013–2016](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2013-L2016)

```clojure
(defn- illegal-state [message])
```

Throws IllegalStateException with `message`.

**Used by** (3): `pop-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2032)), `pop` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2055](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2055)), `var-setter` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2093))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `peek`

**defn** · `public` · [lines 2018–2026](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2018-L2026)

```clojure
(defn peek [coll])
```

Returns the item `pop` would remove: the last item of a vector, the first of a
list, seq or PersistentQueue, and nil for nil or an empty collection. Constant
time for vectors and queues.

**Used by** (7): `pop` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2044](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2044)), `drop-trailing-empty` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3659)), `run-next!` in [async.clj](stdlib-clojure-core-async_clj) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L58)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L143)), `accept-pending-put!` in [async.clj](stdlib-clojure-core-async_clj) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L182)), `take-from-puts!` in [async.clj](stdlib-clojure-core-async_clj) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L191)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L208))  
**Calls** (4): [`empty`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `pop-vector`

**defn-** · `private` · [lines 2028–2033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2028-L2033)

```clojure
(defn- pop-vector [v])
```

Vector `v` without its last item; throws IllegalStateException when empty.

**Used by** (1): `pop` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2053))  
**Calls** (5): [`empty`](clojure-native-cli-src-core_compiled_clj), [`illegal-state`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`subvec`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `pop-queue`

**defn-** · `private` · [lines 2035–2041](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2035-L2041)

```clojure
(defn- pop-queue [q])
```

PersistentQueue `q` without its front item; an empty queue is returned as is.

**Used by** (1): `pop` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2054))  
**Calls** (2): [`subvec`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `pop`

**defn** · `public` · [lines 2043–2056](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2043-L2056)

```clojure
(defn pop [coll])
```

Returns `coll` without the item `peek` returns: a vector without its last item,
a list without its first and a PersistentQueue without its front; nil for nil.
An empty vector or list throws IllegalStateException; an empty queue is
returned unchanged. Eager: vectors and queues are copied in linear time, where
the JVM shares structure in constant time. Other collections are popped as
lists, where the JVM throws ClassCastException.

**Used by** (9): `__cljn-host-PersistentQueue-EMPTY` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2004](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2004)), `peek` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2019](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2019)), `pop-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2032)), `drop-trailing-empty` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3660)), `run-next!` in [async.clj](stdlib-clojure-core-async_clj) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L59)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L144)), `accept-pending-put!` in [async.clj](stdlib-clojure-core-async_clj) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L183)), `take-from-puts!` in [async.clj](stdlib-clojure-core-async_clj) ([L192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L192)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L207))  
**Calls** (6): [`empty`](clojure-native-cli-src-core_compiled_clj), [`illegal-state`](clojure-native-cli-src-core_compiled_clj), [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop-queue`](clojure-native-cli-src-core_compiled_clj), [`pop-vector`](clojure-native-cli-src-core_compiled_clj), [`queue?`](clojure-native-cli-src-core_compiled_clj)  

### `var-table`

**def** · `private` · [lines 2063–2065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2063-L2065)

```clojure
(def var-table …)
```

Atom of the interned Vars, qualified symbol to Var.

**Used by** (1): `__cljn-var` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2073))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-var`

**defn** · `public` · [lines 2067–2076](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2067-L2076)

```clojure
(defn __cljn-var [sym getter setter])
```

Returns the interned Var of qualified symbol `sym`, creating it on first use
with `getter`, a function of no arguments returning the var's value, and
`setter`, a function of one argument storing it (nil for a `defn`). `(var x)`
lowers to this call; there is no `alter-var-root` or `intern` natively.

**Calls** (3): [`deref`](clojure-native-cli-src-core_compiled_clj), [`swap!`](clojure-native-cli-src-core_compiled_clj), [`var-table`](clojure-native-cli-src-core_compiled_clj)  

### `make-array`

**defn** · `public` · [lines 2078–2084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2078-L2084)

```clojure
(defn make-array [c n])
```

Always throws: compiled programs have no Java arrays. The `ex-info` carries
`:kind :unsupported`; the JVM returns an array of `n` default values of class
`c`.

**Calls** (2): [`class`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `var-setter`

**defn-** · `private` · [lines 2086–2094](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2086-L2094)

```clojure
(defn- var-setter [v])
```

The setter of Var `v`; a non-Var throws `:unsupported-host-call`, and a Var
without one (a `defn`) throws IllegalStateException with the JVM's message.

**Used by** (2): `check-vars` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2100)), `set-vars!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2106))  
**Calls** (3): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`illegal-state`](clojure-native-cli-src-core_compiled_clj), [`var?`](clojure-native-cli-src-core_compiled_clj)  

### `check-vars`

**defn-** · `private` · [lines 2096–2100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2096-L2100)

```clojure
(defn- check-vars [vars])
```

Throws unless every element of `vars` is a Var that can be bound.

**Used by** (1): `with-bindings*` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2117))  
**Calls** (1): [`var-setter`](clojure-native-cli-src-core_compiled_clj)  

### `set-vars!`

**defn-** · `private` · [lines 2102–2106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2102-L2106)

```clojure
(defn- set-vars! [vars values])
```

Stores each value of `values` in the Var with the same index in `vars`.

**Used by** (1): `with-bindings*` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2119))  
**Calls** (1): [`var-setter`](clojure-native-cli-src-core_compiled_clj)  

### `with-bindings*`

**defn** · `public` · [lines 2108–2123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2108-L2123)

```clojure
(defn with-bindings* [bindings f])
```

Calls `f` with no arguments while each Var key of map `bindings` holds its
value, restoring the previous values when `f` returns or throws; returns the
result of `f`. Every Var is checked before any is set. Natively any global
`def` can be bound, as with `binding`, where the JVM requires `^:dynamic`; a
`defn` Var throws IllegalStateException as a non-dynamic Var does.

**Calls** (5): [`check-vars`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`key`](clojure-native-cli-src-core_compiled_clj), [`set-vars!`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `eval`

**defn** · `public` · [lines 2125–2131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2125-L2131)

```clojure
(defn eval [form])
```

Always throws: compiled programs cannot evaluate forms at run time. The
`ex-info` carries `:kind :unsupported` and the `:form`; the JVM compiles and
runs `form` instead.

**Calls** (1): [`ex-info`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-level-names`

**def** · `private` · [lines 2141–2143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2141-L2143)

```clojure
(def slf4j-level-names …)
```

Printed slf4j level names, indexed by rank.

**Used by** (1): `slf4j-write!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2203))  

### `slf4j-rank`

**defn-** · `private` · [lines 2145–2156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2145-L2156)

```clojure
(defn- slf4j-rank [text])
```

The rank of level name `text` (trace 0 to error 4, off 5), ignoring case;
info (2) for nil or an unknown name, as slf4j-simple falls back to INFO.

**Used by** (1): `slf4j-threshold` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2162))  

### `slf4j-threshold`

**def** · `private` · [lines 2160–2162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2160-L2162)

```clojure
(def slf4j-threshold …)
```

Delayed rank of the lowest level that is logged, from CLJN_LOG_LEVEL.

**Used by** (1): `slf4j-enabled?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2194))  
**Calls** (1): [`slf4j-rank`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-loggers`

**def** · `private` · [lines 2166–2168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2166-L2168)

```clojure
(def slf4j-loggers …)
```

Atom of the Loggers created so far, name to Logger.

**Used by** (1): `__cljn-host-LoggerFactory-getLogger-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2184))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-logger-name`

**defn-** · `private` · [lines 2170–2176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2170-L2176)

```clojure
(defn- slf4j-logger-name [x])
```

The logger name of `x`: a string, or the name of a class value.

**Used by** (1): `__cljn-host-LoggerFactory-getLogger-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2183))  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`ident?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-LoggerFactory-getLogger-1`

**defn** · `public` · [lines 2178–2187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2178-L2187)

```clojure
(defn __cljn-host-LoggerFactory-getLogger-1 [x])
```

`(LoggerFactory/getLogger name)`: the Logger named by string `name`, or by the
name of a class value; the same object for an equal name. Other arguments
throw `:unsupported-host-call`.

**Calls** (5): [`class`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`slf4j-logger-name`](clojure-native-cli-src-core_compiled_clj), [`slf4j-loggers`](clojure-native-cli-src-core_compiled_clj), [`swap!`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-enabled?`

**defn-** · `private` · [lines 2189–2195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2189-L2195)

```clojure
(defn- slf4j-enabled? [l rank member])
```

Whether Logger `l` writes level rank `rank`; other receivers throw for host
member `member`.

**Used by** (6): `slf4j-log!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2216)), `__cljn-host-isTraceEnabled-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2223)), `__cljn-host-isDebugEnabled-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2228)), `__cljn-host-isInfoEnabled-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2233)), `__cljn-host-isWarnEnabled-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2238)), `__cljn-host-isErrorEnabled-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2243))  
**Calls** (3): [`deref`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`slf4j-threshold`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-write!`

**defn-** · `private` · [lines 2197–2205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2197-L2205)

```clojure
(defn- slf4j-write! [l rank message t])
```

Writes the line of `message` at level rank `rank` for Logger `l` to stderr,
then the toString of Throwable `t` when non-nil; slf4j-simple prints the full
stack trace there, and native throwables have no frames.

**Used by** (1): `slf4j-log!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2217))  
**Calls** (1): [`slf4j-level-names`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-log!`

**defn-** · `private` · [lines 2207–2218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2207-L2218)

```clojure
(defn- slf4j-log! [l rank member args])
```

Logs `args`, `[message]` or `[message throwable]`, at level rank `rank` when
Logger `l` enables it, for host member `member`; returns nil. A second
argument that is not a Throwable (an slf4j format argument) throws
`:unsupported-host-call`.

**Used by** (10): `__cljn-host-trace-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2248)), `__cljn-host-trace-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2253)), `__cljn-host-debug-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2258)), `__cljn-host-debug-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2263)), `__cljn-host-info-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2268)), `__cljn-host-info-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2273)), `__cljn-host-warn-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2278)), `__cljn-host-warn-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2283)), `__cljn-host-error-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2288)), `__cljn-host-error-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2293))  
**Calls** (6): [`format`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj), [`slf4j-write!`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj), [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isTraceEnabled-0`

**defn** · `public` · [lines 2220–2223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2220-L2223)

```clojure
(defn __cljn-host-isTraceEnabled-0 [l])
```

`(.isTraceEnabled logger)`: whether the threshold is trace.

**Calls** (1): [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isDebugEnabled-0`

**defn** · `public` · [lines 2225–2228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2225-L2228)

```clojure
(defn __cljn-host-isDebugEnabled-0 [l])
```

`(.isDebugEnabled logger)`: whether the threshold is debug or lower.

**Calls** (1): [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isInfoEnabled-0`

**defn** · `public` · [lines 2230–2233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2230-L2233)

```clojure
(defn __cljn-host-isInfoEnabled-0 [l])
```

`(.isInfoEnabled logger)`: whether the threshold is info or lower.

**Calls** (1): [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isWarnEnabled-0`

**defn** · `public` · [lines 2235–2238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2235-L2238)

```clojure
(defn __cljn-host-isWarnEnabled-0 [l])
```

`(.isWarnEnabled logger)`: whether the threshold is warn or lower.

**Calls** (1): [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isErrorEnabled-0`

**defn** · `public` · [lines 2240–2243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2240-L2243)

```clojure
(defn __cljn-host-isErrorEnabled-0 [l])
```

`(.isErrorEnabled logger)`: whether the threshold is error or lower.

**Calls** (1): [`slf4j-enabled?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-trace-1`

**defn** · `public` · [lines 2245–2248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2245-L2248)

```clojure
(defn __cljn-host-trace-1 [l message])
```

`(.trace logger message)`: logs `message` at TRACE; returns nil.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-trace-2`

**defn** · `public` · [lines 2250–2253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2250-L2253)

```clojure
(defn __cljn-host-trace-2 [l message t])
```

`(.trace logger message throwable)`: logs at TRACE with `throwable`.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-debug-1`

**defn** · `public` · [lines 2255–2258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2255-L2258)

```clojure
(defn __cljn-host-debug-1 [l message])
```

`(.debug logger message)`: logs `message` at DEBUG; returns nil.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-debug-2`

**defn** · `public` · [lines 2260–2263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2260-L2263)

```clojure
(defn __cljn-host-debug-2 [l message t])
```

`(.debug logger message throwable)`: logs at DEBUG with `throwable`.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-info-1`

**defn** · `public` · [lines 2265–2268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2265-L2268)

```clojure
(defn __cljn-host-info-1 [l message])
```

`(.info logger message)`: logs `message` at INFO; returns nil.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-info-2`

**defn** · `public` · [lines 2270–2273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2270-L2273)

```clojure
(defn __cljn-host-info-2 [l message t])
```

`(.info logger message throwable)`: logs at INFO with `throwable`.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-warn-1`

**defn** · `public` · [lines 2275–2278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2275-L2278)

```clojure
(defn __cljn-host-warn-1 [l message])
```

`(.warn logger message)`: logs `message` at WARN; returns nil.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-warn-2`

**defn** · `public` · [lines 2280–2283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2280-L2283)

```clojure
(defn __cljn-host-warn-2 [l message t])
```

`(.warn logger message throwable)`: logs at WARN with `throwable`.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-error-1`

**defn** · `public` · [lines 2285–2288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2285-L2288)

```clojure
(defn __cljn-host-error-1 [l message])
```

`(.error logger message)`: logs `message` at ERROR; returns nil.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-error-2`

**defn** · `public` · [lines 2290–2293](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2290-L2293)

```clojure
(defn __cljn-host-error-2 [l message t])
```

`(.error logger message throwable)`: logs at ERROR with `throwable`.

**Calls** (1): [`slf4j-log!`](clojure-native-cli-src-core_compiled_clj)  

### `slf4j-mdc`

**def** · `private` · [lines 2297–2299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2297-L2299)

```clojure
(def slf4j-mdc …)
```

The no-op MDC adapter.

**Used by** (1): `__cljn-host-MDC-getMDCAdapter-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2304))  

### `__cljn-host-MDC-getMDCAdapter-0`

**defn** · `public` · [lines 2301–2304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2301-L2304)

```clojure
(defn __cljn-host-MDC-getMDCAdapter-0 [])
```

`(MDC/getMDCAdapter)`: the no-op MDC adapter, always the same object.

**Calls** (1): [`slf4j-mdc`](clojure-native-cli-src-core_compiled_clj)  

### `mdc-noop`

**defn-** · `private` · [lines 2306–2311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2306-L2311)

```clojure
(defn- mdc-noop [a member])
```

Returns nil for MDC adapter `a`; other receivers throw for host member
`member`.

**Used by** (6): `__cljn-host-get-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2316)), `__cljn-host-put-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2321)), `__cljn-host-remove-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2326)), `__cljn-host-clear-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2331)), `__cljn-host-setContextMap-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2336)), `__cljn-host-getCopyOfContextMap-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2341))  
**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-get-1`

**defn** · `public` · [lines 2313–2316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2313-L2316)

```clojure
(defn __cljn-host-get-1 [a _key])
```

`(.get mdc key)`: nil, as the no-op adapter stores nothing.

**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-put-2`

**defn** · `public` · [lines 2318–2321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2318-L2321)

```clojure
(defn __cljn-host-put-2 [a _key _value])
```

`(.put mdc key value)`: does nothing; returns nil.

**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-remove-1`

**defn** · `public` · [lines 2323–2326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2323-L2326)

```clojure
(defn __cljn-host-remove-1 [a _key])
```

`(.remove mdc key)`: does nothing; returns nil.

**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-clear-0`

**defn** · `public` · [lines 2328–2331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2328-L2331)

```clojure
(defn __cljn-host-clear-0 [a])
```

`(.clear mdc)`: does nothing; returns nil.

**Calls** (1): [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-setContextMap-1`

**defn** · `public` · [lines 2333–2336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2333-L2336)

```clojure
(defn __cljn-host-setContextMap-1 [a _m])
```

`(.setContextMap mdc m)`: does nothing; returns nil.

**Calls** (1): [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getCopyOfContextMap-0`

**defn** · `public` · [lines 2338–2341](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2338-L2341)

```clojure
(defn __cljn-host-getCopyOfContextMap-0 [a])
```

`(.getCopyOfContextMap mdc)`: nil, as the no-op adapter returns null.

**Calls** (1): [`mdc-noop`](clojure-native-cli-src-core_compiled_clj)  

### `filterv`

**defn** · `public` · [lines 2343–2347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2343-L2347)

```clojure
(defn filterv [pred coll])
```

Eagerly returns a vector of the items of `coll` for which `(pred item)` is
truthy, in order; nil gives an empty vector.

### `*ns*`

**def** · `public` · [lines 2349–2352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2349-L2352)

```clojure
(def *ns* …)
```

The current namespace at run time: the symbol `user`, as in a JVM program started
through `-main`. Namespaces are their symbols natively.

### `ns-name`

**defn** · `public` · [lines 2354–2357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2354-L2357)

```clojure
(defn ns-name [n])
```

Returns the name symbol of namespace `n`; natively a namespace is its symbol.

### `gensym`

**defn** · `public` · [lines 2359–2365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2359-L2365)

```clojure
(defn gensym [])
(defn gensym [prefix])
```

Returns a fresh symbol named `prefix` (default `G__`) followed by a number
unique within the running program.

The numbering differs from the JVM's; only uniqueness and the prefix match.

### `subs`

**defn** · `public` · [lines 2367–2375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2367-L2375)

```clojure
(defn subs [s start])
(defn subs [s start end])
```

Returns the substring of string `s` from `start` (inclusive) to `end`
(exclusive, default the end of `s`).

Offsets count UTF-16 units, as on the JVM (#322); a bound inside a character
outside the BMP keeps its surrogate half. Offsets out of range are fatal, where
the JVM throws StringIndexOutOfBoundsException.

**Used by** (17): `group-digits` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L603](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L603)), `radix-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L652)), `scan-chars` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L677)), `directive-at` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L695)), `pad-text` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L722)), `format` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L746](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L746)), `host-substring` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L924)), `__cljn-host-lastIndexOf-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L991)), `__cljn-host-regionMatches-4` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1019](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1019)), `simple-class-name` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1824)), `__cljn-host-nextToken-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2852)), `append-escaped` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3742](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3742)) and 5 more  
**Calls** (1): [`range`](clojure-native-cli-src-core_compiled_clj)  

### `pr-str`

**defn** · `public` · [lines 2377–2387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2377-L2387)

```clojure
(defn pr-str [])
(defn pr-str [x])
(defn pr-str [x & more])
```

Returns the `pr` form of the arguments as one string, separated by spaces.

Eager. Strings are quoted with escapes and characters printed by name at every
level, as on the JVM (#350); `*print-readably*` is not supported.

**Used by** (2): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L91)), `print-method` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2401))  

### `print-method`

**defmulti** · `public` · [lines 2397–2406](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2397-L2406)

```clojure
(defmulti print-method …)
```

Writes the printed form of `x` to the java.io.Writer `writer`; returns nil.

Dispatches on `(class x)`, so a record dispatches on its record name. pr, prn,
print, println, pr-str and str call it eagerly for every record and host object
they print, including those inside collections; the :default method writes the
native form. Unlike the JVM, other values (numbers, strings, collections) never
call it, and `*print-readably*`, `print-dup` and `:type` metadata dispatch are
not supported.

**Used by** (2): `print-method :default` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2408)), `print-with-method` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2412))  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`pr-str`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `print-method :default`

**defmethod** · `public` · [lines 2408–2409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2408-L2409)

```clojure
(defmethod print-method :default …)
```

*undocumented.*

**Calls** (1): [`print-method`](clojure-native-cli-src-core_compiled_clj)  

### `print-with-method`

**defn-** · `private` · [lines 2411–2416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2411-L2416)

```clojure
(defn- print-with-method [x])
```

Returns the text `(print-method x w)` writes to a fresh string Writer.

**Used by** (1): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2418))  
**Calls** (1): [`print-method`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-record-field`

**defn** · `public` · [lines 2420–2428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2420-L2428)

```clojure
(defn __cljn-record-field [r k])
```

`(.field r)` for a field `k` (a keyword) declared by some record of the
program: the value of that field of record `r`. A value that is not a record
with that field throws `ex-info` with `{:kind :unsupported-host-call}`, where
the JVM throws IllegalArgumentException.

**Calls** (3): [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`record?`](clojure-native-cli-src-core_compiled_clj)  

### `output-stream-write!`

**defn-** · `private` · [lines 2436–2447](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2436-L2447)

```clojure
(defn- output-stream-write! [out x])
```

Writes `x` to native byte output stream `out` (#413): byte array `x` as is, an
integer as the byte `(mod x 256)` as java.io.OutputStream.write(int) does, and
a string or character as its UTF-8 bytes, for the OutputStreamWriter view.
Returns nil; other arguments throw `:unsupported-host-call`.

**Used by** (1): `__cljn-host-write-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2453))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-write-1`

**defn** · `public` · [lines 2449–2464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2449-L2464)

```clojure
(defn __cljn-host-write-1 [w x])
```

`(.write writer x)` on a java.io.Writer: writes string `x`, or the character
`x` given as a character or an integer code; returns nil. On a
ByteArrayOutputStream, or an OutputStreamWriter over one, see
`output-stream-write!` (#413): an integer is a byte there, even through the
writer view. On a WritableByteChannel, see `channel-write!` (#422). Another receiver or argument throws `ex-info` with `{:kind
:unsupported-host-call}`, where the JVM throws IllegalArgumentException.

**Calls** (6): [`byte`](clojure-native-cli-src-core_compiled_clj), [`channel-write!`](clojure-native-cli-src-core_compiled_clj), [`ex-info`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`output-stream-write!`](clojure-native-cli-src-core_compiled_clj), [`writable-channel?`](clojure-native-cli-src-core_compiled_clj)  

### `piped-input?`

**defn-** · `private` · [lines 2473–2476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2473-L2476)

```clojure
(defn- piped-input? [x])
```

Whether `x` is a java.io.PipedInputStream host object.

**Used by** (5): `native-input` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2502)), `input-stream?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2513)), `__cljn-host-connect-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2554)), `__cljn-host-close-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2920)), `__cljn-closeable-instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3052](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3052))  

### `pipe-error`

**defn-** · `private` · [lines 2478–2481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2478-L2481)

```clojure
(defn- pipe-error [message])
```

Throws java.io.IOException with `message`, as the JVM pipe does.

**Used by** (2): `piped-source!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2492)), `__cljn-host-connect-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2555))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `piped-source!`

**defn-** · `private` · [lines 2483–2497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2483-L2497)

```clojure
(defn- piped-source! [in])
```

The byte input stream behind PipedInputStream `in`. The first read takes the
bytes written to the connected output so far: with one thread, the writer of
`piped-input-stream` has finished by then, while a JVM reader would block for
later writes. An unconnected or closed pipe throws IOException.

**Used by** (1): `native-input` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2502))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`pipe-error`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `native-input`

**defn-** · `private` · [lines 2499–2502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2499-L2502)

```clojure
(defn- native-input [in])
```

The native byte input stream that input stream `in` reads from.

**Used by** (2): `read-byte!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2524)), `remaining-bytes!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2534))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`piped-input?`](clojure-native-cli-src-core_compiled_clj), [`piped-source!`](clojure-native-cli-src-core_compiled_clj)  

### `pushback-input?`

**defn-** · `private` · [lines 2504–2507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2504-L2507)

```clojure
(defn- pushback-input? [x])
```

Whether `x` is a java.io.PushbackInputStream host object.

**Used by** (6): `input-stream?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2513)), `read-byte!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2519)), `remaining-bytes!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2530)), `__cljn-host-unread-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2908](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2908)), `__cljn-host-close-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2919)), `__cljn-closeable-instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3052](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3052))  

### `input-stream?`

**defn-** · `private` · [lines 2509–2513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2509-L2513)

```clojure
(defn- input-stream? [x])
```

Whether `x` is a java.io.InputStream view: a native byte input stream, a
PushbackInputStream or a PipedInputStream.

**Used by** (4): `__cljn-host-new-PushbackInputStream-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2892](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2892)), `__cljn-host-read-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2900)), `__cljn-host-new-InputStreamReader-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2938)), `__cljn-host-Channels-newChannel-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3062))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`piped-input?`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj)  

### `read-byte!`

**defn-** · `private` · [lines 2515–2525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2515-L2525)

```clojure
(defn- read-byte! [in])
```

The next byte (0..255) of input stream `in`, or -1 at its end; pushed-back
bytes come first.

**Used by** (1): `__cljn-host-read-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2900))  
**Calls** (6): [`byte`](clojure-native-cli-src-core_compiled_clj), [`native-input`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `remaining-bytes!`

**defn-** · `private` · [lines 2527–2534](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2527-L2534)

```clojure
(defn- remaining-bytes! [in])
```

A vector of the bytes (0..255) left in input stream `in`, consuming them.

**Used by** (1): `__cljn-host-new-InputStreamReader-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2939))  
**Calls** (4): [`into`](clojure-native-cli-src-core_compiled_clj), [`native-input`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-PipedInputStream-0`

**defn** · `public` · [lines 2536–2540](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2536-L2540)

```clojure
(defn __cljn-host-new-PipedInputStream-0 [])
```

`(PipedInputStream.)`: an unconnected pipe; see `piped-source!` for how it
reads without a second thread (#432).

### `__cljn-host-new-PipedOutputStream-0`

**defn** · `public` · [lines 2542–2546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2542-L2546)

```clojure
(defn __cljn-host-new-PipedOutputStream-0 [])
```

`(PipedOutputStream.)`: a new native byte output stream, without the JVM's
1024-byte pipe buffer, so writes never block (#432).

**Calls** (1): [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-connect-1`

**defn** · `public` · [lines 2548–2556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2548-L2556)

```clojure
(defn __cljn-host-connect-1 [in out])
```

`(.connect in out)`: connects PipedInputStream `in` to output stream `out` and
returns nil. A connected pipe throws IOException `Already connected`; other
arguments throw `:unsupported-host-call`.

**Calls** (4): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`pipe-error`](clojure-native-cli-src-core_compiled_clj), [`piped-input?`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getBytes-0`

**defn** · `public` · [lines 2558–2562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2558-L2562)

```clojure
(defn __cljn-host-getBytes-0 [s])
```

`(.getBytes s)`: the UTF-8 bytes of string `s`, the JVM default charset since
JDK 18. Other receivers throw `:unsupported-host-call`.

**Used by** (1): `__cljn-host-getBytes-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2565))  
**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getBytes-1`

**defn** · `public` · [lines 2564–2570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2564-L2570)

```clojure
(defn __cljn-host-getBytes-1 [s charset])
```

`(.getBytes s charset)`: see `__cljn-host-getBytes-0`; `charset` must be UTF-8,
by name or as a Charset value (#452); other charsets throw
`:unsupported-host-call` (#432).

**Calls** (2): [`__cljn-host-getBytes-0`](clojure-native-cli-src-core_compiled_clj), [`url-utf-8!`](clojure-native-cli-src-core_compiled_clj)  

### `byte-octet`

**defn-** · `private` · [lines 2577–2580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2577-L2580)

```clojure
(defn- byte-octet [x])
```

The octet 0..255 of the low 8 bits of number `x`, as Number.byteValue keeps.

**Used by** (2): `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2591)), `aset` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2629))  

### `byte-array`

**defn** · `public` · [lines 2582–2599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2582-L2599)

```clojure
(defn byte-array [size-or-coll])
(defn byte-array [size init])
```

Returns a new mutable byte array. `(byte-array size)` holds `size` zero bytes;
`(byte-array coll)` the low 8 bits of each number of `coll`; `(byte-array size
init)` `size` copies of number `init`, or the first `size` items of collection
`init` followed by zeros. Eager, O(n). A negative size throws
`:unsupported-host-call`, where the JVM throws NegativeArraySizeException.

**Used by** (2): `bytes` in [io.clj](examples-protobuffer-jvm-cljn-io_clj) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L7)), `response-bytes` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/service.clj#L49))  
**Calls** (8): [`byte`](clojure-native-cli-src-core_compiled_clj), [`byte-octet`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`number?`](clojure-native-cli-src-core_compiled_clj), [`repeat`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `byte-index!`

**defn-** · `private` · [lines 2601–2608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2601-L2608)

```clojure
(defn- byte-index! [bs i])
```

Throws ArrayIndexOutOfBoundsException with the JVM's message unless integer
`i` indexes byte array `bs`.

**Used by** (2): `aget` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2617](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2617)), `aset` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2628))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `aget`

**defn** · `public` · [lines 2610–2619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2610-L2619)

```clojure
(defn aget [array i])
```

Returns item `i` of byte array `array` as a signed java.lang.Byte. An index
outside the array throws ArrayIndexOutOfBoundsException; any other array type
throws `:unsupported-host-call`, as byte arrays are the only native arrays.
O(1).

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`byte-index!`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `aset`

**defn** · `public` · [lines 2621–2631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2621-L2631)

```clojure
(defn aset [array i v])
```

Stores Byte `v` at index `i` of byte array `array` in place and returns `v`.
An index outside the array throws ArrayIndexOutOfBoundsException. As the JVM's
reflective call, a non-Byte value (such as a long) throws, here
`:unsupported-host-call`; so does any other array type. O(1).

**Calls** (5): [`__cljn-byte?`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`byte-index!`](clojure-native-cli-src-core_compiled_clj), [`byte-octet`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `alength`

**defn** · `public` · [lines 2633–2637](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2633-L2637)

```clojure
(defn alength [array])
```

Returns the number of items of byte array `array`; any other value throws
`:unsupported-host-call`. O(1).

**Used by** (2): `byte-count` in [io.clj](examples-protobuffer-jvm-cljn-io_clj) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/io.clj#L21)), `write-response!` in [service.clj](examples-protobuffer-jvm-cljn-pedestal-service_clj) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/service.clj#L79))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `decode-utf-8`

**defn-** · `private` · [lines 2639–2643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2639-L2643)

```clojure
(defn- decode-utf-8 [bs])
```

The string of byte array `bs` decoded as UTF-8, malformed input replaced by
U+FFFD as `new String(bytes, UTF_8)` does.

**Used by** (2): `__cljn-host-new-String-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2651)), `__cljn-host-new-String-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2663](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2663))  
**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`utf8-decode-replacing`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-String-1`

**defn** · `public` · [lines 2645–2653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2645-L2653)

```clojure
(defn __cljn-host-new-String-1 [x])
```

`(String. x)`: byte array `x` decoded as UTF-8 (the JVM default charset), with
malformed input replaced by U+FFFD, or a string `x` itself. Other values throw
`:unsupported-host-call`.

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`decode-utf-8`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-String-2`

**defn** · `public` · [lines 2655–2666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2655-L2666)

```clojure
(defn __cljn-host-new-String-2 [bs charset])
```

`(String. bytes charset)`: byte array `bytes` decoded with UTF-8 `charset`, a
name or a Charset value, with malformed input replaced by U+FFFD. Another
charset name throws UnsupportedEncodingException with the name as message, as
the JVM does only for names it does not support.

**Calls** (5): [`byte`](clojure-native-cli-src-core_compiled_clj), [`decode-utf-8`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`utf-8-charset?`](clojure-native-cli-src-core_compiled_clj)  

### `base64-alphabet`

**def** · `private` · [lines 2668–2669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2668-L2669)

```clojure
(def base64-alphabet …)
```

ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/

**Used by** (1): `base64-encode-unit` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2687](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2687))  

### `__cljn-host-Base64-getEncoder-0`

**defn** · `public` · [lines 2671–2674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2671-L2674)

```clojure
(defn __cljn-host-Base64-getEncoder-0 [])
```

`(Base64/getEncoder)`: the basic Base64 encoder, with padding (RFC 4648).

### `__cljn-host-Base64-getDecoder-0`

**defn** · `public` · [lines 2676–2679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2676-L2679)

```clojure
(defn __cljn-host-Base64-getDecoder-0 [])
```

`(Base64/getDecoder)`: the basic Base64 decoder (RFC 4648).

### `base64-encode-unit`

**defn-** · `private` · [lines 2681–2692](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2681-L2692)

```clojure
(defn- base64-encode-unit [out bs i k])
```

Appends to vector `out` the four ASCII codes encoding the `k` (1..3) octets of
byte array `bs` at index `i`, padded with `=` (61).

**Used by** (1): `__cljn-host-encode-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2703))  
**Calls** (2): [`base64-alphabet`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-encode-1`

**defn** · `public` · [lines 2694–2705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2694-L2705)

```clojure
(defn __cljn-host-encode-1 [encoder bs])
```

`(.encode encoder bs)`: a new byte array with the basic Base64 encoding of byte
array `bs`, padded with `=`. Eager, O(n). Other receivers or arguments throw
`:unsupported-host-call`.

**Calls** (4): [`base64-encode-unit`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`min`](clojure-native-cli-src-core_compiled_clj)  

### `base64-error`

**defn-** · `private` · [lines 2707–2710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2707-L2710)

```clojure
(defn- base64-error [message])
```

Throws IllegalArgumentException with the JDK Base64 decoder's `message`.

**Used by** (4): `base64-illegal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2730](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2730)), `base64-padding-end` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2739](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2739)), `base64-flush` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2751)), `__cljn-host-decode-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2798))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `base64-value`

**defn-** · `private` · [lines 2712–2722](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2712-L2722)

```clojure
(defn- base64-value [b])
```

The sextet of ASCII code `b` in the basic alphabet, -2 for `=`, or -1.

**Used by** (1): `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2769))  

### `base64-illegal`

**defn-** · `private` · [lines 2724–2731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2724-L2731)

```clojure
(defn- base64-illegal [b])
```

Throws the error of illegal input byte `b` (0..255), named in signed
lowercase hex as the JDK's Integer.toString(b, 16).

**Used by** (1): `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2773))  
**Calls** (4): [`base64-error`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`format`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj)  

### `base64-padding-end`

**defn-** · `private` · [lines 2733–2742](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2733-L2742)

```clojure
(defn- base64-padding-end [src sp shift])
```

The index after the `=` padding that ends a unit at index `sp` (just past the
first `=`) with `shift` bits pending, as the JDK decoder accepts it; a lone
`=` after two sextets or a `=` opening a unit throws.

**Used by** (1): `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2771))  
**Calls** (3): [`base64-error`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`not=`](clojure-native-cli-src-core_compiled_clj)  

### `base64-flush`

**defn-** · `private` · [lines 2744–2752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2744-L2752)

```clojure
(defn- base64-flush [out bits shift])
```

Appends to `out` the octets left in `bits` when decoding stops with `shift`;
a unit with a single sextet throws.

**Used by** (1): `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2767](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2767))  
**Calls** (1): [`base64-error`](clojure-native-cli-src-core_compiled_clj)  

### `base64-emit`

**defn-** · `private` · [lines 2754–2757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2754-L2757)

```clojure
(defn- base64-emit [out bits])
```

Appends the three octets of the 24-bit unit `bits` to `out`.

**Used by** (1): `base64-decode-octets` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2774))  

### `base64-decode-octets`

**defn-** · `private` · [lines 2759–2776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2759-L2776)

```clojure
(defn- base64-decode-octets [src])
```

Decodes vector `src` of input bytes (0..255) as the JDK basic decoder:
returns `[octets end]`, where `end` is the index after the last consumed byte
(padding included). Illegal bytes and malformed padding throw.

**Used by** (1): `__cljn-host-decode-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2799](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2799))  
**Calls** (8): [`base64-emit`](clojure-native-cli-src-core_compiled_clj), [`base64-flush`](clojure-native-cli-src-core_compiled_clj), [`base64-illegal`](clojure-native-cli-src-core_compiled_clj), [`base64-padding-end`](clojure-native-cli-src-core_compiled_clj), [`base64-value`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `base64-source`

**defn-** · `private` · [lines 2778–2784](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2778-L2784)

```clojure
(defn- base64-source [x])
```

The input bytes (0..255) of `.decode` argument `x`: a byte array, or a
string encoded as ISO-8859-1 (other characters become `?`); nil otherwise.

**Used by** (1): `__cljn-host-decode-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2793))  
**Calls** (1): [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-decode-1`

**defn** · `public` · [lines 2786–2802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2786-L2802)

```clojure
(defn __cljn-host-decode-1 [decoder x])
```

`(.decode decoder x)`: a new byte array decoded from the basic Base64 byte
array or string `x`, padding optional. Input of one byte, an illegal byte,
malformed padding or bytes after the padding throw IllegalArgumentException
with the JDK's message. Eager, O(n). Other receivers or arguments throw
`:unsupported-host-call`.

**Calls** (5): [`base64-decode-octets`](clojure-native-cli-src-core_compiled_clj), [`base64-error`](clojure-native-cli-src-core_compiled_clj), [`base64-source`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-StringTokenizer-2`

**defn** · `public` · [lines 2806–2814](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2806-L2814)

```clojure
(defn __cljn-host-new-StringTokenizer-2 [s delims])
```

`(StringTokenizer. s delims)`: a tokenizer over string `s` whose delimiters
are the UTF-16 units of string `delims`; a host object with slots `[s
delimiter-set position]`. Delimiters are never returned as tokens. Other
arguments throw `:unsupported-host-call`.

**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj)  

### `tokenizer-skip`

**defn-** · `private` · [lines 2816–2824](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2816-L2824)

```clojure
(defn- tokenizer-skip [s delims i in?])
```

The first index at or after `i` of string `s` whose unit is (when `in?`) or
is not (when not `in?`) in set `delims`, or the length of `s`.

**Used by** (2): `tokenizer-start` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2832](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2832)), `__cljn-host-nextToken-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2850](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2850))  

### `tokenizer-start`

**defn-** · `private` · [lines 2826–2834](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2826-L2834)

```clojure
(defn- tokenizer-start [t member])
```

The index of the next token of StringTokenizer `t` for host member `member`,
or the length of its string when no token remains; other receivers throw
`:unsupported-host-call`.

**Used by** (2): `__cljn-host-hasMoreTokens-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2839](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2839)), `__cljn-host-nextToken-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2846))  
**Calls** (3): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`tokenizer-skip`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-hasMoreTokens-0`

**defn** · `public` · [lines 2836–2839](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2836-L2839)

```clojure
(defn __cljn-host-hasMoreTokens-0 [t])
```

`(.hasMoreTokens t)`: whether StringTokenizer `t` has another token.

**Calls** (1): [`tokenizer-start`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-nextToken-0`

**defn** · `public` · [lines 2841–2852](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2841-L2852)

```clojure
(defn __cljn-host-nextToken-0 [t])
```

`(.nextToken t)`: the next token of StringTokenizer `t`, a maximal run of
non-delimiter units, advancing past it; with no token left, throws
NoSuchElementException without a message.

**Calls** (5): [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj), [`tokenizer-skip`](clojure-native-cli-src-core_compiled_clj), [`tokenizer-start`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-MapEntry-2`

**defn** · `public` · [lines 2854–2859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2854-L2859)

```clojure
(defn __cljn-host-new-MapEntry-2 [k v])
```

`(MapEntry. k v)`: the native map entry `[k v]`, a two-item vector as map
entries are natively (RUNTIME_SPEC), so `key` and `val` read it. Unlike the
JVM, its class is the vector class and `map-entry?` is not provided.

**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`key`](clojure-native-cli-src-core_compiled_clj), [`val`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-ByteArrayInputStream-1`

**defn** · `public` · [lines 2861–2865](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2861-L2865)

```clojure
(defn __cljn-host-new-ByteArrayInputStream-1 [b])
```

`(ByteArrayInputStream. b)`: a native byte input stream over byte array `b`.
Another argument throws `:unsupported-host-call`.

**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-ByteArrayOutputStream-0`

**defn** · `public` · [lines 2867–2870](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2867-L2870)

```clojure
(defn __cljn-host-new-ByteArrayOutputStream-0 [])
```

`(ByteArrayOutputStream.)`: a new native byte output stream.

**Calls** (1): [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-ByteArrayOutputStream-1`

**defn** · `public` · [lines 2872–2881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2872-L2881)

```clojure
(defn __cljn-host-new-ByteArrayOutputStream-1 [size])
```

`(ByteArrayOutputStream. size)`: a new native byte output stream; `size` is
only validated. A negative size throws IllegalArgumentException, as on the
JVM, and a non-integer `:unsupported-host-call`.

**Calls** (4): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-toByteArray-0`

**defn** · `public` · [lines 2883–2886](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2883-L2886)

```clojure
(defn __cljn-host-toByteArray-0 [out])
```

`(.toByteArray out)`: the bytes written so far to byte output stream `out`.

**Calls** (2): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-PushbackInputStream-1`

**defn** · `public` · [lines 2888–2894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2888-L2894)

```clojure
(defn __cljn-host-new-PushbackInputStream-1 [in])
```

`(PushbackInputStream. in)`: a stream reading input stream `in` that can push
one byte back.

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`input-stream?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-read-0`

**defn** · `public` · [lines 2896–2900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2896-L2900)

```clojure
(defn __cljn-host-read-0 [in])
```

`(.read in)`: the next byte (0..255) of input stream `in`, or -1 at its end.
Other receivers throw `:unsupported-host-call`.

**Calls** (5): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`input-stream?`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`read-byte!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-unread-1`

**defn** · `public` · [lines 2902–2911](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2902-L2911)

```clojure
(defn __cljn-host-unread-1 [in b])
```

`(.unread in b)`: pushes byte `(mod b 256)` back into PushbackInputStream `in`.
Its buffer holds one byte, as by default on the JVM: a second unread before a
read throws java.io.IOException `Push back buffer is full`.

**Calls** (6): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-close-0`

**defn** · `public` · [lines 2913–2924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2913-L2924)

```clojure
(defn __cljn-host-close-0 [x])
```

`(.close x)`: closes a native stream or writer, or the stream under a
PushbackInputStream or a channel (#422); returns nil. Other receivers throw
`:unsupported-host-call`.

**Calls** (5): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`piped-input?`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj), [`readable-channel?`](clojure-native-cli-src-core_compiled_clj), [`writable-channel?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-flush-0`

**defn** · `public` · [lines 2926–2929](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2926-L2929)

```clojure
(defn __cljn-host-flush-0 [w])
```

`(.flush w)`: flushes writer or output stream `w`; returns nil.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-InputStreamReader-2`

**defn** · `public` · [lines 2931–2940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2931-L2940)

```clojure
(defn __cljn-host-new-InputStreamReader-2 [in charset])
```

`(InputStreamReader. in charset)`: a reader over the rest of input stream `in`
decoded as UTF-8, malformed input replaced by U+FFFD as on the JVM. The bytes
are read eagerly into a native string reader. Charsets other than UTF-8
throw `:unsupported-host-call`.

**Used by** (1): `__cljn-host-new-InputStreamReader-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2943](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2943))  
**Calls** (6): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`input-stream?`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`remaining-bytes!`](clojure-native-cli-src-core_compiled_clj), [`url-utf-8!`](clojure-native-cli-src-core_compiled_clj), [`utf8-decode-replacing`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-InputStreamReader-1`

**defn** · `public` · [lines 2942–2946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2942-L2946)

```clojure
(defn __cljn-host-new-InputStreamReader-1 [in])
```

`(InputStreamReader. in)`: see `__cljn-host-new-InputStreamReader-2`; the
default charset is UTF-8, as on JDK 18 and later.

**Calls** (1): [`__cljn-host-new-InputStreamReader-2`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-PushbackReader-1`

**defn** · `public` · [lines 2948–2952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2948-L2952)

```clojure
(defn __cljn-host-new-PushbackReader-1 [r])
```

`(PushbackReader. r)`: native reader `r` itself, which already supports
pushing one character back.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-OutputStreamWriter-2`

**defn** · `public` · [lines 2954–2960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2954-L2960)

```clojure
(defn __cljn-host-new-OutputStreamWriter-2 [out charset])
```

`(OutputStreamWriter. out charset)`: byte output stream `out` itself, whose
text writes (`*out*` bindings, `.write`) append UTF-8, so the writer has no
buffer of its own. Charsets other than UTF-8 throw `:unsupported-host-call`.

**Used by** (1): `__cljn-host-new-OutputStreamWriter-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2963](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2963))  
**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`url-utf-8!`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-OutputStreamWriter-1`

**defn** · `public` · [lines 2962–2966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2962-L2966)

```clojure
(defn __cljn-host-new-OutputStreamWriter-1 [out])
```

`(OutputStreamWriter. out)`: see `__cljn-host-new-OutputStreamWriter-2`, in
UTF-8.

**Calls** (1): [`__cljn-host-new-OutputStreamWriter-2`](clojure-native-cli-src-core_compiled_clj)  

### `byte-buffer?`

**defn-** · `private` · [lines 2973–2976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2973-L2976)

```clojure
(defn- byte-buffer? [x])
```

Whether `x` is a java.nio.ByteBuffer host object.

**Used by** (3): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1162)), `__cljn-host-capacity-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1171)), `buffer-member` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2997](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2997))  

### `writable-channel?`

**defn-** · `private` · [lines 2978–2981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2978-L2981)

```clojure
(defn- writable-channel? [x])
```

Whether `x` is a channel from `Channels/newChannel` over an output stream.

**Used by** (4): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2432)), `__cljn-host-write-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2459](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2459)), `__cljn-host-close-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2921](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2921)), `__cljn-closeable-instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3053))  

### `readable-channel?`

**defn-** · `private` · [lines 2983–2986](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2983-L2986)

```clojure
(defn- readable-channel? [x])
```

Whether `x` is a channel from `Channels/newChannel` over an input stream.

**Used by** (4): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2432)), `__cljn-host-close-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2921](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2921)), `__cljn-closeable-instance?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3053)), `__cljn-host-Channels-newInputStream-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3071](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3071))  

### `byte-buffer-of`

**defn-** · `private` · [lines 2988–2991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2988-L2991)

```clojure
(defn- byte-buffer-of [b])
```

A ByteBuffer over byte array `b`, positioned at 0 with its whole size as limit.

**Used by** (2): `__cljn-host-ByteBuffer-wrap-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3003](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3003)), `__cljn-host-ByteBuffer-allocate-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3013))  
**Calls** (1): [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `buffer-member`

**defn-** · `private` · [lines 2993–2997](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2993-L2997)

```clojure
(defn- buffer-member [bb i member])
```

Slot `i` of ByteBuffer `bb` for member `member`; other receivers throw
`:unsupported-host-call`.

**Used by** (4): `__cljn-host-position-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3018)), `__cljn-host-limit-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3023)), `__cljn-host-remaining-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3028](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3028)), `channel-write!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3040](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3040))  
**Calls** (2): [`byte-buffer?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-ByteBuffer-wrap-1`

**defn** · `public` · [lines 2999–3003](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2999-L3003)

```clojure
(defn __cljn-host-ByteBuffer-wrap-1 [b])
```

`(ByteBuffer/wrap b)`: a buffer over byte array `b` (shared, as on the JVM,
though native byte arrays are immutable).

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`byte-buffer-of`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-ByteBuffer-allocate-1`

**defn** · `public` · [lines 3005–3013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3005-L3013)

```clojure
(defn __cljn-host-ByteBuffer-allocate-1 [n])
```

`(ByteBuffer/allocate n)`: a buffer of `n` zero bytes. A negative `n` throws
IllegalArgumentException with the JVM message.

**Calls** (6): [`byte-buffer-of`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`neg?`](clojure-native-cli-src-core_compiled_clj), [`repeat`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-position-0`

**defn** · `public` · [lines 3015–3018](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3015-L3018)

```clojure
(defn __cljn-host-position-0 [bb])
```

`(.position bb)`: the index of the next byte ByteBuffer `bb` gives.

**Calls** (3): [`buffer-member`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-limit-0`

**defn** · `public` · [lines 3020–3023](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3020-L3023)

```clojure
(defn __cljn-host-limit-0 [bb])
```

`(.limit bb)`: the index after the last byte ByteBuffer `bb` gives.

**Calls** (2): [`buffer-member`](clojure-native-cli-src-core_compiled_clj), [`byte`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-remaining-0`

**defn** · `public` · [lines 3025–3028](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3025-L3028)

```clojure
(defn __cljn-host-remaining-0 [bb])
```

`(.remaining bb)`: the bytes left between position and limit of `bb`.

**Used by** (1): `__cljn-host-hasRemaining-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3033))  
**Calls** (1): [`buffer-member`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-hasRemaining-0`

**defn** · `public` · [lines 3030–3033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3030-L3033)

```clojure
(defn __cljn-host-hasRemaining-0 [bb])
```

`(.hasRemaining bb)`: whether ByteBuffer `bb` has bytes left.

**Calls** (2): [`__cljn-host-remaining-0`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj)  

### `channel-write!`

**defn-** · `private` · [lines 3035–3045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3035-L3045)

```clojure
(defn- channel-write! [channel bb])
```

`(.write channel bb)` on a WritableByteChannel: writes the remaining bytes of
ByteBuffer `bb` to the channel's stream, moves `bb`'s position to its limit
and returns the number of bytes written.

**Used by** (2): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2432)), `__cljn-host-write-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2454))  
**Calls** (2): [`buffer-member`](clojure-native-cli-src-core_compiled_clj), [`subvec`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-closeable-instance?`

**defn** · `public` · [lines 3047–3053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3047-L3053)

```clojure
(defn __cljn-closeable-instance? [x])
```

Internal: `(instance? java.io.Closeable x)` (#431): true for native streams,
readers and writers, PushbackInputStream and PipedInputStream objects and
channels.

**Calls** (5): [`instance?`](clojure-native-cli-src-core_compiled_clj), [`piped-input?`](clojure-native-cli-src-core_compiled_clj), [`pushback-input?`](clojure-native-cli-src-core_compiled_clj), [`readable-channel?`](clojure-native-cli-src-core_compiled_clj), [`writable-channel?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Channels-newChannel-1`

**defn** · `public` · [lines 3055–3064](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3055-L3064)

```clojure
(defn __cljn-host-Channels-newChannel-1 [stream])
```

`(Channels/newChannel stream)`: a writable channel over native byte output
stream `stream`, or a readable channel over input stream `stream`.

**Calls** (3): [`byte`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`input-stream?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Channels-newInputStream-1`

**defn** · `public` · [lines 3066–3073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3066-L3073)

```clojure
(defn __cljn-host-Channels-newInputStream-1 [channel])
```

`(Channels/newInputStream channel)`: the input stream under a readable
channel from `Channels/newChannel`, read from its current position; the JVM
returns a new stream over the channel.

**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`readable-channel?`](clojure-native-cli-src-core_compiled_clj)  

### `boolean`

**defn** · `public` · [lines 3075–3078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3075-L3078)

```clojure
(defn boolean [x])
```

Returns true when `x` is truthy and false for nil and false.

**Used by** (3): `__cljn-host-Boolean-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1762)), `boolean?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3081](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3081)), `compare-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3395))  

### `boolean?`

**defn** · `public` · [lines 3080–3083](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3080-L3083)

```clojure
(defn boolean? [x])
```

Returns true when `x` is the boolean `true` or `false`.

**Used by** (1): `__cljn-host-Boolean-valueOf-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1766))  
**Calls** (1): [`boolean`](clojure-native-cli-src-core_compiled_clj)  

### `simple-keyword?`

**defn** · `public` · [lines 3085–3088](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3085-L3088)

```clojure
(defn simple-keyword? [x])
```

Returns true when `x` is a keyword without a namespace.

### `ident?`

**defn** · `public` · [lines 3090–3093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3090-L3093)

```clojure
(defn ident? [x])
```

Returns true when `x` is a keyword or a symbol.

**Used by** (4): `__cljn-host-getName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1913](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1913)), `slf4j-logger-name` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2175)), `simple-ident?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3098)), `qualified-ident?` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3103))  

### `simple-ident?`

**defn** · `public` · [lines 3095–3098](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3095-L3098)

```clojure
(defn simple-ident? [x])
```

Returns true when `x` is a keyword or symbol without a namespace.

**Calls** (1): [`ident?`](clojure-native-cli-src-core_compiled_clj)  

### `qualified-ident?`

**defn** · `public` · [lines 3100–3103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3100-L3103)

```clojure
(defn qualified-ident? [x])
```

Returns true when `x` is a keyword or symbol with a namespace.

**Calls** (2): [`ident?`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `simple-symbol?`

**defn** · `public` · [lines 3105–3108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3105-L3108)

```clojure
(defn simple-symbol? [x])
```

Returns true when `x` is a symbol without a namespace.

### `qualified-symbol?`

**defn** · `public` · [lines 3110–3113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3110-L3113)

```clojure
(defn qualified-symbol? [x])
```

Returns true when `x` is a symbol with a namespace.

**Calls** (1): [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `qualified-keyword?`

**defn** · `public` · [lines 3115–3118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3115-L3118)

```clojure
(defn qualified-keyword? [x])
```

Returns true when `x` is a keyword with a namespace.

**Calls** (1): [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `array-map`

**defn** · `public` · [lines 3120–3129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3120-L3129)

```clojure
(defn array-map [& kvs])
```

Returns a map of the alternating keys and values `kvs`, later keys winning.

Native maps are hash maps; small maps print in insertion order like the JVM's
array maps, but larger ones need not.

### `tap>`

**defn** · `public` · [lines 3131–3135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3131-L3135)

```clojure
(defn tap> [_x])
```

Sends a value to the tap set and returns true. Natively there is no tap set, so
the value is dropped; the JVM returns false only when its queue is full.

### `not=`

**defn** · `public` · [lines 3137–3149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3137-L3149)

```clojure
(defn not= [_])
(defn not= [x y])
(defn not= [x y & more])
```

Returns true when the arguments are not all equal: the negation of `=`.

Accepts one or more arguments of any type; `(not= x)` is false, as on the JVM.
Comparison is eager and stops at the first unequal adjacent pair.

**Used by** (4): `check-flags` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L709)), `__cljn-host-Math-floorDiv-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1405)), `base64-padding-end` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2740)), `expand-replacement` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3766))  
**Calls** (1): [`type`](clojure-native-cli-src-core_compiled_clj)  

### `comp`

**defn** · `public` · [lines 3151–3166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3151-L3166)

```clojure
(defn comp [])
(defn comp [f])
(defn comp [f g])
(defn comp [f g & fs])
```

Returns the composition of `fs`, applied right to left.

With no function it returns `identity` and with one it returns that function.
The rightmost function receives every argument of a call, as on the JVM; zero
to three arguments avoid `apply`.

**Used by** (2): `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L113)), `(top level)` in [reader-resolution-export.clj](scripts-reader-resolution-export_clj) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/reader-resolution-export.clj#L5))  

### `identity`

**defn** · `public` · [lines 3168–3170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3168-L3170)

```clojure
(defn identity [x])
```

Returns `x` unchanged.

### `second`

**defn** · `public` · [lines 3172–3174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3172-L3174)

```clojure
(defn second [coll])
```

Returns the second item of `coll`, or nil when it is absent.

### `last`

**defn** · `public` · [lines 3176–3181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3176-L3181)

```clojure
(defn last [coll])
```

Eagerly traverses `coll` and returns its final item, or nil when empty.

### `concat`

**defn** · `public` · [lines 3183–3192](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3183-L3192)

```clojure
(defn concat [])
(defn concat [a])
(defn concat [a b])
(defn concat [a b & more])
```

Returns a seq of the items of every collection in order.

Eager (the JVM's is lazy); accepts any number of collections, nil or empty
ones contributing nothing. The last collection is copied into a list first,
because native `cons` onto a vector drops it (#287).

**Used by** (3): `mapcat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3199)), `partition-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3482](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3482)), `partial` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3529))  
**Calls** (2): [`into`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `mapcat`

**defn** · `public` · [lines 3194–3199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3194-L3199)

```clojure
(defn mapcat [f coll])
```

Eagerly concatenates the collections returned by applying `f` to `coll`.

The result starts as a list and this subset accepts one input collection.

**Used by** (2): `libspec` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L54)), `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L85))  
**Calls** (1): [`concat`](clojure-native-cli-src-core_compiled_clj)  

### `count-if`

**defn** · `public` · [lines 3201–3204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3201-L3204)

```clojure
(defn count-if [pred coll])
```

Eagerly counts items in `coll` for which `pred` is truthy.

### `ex-info`

**defn** · `public` · [lines 3206–3217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3206-L3217)

```clojure
(defn ex-info [msg data])
(defn ex-info [msg data cause])
```

Creates a `clojure.lang.ExceptionInfo` with message `msg`, data map `data` and
optional `cause` (#325). A nil `data` throws IllegalArgumentException, as on
the JVM. The value is a native host object: `type` returns its class, `catch`
of ExceptionInfo, RuntimeException, Exception or Throwable selects it, and
`str` gives `clojure.lang.ExceptionInfo: msg {data}`.

**Used by** (24): `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L111)), `range` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L230)), `subvec` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L268)), `format-integer` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L627](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L627)), `format-arg` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L665](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L665)), `directive-at` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L694)), `check-flags` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L705)), `format` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L740](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L740)), `host-unsupported` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L881)), `host-out-of-bounds` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L890)), `host-negative-size` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1127)), `__cljn-host-new-ExceptionInfo-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1243)) and 12 more  
**Calls** (3): [`class`](clojure-native-cli-src-core_compiled_clj), [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`type`](clojure-native-cli-src-core_compiled_clj)  

### `ex-data`

**defn** · `public` · [lines 3219–3229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3219-L3229)

```clojure
(defn ex-data [e])
```

Returns the data map of an ExceptionInfo, a data map thrown directly as itself,
and nil for other values, including other throwables.

Native runtime errors (for example from `cljn.io`) are thrown as data maps with
a `:kind`, where the JVM throws exceptions of specific classes.

### `ex-message`

**defn** · `public` · [lines 3231–3234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3231-L3234)

```clojure
(defn ex-message [e])
```

Returns the message of throwable `e`, or nil for other values.

**Calls** (1): [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `ex-cause`

**defn** · `public` · [lines 3236–3239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3236-L3239)

```clojure
(defn ex-cause [e])
```

Returns the cause of throwable `e`, or nil for other values.

**Calls** (1): [`throwable?`](clojure-native-cli-src-core_compiled_clj)  

### `read`

**defn** · `public` · [lines 3244–3251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3244-L3251)

```clojure
(defn read [reader])
(defn read [options reader])
```

Reads one object from a string reader. With an options map, an exhausted
reader yields the map's `:eof` value; without one it raises `:invalid-input`.
Incomplete or unsupported syntax raises `:invalid-input`.

### `get-in`

**defn** · `public` · [lines 3255–3267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3255-L3267)

```clojure
(defn get-in [m ks])
(defn get-in [m ks not-found])
```

Returns the value at the key path `ks` in nested associative `m`.

Returns `not-found` (or nil) when a key is absent; an empty path returns `m`.
Lookups use `get`, so they also index vectors by position.

**Used by** (1): `update-in` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3291))  
**Calls** (1): [`key`](clojure-native-cli-src-core_compiled_clj)  

### `assoc-in`

**defn** · `public` · [lines 3269–3277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3269-L3277)

```clojure
(defn assoc-in [m [k & ks] v])
```

Associates `v` at the key path `ks` in nested associative `m`.

Missing levels are created as maps; vectors are updated by index. The path
must contain at least one key.

**Used by** (1): `update-in` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3289))  
**Calls** (1): [`key`](clojure-native-cli-src-core_compiled_clj)  

### `update`

**defn** · `public` · [lines 3279–3284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3279-L3284)

```clojure
(defn update [m k f & args])
```

Returns `m` with the value at `k` replaced by `(apply f old args)`.

`old` is nil when `k` is absent. Supports any number of extra arguments.

**Used by** (3): `__cljn-host-new-AtomicLong-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1926)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L149)), `take!` in [async.clj](stdlib-clojure-core-async_clj) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L218))  

### `update-in`

**defn** · `public` · [lines 3286–3291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3286-L3291)

```clojure
(defn update-in [m ks f & args])
```

Applies `f` with `args` to the value at the key path `ks` in nested `m`.

Missing levels are created as maps, as `assoc-in` does.

**Calls** (3): [`assoc-in`](clojure-native-cli-src-core_compiled_clj), [`get-in`](clojure-native-cli-src-core_compiled_clj), [`key`](clojure-native-cli-src-core_compiled_clj)  

### `merge-with`

**defn** · `public` · [lines 3293–3304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3293-L3304)

```clojure
(defn merge-with [f & maps])
```

Returns the maps merged left to right, combining the values of a key present
in several maps with `(f earlier later)`; nil when every map is nil or there
are none. Eager; a nil map is skipped.

**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`some?`](clojure-native-cli-src-core_compiled_clj)  

### `merge`

**defn** · `public` · [lines 3306–3317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3306-L3317)

```clojure
(defn merge [& maps])
```

Returns a map with the entries of each map in `maps`, later keys winning.

Nil maps are skipped; with no non-nil map the result is nil, as on the JVM.
Eager; copies entries with `assoc`.

**Used by** (2): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L86)), `merge-sort` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3414))  

### `select-keys`

**defn** · `public` · [lines 3319–3324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3319-L3324)

```clojure
(defn select-keys [m ks])
```

Returns a map with the entries of `m` whose keys are in `ks`.

Keys present with nil values are kept; absent keys are omitted.

### `zipmap`

**defn** · `public` · [lines 3326–3334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3326-L3334)

```clojure
(defn zipmap [ks vs])
```

Returns a map pairing each key of `ks` with the value at the same position of `vs`.

Stops at the shorter collection; a repeated key keeps its last value.

**Used by** (1): `repeat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L201))  
**Calls** (1): [`key`](clojure-native-cli-src-core_compiled_clj)  

### `reduce-kv`

**defn** · `public` · [lines 3336–3348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3336-L3348)

```clojure
(defn reduce-kv [f init m])
```

Folds `(f acc k v)` over the entries of map `m`, or the index/value pairs of a vector.

Nil folds to `init`. Map entries follow the map's iteration order; a step
returning `(reduced x)` stops the fold with `x`.

**Used by** (5): `map-entries` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L61)), `reduced` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L129)), `map-invert` in [set.clj](stdlib-clojure-set_clj) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/set.clj#L70)), `walk-entries` in [walk.clj](stdlib-clojure-walk_clj) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/walk.clj#L21)), `stringify-map` in [walk.clj](stdlib-clojure-walk_clj) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/walk.clj#L74))  
**Calls** (3): [`reduced`](clojure-native-cli-src-core_compiled_clj), [`reduced?`](clojure-native-cli-src-core_compiled_clj), [`unreduced`](clojure-native-cli-src-core_compiled_clj)  

### `group-by`

**defn** · `public` · [lines 3350–3359](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3350-L3359)

```clojure
(defn group-by [f coll])
```

Returns a map from each value of `(f x)` to the vector of items `x` that produced it.

Items keep their order inside each group. Eager.

**Calls** (1): [`keep`](clojure-native-cli-src-core_compiled_clj)  

### `sequential?`

**defn** · `public` · [lines 3363–3365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3363-L3365)

```clojure
(defn sequential? [x])
```

Returns true for vectors and native seqs (lists and cons cells).

**Used by** (3): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L88)), `flatten-into` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3449)), `flatten` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3456))  

### `seq`

**defn** · `public` · [lines 3367–3375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3367-L3375)

```clojure
(defn seq [coll])
```

Returns a seq of `coll`, or nil when it is empty or nil.

Supports lists, vectors, sets, strings (their UTF-16 units, #216/#322) and maps and
records (their `[k v]` entries, #316); the result is eager.

**Used by** (31): `dispatch` in [connector.clj](examples-protobuffer-jvm-cljn-pedestal-connector_clj) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L34)), `reduce-vector` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L68)), `reduce` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L92)), `repeat` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L200)), `map-indexed` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L289)), `next` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L297)), `seq-of` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L304)), `keep` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L309)), `drop-last` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L320)), `butlast` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L325)), `drop-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L334)), `take-while` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L343](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L343)) and 19 more  
**Calls** (1): [`empty`](clojure-native-cli-src-core_compiled_clj)  

### `key`

**defn** · `public` · [lines 3377–3381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3377-L3381)

```clojure
(defn key [e])
```

Returns the key of map entry `e`. Entries are `[k v]` vectors natively (there
is no MapEntry type), so any two-item vector is accepted.

**Used by** (18): `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L113)), `(top level)` in [reader-resolution-export.clj](scripts-reader-resolution-export_clj) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/reader-resolution-export.clj#L5)), `builtin-type` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L793)), `with-bindings*` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2109)), `__cljn-host-get-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2314)), `__cljn-host-put-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2319)), `__cljn-host-remove-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2324)), `__cljn-host-new-MapEntry-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2856)), `get-in` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3256)), `assoc-in` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3270)), `update-in` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3287)), `merge-with` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3294)) and 6 more  
**Calls** (1): [`type`](clojure-native-cli-src-core_compiled_clj)  

### `val`

**defn** · `public` · [lines 3383–3386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3383-L3386)

```clojure
(defn val [e])
```

Returns the value of map entry `e`, a `[k v]` vector natively.

**Used by** (7): `__cljn-host-new-MapEntry-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2856](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2856)), `offer!` in [async.clj](stdlib-clojure-core-async_clj) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L136)), `put!` in [async.clj](stdlib-clojure-core-async_clj) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L157)), `accept-pending-put!` in [async.clj](stdlib-clojure-core-async_clj) ([L182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L182)), `take-from-puts!` in [async.clj](stdlib-clojure-core-async_clj) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L191)), `>!!` in [async.clj](stdlib-clojure-core-async_clj) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L247)), `__put` in [async.clj](stdlib-clojure-core-async_clj) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/core/async.clj#L301))  

### `vec`

**defn** · `public` · [lines 3388–3390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3388-L3390)

```clojure
(defn vec [coll])
```

Returns a vector with the items of `coll`, or an empty vector for nil.

**Used by** (15): `path-segments` in [connector.clj](examples-protobuffer-jvm-cljn-pedestal-connector_clj) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/examples/protobuffer/jvm/cljn/pedestal/connector.clj#L8)), `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L87)), `graph` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L108)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L112)), `mapv` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L261)), `__cljn-host-URLEncoder-encode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1605](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1605)), `__cljn-host-URLDecoder-decode-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1749](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1749)), `with-bindings*` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2115)), `remaining-bytes!` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2533)), `byte-array` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L2597](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L2597)), `__cljn-host-ByteBuffer-allocate-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3013](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3013)), `merge-sort` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3419)) and 3 more  
**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj)  

### `compare-with`

**defn-** · `private` · [lines 3392–3401](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3392-L3401)

```clojure
(defn- compare-with [c a b])
```

Applies comparator `c` as the JVM `AFunction.compare` does.

A boolean result means `a` precedes `b` when true; when false, `(c b a)`
decides between 1 and 0. Numeric results are returned unchanged.

**Used by** (2): `merge-sorted` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3410)), `sort-by` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3435))  
**Calls** (1): [`boolean`](clojure-native-cli-src-core_compiled_clj)  

### `merge-sorted`

**defn-** · `private` · [lines 3403–3411](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3403-L3411)

```clojure
(defn- merge-sorted [c xs ys])
```

Merges sorted vectors `xs` and `ys` under `c`, keeping `xs` first on ties.

**Used by** (1): `merge-sort` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3419))  
**Calls** (2): [`compare-with`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj)  

### `merge-sort`

**defn-** · `private` · [lines 3413–3419](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3413-L3419)

```clojure
(defn- merge-sort [c v])
```

Stable merge sort of vector `v` under comparator `c`. O(n log n).

**Used by** (1): `sort` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3427))  
**Calls** (4): [`merge`](clojure-native-cli-src-core_compiled_clj), [`merge-sorted`](clojure-native-cli-src-core_compiled_clj), [`sort`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `sort`

**defn** · `public` · [lines 3421–3428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3421-L3428)

```clojure
(defn sort [coll])
(defn sort [c coll])
```

Returns the items of `coll` sorted by `compare` or comparator `c`.

The sort is stable and eager; the result is a list, `()` when empty.

**Used by** (5): `node` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L87)), `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L112)), `merge-sort` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3414)), `sort-by` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3433)), `__cljn-host-listFiles-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3971))  
**Calls** (3): [`merge-sort`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `sort-by`

**defn** · `public` · [lines 3430–3435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3430-L3435)

```clojure
(defn sort-by [keyfn coll])
(defn sort-by [keyfn c coll])
```

Returns the items of `coll` sorted by `(keyfn item)`, with `compare` or `c`.

Stable and eager, as `sort`.

**Used by** (2): `(top level)` in [pedestal-upstream-export.clj](scripts-pedestal-upstream-export_clj) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/pedestal-upstream-export.clj#L113)), `(top level)` in [reader-resolution-export.clj](scripts-reader-resolution-export_clj) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/scripts/reader-resolution-export.clj#L5))  
**Calls** (2): [`compare-with`](clojure-native-cli-src-core_compiled_clj), [`sort`](clojure-native-cli-src-core_compiled_clj)  

### `list*`

**defn** · `public` · [lines 3437–3444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3437-L3444)

```clojure
(defn list* [args])
(defn list* [a args])
(defn list* [a b args])
(defn list* [a b c & more])
```

Returns a seq of the leading items followed by the items of the last argument.

The last argument is a collection or nil; `(list* nil)` is nil.

**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `flatten-into`

**defn-** · `private` · [lines 3446–3449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3446-L3449)

```clojure
(defn- flatten-into [acc x])
```

Conjoins the leaves of sequential `x` onto vector `acc`, depth first.

**Used by** (1): `flatten` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3456))  
**Calls** (1): [`sequential?`](clojure-native-cli-src-core_compiled_clj)  

### `flatten`

**defn** · `public` · [lines 3451–3457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3451-L3457)

```clojure
(defn flatten [x])
```

Returns the non-sequential leaves of nested vectors and lists, in order.

Nil and non-sequential arguments give `()`. Eager.

**Calls** (3): [`flatten-into`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`sequential?`](clojure-native-cli-src-core_compiled_clj)  

### `interpose`

**defn** · `public` · [lines 3459–3467](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3459-L3467)

```clojure
(defn interpose [sep coll])
```

Returns the items of `coll` separated by `sep`. Eager; `()` when empty.

**Used by** (1): `join` in [string.clj](stdlib-clojure-string_clj) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L37))  
**Calls** (1): [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `partition-with`

**defn-** · `private` · [lines 3469–3483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3469-L3483)

```clojure
(defn- partition-with [n step opts coll])
```

Collects chunks of `n` items every `step` items of `coll`.

When `opts` contains `:pad`, a final short chunk is completed from it (possibly
still short, and kept even for a nil pad); otherwise incomplete chunks are
dropped.

**Used by** (1): `partition` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3489](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3489))  
**Calls** (3): [`concat`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `partition`

**defn** · `public` · [lines 3485–3491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3485-L3491)

```clojure
(defn partition [n coll])
(defn partition [n step coll])
(defn partition [n step pad coll])
```

Returns lists of `n` items taken every `step` items (default `n`) of `coll`.

With `pad`, a final incomplete chunk is completed from it, as on the JVM. Eager.

**Calls** (1): [`partition-with`](clojure-native-cli-src-core_compiled_clj)  

### `extend-runs`

**defn-** · `private` · [lines 3493–3500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3493-L3500)

```clojure
(defn- extend-runs [state x kx])
```

Returns `[runs run k]` after adding `x`, whose key is `kx`, to the current run, or
after closing the run and starting a new one when the key changes.

**Used by** (1): `partition-by` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3507](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3507))  
**Calls** (2): [`key`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `partition-by`

**defn** · `public` · [lines 3502–3509](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3502-L3509)

```clojure
(defn partition-by [f coll])
```

Returns a seq of lists of consecutive items of `coll` for which `(f item)` returns
the same value; a change of value starts a new list. Calls `f` once per item.
Eager (the JVM's is lazy); empty or nil `coll` gives `()`.

**Calls** (3): [`extend-runs`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj), [`seq-of`](clojure-native-cli-src-core_compiled_clj)  

### `juxt`

**defn** · `public` · [lines 3511–3514](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3511-L3514)

```clojure
(defn juxt [& fs])
```

Returns a function that applies each of `fs` to its arguments, collecting a vector.

### `fnil`

**defn** · `public` · [lines 3516–3524](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3516-L3524)

```clojure
(defn fnil [f x])
(defn fnil [f x y])
(defn fnil [f x y z])
```

Returns `f` with nil leading arguments replaced by the given defaults.

Supports one to three defaults; further arguments pass through.

### `partial`

**defn** · `public` · [lines 3526–3529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3526-L3529)

```clojure
(defn partial [f])
(defn partial [f & args])
```

Returns `f` with `args` supplied before the arguments of each later call.

**Calls** (1): [`concat`](clojure-native-cli-src-core_compiled_clj)  

### `regex-literals`

**def** · `private` · [lines 3546–3548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3546-L3548)

```clojure
(def regex-literals …)
```

Atom of the Pattern of each evaluated regex literal, by literal site.

**Used by** (1): `__cljn-regex-literal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3571))  
**Calls** (1): [`atom`](clojure-native-cli-src-core_compiled_clj)  

### `pattern?`

**defn-** · `private` · [lines 3550–3553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3550-L3553)

```clojure
(defn- pattern? [x])
```

Whether `x` is a native java.util.regex.Pattern.

### `compile-pattern`

**defn-** · `private` · [lines 3555–3565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3555-L3565)

```clojure
(defn- compile-pattern [source])
```

Returns a new Pattern for pattern string `source`. Throws
java.util.regex.PatternSyntaxException, whose Portuguese message names the
problem, its UTF-16 index and the pattern, when `source` is invalid, outside
the ADR-0022 dialect or above its limits (the JVM message differs).

**Used by** (3): `__cljn-regex-literal` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3572)), `re-pattern` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3619)), `__cljn-host-Pattern-compile-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3821))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-regex-literal`

**defn** · `public` · [lines 3567–3574](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3567-L3574)

```clojure
(defn __cljn-regex-literal [site source])
```

Internal: the Pattern of the regex literal at site `site` with text `source`,
compiled on first evaluation; the analyzer has already validated it.

**Calls** (4): [`compile-pattern`](clojure-native-cli-src-core_compiled_clj), [`deref`](clojure-native-cli-src-core_compiled_clj), [`regex-literals`](clojure-native-cli-src-core_compiled_clj), [`swap!`](clojure-native-cli-src-core_compiled_clj)  

### `regex-groups`

**defn-** · `private` · [lines 3576–3583](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3576-L3583)

```clojure
(defn- regex-groups [m])
```

The value of an engine match: the matched string without groups, else the
vector of the whole match and every group (nil when unset), as re-groups.

**Used by** (4): `re-matches` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3629)), `re-find` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3636)), `re-seq` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3654)), `replace-match` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3783))  
**Calls** (1): [`subvec`](clojure-native-cli-src-core_compiled_clj)  

### `regex-operands`

**defn-** · `private` · [lines 3585–3592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3585-L3592)

```clojure
(defn- regex-operands [fname re s])
```

Throws `:unsupported-host-call` for `fname` unless `re` is a Pattern and `s` a
string (the JVM throws ClassCastException or NullPointerException).

**Used by** (5): `re-matches` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3628)), `re-find` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3635](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3635)), `re-seq` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3653)), `__cljn-regex-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3677](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3677)), `__cljn-regex-replace` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3794))  
**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `regex-search`

**defn-** · `private` · [lines 3594–3599](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3594-L3599)

```clojure
(defn- regex-search [re s from])
```

The engine match of Pattern `re` in string `s` at or after cursor `from`, or
nil, also when `from` is nil (the search is exhausted).

**Used by** (3): `re-find` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3636)), `regex-matches-from` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3644)), `__cljn-regex-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3681))  

### `regex-resume`

**defn-** · `private` · [lines 3601–3608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3601-L3608)

```clojure
(defn- regex-resume [s m])
```

The cursor after match `m` of `s` where the next search starts: its end, or
one code point further for an empty match (nil at the end of `s`), as
Matcher.find advances.

**Used by** (2): `regex-matches-from` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3645)), `__cljn-regex-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3686))  
**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj)  

### `re-pattern`

**defn** · `public` · [lines 3610–3620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3610-L3620)

```clojure
(defn re-pattern [s])
```

Returns `s` when it is a Pattern, else a new Pattern compiled from string `s`
at run time. Throws java.util.regex.PatternSyntaxException (an
IllegalArgumentException) for a pattern that is invalid, outside the ADR-0022
dialect, or above its limits; the JVM accepts the constructs outside the
dialect, such as lookarounds and backreferences.

**Used by** (5): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1051)), `__cljn-host-replaceAll-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1073)), `__cljn-host-Pattern-compile-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3818)), `file-normalize` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3853)), `file-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3888))  
**Calls** (2): [`compile-pattern`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `re-matches`

**defn** · `public` · [lines 3622–3629](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3622-L3629)

```clojure
(defn re-matches [re s])
```

Returns the match of Pattern `re` against the whole string `s`: nil, the
matched string when `re` has no groups, else a vector of the match and each
group (nil for a group that did not participate). Eager. Patterns follow the
ADR-0022 subset of java.util.regex; there is no Matcher arity.

**Used by** (1): `re-find` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3633](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3633))  
**Calls** (2): [`regex-groups`](clojure-native-cli-src-core_compiled_clj), [`regex-operands`](clojure-native-cli-src-core_compiled_clj)  

### `re-find`

**defn** · `public` · [lines 3631–3636](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3631-L3636)

```clojure
(defn re-find [re s])
```

Returns the leftmost-first match of Pattern `re` in string `s`, shaped as
`re-matches` returns it, or nil. Eager. The Matcher arity is not supported.

**Used by** (3): `re-seq` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3650)), `file-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3888)), `replace` in [string.clj](stdlib-clojure-string_clj) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L67))  
**Calls** (4): [`re-matches`](clojure-native-cli-src-core_compiled_clj), [`regex-groups`](clojure-native-cli-src-core_compiled_clj), [`regex-operands`](clojure-native-cli-src-core_compiled_clj), [`regex-search`](clojure-native-cli-src-core_compiled_clj)  

### `regex-matches-from`

**defn-** · `private` · [lines 3638–3646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3638-L3646)

```clojure
(defn- regex-matches-from [re s])
```

The engine matches of `re` in `s` from cursor `from`, in order, with
Matcher.find's advance past empty matches.

**Used by** (2): `re-seq` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3654)), `__cljn-regex-replace` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3795))  
**Calls** (3): [`empty`](clojure-native-cli-src-core_compiled_clj), [`regex-resume`](clojure-native-cli-src-core_compiled_clj), [`regex-search`](clojure-native-cli-src-core_compiled_clj)  

### `re-seq`

**defn** · `public` · [lines 3648–3654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3648-L3654)

```clojure
(defn re-seq [re s])
```

Returns the successive matches of Pattern `re` in string `s`, each shaped as
`re-find` returns it, or nil when there is none. An empty match advances the
search by one code point. Eager natively: the JVM returns a lazy sequence.

**Calls** (6): [`empty`](clojure-native-cli-src-core_compiled_clj), [`re-find`](clojure-native-cli-src-core_compiled_clj), [`regex-groups`](clojure-native-cli-src-core_compiled_clj), [`regex-matches-from`](clojure-native-cli-src-core_compiled_clj), [`regex-operands`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `drop-trailing-empty`

**defn-** · `private` · [lines 3656–3661](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3656-L3661)

```clojure
(defn- drop-trailing-empty [parts])
```

Vector `parts` without its trailing empty strings.

**Calls** (4): [`empty`](clojure-native-cli-src-core_compiled_clj), [`peek`](clojure-native-cli-src-core_compiled_clj), [`pop`](clojure-native-cli-src-core_compiled_clj), [`seq`](clojure-native-cli-src-core_compiled_clj)  

### `split-taken`

**defn-** · `private` · [lines 3663–3668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3663-L3668)

```clojure
(defn- split-taken [s index parts limit])
```

The parts of a split of `s` whose matches were taken up to cursor `index`,
with the rest of `s` appended, trailing empty strings removed for limit 0.

**Used by** (1): `__cljn-regex-split` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3683))  
**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`zero?`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-regex-split`

**defn** · `public` · [lines 3670–3689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3670-L3689)

```clojure
(defn __cljn-regex-split [s re limit])
```

Internal: `clojure.string/split` of string `s` around Pattern `re` with
`limit`, following java.util.regex.Pattern.split: at most `limit` parts when
positive, all parts when negative, and without trailing empty strings when 0;
a zero-width match at the start makes no leading empty part, and no match
gives `[s]`. Returns a vector.

**Used by** (1): `split` in [string.clj](stdlib-clojure-string_clj) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L94))  
**Calls** (6): [`empty`](clojure-native-cli-src-core_compiled_clj), [`pos?`](clojure-native-cli-src-core_compiled_clj), [`regex-operands`](clojure-native-cli-src-core_compiled_clj), [`regex-resume`](clojure-native-cli-src-core_compiled_clj), [`regex-search`](clojure-native-cli-src-core_compiled_clj), [`split-taken`](clojure-native-cli-src-core_compiled_clj)  

### `replacement-error`

**defn-** · `private` · [lines 3691–3695](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3691-L3695)

```clojure
(defn- replacement-error [message])
```

Throws IllegalArgumentException with `message`, as Matcher replacement
parsing does on the JVM.

**Used by** (2): `replacement-group` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3716](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3716)), `append-escaped` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3737](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3737))  
**Calls** (1): [`host-throwable`](clojure-native-cli-src-core_compiled_clj)  

### `replacement-digit`

**defn-** · `private` · [lines 3697–3703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3697-L3703)

```clojure
(defn- replacement-digit [c])
```

The value of decimal digit char `c`, or nil for another char or nil.

**Used by** (1): `replacement-group` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3718](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3718))  

### `replacement-group`

**defn-** · `private` · [lines 3705–3727](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3705-L3727)

```clojure
(defn- replacement-group [units i m])
```

Reads the group number of a `$` reference starting at index `i` of the
replacement's UTF-16 units `units`, for engine match `m`: the longest digit
run naming an existing group, as on the JVM. Returns `[group next-index]`.
Throws IllegalArgumentException for a missing or non-digit index and for
`${…}` (there are no named groups natively), and IndexOutOfBoundsException
for a group the pattern lacks, as on the JVM.

**Used by** (1): `append-group` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3750](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3750))  
**Calls** (3): [`host-throwable`](clojure-native-cli-src-core_compiled_clj), [`replacement-digit`](clojure-native-cli-src-core_compiled_clj), [`replacement-error`](clojure-native-cli-src-core_compiled_clj)  

### `append-escaped`

**defn-** · `private` · [lines 3729–3743](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3729-L3743)

```clojure
(defn- append-escaped [sb replacement units i])
```

Appends the code point after the backslash at index `i` of `replacement`
(UTF-16 units `units`) to `sb`; returns the index after it. Throws
IllegalArgumentException when the backslash ends the replacement.

**Used by** (1): `expand-replacement` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3771](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3771))  
**Calls** (2): [`replacement-error`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `append-group`

**defn-** · `private` · [lines 3745–3754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3745-L3754)

```clojure
(defn- append-group [sb units i m])
```

Appends the group named by the `$` reference at index `i` of `units` for
engine match `m` to `sb` (nothing for an unset group); returns the index
after the reference.

**Used by** (1): `expand-replacement` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3773))  
**Calls** (1): [`replacement-group`](clojure-native-cli-src-core_compiled_clj)  

### `expand-replacement`

**defn-** · `private` · [lines 3756–3774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3756-L3774)

```clojure
(defn- expand-replacement [sb replacement m])
```

Appends replacement string `replacement` for engine match `m` to string
builder `sb` with Java's rules: `$n` is group n and a backslash takes the
next character literally. Literal runs are copied whole, so surrogate pairs
stay intact. Returns `sb`.

**Used by** (1): `replace-match` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3782))  
**Calls** (6): [`append-escaped`](clojure-native-cli-src-core_compiled_clj), [`append-group`](clojure-native-cli-src-core_compiled_clj), [`next`](clojure-native-cli-src-core_compiled_clj), [`not=`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj), [`vec`](clojure-native-cli-src-core_compiled_clj)  

### `replace-match`

**defn-** · `private` · [lines 3776–3786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3776-L3786)

```clojure
(defn- replace-match [sb replacement m])
```

Appends the replacement of engine match `m` to `sb`: `replacement` expanded
as a Java replacement string, or the string a function returns for the
match's groups, taken literally.

**Used by** (1): `__cljn-regex-replace` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3802))  
**Calls** (3): [`expand-replacement`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`regex-groups`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-regex-replace`

**defn** · `public` · [lines 3788–3807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3788-L3807)

```clojure
(defn __cljn-regex-replace [s re replacement first?])
```

Internal: `clojure.string/replace` (`first?` false) or `replace-first`
(`first?` true) of Pattern `re` in string `s` by `replacement`, a Java
replacement string or a function of the match's groups returning a string.
Returns `s` itself when nothing matches. Eager.

**Used by** (5): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1051](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1051)), `__cljn-host-replaceAll-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1077](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1077)), `file-normalize` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3853)), `replace` in [string.clj](stdlib-clojure-string_clj) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L71)), `replace-first` in [string.clj](stdlib-clojure-string_clj) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/stdlib/clojure/string.clj#L80))  
**Calls** (3): [`regex-matches-from`](clojure-native-cli-src-core_compiled_clj), [`regex-operands`](clojure-native-cli-src-core_compiled_clj), [`replace-match`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-pattern-0`

**defn** · `public` · [lines 3809–3815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3809-L3815)

```clojure
(defn __cljn-host-pattern-0 [p])
```

`(.pattern p)`: the source string of Pattern `p`. Other receivers throw
`:unsupported-host-call`.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Pattern-compile-1`

**defn** · `public` · [lines 3817–3822](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3817-L3822)

```clojure
(defn __cljn-host-Pattern-compile-1 [s])
```

`(Pattern/compile s)`: `re-pattern` of string `s` (flags are not supported).

**Calls** (3): [`compile-pattern`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`re-pattern`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-Pattern-quote-1`

**defn** · `public` · [lines 3824–3830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3824-L3830)

```clojure
(defn __cljn-host-Pattern-quote-1 [s])
```

`(Pattern/quote s)`: a pattern string matching `s` literally, `\Q…\E`
quoted with each `\E` inside `s` escaped as on the JVM.

**Calls** (1): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `file-object?`

**defn-** · `private` · [lines 3838–3841](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3838-L3841)

```clojure
(defn- file-object? [x])
```

Whether `x` is a java.io.File host object.

**Used by** (5): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L896)), `__cljn-host-length-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L906](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L906)), `__cljn-host-getName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1916](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1916)), `file-path` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3847](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3847)), `__cljn-host-new-File-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3876))  

### `file-path`

**defn-** · `private` · [lines 3843–3847](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3843-L3847)

```clojure
(defn- file-path [member f])
```

The path of File `f`, or `:unsupported-host-call` for `member` on another
receiver.

**Used by** (11): `__cljn-host-getPath-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3898)), `file-last-name` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3903)), `__cljn-host-getParent-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3909)), `__cljn-host-getAbsolutePath-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3915)), `__cljn-host-exists-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3929](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3929)), `__cljn-host-isDirectory-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3934)), `__cljn-host-isFile-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3939)), `file-length` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3945](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3945)), `__cljn-host-lastModified-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3953](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3953)), `__cljn-host-delete-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3960)), `__cljn-host-listFiles-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3969](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3969))  
**Calls** (2): [`file-object?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj)  

### `file-normalize`

**defn-** · `private` · [lines 3849–3857](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3849-L3857)

```clojure
(defn- file-normalize [path])
```

`path` as java.io.File stores it on Unix: repeated slashes collapse into one
and a trailing slash is dropped, except for the root itself.

**Used by** (2): `new-file` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3862)), `__cljn-host-getAbsolutePath-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3916](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3916))  
**Calls** (4): [`__cljn-regex-replace`](clojure-native-cli-src-core_compiled_clj), [`into`](clojure-native-cli-src-core_compiled_clj), [`re-pattern`](clojure-native-cli-src-core_compiled_clj), [`subs`](clojure-native-cli-src-core_compiled_clj)  

### `new-file`

**defn-** · `private` · [lines 3859–3862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3859-L3862)

```clojure
(defn- new-file [path])
```

A File over `path`, normalized.

**Used by** (3): `__cljn-host-new-File-1` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3869)), `__cljn-host-new-File-2` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3879)), `__cljn-host-listFiles-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3971))  
**Calls** (1): [`file-normalize`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-File-1`

**defn** · `public` · [lines 3864–3869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3864-L3869)

```clojure
(defn __cljn-host-new-File-1 [path])
```

`(File. path)`: a File over string `path`, normalized; no I/O. A non-string
`path` throws `:unsupported-host-call`, where the JVM throws
NullPointerException for nil.

**Calls** (2): [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`new-file`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-new-File-2`

**defn** · `public` · [lines 3871–3882](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3871-L3882)

```clojure
(defn __cljn-host-new-File-2 [parent child])
```

`(File. parent child)`: a File over `child` below `parent`, a File, a string
or nil (then `child` alone). An empty parent string resolves `child` against
the root, as on the JVM. No I/O.

**Calls** (4): [`empty`](clojure-native-cli-src-core_compiled_clj), [`file-object?`](clojure-native-cli-src-core_compiled_clj), [`host-unsupported`](clojure-native-cli-src-core_compiled_clj), [`new-file`](clojure-native-cli-src-core_compiled_clj)  

### `file-split`

**defn-** · `private` · [lines 3884–3893](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3884-L3893)

```clojure
(defn- file-split [path])
```

`[parent name]` of normalized path `path`: parent is nil without a slash, and
`/` for a child of the root, as java.io.File reports them.

**Used by** (2): `file-last-name` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3903)), `__cljn-host-getParent-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3909))  
**Calls** (2): [`re-find`](clojure-native-cli-src-core_compiled_clj), [`re-pattern`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getPath-0`

**defn** · `public` · [lines 3895–3898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3895-L3898)

```clojure
(defn __cljn-host-getPath-0 [f])
```

`(.getPath f)`: the normalized path of File `f`.

**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `file-last-name`

**defn-** · `private` · [lines 3900–3903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3900-L3903)

```clojure
(defn- file-last-name [f])
```

The last name of File `f`'s path, `getName` on the JVM.

**Used by** (2): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L896)), `__cljn-host-getName-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L1916](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L1916))  
**Calls** (2): [`file-path`](clojure-native-cli-src-core_compiled_clj), [`file-split`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getParent-0`

**defn** · `public` · [lines 3905–3909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3905-L3909)

```clojure
(defn __cljn-host-getParent-0 [f])
```

`(.getParent f)`: the path of File `f` without its last name, or nil when it
has no parent.

**Calls** (2): [`file-path`](clojure-native-cli-src-core_compiled_clj), [`file-split`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getAbsolutePath-0`

**defn** · `public` · [lines 3911–3916](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3911-L3916)

```clojure
(defn __cljn-host-getAbsolutePath-0 [f])
```

`(.getAbsolutePath f)`: the path of File `f`, resolved against the process
working directory when relative; `..` and `.` are kept, as on the JVM.

**Used by** (1): `__cljn-host-getCanonicalPath-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L3923](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3923))  
**Calls** (2): [`file-normalize`](clojure-native-cli-src-core_compiled_clj), [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-getCanonicalPath-0`

**defn** · `public` · [lines 3918–3924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3918-L3924)

```clojure
(defn __cljn-host-getCanonicalPath-0 [f])
```

`(.getCanonicalPath f)`: the absolute path of File `f` with symbolic links
resolved when it exists. A missing path is normalized lexically (`.` and `..`
removed); the JVM still resolves the links of its existing prefix.

**Calls** (1): [`__cljn-host-getAbsolutePath-0`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-exists-0`

**defn** · `public` · [lines 3926–3929](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3926-L3929)

```clojure
(defn __cljn-host-exists-0 [f])
```

`(.exists f)`: whether the path of File `f` names an existing file.

**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isDirectory-0`

**defn** · `public` · [lines 3931–3934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3931-L3934)

```clojure
(defn __cljn-host-isDirectory-0 [f])
```

`(.isDirectory f)`: whether File `f` names an existing directory.

**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-isFile-0`

**defn** · `public` · [lines 3936–3939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3936-L3939)

```clojure
(defn __cljn-host-isFile-0 [f])
```

`(.isFile f)`: whether File `f` names an existing regular file.

**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `file-length`

**defn-** · `private` · [lines 3941–3946](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3941-L3946)

```clojure
(defn- file-length [f])
```

The size in bytes of File `f`, or 0 when it does not exist, as `length` on
the JVM.

**Used by** (2): `(top level)` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L896)), `__cljn-host-length-0` in [core_compiled.clj](clojure-native-cli-src-core_compiled_clj) ([L906](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L906))  
**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-lastModified-0`

**defn** · `public` · [lines 3948–3954](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3948-L3954)

```clojure
(defn __cljn-host-lastModified-0 [f])
```

`(.lastModified f)`: the modification time of File `f` in milliseconds since
the epoch, or 0 when it does not exist. The native value has second
precision (a multiple of 1000); the JVM keeps the file system's precision.

**Calls** (1): [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-delete-0`

**defn** · `public` · [lines 3956–3962](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3956-L3962)

```clojure
(defn __cljn-host-delete-0 [f])
```

`(.delete f)`: deletes the file or empty directory of File `f` and returns
whether it did; a missing path or a failure returns false, as on the JVM.

**Calls** (2): [`empty`](clojure-native-cli-src-core_compiled_clj), [`file-path`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-listFiles-0`

**defn** · `public` · [lines 3964–3971](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3964-L3971)

```clojure
(defn __cljn-host-listFiles-0 [f])
```

`(.listFiles f)`: a vector of Files for the entries of directory `f`, sorted
by name, or nil when `f` is not a directory. The JVM returns an array in file
system order.

**Calls** (3): [`file-path`](clojure-native-cli-src-core_compiled_clj), [`new-file`](clojure-native-cli-src-core_compiled_clj), [`sort`](clojure-native-cli-src-core_compiled_clj)  

### `__cljn-host-File-separator`

**defn** · `public` · [lines 3973–3976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3973-L3976)

```clojure
(defn __cljn-host-File-separator [])
```

`File/separator`: the name separator, `/` on the supported Unix targets.

### `__cljn-host-File-separatorChar`

**defn** · `public` · [lines 3978–3981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/core_compiled.clj#L3978-L3981)

```clojure
(defn __cljn-host-File-separatorChar [])
```

`File/separatorChar`: the name separator character, `\/`.
