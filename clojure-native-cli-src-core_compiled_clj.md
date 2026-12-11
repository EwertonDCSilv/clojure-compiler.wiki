# `src/compiler/clojure-native-cli/src/core_compiled.clj`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src](clojure-native-cli-src) · **Source:** [core_compiled.clj](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj) · **Language:** Clojure · **Lines:** 3960 · **Functions:** 435 (434 documented)

## Overview

Compiled portion of clojure.core, preloaded by every `clojure-native build`.

This file uses only forms accepted by the native compiler. Functions are
intentionally eager unless their docstring states short-circuit behavior.
Differences from the JVM implementation are part of the current subset
contract rather than promises of future compatibility.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L10) | defn | `zero?` | Returns true when numeric `n` equals zero. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L13) | defn | `pos?` | Returns true when numeric `n` is greater than zero. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L16) | defn | `neg?` | Returns true when numeric `n` is less than zero. |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L19) | defn | `even?` | Returns true when fixnum `n` is evenly divisible by two. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L22) | defn | `odd?` | Returns true when fixnum `n` is not even. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L25) | defn | `max` | Returns the greatest of `x`, `y` and the eagerly reduced `more` arguments. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L36) | defn | `min` | Returns the least of `x`, `y` and the eagerly reduced `more` arguments. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L48) | defn- | `reduce-items` | Folds `f` over the items of sequential `coll` from `acc`, honoring `reduced`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L58) | defn- | `map-entries` | Returns the `[k v]` entries of map `m` as a vector, in its iteration order. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L66) | defn- | `reduce-vector` | Folds `f` over persistent vector `v` from index `i` and `acc`, honoring `reduced`. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L77) | defn- | `reduce-init-object?` | Whether `x` is a `(reify clojure.lang.IReduceInit ...)` object (#462): a host object whose slot 0 is its `reduce` method as a function of `[f init]`. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L86) | defn | `reduce` | Eagerly folds `coll` from left to right, starting with `acc`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L128) | defn | `reduced` | Wraps `x` so that `reduce` and `reduce-kv` stop and return `x`. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L136) | defn | `reduced?` | Returns true when `x` was produced by `reduced`. |
| [141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L141) | defn | `unreduced` | Returns the value wrapped by `reduced`, or `x` itself when it is not reduced. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L146) | defn | `map` | Returns an eagerly realized list containing `(f item)` for each item in `coll`. |
| [166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L166) | defn | `filter` | Returns an eagerly realized list of items for which `pred` is truthy. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L176) | defn | `remove` | Eagerly returns the items in `coll` for which `pred` is falsey. |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L183) | defn | `reverse` | Eagerly returns a list containing the items of `coll` in reverse order. |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L188) | defn | `take` | Eagerly returns a list of at most the first `n` items of `coll`. |
| [199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L199) | defn | `repeat` | `(repeat x)` returns the infinite seq of `x` (#415), a `clojure.lang.Repeat` that `first`, `rest`, `next`, `seq`, `take`, `interleave`, `map` and `zipmap` cons… |
| [215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L215) | defn | `drop` | Traverses at most `n` items and returns the remaining collection. |
| [225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L225) | defn | `range` | Eagerly returns a list of numbers from `start` (inclusive, default 0) to `end` (exclusive) by `step` (default 1; negative steps count down). |
| [247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L247) | defn | `into` | Eagerly conjoins every item from `from` into collection `to`. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L255) | defn | `mapv` | Eagerly applies `f` to every item in `coll`, or to one item of each of several collections up to the shortest, and returns a persistent vector. |
| [263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L263) | defn | `subvec` | Returns the items of vector `v` from `start` (inclusive) to `end` (exclusive, default `(count v)`) as a new vector. |
| [280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L280) | defn- | `indexed-pairs` | Returns a vector of `[index item]` pairs for the items of `coll`, from 0. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L288) | defn | `map-indexed` | Returns a seq of `(f index item)` for the items of `coll`, with indices from 0. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L296) | defn | `next` | Returns the items of `coll` after the first as a seq, or nil when none remain. |
| [303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L303) | defn- | `seq-of` | Returns the items of `coll` as a seq; an empty or nil `coll` gives `()`. |
| [308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L308) | defn | `keep` | Returns a seq of the non-nil results of `(f item)` for the items of `coll`. |
| [319](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L319) | defn | `drop-last` | Returns a seq of the items of `coll` without the last `n` (default 1). |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L324) | defn | `butlast` | Returns a seq of all items of `coll` but the last, or nil when `coll` has at most one item. |
| [333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L333) | defn | `drop-while` | Returns a seq of the items of `coll` starting at the first for which `pred` is falsey. |
| [342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L342) | defn | `take-while` | Returns a seq of the leading items of `coll` for which `pred` is truthy. |
| [352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L352) | defn | `split-with` | Returns `[(take-while pred coll) (drop-while pred coll)]`. |
| [358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L358) | defn | `interleave` | Returns a seq of the first item of each collection, then the second, and so on, stopping at the shortest; `()` with no collections. |
| [371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L371) | defn | `distinct` | Returns a seq of the items of `coll` without duplicates, keeping first occurrences in order. |
| [381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L381) | defn | `constantly` | Returns a function that accepts any arguments and always returns `x`. |
| [386](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L386) | defn- | `or-calls` | `(or (f a) (f b) ...)` over `items`: the first truthy value, else the last value (nil without items). |
| [397](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L397) | defn | `some-fn` | Returns a function that returns the first truthy value of a predicate of `p`/`ps` applied to its arguments. |
| [420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L420) | defn | `every-pred` | Returns a predicate that is true when every one of the given predicates is truthy for every argument, and true with no arguments. |
| [428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L428) | defn | `number?` | Returns true when `x` is a number: natively an integer (a Long or a Byte, #461) or a double, as there are no ratios, bignums or other boxed numeric classes. |
| [435](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L435) | defn | `true?` | Returns true when `x` is the value true. |
| [440](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L440) | defn | `false?` | Returns true when `x` is the value false. |
| [445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L445) | defn | `every?` | Returns true when `pred` is truthy for every item in `coll`. |
| [455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L455) | defn | `some` | Returns the first truthy value produced by `pred`, or nil. |
| [465](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L465) | defn | `some?` | Returns true when `x` is not nil; `false` is a value, so `(some? |
| [487](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L487) | defn | `atom` | Returns an atom holding `x`. |
| [492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L492) | defn | `volatile!` | Returns a volatile holding `x`. |
| [497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L497) | defn | `volatile?` | Returns true when `x` is a volatile. |
| [502](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L502) | defn | `__cljn-delay` | Internal: returns a pending delay that will call `thunk` once; `delay` expands to it. |
| [508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L508) | defn | `delay?` | Returns true when `x` is a delay, realized or not. |
| [516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L516) | defn | `realized?` | Returns true when delay `x` has been forced, or when `x` is a future (#432), whose body has always run. |
| [522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L522) | defn | `var?` | Returns true when `x` is a Var object, as `(var x)` and `#'x` return (#366). |
| [527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L527) | defn | `deref` | Returns the value of atom, volatile or delay `r`, forcing a pending delay once, the current value of Var `r`, including a `binding` of a dynamic Var, or the va… |
| [541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L541) | defn | `force` | Returns the value of delay `x`, forcing it once, or `x` when it is not a delay. |
| [546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L546) | defn | `reset!` | Sets atom `a` to `v` and returns `v`. |
| [551](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L551) | defn | `vreset!` | Sets volatile `v` to `x` and returns `x`. |
| [556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L556) | defn | `swap!` | Sets atom `a` to `(apply f @a args)` and returns the new value. |
| [564](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L564) | defn | `vswap!` | Sets volatile `v` to `(apply f @v args)` and returns the new value. |
| [569](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L569) | defn | `compare-and-set!` | Sets atom `a` to `replacement` when its value equals `old` and returns whether it did. |
| [579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L579) | defn | `memoize` | Returns a function that caches the results of `f` by argument list, eagerly. |
| [590](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L590) | def | `*print-length*` | Maximum number of collection items the printer shows; nil (unlimited). |
| [595](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L595) | def | `*print-level*` | Maximum nesting depth the printer shows; nil (unlimited). |
| [600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L600) | defn- | `group-digits` | Returns decimal text `digits` with commas between groups of three digits. |
| [610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L610) | defn | `__cljn-byte?` | Whether `x` is a native java.lang.Byte (#461), the immediate value that `byte` and `unchecked-byte` return; its class code 1019 matches cljn_type_key. |
| [616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L616) | defn | `__cljn-long?` | Whether `x` is a java.lang.Long: an integer that is not a Byte (#461). |
| [621](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L621) | defn- | `format-integer` | Returns `arg` when it is an integer; otherwise throws `:invalid-input` naming directive `directive`. |
| [630](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L630) | defn- | `radix-digit-values` | The digits, most significant first, of the `total-bits` two's complement of integer `v` in base 2^`digit-bits`, as the JVM formats a negative Byte (8 bits) or… |
| [644](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L644) | defn- | `radix-text` | Text of integer `arg` in base 2^`digit-bits` (4 hex, 3 octal), lowercase and without leading zeros: a Byte in 8-bit and any other integer in 64-bit two's compl… |
| [654](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L654) | defn- | `format-arg` | Returns the unpadded text of `arg` for conversion `conversion` (`s`, `d`, `x`, `X` or `o`), with `d` comma-grouped when `grouped?`. |
| [668](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L668) | defn- | `format-flag?` | Whether flag character `flag` occurs in the flags text `flags`. |
| [673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L673) | defn- | `scan-chars` | The index of the first character of `s` at or after `i` outside the string `allowed`. |
| [681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L681) | defn- | `decimal-value` | The value of the decimal digit text `digits`. |
| [686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L686) | defn- | `directive-at` | Returns `[flags width conversion length]` of the format directive at index `i` (a `%`) of `fmt`: the flags text over `-`, `0` and `,`, the width or nil, the on… |
| [700](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L700) | defn- | `check-flags` | Throws `:invalid-input` when `flags` do not apply to `conversion`, as `java.util.Formatter` rejects them: `-` and `0` need a width, `0` a numeric conversion an… |
| [711](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L711) | defn- | `pad-text` | Pads `text` to `width` (nil for none): left-justified with spaces for flag `-`, with zeros after any sign for flag `0`, and right-justified with spaces otherwi… |
| [725](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L725) | defn- | `format-directive` | The text of directive `[flags width conversion]` applied to `arg`. |
| [731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L731) | defn | `format` | Returns `fmt` with each directive replaced by the next argument. |
| [756](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L756) | defn | `empty` | Returns an empty collection of the same kind as `coll` (sorted collections stay sorted), or nil for nil and non-collections. |
| [768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L768) | defn | `list?` | Returns true when `x` is a list. |
| [774](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L774) | defn | `meta` | Returns nil: native values carry no metadata. |
| [779](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L779) | defn | `with-meta` | Returns `x` unchanged: native values carry no metadata. |
| [784](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L784) | defn | `record?` | Returns true when `x` is a record instance created by `defrecord`. |
| [789](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L789) | defn- | `builtin-type` | Returns the JVM class name symbol for the built-in class code `k` of `__cljn-class-code`, or `java.lang.Object` for a type without one. |
| [815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L815) | defn | `type` | Returns the type of `x`: for a record, the value its record name evaluates to, so `(= (type r) Name)` holds; nil for nil; otherwise a symbol naming the JVM cla… |
| [837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L837) | defn | `class` | Returns the class of `x` as a fully qualified class name symbol, nil for nil (#358). |
| [851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L851) | defn | `instance?` | Returns true when `x` is an instance of `c`, for a class only known at run time (a local or an expression) or a class of the native value hierarchy (#417): `c`… |
| [863](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L863) | defn | `__cljn-instance-map?` | Returns true when `x` is a `clojure.lang.IPersistentMap` on the JVM: a map or a record. |
| [879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L879) | defn- | `host-unsupported` | Throws the error of host member `member` called on `x`, whose type lacks it: `ex-info` with `{:kind :unsupported-host-call :member member :type t}`, where the… |
| [888](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L888) | defn- | `host-out-of-bounds` | Throws the error of String index `detail` out of range for `length` units: `ex-info` with `{:kind :index-out-of-bounds}`, where the JVM throws StringIndexOutOf… |
| [898](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L898) | defn | `__cljn-host-length-0` | `(.length s)`: the length of string or StringBuilder `s` in UTF-16 units, or the size in bytes of File `s` (#431). |
| [909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L909) | defn | `__cljn-host-charAt-1` | `(.charAt s i)`: UTF-16 unit `i` of string `s` as a char, a surrogate half for a character outside the BMP. |
| [919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L919) | defn- | `host-substring` | Returns UTF-16 units `begin` to `end` of string `s` for `.substring`, or throws `:index-out-of-bounds` for a range the JVM rejects. |
| [927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L927) | defn | `__cljn-host-substring-1` | `(.substring s begin)`: UTF-16 units `begin` to the end of string `s`. |
| [933](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L933) | defn | `__cljn-host-substring-2` | `(.substring s begin end)`: UTF-16 units `begin` (inclusive) to `end` (exclusive) of string `s`; a bound may split a character outside the BMP. |
| [940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L940) | defn | `__cljn-host-contains-1` | `(.contains s sub)`: whether string `sub` occurs in string `s`; the empty string occurs in every string. |
| [949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L949) | defn- | `code-point-text` | The string of code point `cp`, a surrogate pair above U+FFFF, or nil outside 0..U+10FFFF. |
| [959](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L959) | defn | `__cljn-host-indexOf-2` | `(.indexOf s sub from)`: the UTF-16 index of `sub` in string `s` at or after `from` (clamped to `[0, length]`), or -1. |
| [972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L972) | defn | `__cljn-host-indexOf-1` | `(.indexOf s sub)`: the UTF-16 index of string or code point `sub` in string `s`, or -1; see `__cljn-host-indexOf-2`. |
| [978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L978) | defn | `__cljn-host-lastIndexOf-2` | `(.lastIndexOf s sub from)`: the last UTF-16 index of string `sub` in string `s` at or before `from` (capped at the last possible start), or -1; an empty `sub`… |
| [995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L995) | defn | `__cljn-host-lastIndexOf-1` | `(.lastIndexOf s sub)`: the last UTF-16 index of string `sub` in string `s`, or -1; see `__cljn-host-lastIndexOf-2`. |
| [1001](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1001) | defn- | `region-in-bounds?` | Whether `length` units from `offset` fit in string `s`, a negative `length` counting as an empty region, as String.regionMatches checks its offsets. |
| [1007](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1007) | defn | `__cljn-host-regionMatches-4` | `(.regionMatches s offset other other-offset length)`: whether `length` UTF-16 units of string `s` from `offset` equal those of string `other` from `other-offs… |
| [1022](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1022) | defn | `__cljn-host-startsWith-2` | `(.startsWith s prefix offset)`: whether string `s` has string `prefix` at UTF-16 unit `offset`; an offset out of range is false and an empty `prefix` at a val… |
| [1033](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1033) | defn | `__cljn-host-startsWith-1` | `(.startsWith s prefix)`: whether string `s` begins with string `prefix`; see `__cljn-host-startsWith-2`. |
| [1039](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1039) | defn | `__cljn-host-endsWith-1` | `(.endsWith s suffix)`: whether string `s` ends with string `suffix`, comparing UTF-16 units; see `__cljn-host-startsWith-2` for the failure behavior. |
| [1053](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1053) | defn | `__cljn-host-replace-2` | `(.replace s target replacement)`: string `s` with every non-overlapping `target` replaced by `replacement`, both chars or both strings, left to right. |
| [1069](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1069) | defn | `__cljn-host-replaceAll-2` | `(.replaceAll s regex replacement)`: string `s` with every match of the pattern text `regex` replaced by the Java replacement string `replacement` (`$n` names… |
| [1080](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1080) | defn | `__cljn-host-toLowerCase-0` | `(.toLowerCase s)`: string `s` with ASCII letters in lower case. |
| [1086](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1086) | defn | `__cljn-host-toUpperCase-0` | `(.toUpperCase s)`: string `s` with ASCII letters in upper case. |
| [1092](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1092) | defn | `__cljn-host-equalsIgnoreCase-1` | `(.equalsIgnoreCase s other)`: whether strings `s` and `other` are equal ignoring ASCII case; a non-string `other`, such as nil, is false, as on the JVM. |
| [1102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1102) | def | `compiler-char-map` | *undocumented* |
| [1109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1109) | defn | `__cljn-host-Compiler-CHAR_MAP` | `Compiler/CHAR_MAP`: the map from characters to the munged name text of Clojure 1.12.5 (#360), with the same 24 entries; its iteration order differs from the J… |
| [1116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1116) | defn | `__cljn-host-toString-0` | `(.toString x)`: the text of any non-nil `x`, which is `(str x)`: a string returns its own text and a StringBuilder a fresh string with its content. |
| [1124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1124) | defn- | `host-negative-size` | Throws the error of negative StringBuilder capacity `n`: `ex-info` with `{:kind :negative-array-size}`, where the JVM throws NegativeArraySizeException. |
| [1130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1130) | defn | `__cljn-host-new-StringBuilder-0` | `(StringBuilder.)`: a new empty mutable builder of capacity 16. |
| [1136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1136) | defn | `__cljn-host-new-StringBuilder-1` | `(StringBuilder. |
| [1149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1149) | defn | `__cljn-host-append-1` | `(.append sb x)`: appends the text of `x` to StringBuilder `sb` and returns `sb`, mutated in place. |
| [1162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1162) | defn | `__cljn-host-capacity-0` | `(.capacity x)`: the logical capacity of StringBuilder `x` under the JVM growth rule, or the size of java.nio.ByteBuffer `x` (#422). |
| [1179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1179) | defn- | `throwable-class?` | Whether class name symbol `c` names a registered Throwable class. |
| [1195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1195) | defn- | `throwable?` | Whether `x` is a native Throwable instance; values thrown directly (data maps, keywords) are not. |
| [1201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1201) | defn- | `host-throwable` | Returns a new instance of Throwable class symbol `cls` with `message`, `cause` and `data` (non-nil only for ExceptionInfo). |
| [1207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1207) | defn | `byte` | Coerces number `x` to a java.lang.Byte (#461): an immediate native value that arithmetic widens to a Long and that `=` and hashed collections treat as the Long… |
| [1220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1220) | defn | `__cljn-host-new-throwable-0` | `(Class.)` for Throwable class symbol `cls`: no message and no cause. |
| [1225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1225) | defn | `__cljn-host-new-throwable-1` | `(Class. |
| [1235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1235) | defn | `__cljn-host-new-throwable-2` | `(Class. |
| [1240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1240) | defn | `__cljn-host-new-ExceptionInfo-2` | `(clojure.lang.ExceptionInfo. |
| [1245](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1245) | defn | `__cljn-host-new-ExceptionInfo-3` | `(clojure.lang.ExceptionInfo. |
| [1250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1250) | defn- | `throwable-slot` | Slot `i` of throwable `t` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1256) | defn | `__cljn-host-getMessage-0` | `(.getMessage t)`: the message of throwable `t`, or nil. |
| [1261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1261) | defn | `__cljn-host-getCause-0` | `(.getCause t)`: the cause of throwable `t`, or nil. |
| [1268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1268) | defn | `__cljn-host-getStackTrace-0` | `(.getStackTrace t)` of a Throwable or Thread `t`: an empty vector, since native frames are not reported; the JVM returns an array of StackTraceElement. |
| [1274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1274) | defn | `__cljn-host-getData-0` | `(.getData e)`: the data map of ExceptionInfo `e`. |
| [1281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1281) | defn | `bean` | Returns the JavaBean properties of Throwable `x` as a map (#365): `:cause`, `:class`, `:localizedMessage`, `:message`, `:stackTrace` (empty: native frames are… |
| [1303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1303) | defn- | `future-object?` | Whether `x` is a future from `future-call`. |
| [1308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1308) | defn- | `future-outcome` | `[true v]` when calling `f` returns `v`, `[false e]` when it throws `e`. |
| [1313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1313) | defn | `future-call` | Calls the no-argument function `f` and returns a future holding its value or what it threw; `future` expands to `(future-call (fn [] body...))`. |
| [1325](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1325) | defn- | `future-value` | The value of future `fut`, or a java.util.concurrent.ExecutionException over what its body threw, as `deref` of a failed JVM future throws. |
| [1335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1335) | defn | `future?` | Returns true when `x` is a future from `future` or `future-call`. |
| [1340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1340) | defn | `future-done?` | Returns true for future `fut`, whose body has always run (#432). |
| [1346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1346) | defn | `shutdown-agents` | Returns nil. |
| [1352](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1352) | defn | `__cljn-host-new-StackTraceElement-4` | `(StackTraceElement. |
| [1358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1358) | defn- | `frame-slot` | Slot `i` of StackTraceElement `e` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1366) | defn | `__cljn-host-getClassName-0` | `(.getClassName e)`: the class name of StackTraceElement `e`. |
| [1371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1371) | defn | `__cljn-host-getMethodName-0` | `(.getMethodName e)`: the method name of StackTraceElement `e`. |
| [1376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1376) | defn | `__cljn-host-getFileName-0` | `(.getFileName e)`: the file name of StackTraceElement `e`, or nil. |
| [1381](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1381) | defn | `__cljn-host-getLineNumber-0` | `(.getLineNumber e)`: the line number of StackTraceElement `e`. |
| [1390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1390) | defn- | `arithmetic-error` | Throws java.lang.ArithmeticException with `message`. |
| [1395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1395) | defn | `__cljn-host-Math-floorDiv-2` | `(Math/floorDiv x y)`: the largest integer not above x / y. |
| [1405](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1405) | defn- | `number-format-error` | Throws java.lang.NumberFormatException with `message`. |
| [1410](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1410) | defn- | `radix-digit` | The value of char `c` as a digit of `radix` (2..36): ASCII `0`-`9`, then `a`-`z` or `A`-`Z` from 10; nil for any other char or a value not below `radix`. |
| [1422](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1422) | defn- | `parse-radix-digits` | Parses string `s`, an optional sign and digits of `radix`, as an integer in [`lo`, `hi`], accumulating negatively as the JVM does so the bound `lo` itself pars… |
| [1446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1446) | defn- | `parse-decimal` | Parses `s` for static `member` within [`lo`, `hi`]: nil throws NumberFormatException "Cannot parse null string", a non-string `:unsupported-host-call`. |
| [1456](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1456) | defn | `__cljn-host-Integer-parseInt-1` | `(Integer/parseInt s)`: decimal string `s` as an integer in the 32-bit range; malformed or out-of-range text throws NumberFormatException. |
| [1462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1462) | defn | `__cljn-host-Integer-valueOf-1` | `(Integer/valueOf s)`: decimal string `s` as an integer in the 32-bit range, as `__cljn-host-Integer-parseInt-1` (the JVM boxes the same value). |
| [1468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1468) | defn | `__cljn-host-Integer-valueOf-2` | `(Integer/valueOf s radix)`: string `s` in base `radix` (2..36) as an integer in the 32-bit range, as ring.util.codec parses `%XX` escapes (#452). |
| [1481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1481) | defn | `__cljn-host-byteValue-0` | `(.byteValue n)`: the low 8 bits of integer `n` as a signed Byte (two's complement truncation, as Number.byteValue); a double is first truncated toward zero. |
| [1490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1490) | defn | `__cljn-host-Long-parseLong-1` | `(Long/parseLong s)`: decimal string `s` as an integer. |
| [1497](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1497) | defn | `__cljn-host-Long-valueOf-1` | `(Long/valueOf s)`: decimal string `s` as an integer, as `__cljn-host-Long-parseLong-1` (the JVM boxes the same value). |
| [1510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1510) | defn- | `url-between?` | Whether integer `x` lies in [`low`, `high`]; native `<=` takes two arguments. |
| [1515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1515) | defn- | `utf-8-name?` | Whether `charset-name` is a string naming UTF-8: `UTF-8` or `UTF8`, any case. |
| [1523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1523) | def | `utf-8-charset` | *undocumented* |
| [1525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1525) | defn- | `utf-8-charset?` | Whether `charset` is UTF-8: a name accepted by `utf-8-name?` or the Charset value of `Charset/forName`. |
| [1532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1532) | defn | `__cljn-host-Charset-forName-1` | `(Charset/forName charset-name)`: the UTF-8 Charset for `UTF-8` or `UTF8` in any case, whose `str` is `UTF-8`. |
| [1547](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1547) | defn- | `url-utf-8!` | Throws `:unsupported-host-call` for `member` unless `charset` is UTF-8, by name (`UTF-8` or `UTF8`, any case) or as the Charset of `Charset/forName`; the JVM s… |
| [1555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1555) | def | `url-hex-digits` | *undocumented* |
| [1558](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1558) | defn- | `url-unreserved?` | Whether char `c` is left unencoded by URLEncoder: ASCII letters, digits and `.-*_`. |
| [1568](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1568) | defn- | `url-append-escaped!` | Appends each byte (0..255) of `bs` to StringBuilder `sb` as `%XX`. |
| [1577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1577) | defn- | `url-encode-step!` | Appends the encoding of the UTF-16 unit at index `i` of `units` (a surrogate pair counts as one character) to `sb` and returns the next index. |
| [1593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1593) | defn | `__cljn-host-URLEncoder-encode-2` | `(URLEncoder/encode s charset)`: `s` in application/x-www-form-urlencoded form: ASCII letters, digits and `.-*_` unchanged, space as `+`, every other character… |
| [1608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1608) | defn- | `url-decoder-error` | An IllegalArgumentException with message `URLDecoder: ` and `detail`. |
| [1613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1613) | defn- | `url-hex-value` | The value of ASCII hex digit char `c`, or nil. |
| [1624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1624) | defn- | `url-escape-byte` | The byte of the escape whose two characters start at index `j` of `units`, parsed as `Integer/parseInt` with radix 16 does (a leading `+` or `-` is a sign). |
| [1645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1645) | def | `utf8-replacement` | *undocumented* |
| [1647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1647) | defn- | `utf8-continuation?` | Whether byte `b` (nil at the end of input) is a UTF-8 continuation byte. |
| [1652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1652) | defn- | `utf8-step-2` | The [bytes next-index] step for 2-byte lead `b1` at index `i` of `bs`. |
| [1661](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1661) | defn- | `utf8-step-3` | The [bytes next-index] step for 3-byte lead `b1` at index `i` of `bs`; an overlong form, a bad continuation or a surrogate is replaced as the JDK does. |
| [1674](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1674) | defn- | `utf8-bad-second-of-4?` | Whether `b2` cannot follow 4-byte lead `b1` (out of range or not a continuation byte). |
| [1682](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1682) | defn- | `utf8-step-4` | The [bytes next-index] step for 4-byte lead `b1` (240..247) at index `i` of `bs`, following the JDK's replacement lengths. |
| [1696](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1696) | defn- | `utf8-step` | Decodes the sequence at index `i` of byte vector `bs` as `new String(bytes, UTF_8)` does: returns [valid-utf8-bytes next-index], with U+FFFD for a malformed se… |
| [1709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1709) | defn- | `utf8-decode-replacing` | The string of byte vector `bs` (0..255), malformed UTF-8 replaced by U+FFFD. |
| [1719](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1719) | defn- | `url-decode-run!` | Decodes the run of `%XX` escapes starting at index `i` of `units`, appends its UTF-8 text to `sb` and returns the index after it. |
| [1734](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1734) | defn | `__cljn-host-URLDecoder-decode-2` | `(URLDecoder/decode s charset)`: `s` decoded from application/x-www-form-urlencoded form: `+` as space and each run of `%XX` escapes as UTF-8, malformed bytes… |
| [1754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1754) | defn | `__cljn-host-Boolean-valueOf-1` | `(Boolean/valueOf x)`: a boolean `x` itself; for a string, true exactly when it equals "true" ignoring case; nil is false. |
| [1764](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1764) | defn | `__cljn-host-System-getenv-1` | `(System/getenv variable)`: the process environment variable `variable`, or nil. |
| [1769](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1769) | defn | `__cljn-host-System-getenv-0` | `(System/getenv)`: a snapshot of the process environment as a map of strings; the JVM returns an unmodifiable java.util.Map. |
| [1775](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1775) | defn | `__cljn-host-System-getProperty-2` | `(System/getProperty property default)`: the native value of system property `property`, else `default`. |
| [1788](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1788) | defn | `__cljn-host-System-getProperty-1` | `(System/getProperty property)`: see `__cljn-host-System-getProperty-2`; nil when undefined. |
| [1794](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1794) | defn | `__cljn-host-System-console-0` | `(System/console)`: nil, since the native runtime has no java.io.Console; the JVM also returns nil when the process is not attached to a terminal. |
| [1804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1804) | defn | `__cljn-host-getClass-0` | Eagerly returns the class name of `x`, as `class` does, for one argument. |
| [1811](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1811) | defn- | `simple-class-name` | The part of class name string `n` after its last dot. |
| [1820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1820) | defn | `__cljn-host-getSimpleName-0` | `(.getSimpleName c)`: the name of class `c` without its package. |
| [1830](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1830) | def | `main-thread` | *undocumented* |
| [1833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1833) | defn- | `thread?` | Whether `x` is the native Thread. |
| [1838](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1838) | defn | `__cljn-host-getContextClassLoader-0` | `(.getContextClassLoader thread)`: the native class loader of Thread `thread`, which loads no class (#367). |
| [1846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1846) | defn | `__cljn-host-loadClass-1` | `(.loadClass loader name)`: always throws ClassNotFoundException with message `name`, as compiled programs cannot load classes; the JVM loads the class when it… |
| [1859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1859) | def | `embedded-resources` | *undocumented* |
| [1861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1861) | defn | `__cljn-resources-init!` | Installs the map of embedded resource names to contents `resources`; called once by the form that `clojure-native build` generates for its declared `--resource… |
| [1869](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1869) | defn | `__cljn-resource` | The embedded resource named `resource-name` as a `java.net.URL` host object whose slots are the name and its content, which `slurp` returns, or nil when no dec… |
| [1879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1879) | defn | `__cljn-host-getMethod-2` | `(.getMethod class name parameter-types)`: always throws `:unsupported-host-call`; there is no native reflection. |
| [1885](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1885) | defn | `__cljn-host-invoke-2` | `(.invoke method target args)`: always throws `:unsupported-host-call`; there is no native reflection. |
| [1891](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1891) | defn | `__cljn-host-Thread-currentThread-0` | `(Thread/currentThread)`: the runtime's single thread, always the same object. |
| [1896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1896) | defn | `__cljn-host-getName-0` | `(.getName x)`: the fully qualified name of class `x` (a class name symbol, a keyword for a record class), the name of Thread `x`, `main`, the name of slf4j Lo… |
| [1909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1909) | defn- | `atomic-long?` | Whether `x` is a native AtomicLong. |
| [1914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1914) | defn | `__cljn-host-new-AtomicLong-0` | `(AtomicLong.)`: a mutable box holding 0. |
| [1920](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1920) | defn | `__cljn-host-new-AtomicLong-1` | `(AtomicLong. |
| [1927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1927) | defn- | `atomic-value` | The value of AtomicLong `a` for host member `member`; other receivers throw `:unsupported-host-call`. |
| [1933](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1933) | defn | `__cljn-host-get-0` | `(.get a)`: the value of AtomicLong `a`. |
| [1938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1938) | defn | `__cljn-host-set-1` | `(.set a n)`: stores `n` in AtomicLong `a`; returns nil, as the JVM's void. |
| [1945](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1945) | defn | `__cljn-host-incrementAndGet-0` | `(.incrementAndGet a)`: adds one to AtomicLong `a` and returns the new value. |
| [1950](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1950) | defn | `__cljn-host-decrementAndGet-0` | `(.decrementAndGet a)`: subtracts one from AtomicLong `a` and returns the new value. |
| [1956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1956) | defn | `__cljn-host-getAndIncrement-0` | `(.getAndIncrement a)`: adds one to AtomicLong `a` and returns the old value. |
| [1963](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1963) | defn | `__cljn-host-addAndGet-1` | `(.addAndGet a n)`: adds `n` to AtomicLong `a` and returns the new value. |
| [1968](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1968) | defn | `__cljn-host-getAndSet-1` | `(.getAndSet a n)`: stores `n` in AtomicLong `a` and returns the old value. |
| [1975](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1975) | defn | `__cljn-host-compareAndSet-2` | `(.compareAndSet a expected n)`: stores `n` in AtomicLong `a` and returns true when its value equals `expected`; otherwise returns false. |
| [1988](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1988) | def | `empty-queue` | *undocumented* |
| [1991](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1991) | defn | `__cljn-host-PersistentQueue-EMPTY` | `PersistentQueue/EMPTY`: the empty FIFO queue; `conj` adds at the back, `peek` and `pop` work at the front. |
| [1997](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1997) | defn- | `queue?` | Whether `x` is a native PersistentQueue. |
| [2002](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2002) | defn- | `illegal-state` | Throws IllegalStateException with `message`. |
| [2007](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2007) | defn | `peek` | Returns the item `pop` would remove: the last item of a vector, the first of a list, seq or PersistentQueue, and nil for nil or an empty collection. |
| [2017](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2017) | defn- | `pop-vector` | Vector `v` without its last item; throws IllegalStateException when empty. |
| [2024](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2024) | defn- | `pop-queue` | PersistentQueue `q` without its front item; an empty queue is returned as is. |
| [2032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2032) | defn | `pop` | Returns `coll` without the item `peek` returns: a vector without its last item, a list without its first and a PersistentQueue without its front; nil for nil. |
| [2052](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2052) | def | `var-table` | *undocumented* |
| [2054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2054) | defn | `__cljn-var` | Returns the interned Var of qualified symbol `sym`, creating it on first use with `getter`, a function of no arguments returning the var's value, and `setter`,… |
| [2065](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2065) | defn | `make-array` | Always throws: compiled programs have no Java arrays. |
| [2073](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2073) | defn- | `var-setter` | The setter of Var `v`; a non-Var throws `:unsupported-host-call`, and a Var without one (a `defn`) throws IllegalStateException with the JVM's message. |
| [2083](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2083) | defn- | `check-vars` | Throws unless every element of `vars` is a Var that can be bound. |
| [2089](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2089) | defn- | `set-vars!` | Stores each value of `values` in the Var with the same index in `vars`. |
| [2095](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2095) | defn | `with-bindings*` | Calls `f` with no arguments while each Var key of map `bindings` holds its value, restoring the previous values when `f` returns or throws; returns the result… |
| [2112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2112) | defn | `eval` | Always throws: compiled programs cannot evaluate forms at run time. |
| [2128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2128) | def | `slf4j-level-names` | *undocumented* |
| [2130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2130) | defn- | `slf4j-rank` | The rank of level name `text` (trace 0 to error 4, off 5), ignoring case; info (2) for nil or an unknown name, as slf4j-simple falls back to INFO. |
| [2145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2145) | def | `slf4j-threshold` | *undocumented* |
| [2149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2149) | def | `slf4j-loggers` | *undocumented* |
| [2151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2151) | defn- | `slf4j-logger-name` | The logger name of `x`: a string, or the name of a class value. |
| [2159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2159) | defn | `__cljn-host-LoggerFactory-getLogger-1` | `(LoggerFactory/getLogger name)`: the Logger named by string `name`, or by the name of a class value; the same object for an equal name. |
| [2170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2170) | defn- | `slf4j-enabled?` | Whether Logger `l` writes level rank `rank`; other receivers throw for host member `member`. |
| [2178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2178) | defn- | `slf4j-write!` | Writes the line of `message` at level rank `rank` for Logger `l` to stderr, then the toString of Throwable `t` when non-nil; slf4j-simple prints the full stack… |
| [2188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2188) | defn- | `slf4j-log!` | Logs `args`, `[message]` or `[message throwable]`, at level rank `rank` when Logger `l` enables it, for host member `member`; returns nil. |
| [2201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2201) | defn | `__cljn-host-isTraceEnabled-0` | `(.isTraceEnabled logger)`: whether the threshold is trace. |
| [2206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2206) | defn | `__cljn-host-isDebugEnabled-0` | `(.isDebugEnabled logger)`: whether the threshold is debug or lower. |
| [2211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2211) | defn | `__cljn-host-isInfoEnabled-0` | `(.isInfoEnabled logger)`: whether the threshold is info or lower. |
| [2216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2216) | defn | `__cljn-host-isWarnEnabled-0` | `(.isWarnEnabled logger)`: whether the threshold is warn or lower. |
| [2221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2221) | defn | `__cljn-host-isErrorEnabled-0` | `(.isErrorEnabled logger)`: whether the threshold is error or lower. |
| [2226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2226) | defn | `__cljn-host-trace-1` | `(.trace logger message)`: logs `message` at TRACE; returns nil. |
| [2231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2231) | defn | `__cljn-host-trace-2` | `(.trace logger message throwable)`: logs at TRACE with `throwable`. |
| [2236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2236) | defn | `__cljn-host-debug-1` | `(.debug logger message)`: logs `message` at DEBUG; returns nil. |
| [2241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2241) | defn | `__cljn-host-debug-2` | `(.debug logger message throwable)`: logs at DEBUG with `throwable`. |
| [2246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2246) | defn | `__cljn-host-info-1` | `(.info logger message)`: logs `message` at INFO; returns nil. |
| [2251](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2251) | defn | `__cljn-host-info-2` | `(.info logger message throwable)`: logs at INFO with `throwable`. |
| [2256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2256) | defn | `__cljn-host-warn-1` | `(.warn logger message)`: logs `message` at WARN; returns nil. |
| [2261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2261) | defn | `__cljn-host-warn-2` | `(.warn logger message throwable)`: logs at WARN with `throwable`. |
| [2266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2266) | defn | `__cljn-host-error-1` | `(.error logger message)`: logs `message` at ERROR; returns nil. |
| [2271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2271) | defn | `__cljn-host-error-2` | `(.error logger message throwable)`: logs at ERROR with `throwable`. |
| [2278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2278) | def | `slf4j-mdc` | *undocumented* |
| [2280](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2280) | defn | `__cljn-host-MDC-getMDCAdapter-0` | `(MDC/getMDCAdapter)`: the no-op MDC adapter, always the same object. |
| [2285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2285) | defn- | `mdc-noop` | Returns nil for MDC adapter `a`; other receivers throw for host member `member`. |
| [2292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2292) | defn | `__cljn-host-get-1` | `(.get mdc key)`: nil, as the no-op adapter stores nothing. |
| [2297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2297) | defn | `__cljn-host-put-2` | `(.put mdc key value)`: does nothing; returns nil. |
| [2302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2302) | defn | `__cljn-host-remove-1` | `(.remove mdc key)`: does nothing; returns nil. |
| [2307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2307) | defn | `__cljn-host-clear-0` | `(.clear mdc)`: does nothing; returns nil. |
| [2312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2312) | defn | `__cljn-host-setContextMap-1` | `(.setContextMap mdc m)`: does nothing; returns nil. |
| [2317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2317) | defn | `__cljn-host-getCopyOfContextMap-0` | `(.getCopyOfContextMap mdc)`: nil, as the no-op adapter returns null. |
| [2322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2322) | defn | `filterv` | Eagerly returns a vector of the items of `coll` for which `(pred item)` is truthy, in order; nil gives an empty vector. |
| [2328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2328) | def | `*ns*` | The current namespace at run time: the symbol `user`, as in a JVM program started through `-main`. |
| [2333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2333) | defn | `ns-name` | Returns the name symbol of namespace `n`; natively a namespace is its symbol. |
| [2338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2338) | defn | `gensym` | Returns a fresh symbol named `prefix` (default `G__`) followed by a number unique within the running program. |
| [2346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2346) | defn | `subs` | Returns the substring of string `s` from `start` (inclusive) to `end` (exclusive, default the end of `s`). |
| [2356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2356) | defn | `pr-str` | Returns the `pr` form of the arguments as one string, separated by spaces. |
| [2376](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2376) | defmulti | `print-method` | Writes the printed form of `x` to the java.io.Writer `writer`; returns nil. |
| [2387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2387) | defmethod | `print-method :default` | *undocumented* |
| [2390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2390) | defn- | `print-with-method` | Returns the text `(print-method x w)` writes to a fresh string Writer. |
| [2399](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2399) | defn | `__cljn-record-field` | `(.field r)` for a field `k` (a keyword) declared by some record of the program: the value of that field of record `r`. |
| [2415](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2415) | defn- | `output-stream-write!` | Writes `x` to native byte output stream `out` (#413): byte array `x` as is, an integer as the byte `(mod x 256)` as java.io.OutputStream.write(int) does, and a… |
| [2428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2428) | defn | `__cljn-host-write-1` | `(.write writer x)` on a java.io.Writer: writes string `x`, or the character `x` given as a character or an integer code; returns nil. |
| [2452](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2452) | defn- | `piped-input?` | Whether `x` is a java.io.PipedInputStream host object. |
| [2457](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2457) | defn- | `pipe-error` | Throws java.io.IOException with `message`, as the JVM pipe does. |
| [2462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2462) | defn- | `piped-source!` | The byte input stream behind PipedInputStream `in`. |
| [2478](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2478) | defn- | `native-input` | The native byte input stream that input stream `in` reads from. |
| [2483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2483) | defn- | `pushback-input?` | Whether `x` is a java.io.PushbackInputStream host object. |
| [2488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2488) | defn- | `input-stream?` | Whether `x` is a java.io.InputStream view: a native byte input stream, a PushbackInputStream or a PipedInputStream. |
| [2494](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2494) | defn- | `read-byte!` | The next byte (0..255) of input stream `in`, or -1 at its end; pushed-back bytes come first. |
| [2506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2506) | defn- | `remaining-bytes!` | A vector of the bytes (0..255) left in input stream `in`, consuming them. |
| [2515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2515) | defn | `__cljn-host-new-PipedInputStream-0` | `(PipedInputStream.)`: an unconnected pipe; see `piped-source!` for how it reads without a second thread (#432). |
| [2521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2521) | defn | `__cljn-host-new-PipedOutputStream-0` | `(PipedOutputStream.)`: a new native byte output stream, without the JVM's 1024-byte pipe buffer, so writes never block (#432). |
| [2527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2527) | defn | `__cljn-host-connect-1` | `(.connect in out)`: connects PipedInputStream `in` to output stream `out` and returns nil. |
| [2537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2537) | defn | `__cljn-host-getBytes-0` | `(.getBytes s)`: the UTF-8 bytes of string `s`, the JVM default charset since JDK 18. |
| [2543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2543) | defn | `__cljn-host-getBytes-1` | `(.getBytes s charset)`: see `__cljn-host-getBytes-0`; `charset` must be UTF-8, by name or as a Charset value (#452); other charsets throw `:unsupported-host-c… |
| [2556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2556) | defn- | `byte-octet` | The octet 0..255 of the low 8 bits of number `x`, as Number.byteValue keeps. |
| [2561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2561) | defn | `byte-array` | Returns a new mutable byte array. |
| [2580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2580) | defn- | `byte-index!` | Throws ArrayIndexOutOfBoundsException with the JVM's message unless integer `i` indexes byte array `bs`. |
| [2589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2589) | defn | `aget` | Returns item `i` of byte array `array` as a signed java.lang.Byte. |
| [2600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2600) | defn | `aset` | Stores Byte `v` at index `i` of byte array `array` in place and returns `v`. |
| [2612](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2612) | defn | `alength` | Returns the number of items of byte array `array`; any other value throws `:unsupported-host-call`. |
| [2618](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2618) | defn- | `decode-utf-8` | The string of byte array `bs` decoded as UTF-8, malformed input replaced by U+FFFD as `new String(bytes, UTF_8)` does. |
| [2624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2624) | defn | `__cljn-host-new-String-1` | `(String. |
| [2634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2634) | defn | `__cljn-host-new-String-2` | `(String. |
| [2647](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2647) | def | `base64-alphabet` | ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/ |
| [2650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2650) | defn | `__cljn-host-Base64-getEncoder-0` | `(Base64/getEncoder)`: the basic Base64 encoder, with padding (RFC 4648). |
| [2655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2655) | defn | `__cljn-host-Base64-getDecoder-0` | `(Base64/getDecoder)`: the basic Base64 decoder (RFC 4648). |
| [2660](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2660) | defn- | `base64-encode-unit` | Appends to vector `out` the four ASCII codes encoding the `k` (1..3) octets of byte array `bs` at index `i`, padded with `=` (61). |
| [2673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2673) | defn | `__cljn-host-encode-1` | `(.encode encoder bs)`: a new byte array with the basic Base64 encoding of byte array `bs`, padded with `=`. |
| [2686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2686) | defn- | `base64-error` | Throws IllegalArgumentException with the JDK Base64 decoder's `message`. |
| [2691](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2691) | defn- | `base64-value` | The sextet of ASCII code `b` in the basic alphabet, -2 for `=`, or -1. |
| [2703](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2703) | defn- | `base64-illegal` | Throws the error of illegal input byte `b` (0..255), named in signed lowercase hex as the JDK's Integer.toString(b, 16). |
| [2712](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2712) | defn- | `base64-padding-end` | The index after the `=` padding that ends a unit at index `sp` (just past the first `=`) with `shift` bits pending, as the JDK decoder accepts it; a lone `=` a… |
| [2723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2723) | defn- | `base64-flush` | Appends to `out` the octets left in `bits` when decoding stops with `shift`; a unit with a single sextet throws. |
| [2733](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2733) | defn- | `base64-emit` | Appends the three octets of the 24-bit unit `bits` to `out`. |
| [2738](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2738) | defn- | `base64-decode-octets` | Decodes vector `src` of input bytes (0..255) as the JDK basic decoder: returns `[octets end]`, where `end` is the index after the last consumed byte (padding i… |
| [2757](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2757) | defn- | `base64-source` | The input bytes (0..255) of `.decode` argument `x`: a byte array, or a string encoded as ISO-8859-1 (other characters become `?`); nil otherwise. |
| [2765](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2765) | defn | `__cljn-host-decode-1` | `(.decode decoder x)`: a new byte array decoded from the basic Base64 byte array or string `x`, padding optional. |
| [2785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2785) | defn | `__cljn-host-new-StringTokenizer-2` | `(StringTokenizer. |
| [2795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2795) | defn- | `tokenizer-skip` | The first index at or after `i` of string `s` whose unit is (when `in?`) or is not (when not `in?`) in set `delims`, or the length of `s`. |
| [2805](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2805) | defn- | `tokenizer-start` | The index of the next token of StringTokenizer `t` for host member `member`, or the length of its string when no token remains; other receivers throw `:unsuppo… |
| [2815](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2815) | defn | `__cljn-host-hasMoreTokens-0` | `(.hasMoreTokens t)`: whether StringTokenizer `t` has another token. |
| [2820](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2820) | defn | `__cljn-host-nextToken-0` | `(.nextToken t)`: the next token of StringTokenizer `t`, a maximal run of non-delimiter units, advancing past it; with no token left, throws NoSuchElementExcep… |
| [2833](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2833) | defn | `__cljn-host-new-MapEntry-2` | `(MapEntry. |
| [2840](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2840) | defn | `__cljn-host-new-ByteArrayInputStream-1` | `(ByteArrayInputStream. |
| [2846](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2846) | defn | `__cljn-host-new-ByteArrayOutputStream-0` | `(ByteArrayOutputStream.)`: a new native byte output stream. |
| [2851](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2851) | defn | `__cljn-host-new-ByteArrayOutputStream-1` | `(ByteArrayOutputStream. |
| [2862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2862) | defn | `__cljn-host-toByteArray-0` | `(.toByteArray out)`: the bytes written so far to byte output stream `out`. |
| [2867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2867) | defn | `__cljn-host-new-PushbackInputStream-1` | `(PushbackInputStream. |
| [2875](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2875) | defn | `__cljn-host-read-0` | `(.read in)`: the next byte (0..255) of input stream `in`, or -1 at its end. |
| [2881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2881) | defn | `__cljn-host-unread-1` | `(.unread in b)`: pushes byte `(mod b 256)` back into PushbackInputStream `in`. |
| [2892](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2892) | defn | `__cljn-host-close-0` | `(.close x)`: closes a native stream or writer, or the stream under a PushbackInputStream or a channel (#422); returns nil. |
| [2905](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2905) | defn | `__cljn-host-flush-0` | `(.flush w)`: flushes writer or output stream `w`; returns nil. |
| [2910](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2910) | defn | `__cljn-host-new-InputStreamReader-2` | `(InputStreamReader. |
| [2921](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2921) | defn | `__cljn-host-new-InputStreamReader-1` | `(InputStreamReader. |
| [2927](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2927) | defn | `__cljn-host-new-PushbackReader-1` | `(PushbackReader. |
| [2933](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2933) | defn | `__cljn-host-new-OutputStreamWriter-2` | `(OutputStreamWriter. |
| [2941](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2941) | defn | `__cljn-host-new-OutputStreamWriter-1` | `(OutputStreamWriter. |
| [2952](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2952) | defn- | `byte-buffer?` | Whether `x` is a java.nio.ByteBuffer host object. |
| [2957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2957) | defn- | `writable-channel?` | Whether `x` is a channel from `Channels/newChannel` over an output stream. |
| [2962](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2962) | defn- | `readable-channel?` | Whether `x` is a channel from `Channels/newChannel` over an input stream. |
| [2967](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2967) | defn- | `byte-buffer-of` | A ByteBuffer over byte array `b`, positioned at 0 with its whole size as limit. |
| [2972](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2972) | defn- | `buffer-member` | Slot `i` of ByteBuffer `bb` for member `member`; other receivers throw `:unsupported-host-call`. |
| [2978](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2978) | defn | `__cljn-host-ByteBuffer-wrap-1` | `(ByteBuffer/wrap b)`: a buffer over byte array `b` (shared, as on the JVM, though native byte arrays are immutable). |
| [2984](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2984) | defn | `__cljn-host-ByteBuffer-allocate-1` | `(ByteBuffer/allocate n)`: a buffer of `n` zero bytes. |
| [2994](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2994) | defn | `__cljn-host-position-0` | `(.position bb)`: the index of the next byte ByteBuffer `bb` gives. |
| [2999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2999) | defn | `__cljn-host-limit-0` | `(.limit bb)`: the index after the last byte ByteBuffer `bb` gives. |
| [3004](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3004) | defn | `__cljn-host-remaining-0` | `(.remaining bb)`: the bytes left between position and limit of `bb`. |
| [3009](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3009) | defn | `__cljn-host-hasRemaining-0` | `(.hasRemaining bb)`: whether ByteBuffer `bb` has bytes left. |
| [3014](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3014) | defn- | `channel-write!` | `(.write channel bb)` on a WritableByteChannel: writes the remaining bytes of ByteBuffer `bb` to the channel's stream, moves `bb`'s position to its limit and r… |
| [3026](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3026) | defn | `__cljn-closeable-instance?` | Internal: `(instance? |
| [3034](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3034) | defn | `__cljn-host-Channels-newChannel-1` | `(Channels/newChannel stream)`: a writable channel over native byte output stream `stream`, or a readable channel over input stream `stream`. |
| [3045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3045) | defn | `__cljn-host-Channels-newInputStream-1` | `(Channels/newInputStream channel)`: the input stream under a readable channel from `Channels/newChannel`, read from its current position; the JVM returns a ne… |
| [3054](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3054) | defn | `boolean` | Returns true when `x` is truthy and false for nil and false. |
| [3059](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3059) | defn | `boolean?` | Returns true when `x` is the boolean `true` or `false`. |
| [3064](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3064) | defn | `simple-keyword?` | Returns true when `x` is a keyword without a namespace. |
| [3069](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3069) | defn | `ident?` | Returns true when `x` is a keyword or a symbol. |
| [3074](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3074) | defn | `simple-ident?` | Returns true when `x` is a keyword or symbol without a namespace. |
| [3079](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3079) | defn | `qualified-ident?` | Returns true when `x` is a keyword or symbol with a namespace. |
| [3084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3084) | defn | `simple-symbol?` | Returns true when `x` is a symbol without a namespace. |
| [3089](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3089) | defn | `qualified-symbol?` | Returns true when `x` is a symbol with a namespace. |
| [3094](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3094) | defn | `qualified-keyword?` | Returns true when `x` is a keyword with a namespace. |
| [3099](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3099) | defn | `array-map` | Returns a map of the alternating keys and values `kvs`, later keys winning. |
| [3110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3110) | defn | `tap>` | Sends a value to the tap set and returns true. |
| [3116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3116) | defn | `not=` | Returns true when the arguments are not all equal: the negation of `=`. |
| [3130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3130) | defn | `comp` | Returns the composition of `fs`, applied right to left. |
| [3147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3147) | defn | `identity` | Returns `x` unchanged. |
| [3151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3151) | defn | `second` | Returns the second item of `coll`, or nil when it is absent. |
| [3155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3155) | defn | `last` | Eagerly traverses `coll` and returns its final item, or nil when empty. |
| [3162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3162) | defn | `concat` | Returns a seq of the items of every collection in order. |
| [3173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3173) | defn | `mapcat` | Eagerly concatenates the collections returned by applying `f` to `coll`. |
| [3180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3180) | defn | `count-if` | Eagerly counts items in `coll` for which `pred` is truthy. |
| [3185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3185) | defn | `ex-info` | Creates a `clojure.lang.ExceptionInfo` with message `msg`, data map `data` and optional `cause` (#325). |
| [3198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3198) | defn | `ex-data` | Returns the data map of an ExceptionInfo, a data map thrown directly as itself, and nil for other values, including other throwables. |
| [3210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3210) | defn | `ex-message` | Returns the message of throwable `e`, or nil for other values. |
| [3215](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3215) | defn | `ex-cause` | Returns the cause of throwable `e`, or nil for other values. |
| [3223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3223) | defn | `read` | Reads one object from a string reader. |
| [3234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3234) | defn | `get-in` | Returns the value at the key path `ks` in nested associative `m`. |
| [3248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3248) | defn | `assoc-in` | Associates `v` at the key path `ks` in nested associative `m`. |
| [3258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3258) | defn | `update` | Returns `m` with the value at `k` replaced by `(apply f old args)`. |
| [3265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3265) | defn | `update-in` | Applies `f` with `args` to the value at the key path `ks` in nested `m`. |
| [3272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3272) | defn | `merge-with` | Returns the maps merged left to right, combining the values of a key present in several maps with `(f earlier later)`; nil when every map is nil or there are n… |
| [3285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3285) | defn | `merge` | Returns a map with the entries of each map in `maps`, later keys winning. |
| [3298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3298) | defn | `select-keys` | Returns a map with the entries of `m` whose keys are in `ks`. |
| [3305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3305) | defn | `zipmap` | Returns a map pairing each key of `ks` with the value at the same position of `vs`. |
| [3315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3315) | defn | `reduce-kv` | Folds `(f acc k v)` over the entries of map `m`, or the index/value pairs of a vector. |
| [3329](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3329) | defn | `group-by` | Returns a map from each value of `(f x)` to the vector of items `x` that produced it. |
| [3342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3342) | defn | `sequential?` | Returns true for vectors and native seqs (lists and cons cells). |
| [3346](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3346) | defn | `seq` | Returns a seq of `coll`, or nil when it is empty or nil. |
| [3356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3356) | defn | `key` | Returns the key of map entry `e`. |
| [3362](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3362) | defn | `val` | Returns the value of map entry `e`, a `[k v]` vector natively. |
| [3367](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3367) | defn | `vec` | Returns a vector with the items of `coll`, or an empty vector for nil. |
| [3371](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3371) | defn- | `compare-with` | Applies comparator `c` as the JVM `AFunction.compare` does. |
| [3382](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3382) | defn- | `merge-sorted` | Merges sorted vectors `xs` and `ys` under `c`, keeping `xs` first on ties. |
| [3392](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3392) | defn- | `merge-sort` | Stable merge sort of vector `v` under comparator `c`. |
| [3400](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3400) | defn | `sort` | Returns the items of `coll` sorted by `compare` or comparator `c`. |
| [3409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3409) | defn | `sort-by` | Returns the items of `coll` sorted by `(keyfn item)`, with `compare` or `c`. |
| [3416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3416) | defn | `list*` | Returns a seq of the leading items followed by the items of the last argument. |
| [3425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3425) | defn- | `flatten-into` | Conjoins the leaves of sequential `x` onto vector `acc`, depth first. |
| [3430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3430) | defn | `flatten` | Returns the non-sequential leaves of nested vectors and lists, in order. |
| [3438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3438) | defn | `interpose` | Returns the items of `coll` separated by `sep`. |
| [3448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3448) | defn- | `partition-with` | Collects chunks of `n` items every `step` items of `coll`. |
| [3464](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3464) | defn | `partition` | Returns lists of `n` items taken every `step` items (default `n`) of `coll`. |
| [3472](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3472) | defn- | `extend-runs` | Returns `[runs run k]` after adding `x`, whose key is `kx`, to the current run, or after closing the run and starting a new one when the key changes. |
| [3481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3481) | defn | `partition-by` | Returns a seq of lists of consecutive items of `coll` for which `(f item)` returns the same value; a change of value starts a new list. |
| [3490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3490) | defn | `juxt` | Returns a function that applies each of `fs` to its arguments, collecting a vector. |
| [3495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3495) | defn | `fnil` | Returns `f` with nil leading arguments replaced by the given defaults. |
| [3505](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3505) | defn | `partial` | Returns `f` with `args` supplied before the arguments of each later call. |
| [3525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3525) | def | `regex-literals` | *undocumented* |
| [3528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3528) | defn- | `pattern?` | Whether `x` is a native java.util.regex.Pattern. |
| [3533](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3533) | defn- | `compile-pattern` | Returns a new Pattern for pattern string `source`. |
| [3545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3545) | defn | `__cljn-regex-literal` | Internal: the Pattern of the regex literal at site `site` with text `source`, compiled on first evaluation; the analyzer has already validated it. |
| [3554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3554) | defn- | `regex-groups` | The value of an engine match: the matched string without groups, else the vector of the whole match and every group (nil when unset), as re-groups. |
| [3563](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3563) | defn- | `regex-operands` | Throws `:unsupported-host-call` for `fname` unless `re` is a Pattern and `s` a string (the JVM throws ClassCastException or NullPointerException). |
| [3572](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3572) | defn- | `regex-search` | The engine match of Pattern `re` in string `s` at or after cursor `from`, or nil, also when `from` is nil (the search is exhausted). |
| [3579](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3579) | defn- | `regex-resume` | The cursor after match `m` of `s` where the next search starts: its end, or one code point further for an empty match (nil at the end of `s`), as Matcher.find… |
| [3588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3588) | defn | `re-pattern` | Returns `s` when it is a Pattern, else a new Pattern compiled from string `s` at run time. |
| [3600](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3600) | defn | `re-matches` | Returns the match of Pattern `re` against the whole string `s`: nil, the matched string when `re` has no groups, else a vector of the match and each group (nil… |
| [3609](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3609) | defn | `re-find` | Returns the leftmost-first match of Pattern `re` in string `s`, shaped as `re-matches` returns it, or nil. |
| [3616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3616) | defn- | `regex-matches-from` | The engine matches of `re` in `s` from cursor `from`, in order, with Matcher.find's advance past empty matches. |
| [3626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3626) | defn | `re-seq` | Returns the successive matches of Pattern `re` in string `s`, each shaped as `re-find` returns it, or nil when there is none. |
| [3634](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3634) | defn- | `drop-trailing-empty` | Vector `parts` without its trailing empty strings. |
| [3641](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3641) | defn- | `split-taken` | The parts of a split of `s` whose matches were taken up to cursor `index`, with the rest of `s` appended, trailing empty strings removed for limit 0. |
| [3648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3648) | defn | `__cljn-regex-split` | Internal: `clojure.string/split` of string `s` around Pattern `re` with `limit`, following java.util.regex.Pattern.split: at most `limit` parts when positive,… |
| [3669](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3669) | defn- | `replacement-error` | Throws IllegalArgumentException with `message`, as Matcher replacement parsing does on the JVM. |
| [3675](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3675) | defn- | `replacement-digit` | The value of decimal digit char `c`, or nil for another char or nil. |
| [3683](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3683) | defn- | `replacement-group` | Reads the group number of a `$` reference starting at index `i` of the replacement's UTF-16 units `units`, for engine match `m`: the longest digit run naming a… |
| [3707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3707) | defn- | `append-escaped` | Appends the code point after the backslash at index `i` of `replacement` (UTF-16 units `units`) to `sb`; returns the index after it. |
| [3723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3723) | defn- | `append-group` | Appends the group named by the `$` reference at index `i` of `units` for engine match `m` to `sb` (nothing for an unset group); returns the index after the ref… |
| [3734](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3734) | defn- | `expand-replacement` | Appends replacement string `replacement` for engine match `m` to string builder `sb` with Java's rules: `$n` is group n and a backslash takes the next characte… |
| [3754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3754) | defn- | `replace-match` | Appends the replacement of engine match `m` to `sb`: `replacement` expanded as a Java replacement string, or the string a function returns for the match's grou… |
| [3766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3766) | defn | `__cljn-regex-replace` | Internal: `clojure.string/replace` (`first?` false) or `replace-first` (`first?` true) of Pattern `re` in string `s` by `replacement`, a Java replacement strin… |
| [3787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3787) | defn | `__cljn-host-pattern-0` | `(.pattern p)`: the source string of Pattern `p`. |
| [3795](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3795) | defn | `__cljn-host-Pattern-compile-1` | `(Pattern/compile s)`: `re-pattern` of string `s` (flags are not supported). |
| [3802](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3802) | defn | `__cljn-host-Pattern-quote-1` | `(Pattern/quote s)`: a pattern string matching `s` literally, `\Q…\E` quoted with each `\E` inside `s` escaped as on the JVM. |
| [3816](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3816) | defn- | `file-object?` | Whether `x` is a java.io.File host object. |
| [3821](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3821) | defn- | `file-path` | The path of File `f`, or `:unsupported-host-call` for `member` on another receiver. |
| [3827](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3827) | defn- | `file-normalize` | `path` as java.io.File stores it on Unix: repeated slashes collapse into one and a trailing slash is dropped, except for the root itself. |
| [3837](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3837) | defn- | `new-file` | A File over `path`, normalized. |
| [3842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3842) | defn | `__cljn-host-new-File-1` | `(File. |
| [3849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3849) | defn | `__cljn-host-new-File-2` | `(File. |
| [3862](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3862) | defn- | `file-split` | `[parent name]` of normalized path `path`: parent is nil without a slash, and `/` for a child of the root, as java.io.File reports them. |
| [3873](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3873) | defn | `__cljn-host-getPath-0` | `(.getPath f)`: the normalized path of File `f`. |
| [3878](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3878) | defn- | `file-last-name` | The last name of File `f`'s path, `getName` on the JVM. |
| [3883](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3883) | defn | `__cljn-host-getParent-0` | `(.getParent f)`: the path of File `f` without its last name, or nil when it has no parent. |
| [3889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3889) | defn | `__cljn-host-getAbsolutePath-0` | `(.getAbsolutePath f)`: the path of File `f`, resolved against the process working directory when relative; `..` and `.` are kept, as on the JVM. |
| [3896](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3896) | defn | `__cljn-host-getCanonicalPath-0` | `(.getCanonicalPath f)`: the absolute path of File `f` with symbolic links resolved when it exists. |
| [3904](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3904) | defn | `__cljn-host-exists-0` | `(.exists f)`: whether the path of File `f` names an existing file. |
| [3909](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3909) | defn | `__cljn-host-isDirectory-0` | `(.isDirectory f)`: whether File `f` names an existing directory. |
| [3914](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3914) | defn | `__cljn-host-isFile-0` | `(.isFile f)`: whether File `f` names an existing regular file. |
| [3919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3919) | defn- | `file-length` | The size in bytes of File `f`, or 0 when it does not exist, as `length` on the JVM. |
| [3926](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3926) | defn | `__cljn-host-lastModified-0` | `(.lastModified f)`: the modification time of File `f` in milliseconds since the epoch, or 0 when it does not exist. |
| [3934](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3934) | defn | `__cljn-host-delete-0` | `(.delete f)`: deletes the file or empty directory of File `f` and returns whether it did; a missing path or a failure returns false, as on the JVM. |
| [3942](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3942) | defn | `__cljn-host-listFiles-0` | `(.listFiles f)`: a vector of Files for the entries of directory `f`, sorted by name, or nil when `f` is not a directory. |
| [3951](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3951) | defn | `__cljn-host-File-separator` | `File/separator`: the name separator, `/` on the supported Unix targets. |
| [3956](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3956) | defn | `__cljn-host-File-separatorChar` | `File/separatorChar`: the name separator character, `\/`. |

## Items

### `zero?`

**defn** · `public` · [lines 10–12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L10-L12)

```clojure
(defn zero? [n])
```

Returns true when numeric `n` equals zero.

### `pos?`

**defn** · `public` · [lines 13–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L13-L15)

```clojure
(defn pos? [n])
```

Returns true when numeric `n` is greater than zero.

### `neg?`

**defn** · `public` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L16-L18)

```clojure
(defn neg? [n])
```

Returns true when numeric `n` is less than zero.

### `even?`

**defn** · `public` · [lines 19–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L19-L21)

```clojure
(defn even? [n])
```

Returns true when fixnum `n` is evenly divisible by two.

### `odd?`

**defn** · `public` · [lines 22–24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L22-L24)

```clojure
(defn odd? [n])
```

Returns true when fixnum `n` is not even.

### `max`

**defn** · `public` · [lines 25–35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L25-L35)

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

### `min`

**defn** · `public` · [lines 36–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L36-L46)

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

### `reduce-items`

**defn-** · `private` · [lines 48–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L48-L56)

```clojure
(defn- reduce-items [f acc coll])
```

Folds `f` over the items of sequential `coll` from `acc`, honoring `reduced`.

### `map-entries`

**defn-** · `private` · [lines 58–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L58-L61)

```clojure
(defn- map-entries [m])
```

Returns the `[k v]` entries of map `m` as a vector, in its iteration order.

### `reduce-vector`

**defn-** · `private` · [lines 66–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L66-L75)

```clojure
(defn- reduce-vector [f acc v i])
```

Folds `f` over persistent vector `v` from index `i` and `acc`, honoring
`reduced`. Reads items with `nth`, so it allocates no seq of `v` (#484).

### `reduce-init-object?`

**defn-** · `private` · [lines 77–84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L77-L84)

```clojure
(defn- reduce-init-object? [x])
```

Whether `x` is a `(reify clojure.lang.IReduceInit ...)` object (#462): a host
object whose slot 0 is its `reduce` method as a function of `[f init]`.

The quoted class symbol is built on each evaluation, so `reduce` calls this
only for host objects (see `reduce`).

### `reduce`

**defn** · `public` · [lines 86–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L86-L126)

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

### `reduced`

**defn** · `public` · [lines 128–134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L128-L134)

```clojure
(defn reduced [x])
```

Wraps `x` so that `reduce` and `reduce-kv` stop and return `x`.

Natively a reduced value is the marker map `{:cljn-reduced x}` (the JVM uses a
`clojure.lang.Reduced` box), so such a literal map also counts as reduced.

### `reduced?`

**defn** · `public` · [lines 136–139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L136-L139)

```clojure
(defn reduced? [x])
```

Returns true when `x` was produced by `reduced`.

### `unreduced`

**defn** · `public` · [lines 141–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L141-L144)

```clojure
(defn unreduced [x])
```

Returns the value wrapped by `reduced`, or `x` itself when it is not reduced.

### `map`

**defn** · `public` · [lines 146–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L146-L164)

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

**defn** · `public` · [lines 166–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L166-L174)

```clojure
(defn filter [pred coll])
```

Returns an eagerly realized list of items for which `pred` is truthy.

Unlike the JVM function, the result is not lazy or chunked.

### `remove`

**defn** · `public` · [lines 176–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L176-L181)

```clojure
(defn remove [pred coll])
```

Eagerly returns the items in `coll` for which `pred` is falsey.

The result is a realized list because this delegates to the compiled `filter`.

### `reverse`

**defn** · `public` · [lines 183–186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L183-L186)

```clojure
(defn reverse [coll])
```

Eagerly returns a list containing the items of `coll` in reverse order.

### `take`

**defn** · `public` · [lines 188–195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L188-L195)

```clojure
(defn take [n coll])
```

Eagerly returns a list of at most the first `n` items of `coll`.

Non-positive `n` returns an empty list; this implementation is not lazy.

### `repeat`

**defn** · `public` · [lines 199–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L199-L213)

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

### `drop`

**defn** · `public` · [lines 215–223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L215-L223)

```clojure
(defn drop [n coll])
```

Traverses at most `n` items and returns the remaining collection.

Non-positive `n` returns `coll` unchanged. Traversal is eager even though the
returned tail may share structure with the input.

### `range`

**defn** · `public` · [lines 225–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L225-L243)

```clojure
(defn range [n])
(defn range [start end])
(defn range [start end step])
```

Eagerly returns a list of numbers from `start` (inclusive, default 0) to `end`
(exclusive) by `step` (default 1; negative steps count down).

The infinite zero-argument form is not available, and a zero `step` (an
infinite sequence on the JVM) throws an `ex-info` with `:kind :invalid-input`.

### `into`

**defn** · `public` · [lines 247–253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L247-L253)

```clojure
(defn into [to from])
```

Eagerly conjoins every item from `from` into collection `to`.

Uses transient mutation internally when supported, but returns a persistent
value and preserves the observable collection semantics.

### `mapv`

**defn** · `public` · [lines 255–261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L255-L261)

```clojure
(defn mapv [f coll])
(defn mapv [f c1 c2 & colls])
```

Eagerly applies `f` to every item in `coll`, or to one item of each of several
collections up to the shortest, and returns a persistent vector.

### `subvec`

**defn** · `public` · [lines 263–278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L263-L278)

```clojure
(defn subvec [v start])
(defn subvec [v start end])
```

Returns the items of vector `v` from `start` (inclusive) to `end` (exclusive,
default `(count v)`) as a new vector.

Eager: the range is copied, where the JVM shares structure with `v`. Throws an
`ex-info` with `:kind :index-out-of-bounds` unless 0 <= start <= end <= count,
where the JVM throws IndexOutOfBoundsException.

### `indexed-pairs`

**defn-** · `private` · [lines 280–286](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L280-L286)

```clojure
(defn- indexed-pairs [coll])
```

Returns a vector of `[index item]` pairs for the items of `coll`, from 0.

### `map-indexed`

**defn** · `public` · [lines 288–294](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L288-L294)

```clojure
(defn map-indexed [f coll])
```

Returns a seq of `(f index item)` for the items of `coll`, with indices from 0.

Eager, like the native `map` (the JVM's is lazy); nil or an empty collection
yields an empty seq. Only the two-argument arity is provided (no transducer).

### `next`

**defn** · `public` · [lines 296–301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L296-L301)

```clojure
(defn next [coll])
```

Returns the items of `coll` after the first as a seq, or nil when none remain.

Unlike `rest`, it never returns an empty seq. Eager like the native seqs.

### `seq-of`

**defn-** · `private` · [lines 303–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L303-L306)

```clojure
(defn- seq-of [coll])
```

Returns the items of `coll` as a seq; an empty or nil `coll` gives `()`.

### `keep`

**defn** · `public` · [lines 308–317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L308-L317)

```clojure
(defn keep [f coll])
```

Returns a seq of the non-nil results of `(f item)` for the items of `coll`.

Eager (the JVM's is lazy); `false` results are kept. No transducer arity.

### `drop-last`

**defn** · `public` · [lines 319–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L319-L322)

```clojure
(defn drop-last [coll])
(defn drop-last [n coll])
```

Returns a seq of the items of `coll` without the last `n` (default 1). Eager.

### `butlast`

**defn** · `public` · [lines 324–331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L324-L331)

```clojure
(defn butlast [coll])
```

Returns a seq of all items of `coll` but the last, or nil when `coll` has at most
one item. Eager, as on the JVM.

### `drop-while`

**defn** · `public` · [lines 333–340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L333-L340)

```clojure
(defn drop-while [pred coll])
```

Returns a seq of the items of `coll` starting at the first for which `pred` is
falsey. Eager (the JVM's is lazy); nil gives `()`.

### `take-while`

**defn** · `public` · [lines 342–350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L342-L350)

```clojure
(defn take-while [pred coll])
```

Returns a seq of the leading items of `coll` for which `pred` is truthy.
Eager (the JVM's is lazy); nil or no match gives `()`. No transducer arity.

### `split-with`

**defn** · `public` · [lines 352–356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L352-L356)

```clojure
(defn split-with [pred coll])
```

Returns `[(take-while pred coll) (drop-while pred coll)]`. Eager (the JVM's
halves are lazy); each half is a seq, `()` when empty.

### `interleave`

**defn** · `public` · [lines 358–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L358-L369)

```clojure
(defn interleave [])
(defn interleave [c1])
(defn interleave [c1 c2 & colls])
```

Returns a seq of the first item of each collection, then the second, and so
on, stopping at the shortest; `()` with no collections. Eager (the JVM's is
lazy).

### `distinct`

**defn** · `public` · [lines 371–379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L371-L379)

```clojure
(defn distinct [coll])
```

Returns a seq of the items of `coll` without duplicates, keeping first
occurrences in order. Eager (the JVM's is lazy); no transducer arity.

### `constantly`

**defn** · `public` · [lines 381–384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L381-L384)

```clojure
(defn constantly [x])
```

Returns a function that accepts any arguments and always returns `x`.

### `or-calls`

**defn-** · `private` · [lines 386–395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L386-L395)

```clojure
(defn- or-calls [f items])
```

`(or (f a) (f b) ...)` over `items`: the first truthy value, else the last
value (nil without items). Short-circuits.

### `some-fn`

**defn** · `public` · [lines 397–418](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L397-L418)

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

### `every-pred`

**defn** · `public` · [lines 420–426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L420-L426)

```clojure
(defn every-pred [p & ps])
```

Returns a predicate that is true when every one of the given predicates is
truthy for every argument, and true with no arguments. Short-circuits; the
result is a boolean.

### `number?`

**defn** · `public` · [lines 428–433](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L428-L433)

```clojure
(defn number? [x])
```

Returns true when `x` is a number: natively an integer (a Long or a Byte,
#461) or a double, as there are no ratios, bignums or other boxed numeric
classes.

### `true?`

**defn** · `public` · [lines 435–438](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L435-L438)

```clojure
(defn true? [x])
```

Returns true when `x` is the value true.

### `false?`

**defn** · `public` · [lines 440–443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L440-L443)

```clojure
(defn false? [x])
```

Returns true when `x` is the value false.

### `every?`

**defn** · `public` · [lines 445–453](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L445-L453)

```clojure
(defn every? [pred coll])
```

Returns true when `pred` is truthy for every item in `coll`.

Evaluation stops at the first falsey result.

### `some`

**defn** · `public` · [lines 455–463](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L455-L463)

```clojure
(defn some [pred coll])
```

Returns the first truthy value produced by `pred`, or nil.

Evaluation stops at the first truthy result.

### `some?`

**defn** · `public` · [lines 465–468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L465-L468)

```clojure
(defn some? [x])
```

Returns true when `x` is not nil; `false` is a value, so `(some? false)` is true.

### `atom`

**defn** · `public` · [lines 487–490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L487-L490)

```clojure
(defn atom [x])
```

Returns an atom holding `x`. No validators, metadata or watches natively.

### `volatile!`

**defn** · `public` · [lines 492–495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L492-L495)

```clojure
(defn volatile! [x])
```

Returns a volatile holding `x`.

### `volatile?`

**defn** · `public` · [lines 497–500](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L497-L500)

```clojure
(defn volatile? [x])
```

Returns true when `x` is a volatile.

### `__cljn-delay`

**defn** · `public` · [lines 502–506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L502-L506)

```clojure
(defn __cljn-delay [thunk])
```

Internal: returns a pending delay that will call `thunk` once; `delay` expands
to it.

### `delay?`

**defn** · `public` · [lines 508–512](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L508-L512)

```clojure
(defn delay? [x])
```

Returns true when `x` is a delay, realized or not.

### `realized?`

**defn** · `public` · [lines 516–520](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L516-L520)

```clojure
(defn realized? [x])
```

Returns true when delay `x` has been forced, or when `x` is a future (#432),
whose body has always run.

### `var?`

**defn** · `public` · [lines 522–525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L522-L525)

```clojure
(defn var? [x])
```

Returns true when `x` is a Var object, as `(var x)` and `#'x` return (#366).

### `deref`

**defn** · `public` · [lines 527–539](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L527-L539)

```clojure
(defn deref [r])
```

Returns the value of atom, volatile or delay `r`, forcing a pending delay once,
the current value of Var `r`, including a `binding` of a dynamic Var, or the
value of future `r` (#432), which throws ExecutionException over what its body
threw.

Other values are fatal; there is no blocking deref with a timeout.

### `force`

**defn** · `public` · [lines 541–544](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L541-L544)

```clojure
(defn force [x])
```

Returns the value of delay `x`, forcing it once, or `x` when it is not a delay.

### `reset!`

**defn** · `public` · [lines 546–549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L546-L549)

```clojure
(defn reset! [a v])
```

Sets atom `a` to `v` and returns `v`.

### `vreset!`

**defn** · `public` · [lines 551–554](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L551-L554)

```clojure
(defn vreset! [v x])
```

Sets volatile `v` to `x` and returns `x`.

### `swap!`

**defn** · `public` · [lines 556–562](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L556-L562)

```clojure
(defn swap! [a f])
(defn swap! [a f x])
(defn swap! [a f x y])
(defn swap! [a f x y & more])
```

Sets atom `a` to `(apply f @a args)` and returns the new value. Single-threaded:
`f` runs exactly once.

### `vswap!`

**defn** · `public` · [lines 564–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L564-L567)

```clojure
(defn vswap! [v f & args])
```

Sets volatile `v` to `(apply f @v args)` and returns the new value.

### `compare-and-set!`

**defn** · `public` · [lines 569–577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L569-L577)

```clojure
(defn compare-and-set! [a old replacement])
```

Sets atom `a` to `replacement` when its value equals `old` and returns whether
it did.

Compares with `=`, where the JVM compares identity.

### `memoize`

**defn** · `public` · [lines 579–588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L579-L588)

```clojure
(defn memoize [f])
```

Returns a function that caches the results of `f` by argument list, eagerly.

### `*print-length*`

**def** · `public` · [lines 590–593](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L590-L593)

```clojure
(def *print-length* …)
```

Maximum number of collection items the printer shows; nil (unlimited). The
native printer does not consult it; it exists so code can bind it (#293).

### `*print-level*`

**def** · `public` · [lines 595–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L595-L598)

```clojure
(def *print-level* …)
```

Maximum nesting depth the printer shows; nil (unlimited). The native printer
does not consult it; it exists so code can bind it (#293).

### `group-digits`

**defn-** · `private` · [lines 600–608](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L600-L608)

```clojure
(defn- group-digits [digits])
```

Returns decimal text `digits` with commas between groups of three digits.

### `__cljn-byte?`

**defn** · `public` · [lines 610–614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L610-L614)

```clojure
(defn __cljn-byte? [x])
```

Whether `x` is a native java.lang.Byte (#461), the immediate value that `byte`
and `unchecked-byte` return; its class code 1019 matches cljn_type_key.

### `__cljn-long?`

**defn** · `public` · [lines 616–619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L616-L619)

```clojure
(defn __cljn-long? [x])
```

Whether `x` is a java.lang.Long: an integer that is not a Byte (#461).

### `format-integer`

**defn-** · `private` · [lines 621–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L621-L628)

```clojure
(defn- format-integer [directive arg])
```

Returns `arg` when it is an integer; otherwise throws `:invalid-input` naming
directive `directive`.

### `radix-digit-values`

**defn-** · `private` · [lines 630–642](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L630-L642)

```clojure
(defn- radix-digit-values [v total-bits digit-bits])
```

The digits, most significant first, of the `total-bits` two's complement of
integer `v` in base 2^`digit-bits`, as the JVM formats a negative Byte (8 bits)
or Long (64 bits) in hex or octal; the top digit keeps only the bits left.
Uses floored `mod` and exact `quot`, so negative values shift arithmetically.

### `radix-text`

**defn-** · `private` · [lines 644–652](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L644-L652)

```clojure
(defn- radix-text [directive arg digit-bits])
```

Text of integer `arg` in base 2^`digit-bits` (4 hex, 3 octal), lowercase and
without leading zeros: a Byte in 8-bit and any other integer in 64-bit two's
complement, as `java.util.Formatter` renders Byte and Long values (#461).

### `format-arg`

**defn-** · `private` · [lines 654–666](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L654-L666)

```clojure
(defn- format-arg [conversion grouped? arg])
```

Returns the unpadded text of `arg` for conversion `conversion` (`s`, `d`, `x`,
`X` or `o`), with `d` comma-grouped when `grouped?`.

### `format-flag?`

**defn-** · `private` · [lines 668–671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L668-L671)

```clojure
(defn- format-flag? [flags flag])
```

Whether flag character `flag` occurs in the flags text `flags`.

### `scan-chars`

**defn-** · `private` · [lines 673–679](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L673-L679)

```clojure
(defn- scan-chars [s i allowed])
```

The index of the first character of `s` at or after `i` outside the string
`allowed`.

### `decimal-value`

**defn-** · `private` · [lines 681–684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L681-L684)

```clojure
(defn- decimal-value [digits])
```

The value of the decimal digit text `digits`.

### `directive-at`

**defn-** · `private` · [lines 686–698](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L686-L698)

```clojure
(defn- directive-at [fmt i])
```

Returns `[flags width conversion length]` of the format directive at index `i`
(a `%`) of `fmt`: the flags text over `-`, `0` and `,`, the width or nil, the
one-character conversion and the directive's length.

### `check-flags`

**defn-** · `private` · [lines 700–709](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L700-L709)

```clojure
(defn- check-flags [flags width conversion])
```

Throws `:invalid-input` when `flags` do not apply to `conversion`, as
`java.util.Formatter` rejects them: `-` and `0` need a width, `0` a numeric
conversion and `,` the `d` conversion.

### `pad-text`

**defn-** · `private` · [lines 711–723](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L711-L723)

```clojure
(defn- pad-text [text flags width])
```

Pads `text` to `width` (nil for none): left-justified with spaces for flag `-`,
with zeros after any sign for flag `0`, and right-justified with spaces
otherwise.

### `format-directive`

**defn-** · `private` · [lines 725–729](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L725-L729)

```clojure
(defn- format-directive [[flags width conversion] arg])
```

The text of directive `[flags width conversion]` applied to `arg`.

### `format`

**defn** · `public` · [lines 731–754](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L731-L754)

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

### `empty`

**defn** · `public` · [lines 756–766](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L756-L766)

```clojure
(defn empty [coll])
```

Returns an empty collection of the same kind as `coll` (sorted collections stay
sorted), or nil for nil and non-collections.

### `list?`

**defn** · `public` · [lines 768–772](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L768-L772)

```clojure
(defn list? [x])
```

Returns true when `x` is a list. Native lists and seqs share one representation,
so a realized seq also counts, unlike the JVM's lazy seqs.

### `meta`

**defn** · `public` · [lines 774–777](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L774-L777)

```clojure
(defn meta [_x])
```

Returns nil: native values carry no metadata.

### `with-meta`

**defn** · `public` · [lines 779–782](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L779-L782)

```clojure
(defn with-meta [x _m])
```

Returns `x` unchanged: native values carry no metadata.

### `record?`

**defn** · `public` · [lines 784–787](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L784-L787)

```clojure
(defn record? [x])
```

Returns true when `x` is a record instance created by `defrecord`.

### `builtin-type`

**defn-** · `private` · [lines 789–813](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L789-L813)

```clojure
(defn- builtin-type [k])
```

Returns the JVM class name symbol for the built-in class code `k` of
`__cljn-class-code`, or `java.lang.Object` for a type without one. Codes 1014
to 1018 match CLASS_CODE_* in runtime/105_class_hierarchy.c (#417, #413), and
1019 is the Byte key of cljn_type_key (#461).

### `type`

**defn** · `public` · [lines 815–835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L815-L835)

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

### `class`

**defn** · `public` · [lines 837–845](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L837-L845)

```clojure
(defn class [x])
```

Returns the class of `x` as a fully qualified class name symbol, nil for nil
(#358). A class name written as a value, such as `String`, evaluates to the same
symbol, so `(= String (class "s"))` holds. Native values have no classes: the
result is the name `type` reports, so maps give `clojure.lang.PersistentArrayMap`
or another concrete map class, seqs `clojure.lang.ISeq`, functions
`clojure.lang.IFn`, and a record its name keyword rather than its JVM class.

### `instance?`

**defn** · `public` · [lines 851–861](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L851-L861)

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

### `__cljn-instance-map?`

**defn** · `public` · [lines 863–868](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L863-L868)

```clojure
(defn __cljn-instance-map? [x])
```

Returns true when `x` is a `clojure.lang.IPersistentMap` on the JVM: a map or
a record. Backs `(instance? IPersistentMap x)`; `map?` is false for native
records.

### `host-unsupported`

**defn-** · `private` · [lines 879–886](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L879-L886)

```clojure
(defn- host-unsupported [member x])
```

Throws the error of host member `member` called on `x`, whose type lacks it:
`ex-info` with `{:kind :unsupported-host-call :member member :type t}`, where the
JVM throws IllegalArgumentException.

### `host-out-of-bounds`

**defn-** · `private` · [lines 888–894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L888-L894)

```clojure
(defn- host-out-of-bounds [detail length])
```

Throws the error of String index `detail` out of range for `length` units:
`ex-info` with `{:kind :index-out-of-bounds}`, where the JVM throws
StringIndexOutOfBoundsException.

### `__cljn-host-length-0`

**defn** · `public` · [lines 898–907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L898-L907)

```clojure
(defn __cljn-host-length-0 [s])
```

`(.length s)`: the length of string or StringBuilder `s` in UTF-16 units, or
the size in bytes of File `s` (#431). Other receivers throw
`:unsupported-host-call`.

### `__cljn-host-charAt-1`

**defn** · `public` · [lines 909–917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L909-L917)

```clojure
(defn __cljn-host-charAt-1 [s i])
```

`(.charAt s i)`: UTF-16 unit `i` of string `s` as a char, a surrogate half for a
character outside the BMP. An index out of range throws `:index-out-of-bounds`;
other receivers throw `:unsupported-host-call`.

### `host-substring`

**defn-** · `private` · [lines 919–925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L919-L925)

```clojure
(defn- host-substring [s begin end])
```

Returns UTF-16 units `begin` to `end` of string `s` for `.substring`, or throws
`:index-out-of-bounds` for a range the JVM rejects.

### `__cljn-host-substring-1`

**defn** · `public` · [lines 927–931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L927-L931)

```clojure
(defn __cljn-host-substring-1 [s begin])
```

`(.substring s begin)`: UTF-16 units `begin` to the end of string `s`. A bad
index throws `:index-out-of-bounds`; other receivers `:unsupported-host-call`.

### `__cljn-host-substring-2`

**defn** · `public` · [lines 933–938](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L933-L938)

```clojure
(defn __cljn-host-substring-2 [s begin end])
```

`(.substring s begin end)`: UTF-16 units `begin` (inclusive) to `end` (exclusive)
of string `s`; a bound may split a character outside the BMP. A bad range throws
`:index-out-of-bounds`; other receivers `:unsupported-host-call`.

### `__cljn-host-contains-1`

**defn** · `public` · [lines 940–947](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L940-L947)

```clojure
(defn __cljn-host-contains-1 [s sub])
```

`(.contains s sub)`: whether string `sub` occurs in string `s`; the empty
string occurs in every string. A non-string `sub` throws
`:unsupported-host-call`, where the JVM accepts any CharSequence (#453).

### `code-point-text`

**defn-** · `private` · [lines 949–957](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L949-L957)

```clojure
(defn- code-point-text [cp])
```

The string of code point `cp`, a surrogate pair above U+FFFF, or nil outside
0..U+10FFFF.

### `__cljn-host-indexOf-2`

**defn** · `public` · [lines 959–970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L959-L970)

```clojure
(defn __cljn-host-indexOf-2 [s sub from])
```

`(.indexOf s sub from)`: the UTF-16 index of `sub` in string `s` at or after
`from` (clamped to `[0, length]`), or -1. `sub` is a string or an integer code
point, as `String.indexOf(int)` (ring.util.codec passes `(int \=)`, #453); a
code point outside Unicode is never found. Any other `sub` throws
`:unsupported-host-call`, as the JVM's reflective call does for a char.

### `__cljn-host-indexOf-1`

**defn** · `public` · [lines 972–976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L972-L976)

```clojure
(defn __cljn-host-indexOf-1 [s sub])
```

`(.indexOf s sub)`: the UTF-16 index of string or code point `sub` in string
`s`, or -1; see `__cljn-host-indexOf-2`.

### `__cljn-host-lastIndexOf-2`

**defn** · `public` · [lines 978–993](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L978-L993)

```clojure
(defn __cljn-host-lastIndexOf-2 [s sub from])
```

`(.lastIndexOf s sub from)`: the last UTF-16 index of string `sub` in string
`s` at or before `from` (capped at the last possible start), or -1; an empty
`sub` is found at the cap. Scans backward comparing units, O(length * length of
`sub`). A non-string `sub` throws `:unsupported-host-call`, as the JVM's
reflective call does for a char.

### `__cljn-host-lastIndexOf-1`

**defn** · `public` · [lines 995–999](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L995-L999)

```clojure
(defn __cljn-host-lastIndexOf-1 [s sub])
```

`(.lastIndexOf s sub)`: the last UTF-16 index of string `sub` in string `s`, or
-1; see `__cljn-host-lastIndexOf-2`.

### `region-in-bounds?`

**defn-** · `private` · [lines 1001–1005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1001-L1005)

```clojure
(defn- region-in-bounds? [s offset length])
```

Whether `length` units from `offset` fit in string `s`, a negative `length`
counting as an empty region, as String.regionMatches checks its offsets.

### `__cljn-host-regionMatches-4`

**defn** · `public` · [lines 1007–1020](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1007-L1020)

```clojure
(defn __cljn-host-regionMatches-4 [s offset other other-offset length])
```

`(.regionMatches s offset other other-offset length)`: whether `length` UTF-16
units of string `s` from `offset` equal those of string `other` from
`other-offset`. An offset out of range is false; a non-positive `length` with
valid offsets is true. Five parameters mirror the JVM method and its receiver.
Other receivers throw `:unsupported-host-call`.

### `__cljn-host-startsWith-2`

**defn** · `public` · [lines 1022–1031](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1022-L1031)

```clojure
(defn __cljn-host-startsWith-2 [s prefix offset])
```

`(.startsWith s prefix offset)`: whether string `s` has string `prefix` at
UTF-16 unit `offset`; an offset out of range is false and an empty `prefix` at
a valid offset is true, as on the JVM. A non-string `s` or `prefix`, or a
non-integer `offset`, throws `:unsupported-host-call` where the JVM throws
NullPointerException or ClassCastException.

### `__cljn-host-startsWith-1`

**defn** · `public` · [lines 1033–1037](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1033-L1037)

```clojure
(defn __cljn-host-startsWith-1 [s prefix])
```

`(.startsWith s prefix)`: whether string `s` begins with string `prefix`; see
`__cljn-host-startsWith-2`.

### `__cljn-host-endsWith-1`

**defn** · `public` · [lines 1039–1045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1039-L1045)

```clojure
(defn __cljn-host-endsWith-1 [s suffix])
```

`(.endsWith s suffix)`: whether string `s` ends with string `suffix`, comparing
UTF-16 units; see `__cljn-host-startsWith-2` for the failure behavior.

### `__cljn-host-replace-2`

**defn** · `public` · [lines 1053–1067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1053-L1067)

```clojure
(defn __cljn-host-replace-2 [s target replacement])
```

`(.replace s target replacement)`: string `s` with every non-overlapping
`target` replaced by `replacement`, both chars or both strings, left to right.
An empty target inserts `replacement` before every unit and at the end; for
non-ASCII text the native unit is a byte, where the JVM's is a UTF-16 unit.
Other argument types throw `:unsupported-host-call`, where the JVM throws
IllegalArgumentException or NullPointerException.

### `__cljn-host-replaceAll-2`

**defn** · `public` · [lines 1069–1078](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1069-L1078)

```clojure
(defn __cljn-host-replaceAll-2 [s regex replacement])
```

`(.replaceAll s regex replacement)`: string `s` with every match of the
pattern text `regex` replaced by the Java replacement string `replacement`
(`$n` names group n, a backslash quotes the next character). Eager. An invalid
pattern throws PatternSyntaxException as `re-pattern`; non-string arguments
throw `:unsupported-host-call`.

### `__cljn-host-toLowerCase-0`

**defn** · `public` · [lines 1080–1084](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1080-L1084)

```clojure
(defn __cljn-host-toLowerCase-0 [s])
```

`(.toLowerCase s)`: string `s` with ASCII letters in lower case. Other
receivers throw `:unsupported-host-call`.

### `__cljn-host-toUpperCase-0`

**defn** · `public` · [lines 1086–1090](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1086-L1090)

```clojure
(defn __cljn-host-toUpperCase-0 [s])
```

`(.toUpperCase s)`: string `s` with ASCII letters in upper case. Other
receivers throw `:unsupported-host-call`.

### `__cljn-host-equalsIgnoreCase-1`

**defn** · `public` · [lines 1092–1100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1092-L1100)

```clojure
(defn __cljn-host-equalsIgnoreCase-1 [s other])
```

`(.equalsIgnoreCase s other)`: whether strings `s` and `other` are equal
ignoring ASCII case; a non-string `other`, such as nil, is false, as on the JVM.
A non-string receiver throws `:unsupported-host-call`.

### `compiler-char-map`

**def** · `private` · [lines 1102–1107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1102-L1107)

```clojure
(def compiler-char-map …)
```

*undocumented.*

### `__cljn-host-Compiler-CHAR_MAP`

**defn** · `public` · [lines 1109–1114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1109-L1114)

```clojure
(defn __cljn-host-Compiler-CHAR_MAP [])
```

`Compiler/CHAR_MAP`: the map from characters to the munged name text of
Clojure 1.12.5 (#360), with the same 24 entries; its iteration order differs
from the JVM's hash map.

### `__cljn-host-toString-0`

**defn** · `public` · [lines 1116–1122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1116-L1122)

```clojure
(defn __cljn-host-toString-0 [x])
```

`(.toString x)`: the text of any non-nil `x`, which is `(str x)`: a string
returns its own text and a StringBuilder a fresh string with its content. A nil
receiver throws `:unsupported-host-call`, where the JVM throws
NullPointerException.

### `host-negative-size`

**defn-** · `private` · [lines 1124–1128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1124-L1128)

```clojure
(defn- host-negative-size [n])
```

Throws the error of negative StringBuilder capacity `n`: `ex-info` with
`{:kind :negative-array-size}`, where the JVM throws NegativeArraySizeException.

### `__cljn-host-new-StringBuilder-0`

**defn** · `public` · [lines 1130–1134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1130-L1134)

```clojure
(defn __cljn-host-new-StringBuilder-0 [])
```

`(StringBuilder.)`: a new empty mutable builder of capacity 16. Its content is
native WTF-8 text whose lengths count UTF-16 units.

### `__cljn-host-new-StringBuilder-1`

**defn** · `public` · [lines 1136–1147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1136-L1147)

```clojure
(defn __cljn-host-new-StringBuilder-1 [x])
```

`(StringBuilder. x)`: for an integer `x`, an empty builder of capacity `x`
(negative throws `:negative-array-size`); for a string or builder, one holding its
text with capacity 16 plus its length. Capacity is bookkeeping only and allocates
nothing up front. Other arguments throw `:unsupported-host-call`.

### `__cljn-host-append-1`

**defn** · `public` · [lines 1149–1158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1149-L1158)

```clojure
(defn __cljn-host-append-1 [sb x])
```

`(.append sb x)`: appends the text of `x` to StringBuilder `sb` and returns
`sb`, mutated in place. The text is `(str x)`, except nil appends "null" as
on the JVM; a high surrogate ending the content joins a low surrogate starting
the text. Grows capacity to max(needed, 2 * old + 2). Amortized O(text). Other
receivers throw `:unsupported-host-call`.

### `__cljn-host-capacity-0`

**defn** · `public` · [lines 1162–1170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1162-L1170)

```clojure
(defn __cljn-host-capacity-0 [x])
```

`(.capacity x)`: the logical capacity of StringBuilder `x` under the JVM
growth rule, or the size of java.nio.ByteBuffer `x` (#422). Other receivers
throw `:unsupported-host-call`.

### `throwable-class?`

**defn-** · `private` · [lines 1179–1193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1179-L1193)

```clojure
(defn- throwable-class? [c])
```

Whether class name symbol `c` names a registered Throwable class. Keep in sync
with the Throwable family of clojure-analyzer/src/host_classes.rs and its
java_io, java_nio and java_util modules.

### `throwable?`

**defn-** · `private` · [lines 1195–1199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1195-L1199)

```clojure
(defn- throwable? [x])
```

Whether `x` is a native Throwable instance; values thrown directly (data maps,
keywords) are not.

### `host-throwable`

**defn-** · `private` · [lines 1201–1205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1201-L1205)

```clojure
(defn- host-throwable [cls message cause data])
```

Returns a new instance of Throwable class symbol `cls` with `message`, `cause`
and `data` (non-nil only for ExceptionInfo).

### `byte`

**defn** · `public` · [lines 1207–1218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1207-L1218)

```clojure
(defn byte [x])
```

Coerces number `x` to a java.lang.Byte (#461): an immediate native value that
arithmetic widens to a Long and that `=` and hashed collections treat as the
Long of the same value. A double truncates toward zero. Values outside
-128..127 throw IllegalArgumentException `Value out of range for byte: x`, as
on the JVM; `unchecked-byte` truncates instead. A non-number is a fatal
numeric error, where the JVM throws ClassCastException.

### `__cljn-host-new-throwable-0`

**defn** · `public` · [lines 1220–1223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1220-L1223)

```clojure
(defn __cljn-host-new-throwable-0 [cls])
```

`(Class.)` for Throwable class symbol `cls`: no message and no cause.

### `__cljn-host-new-throwable-1`

**defn** · `public` · [lines 1225–1233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1225-L1233)

```clojure
(defn __cljn-host-new-throwable-1 [cls x])
```

`(Class. x)` for Throwable class symbol `cls`: a string or nil `x` is the
message; a throwable `x` is the cause and its `toString` the message, as on the
JVM. Other arguments throw `:unsupported-host-call`.

### `__cljn-host-new-throwable-2`

**defn** · `public` · [lines 1235–1238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1235-L1238)

```clojure
(defn __cljn-host-new-throwable-2 [cls message cause])
```

`(Class. message cause)` for Throwable class symbol `cls`.

### `__cljn-host-new-ExceptionInfo-2`

**defn** · `public` · [lines 1240–1243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1240-L1243)

```clojure
(defn __cljn-host-new-ExceptionInfo-2 [message data])
```

`(clojure.lang.ExceptionInfo. message data)`: the same value as `ex-info`.

### `__cljn-host-new-ExceptionInfo-3`

**defn** · `public` · [lines 1245–1248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1245-L1248)

```clojure
(defn __cljn-host-new-ExceptionInfo-3 [message data cause])
```

`(clojure.lang.ExceptionInfo. message data cause)`: the same value as `ex-info`.

### `throwable-slot`

**defn-** · `private` · [lines 1250–1254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1250-L1254)

```clojure
(defn- throwable-slot [t i member])
```

Slot `i` of throwable `t` for host member `member`; other receivers throw
`:unsupported-host-call`.

### `__cljn-host-getMessage-0`

**defn** · `public` · [lines 1256–1259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1256-L1259)

```clojure
(defn __cljn-host-getMessage-0 [t])
```

`(.getMessage t)`: the message of throwable `t`, or nil.

### `__cljn-host-getCause-0`

**defn** · `public` · [lines 1261–1264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1261-L1264)

```clojure
(defn __cljn-host-getCause-0 [t])
```

`(.getCause t)`: the cause of throwable `t`, or nil.

### `__cljn-host-getStackTrace-0`

**defn** · `public` · [lines 1268–1272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1268-L1272)

```clojure
(defn __cljn-host-getStackTrace-0 [t])
```

`(.getStackTrace t)` of a Throwable or Thread `t`: an empty vector, since native
frames are not reported; the JVM returns an array of StackTraceElement.

### `__cljn-host-getData-0`

**defn** · `public` · [lines 1274–1279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1274-L1279)

```clojure
(defn __cljn-host-getData-0 [e])
```

`(.getData e)`: the data map of ExceptionInfo `e`.

### `bean`

**defn** · `public` · [lines 1281–1296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1281-L1296)

```clojure
(defn bean [x])
```

Returns the JavaBean properties of Throwable `x` as a map (#365): `:cause`,
`:class`, `:localizedMessage`, `:message`, `:stackTrace` (empty: native frames
are not reported), `:suppressed` (empty) and, for ExceptionInfo, `:data`. The JVM
returns a live proxy map over any object; natively the map is eager and other
values throw `:unsupported-host-call`.

### `future-object?`

**defn-** · `private` · [lines 1303–1306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1303-L1306)

```clojure
(defn- future-object? [x])
```

Whether `x` is a future from `future-call`.

### `future-outcome`

**defn-** · `private` · [lines 1308–1311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1308-L1311)

```clojure
(defn- future-outcome [f])
```

`[true v]` when calling `f` returns `v`, `[false e]` when it throws `e`.

### `future-call`

**defn** · `public` · [lines 1313–1323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1313-L1323)

```clojure
(defn future-call [f])
```

Calls the no-argument function `f` and returns a future holding its value or
what it threw; `future` expands to `(future-call (fn [] body...))`. Eager: the
body has run when this returns, on the calling thread, where the JVM runs it on
the agent pool; a body that blocks or never ends blocks the caller. A
non-function `f` throws `:unsupported-host-call`, where the JVM fails on deref.
There is no `future-cancel`.

### `future-value`

**defn-** · `private` · [lines 1325–1333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1325-L1333)

```clojure
(defn- future-value [fut])
```

The value of future `fut`, or a java.util.concurrent.ExecutionException over
what its body threw, as `deref` of a failed JVM future throws.

### `future?`

**defn** · `public` · [lines 1335–1338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1335-L1338)

```clojure
(defn future? [x])
```

Returns true when `x` is a future from `future` or `future-call`.

### `future-done?`

**defn** · `public` · [lines 1340–1344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1340-L1344)

```clojure
(defn future-done? [fut])
```

Returns true for future `fut`, whose body has always run (#432). Other values
throw `:unsupported-host-call`, where the JVM throws ClassCastException.

### `shutdown-agents`

**defn** · `public` · [lines 1346–1350](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1346-L1350)

```clojure
(defn shutdown-agents [])
```

Returns nil. Native programs have no agent thread pool to stop (#432); JVM
programs call it so that pending futures do not delay their exit.

### `__cljn-host-new-StackTraceElement-4`

**defn** · `public` · [lines 1352–1356](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1352-L1356)

```clojure
(defn __cljn-host-new-StackTraceElement-4 [class-name method-name file-name line])
```

`(StackTraceElement. class-name method-name file-name line)`: a stack frame
value; `str` gives `class.method(file:line)`.

### `frame-slot`

**defn-** · `private` · [lines 1358–1364](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1358-L1364)

```clojure
(defn- frame-slot [e i member])
```

Slot `i` of StackTraceElement `e` for host member `member`; other receivers
throw `:unsupported-host-call`.

### `__cljn-host-getClassName-0`

**defn** · `public` · [lines 1366–1369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1366-L1369)

```clojure
(defn __cljn-host-getClassName-0 [e])
```

`(.getClassName e)`: the class name of StackTraceElement `e`.

### `__cljn-host-getMethodName-0`

**defn** · `public` · [lines 1371–1374](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1371-L1374)

```clojure
(defn __cljn-host-getMethodName-0 [e])
```

`(.getMethodName e)`: the method name of StackTraceElement `e`.

### `__cljn-host-getFileName-0`

**defn** · `public` · [lines 1376–1379](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1376-L1379)

```clojure
(defn __cljn-host-getFileName-0 [e])
```

`(.getFileName e)`: the file name of StackTraceElement `e`, or nil.

### `__cljn-host-getLineNumber-0`

**defn** · `public` · [lines 1381–1384](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1381-L1384)

```clojure
(defn __cljn-host-getLineNumber-0 [e])
```

`(.getLineNumber e)`: the line number of StackTraceElement `e`.

### `arithmetic-error`

**defn-** · `private` · [lines 1390–1393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1390-L1393)

```clojure
(defn- arithmetic-error [message])
```

Throws java.lang.ArithmeticException with `message`.

### `__cljn-host-Math-floorDiv-2`

**defn** · `public` · [lines 1395–1403](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1395-L1403)

```clojure
(defn __cljn-host-Math-floorDiv-2 [x y])
```

`(Math/floorDiv x y)`: the largest integer not above x / y. A zero `y` throws
ArithmeticException "/ by zero"; non-integers throw `:unsupported-host-call`.

### `number-format-error`

**defn-** · `private` · [lines 1405–1408](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1405-L1408)

```clojure
(defn- number-format-error [message])
```

Throws java.lang.NumberFormatException with `message`.

### `radix-digit`

**defn-** · `private` · [lines 1410–1420](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1410-L1420)

```clojure
(defn- radix-digit [c radix])
```

The value of char `c` as a digit of `radix` (2..36): ASCII `0`-`9`, then `a`-`z`
or `A`-`Z` from 10; nil for any other char or a value not below `radix`. Unlike
the JVM's Character/digit, non-ASCII digits are rejected.

### `parse-radix-digits`

**defn-** · `private` · [lines 1422–1444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1422-L1444)

```clojure
(defn- parse-radix-digits [s radix lo hi])
```

Parses string `s`, an optional sign and digits of `radix`, as an integer in
[`lo`, `hi`], accumulating negatively as the JVM does so the bound `lo` itself
parses; any other text or a value out of range throws NumberFormatException
`For input string`, suffixed `under radix r` outside radix 10 (JDK 17+).

### `parse-decimal`

**defn-** · `private` · [lines 1446–1454](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1446-L1454)

```clojure
(defn- parse-decimal [member s lo hi])
```

Parses `s` for static `member` within [`lo`, `hi`]: nil throws
NumberFormatException "Cannot parse null string", a non-string
`:unsupported-host-call`.

### `__cljn-host-Integer-parseInt-1`

**defn** · `public` · [lines 1456–1460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1456-L1460)

```clojure
(defn __cljn-host-Integer-parseInt-1 [s])
```

`(Integer/parseInt s)`: decimal string `s` as an integer in the 32-bit range;
malformed or out-of-range text throws NumberFormatException.

### `__cljn-host-Integer-valueOf-1`

**defn** · `public` · [lines 1462–1466](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1462-L1466)

```clojure
(defn __cljn-host-Integer-valueOf-1 [s])
```

`(Integer/valueOf s)`: decimal string `s` as an integer in the 32-bit range, as
`__cljn-host-Integer-parseInt-1` (the JVM boxes the same value).

### `__cljn-host-Integer-valueOf-2`

**defn** · `public` · [lines 1468–1479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1468-L1479)

```clojure
(defn __cljn-host-Integer-valueOf-2 [s radix])
```

`(Integer/valueOf s radix)`: string `s` in base `radix` (2..36) as an integer
in the 32-bit range, as ring.util.codec parses `%XX` escapes (#452). Malformed
or out-of-range text, nil, or a radix outside 2..36 throws NumberFormatException
with the JVM's message; a non-string `s` throws `:unsupported-host-call`.

### `__cljn-host-byteValue-0`

**defn** · `public` · [lines 1481–1488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1481-L1488)

```clojure
(defn __cljn-host-byteValue-0 [n])
```

`(.byteValue n)`: the low 8 bits of integer `n` as a signed Byte (two's
complement truncation, as Number.byteValue); a double is first truncated toward
zero. Other receivers throw `:unsupported-host-call`.

### `__cljn-host-Long-parseLong-1`

**defn** · `public` · [lines 1490–1495](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1490-L1495)

```clojure
(defn __cljn-host-Long-parseLong-1 [s])
```

`(Long/parseLong s)`: decimal string `s` as an integer. The range is the
runtime's 63-bit fixnums, narrower than the JVM's 64-bit long; text outside it
throws NumberFormatException.

### `__cljn-host-Long-valueOf-1`

**defn** · `public` · [lines 1497–1501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1497-L1501)

```clojure
(defn __cljn-host-Long-valueOf-1 [s])
```

`(Long/valueOf s)`: decimal string `s` as an integer, as
`__cljn-host-Long-parseLong-1` (the JVM boxes the same value).

### `url-between?`

**defn-** · `private` · [lines 1510–1513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1510-L1513)

```clojure
(defn- url-between? [low x high])
```

Whether integer `x` lies in [`low`, `high`]; native `<=` takes two arguments.

### `utf-8-name?`

**defn-** · `private` · [lines 1515–1519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1515-L1519)

```clojure
(defn- utf-8-name? [charset-name])
```

Whether `charset-name` is a string naming UTF-8: `UTF-8` or `UTF8`, any case.

### `utf-8-charset`

**def** · `private` · [lines 1523–1523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1523)

```clojure
(def utf-8-charset …)
```

*undocumented.*

### `utf-8-charset?`

**defn-** · `private` · [lines 1525–1530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1525-L1530)

```clojure
(defn- utf-8-charset? [charset])
```

Whether `charset` is UTF-8: a name accepted by `utf-8-name?` or the Charset
value of `Charset/forName`.

### `__cljn-host-Charset-forName-1`

**defn** · `public` · [lines 1532–1545](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1532-L1545)

```clojure
(defn __cljn-host-Charset-forName-1 [charset-name])
```

`(Charset/forName charset-name)`: the UTF-8 Charset for `UTF-8` or `UTF8` in
any case, whose `str` is `UTF-8`. Any other name throws UnsupportedCharsetException with
the name as message, where the JVM supports every installed charset and throws
IllegalCharsetNameException for a malformed name; nil throws
IllegalArgumentException `Null charset name`.

### `url-utf-8!`

**defn-** · `private` · [lines 1547–1553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1547-L1553)

```clojure
(defn- url-utf-8! [member charset])
```

Throws `:unsupported-host-call` for `member` unless `charset` is UTF-8, by name
(`UTF-8` or `UTF8`, any case) or as the Charset of `Charset/forName`; the JVM
supports every installed charset.

### `url-hex-digits`

**def** · `private` · [lines 1555–1556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1555-L1556)

```clojure
(def url-hex-digits …)
```

*undocumented.*

### `url-unreserved?`

**defn-** · `private` · [lines 1558–1566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1558-L1566)

```clojure
(defn- url-unreserved? [c])
```

Whether char `c` is left unencoded by URLEncoder: ASCII letters, digits and
`.-*_`.

### `url-append-escaped!`

**defn-** · `private` · [lines 1568–1575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1568-L1575)

```clojure
(defn- url-append-escaped! [sb bs])
```

Appends each byte (0..255) of `bs` to StringBuilder `sb` as `%XX`.

### `url-encode-step!`

**defn-** · `private` · [lines 1577–1591](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1577-L1591)

```clojure
(defn- url-encode-step! [sb units i])
```

Appends the encoding of the UTF-16 unit at index `i` of `units` (a surrogate
pair counts as one character) to `sb` and returns the next index. A lone
surrogate encodes as `%3F`, as the JVM's replacement `?`.

### `__cljn-host-URLEncoder-encode-2`

**defn** · `public` · [lines 1593–1606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1593-L1606)

```clojure
(defn __cljn-host-URLEncoder-encode-2 [s charset])
```

`(URLEncoder/encode s charset)`: `s` in application/x-www-form-urlencoded form:
ASCII letters, digits and `.-*_` unchanged, space as `+`, every other
character as `%XX` of its UTF-8 bytes (uppercase hex). Eager, O(n). Only UTF-8
is supported; another charset throws `:unsupported-host-call`.

### `url-decoder-error`

**defn-** · `private` · [lines 1608–1611](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1608-L1611)

```clojure
(defn- url-decoder-error [detail])
```

An IllegalArgumentException with message `URLDecoder: ` and `detail`.

### `url-hex-value`

**defn-** · `private` · [lines 1613–1622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1613-L1622)

```clojure
(defn- url-hex-value [c])
```

The value of ASCII hex digit char `c`, or nil. Unlike the JVM's
Character/digit, non-ASCII digits are not accepted.

### `url-escape-byte`

**defn-** · `private` · [lines 1624–1643](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1624-L1643)

```clojure
(defn- url-escape-byte [units j])
```

The byte of the escape whose two characters start at index `j` of `units`,
parsed as `Integer/parseInt` with radix 16 does (a leading `+` or `-` is a
sign). Throws URLDecoder's IllegalArgumentException for a non-hex character
(with the JVM's NumberFormatException text) or a negative value.

### `utf8-replacement`

**def** · `private` · [lines 1645–1645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1645)

```clojure
(def utf8-replacement …)
```

*undocumented.*

### `utf8-continuation?`

**defn-** · `private` · [lines 1647–1650](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1647-L1650)

```clojure
(defn- utf8-continuation? [b])
```

Whether byte `b` (nil at the end of input) is a UTF-8 continuation byte.

### `utf8-step-2`

**defn-** · `private` · [lines 1652–1659](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1652-L1659)

```clojure
(defn- utf8-step-2 [bs i b1])
```

The [bytes next-index] step for 2-byte lead `b1` at index `i` of `bs`.

### `utf8-step-3`

**defn-** · `private` · [lines 1661–1672](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1661-L1672)

```clojure
(defn- utf8-step-3 [bs i b1])
```

The [bytes next-index] step for 3-byte lead `b1` at index `i` of `bs`; an
overlong form, a bad continuation or a surrogate is replaced as the JDK does.

### `utf8-bad-second-of-4?`

**defn-** · `private` · [lines 1674–1680](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1674-L1680)

```clojure
(defn- utf8-bad-second-of-4? [b1 b2])
```

Whether `b2` cannot follow 4-byte lead `b1` (out of range or not a
continuation byte).

### `utf8-step-4`

**defn-** · `private` · [lines 1682–1694](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1682-L1694)

```clojure
(defn- utf8-step-4 [bs i b1])
```

The [bytes next-index] step for 4-byte lead `b1` (240..247) at index `i` of
`bs`, following the JDK's replacement lengths.

### `utf8-step`

**defn-** · `private` · [lines 1696–1707](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1696-L1707)

```clojure
(defn- utf8-step [bs i])
```

Decodes the sequence at index `i` of byte vector `bs` as `new String(bytes,
UTF_8)` does: returns [valid-utf8-bytes next-index], with U+FFFD for a
malformed sequence and a nil index when decoding stops at a truncated end.

### `utf8-decode-replacing`

**defn-** · `private` · [lines 1709–1717](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1709-L1717)

```clojure
(defn- utf8-decode-replacing [bs])
```

The string of byte vector `bs` (0..255), malformed UTF-8 replaced by U+FFFD.

### `url-decode-run!`

**defn-** · `private` · [lines 1719–1732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1719-L1732)

```clojure
(defn- url-decode-run! [sb units i])
```

Decodes the run of `%XX` escapes starting at index `i` of `units`, appends its
UTF-8 text to `sb` and returns the index after it. Throws IllegalArgumentException
for an escape with fewer than two characters left.

### `__cljn-host-URLDecoder-decode-2`

**defn** · `public` · [lines 1734–1752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1734-L1752)

```clojure
(defn __cljn-host-URLDecoder-decode-2 [s charset])
```

`(URLDecoder/decode s charset)`: `s` decoded from application/x-www-form-urlencoded
form: `+` as space and each run of `%XX` escapes as UTF-8, malformed bytes
replaced by U+FFFD. An illegal or incomplete escape throws IllegalArgumentException
with the JVM's message. Eager, O(n). Only UTF-8 is supported; another charset
throws `:unsupported-host-call`.

### `__cljn-host-Boolean-valueOf-1`

**defn** · `public` · [lines 1754–1762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1754-L1762)

```clojure
(defn __cljn-host-Boolean-valueOf-1 [x])
```

`(Boolean/valueOf x)`: a boolean `x` itself; for a string, true exactly when it
equals "true" ignoring case; nil is false.

### `__cljn-host-System-getenv-1`

**defn** · `public` · [lines 1764–1767](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1764-L1767)

```clojure
(defn __cljn-host-System-getenv-1 [variable])
```

`(System/getenv variable)`: the process environment variable `variable`, or nil.

### `__cljn-host-System-getenv-0`

**defn** · `public` · [lines 1769–1773](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1769-L1773)

```clojure
(defn __cljn-host-System-getenv-0 [])
```

`(System/getenv)`: a snapshot of the process environment as a map of strings;
the JVM returns an unmodifiable java.util.Map.

### `__cljn-host-System-getProperty-2`

**defn** · `public` · [lines 1775–1786](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1775-L1786)

```clojure
(defn __cljn-host-System-getProperty-2 [property default])
```

`(System/getProperty property default)`: the native value of system property
`property`, else `default`. Natively only `user.dir` (the working directory),
`line.separator`, `file.separator` and `path.separator` are defined; there is
no `-D` option.

### `__cljn-host-System-getProperty-1`

**defn** · `public` · [lines 1788–1792](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1788-L1792)

```clojure
(defn __cljn-host-System-getProperty-1 [property])
```

`(System/getProperty property)`: see `__cljn-host-System-getProperty-2`; nil
when undefined.

### `__cljn-host-System-console-0`

**defn** · `public` · [lines 1794–1798](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1794-L1798)

```clojure
(defn __cljn-host-System-console-0 [])
```

`(System/console)`: nil, since the native runtime has no java.io.Console; the
JVM also returns nil when the process is not attached to a terminal.

### `__cljn-host-getClass-0`

**defn** · `public` · [lines 1804–1809](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1804-L1809)

```clojure
(defn __cljn-host-getClass-0 [x])
```

Eagerly returns the class name of `x`, as `class` does, for one argument.
Native class values are names rather than JVM Class objects; nil returns nil
instead of throwing the JVM's NullPointerException.

### `simple-class-name`

**defn-** · `private` · [lines 1811–1818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1811-L1818)

```clojure
(defn- simple-class-name [n])
```

The part of class name string `n` after its last dot.

### `__cljn-host-getSimpleName-0`

**defn** · `public` · [lines 1820–1826](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1820-L1826)

```clojure
(defn __cljn-host-getSimpleName-0 [c])
```

`(.getSimpleName c)`: the name of class `c` without its package. Receivers
other than a class name symbol throw `:unsupported-host-call`.

### `main-thread`

**def** · `private` · [lines 1830–1831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1830-L1831)

```clojure
(def main-thread …)
```

*undocumented.*

### `thread?`

**defn-** · `private` · [lines 1833–1836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1833-L1836)

```clojure
(defn- thread? [x])
```

Whether `x` is the native Thread.

### `__cljn-host-getContextClassLoader-0`

**defn** · `public` · [lines 1838–1844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1838-L1844)

```clojure
(defn __cljn-host-getContextClassLoader-0 [t])
```

`(.getContextClassLoader thread)`: the native class loader of Thread `thread`,
which loads no class (#367). Other receivers throw `:unsupported-host-call`.

### `__cljn-host-loadClass-1`

**defn** · `public` · [lines 1846–1853](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1846-L1853)

```clojure
(defn __cljn-host-loadClass-1 [loader class-name])
```

`(.loadClass loader name)`: always throws ClassNotFoundException with message
`name`, as compiled programs cannot load classes; the JVM loads the class when
it is on the classpath.

### `embedded-resources`

**def** · `private` · [lines 1859–1859](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1859)

```clojure
(def embedded-resources …)
```

*undocumented.*

### `__cljn-resources-init!`

**defn** · `public` · [lines 1861–1867](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1861-L1867)

```clojure
(defn __cljn-resources-init! [resources])
```

Installs the map of embedded resource names to contents `resources`; called
once by the form that `clojure-native build` generates for its declared
`--resource-path` roots, never by user code (#409). Returns nil.

### `__cljn-resource`

**defn** · `public` · [lines 1869–1877](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1869-L1877)

```clojure
(defn __cljn-resource [resource-name])
```

The embedded resource named `resource-name` as a `java.net.URL` host object
whose slots are the name and its content, which `slurp` returns, or nil when no
declared root holds that name (#409). Names are relative paths with `/`
separators, compared verbatim: unlike the JVM, a directory or a leading `/` is
never found, and the classpath is not searched.

### `__cljn-host-getMethod-2`

**defn** · `public` · [lines 1879–1883](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1879-L1883)

```clojure
(defn __cljn-host-getMethod-2 [c _method-name _parameter-types])
```

`(.getMethod class name parameter-types)`: always throws
`:unsupported-host-call`; there is no native reflection.

### `__cljn-host-invoke-2`

**defn** · `public` · [lines 1885–1889](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1885-L1889)

```clojure
(defn __cljn-host-invoke-2 [m _target _args])
```

`(.invoke method target args)`: always throws `:unsupported-host-call`; there
is no native reflection.

### `__cljn-host-Thread-currentThread-0`

**defn** · `public` · [lines 1891–1894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1891-L1894)

```clojure
(defn __cljn-host-Thread-currentThread-0 [])
```

`(Thread/currentThread)`: the runtime's single thread, always the same object.

### `__cljn-host-getName-0`

**defn** · `public` · [lines 1896–1907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1896-L1907)

```clojure
(defn __cljn-host-getName-0 [x])
```

`(.getName x)`: the fully qualified name of class `x` (a class name symbol, a
keyword for a record class), the name of Thread `x`, `main`, the name of
slf4j Logger `x` (#367), or the last name of File `x` (#431). Other receivers
throw `:unsupported-host-call`.

### `atomic-long?`

**defn-** · `private` · [lines 1909–1912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1909-L1912)

```clojure
(defn- atomic-long? [x])
```

Whether `x` is a native AtomicLong.

### `__cljn-host-new-AtomicLong-0`

**defn** · `public` · [lines 1914–1918](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1914-L1918)

```clojure
(defn __cljn-host-new-AtomicLong-0 [])
```

`(AtomicLong.)`: a mutable box holding 0. `str` gives its value. The runtime is
single-threaded, so every update is trivially atomic.

### `__cljn-host-new-AtomicLong-1`

**defn** · `public` · [lines 1920–1925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1920-L1925)

```clojure
(defn __cljn-host-new-AtomicLong-1 [n])
```

`(AtomicLong. n)`: a mutable box holding integer `n`.

### `atomic-value`

**defn-** · `private` · [lines 1927–1931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1927-L1931)

```clojure
(defn- atomic-value [a member])
```

The value of AtomicLong `a` for host member `member`; other receivers throw
`:unsupported-host-call`.

### `__cljn-host-get-0`

**defn** · `public` · [lines 1933–1936](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1933-L1936)

```clojure
(defn __cljn-host-get-0 [a])
```

`(.get a)`: the value of AtomicLong `a`.

### `__cljn-host-set-1`

**defn** · `public` · [lines 1938–1943](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1938-L1943)

```clojure
(defn __cljn-host-set-1 [a n])
```

`(.set a n)`: stores `n` in AtomicLong `a`; returns nil, as the JVM's void.

### `__cljn-host-incrementAndGet-0`

**defn** · `public` · [lines 1945–1948](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1945-L1948)

```clojure
(defn __cljn-host-incrementAndGet-0 [a])
```

`(.incrementAndGet a)`: adds one to AtomicLong `a` and returns the new value.

### `__cljn-host-decrementAndGet-0`

**defn** · `public` · [lines 1950–1954](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1950-L1954)

```clojure
(defn __cljn-host-decrementAndGet-0 [a])
```

`(.decrementAndGet a)`: subtracts one from AtomicLong `a` and returns the new
value.

### `__cljn-host-getAndIncrement-0`

**defn** · `public` · [lines 1956–1961](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1956-L1961)

```clojure
(defn __cljn-host-getAndIncrement-0 [a])
```

`(.getAndIncrement a)`: adds one to AtomicLong `a` and returns the old value.

### `__cljn-host-addAndGet-1`

**defn** · `public` · [lines 1963–1966](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1963-L1966)

```clojure
(defn __cljn-host-addAndGet-1 [a n])
```

`(.addAndGet a n)`: adds `n` to AtomicLong `a` and returns the new value.

### `__cljn-host-getAndSet-1`

**defn** · `public` · [lines 1968–1973](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1968-L1973)

```clojure
(defn __cljn-host-getAndSet-1 [a n])
```

`(.getAndSet a n)`: stores `n` in AtomicLong `a` and returns the old value.

### `__cljn-host-compareAndSet-2`

**defn** · `public` · [lines 1975–1981](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1975-L1981)

```clojure
(defn __cljn-host-compareAndSet-2 [a expected n])
```

`(.compareAndSet a expected n)`: stores `n` in AtomicLong `a` and returns true
when its value equals `expected`; otherwise returns false.

### `empty-queue`

**def** · `private` · [lines 1988–1989](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1988-L1989)

```clojure
(def empty-queue …)
```

*undocumented.*

### `__cljn-host-PersistentQueue-EMPTY`

**defn** · `public` · [lines 1991–1995](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1991-L1995)

```clojure
(defn __cljn-host-PersistentQueue-EMPTY [])
```

`PersistentQueue/EMPTY`: the empty FIFO queue; `conj` adds at the back, `peek`
and `pop` work at the front.

### `queue?`

**defn-** · `private` · [lines 1997–2000](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L1997-L2000)

```clojure
(defn- queue? [x])
```

Whether `x` is a native PersistentQueue.

### `illegal-state`

**defn-** · `private` · [lines 2002–2005](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2002-L2005)

```clojure
(defn- illegal-state [message])
```

Throws IllegalStateException with `message`.

### `peek`

**defn** · `public` · [lines 2007–2015](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2007-L2015)

```clojure
(defn peek [coll])
```

Returns the item `pop` would remove: the last item of a vector, the first of a
list, seq or PersistentQueue, and nil for nil or an empty collection. Constant
time for vectors and queues.

### `pop-vector`

**defn-** · `private` · [lines 2017–2022](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2017-L2022)

```clojure
(defn- pop-vector [v])
```

Vector `v` without its last item; throws IllegalStateException when empty.

### `pop-queue`

**defn-** · `private` · [lines 2024–2030](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2024-L2030)

```clojure
(defn- pop-queue [q])
```

PersistentQueue `q` without its front item; an empty queue is returned as is.

### `pop`

**defn** · `public` · [lines 2032–2045](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2032-L2045)

```clojure
(defn pop [coll])
```

Returns `coll` without the item `peek` returns: a vector without its last item,
a list without its first and a PersistentQueue without its front; nil for nil.
An empty vector or list throws IllegalStateException; an empty queue is
returned unchanged. Eager: vectors and queues are copied in linear time, where
the JVM shares structure in constant time. Other collections are popped as
lists, where the JVM throws ClassCastException.

### `var-table`

**def** · `private` · [lines 2052–2052](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2052)

```clojure
(def var-table …)
```

*undocumented.*

### `__cljn-var`

**defn** · `public` · [lines 2054–2063](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2054-L2063)

```clojure
(defn __cljn-var [sym getter setter])
```

Returns the interned Var of qualified symbol `sym`, creating it on first use
with `getter`, a function of no arguments returning the var's value, and
`setter`, a function of one argument storing it (nil for a `defn`). `(var x)`
lowers to this call; there is no `alter-var-root` or `intern` natively.

### `make-array`

**defn** · `public` · [lines 2065–2071](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2065-L2071)

```clojure
(defn make-array [c n])
```

Always throws: compiled programs have no Java arrays. The `ex-info` carries
`:kind :unsupported`; the JVM returns an array of `n` default values of class
`c`.

### `var-setter`

**defn-** · `private` · [lines 2073–2081](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2073-L2081)

```clojure
(defn- var-setter [v])
```

The setter of Var `v`; a non-Var throws `:unsupported-host-call`, and a Var
without one (a `defn`) throws IllegalStateException with the JVM's message.

### `check-vars`

**defn-** · `private` · [lines 2083–2087](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2083-L2087)

```clojure
(defn- check-vars [vars])
```

Throws unless every element of `vars` is a Var that can be bound.

### `set-vars!`

**defn-** · `private` · [lines 2089–2093](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2089-L2093)

```clojure
(defn- set-vars! [vars values])
```

Stores each value of `values` in the Var with the same index in `vars`.

### `with-bindings*`

**defn** · `public` · [lines 2095–2110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2095-L2110)

```clojure
(defn with-bindings* [bindings f])
```

Calls `f` with no arguments while each Var key of map `bindings` holds its
value, restoring the previous values when `f` returns or throws; returns the
result of `f`. Every Var is checked before any is set. Natively any global
`def` can be bound, as with `binding`, where the JVM requires `^:dynamic`; a
`defn` Var throws IllegalStateException as a non-dynamic Var does.

### `eval`

**defn** · `public` · [lines 2112–2118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2112-L2118)

```clojure
(defn eval [form])
```

Always throws: compiled programs cannot evaluate forms at run time. The
`ex-info` carries `:kind :unsupported` and the `:form`; the JVM compiles and
runs `form` instead.

### `slf4j-level-names`

**def** · `private` · [lines 2128–2128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2128)

```clojure
(def slf4j-level-names …)
```

*undocumented.*

### `slf4j-rank`

**defn-** · `private` · [lines 2130–2141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2130-L2141)

```clojure
(defn- slf4j-rank [text])
```

The rank of level name `text` (trace 0 to error 4, off 5), ignoring case;
info (2) for nil or an unknown name, as slf4j-simple falls back to INFO.

### `slf4j-threshold`

**def** · `private` · [lines 2145–2145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2145)

```clojure
(def slf4j-threshold …)
```

*undocumented.*

### `slf4j-loggers`

**def** · `private` · [lines 2149–2149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2149)

```clojure
(def slf4j-loggers …)
```

*undocumented.*

### `slf4j-logger-name`

**defn-** · `private` · [lines 2151–2157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2151-L2157)

```clojure
(defn- slf4j-logger-name [x])
```

The logger name of `x`: a string, or the name of a class value.

### `__cljn-host-LoggerFactory-getLogger-1`

**defn** · `public` · [lines 2159–2168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2159-L2168)

```clojure
(defn __cljn-host-LoggerFactory-getLogger-1 [x])
```

`(LoggerFactory/getLogger name)`: the Logger named by string `name`, or by the
name of a class value; the same object for an equal name. Other arguments
throw `:unsupported-host-call`.

### `slf4j-enabled?`

**defn-** · `private` · [lines 2170–2176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2170-L2176)

```clojure
(defn- slf4j-enabled? [l rank member])
```

Whether Logger `l` writes level rank `rank`; other receivers throw for host
member `member`.

### `slf4j-write!`

**defn-** · `private` · [lines 2178–2186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2178-L2186)

```clojure
(defn- slf4j-write! [l rank message t])
```

Writes the line of `message` at level rank `rank` for Logger `l` to stderr,
then the toString of Throwable `t` when non-nil; slf4j-simple prints the full
stack trace there, and native throwables have no frames.

### `slf4j-log!`

**defn-** · `private` · [lines 2188–2199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2188-L2199)

```clojure
(defn- slf4j-log! [l rank member args])
```

Logs `args`, `[message]` or `[message throwable]`, at level rank `rank` when
Logger `l` enables it, for host member `member`; returns nil. A second
argument that is not a Throwable (an slf4j format argument) throws
`:unsupported-host-call`.

### `__cljn-host-isTraceEnabled-0`

**defn** · `public` · [lines 2201–2204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2201-L2204)

```clojure
(defn __cljn-host-isTraceEnabled-0 [l])
```

`(.isTraceEnabled logger)`: whether the threshold is trace.

### `__cljn-host-isDebugEnabled-0`

**defn** · `public` · [lines 2206–2209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2206-L2209)

```clojure
(defn __cljn-host-isDebugEnabled-0 [l])
```

`(.isDebugEnabled logger)`: whether the threshold is debug or lower.

### `__cljn-host-isInfoEnabled-0`

**defn** · `public` · [lines 2211–2214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2211-L2214)

```clojure
(defn __cljn-host-isInfoEnabled-0 [l])
```

`(.isInfoEnabled logger)`: whether the threshold is info or lower.

### `__cljn-host-isWarnEnabled-0`

**defn** · `public` · [lines 2216–2219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2216-L2219)

```clojure
(defn __cljn-host-isWarnEnabled-0 [l])
```

`(.isWarnEnabled logger)`: whether the threshold is warn or lower.

### `__cljn-host-isErrorEnabled-0`

**defn** · `public` · [lines 2221–2224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2221-L2224)

```clojure
(defn __cljn-host-isErrorEnabled-0 [l])
```

`(.isErrorEnabled logger)`: whether the threshold is error or lower.

### `__cljn-host-trace-1`

**defn** · `public` · [lines 2226–2229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2226-L2229)

```clojure
(defn __cljn-host-trace-1 [l message])
```

`(.trace logger message)`: logs `message` at TRACE; returns nil.

### `__cljn-host-trace-2`

**defn** · `public` · [lines 2231–2234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2231-L2234)

```clojure
(defn __cljn-host-trace-2 [l message t])
```

`(.trace logger message throwable)`: logs at TRACE with `throwable`.

### `__cljn-host-debug-1`

**defn** · `public` · [lines 2236–2239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2236-L2239)

```clojure
(defn __cljn-host-debug-1 [l message])
```

`(.debug logger message)`: logs `message` at DEBUG; returns nil.

### `__cljn-host-debug-2`

**defn** · `public` · [lines 2241–2244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2241-L2244)

```clojure
(defn __cljn-host-debug-2 [l message t])
```

`(.debug logger message throwable)`: logs at DEBUG with `throwable`.

### `__cljn-host-info-1`

**defn** · `public` · [lines 2246–2249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2246-L2249)

```clojure
(defn __cljn-host-info-1 [l message])
```

`(.info logger message)`: logs `message` at INFO; returns nil.

### `__cljn-host-info-2`

**defn** · `public` · [lines 2251–2254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2251-L2254)

```clojure
(defn __cljn-host-info-2 [l message t])
```

`(.info logger message throwable)`: logs at INFO with `throwable`.

### `__cljn-host-warn-1`

**defn** · `public` · [lines 2256–2259](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2256-L2259)

```clojure
(defn __cljn-host-warn-1 [l message])
```

`(.warn logger message)`: logs `message` at WARN; returns nil.

### `__cljn-host-warn-2`

**defn** · `public` · [lines 2261–2264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2261-L2264)

```clojure
(defn __cljn-host-warn-2 [l message t])
```

`(.warn logger message throwable)`: logs at WARN with `throwable`.

### `__cljn-host-error-1`

**defn** · `public` · [lines 2266–2269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2266-L2269)

```clojure
(defn __cljn-host-error-1 [l message])
```

`(.error logger message)`: logs `message` at ERROR; returns nil.

### `__cljn-host-error-2`

**defn** · `public` · [lines 2271–2274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2271-L2274)

```clojure
(defn __cljn-host-error-2 [l message t])
```

`(.error logger message throwable)`: logs at ERROR with `throwable`.

### `slf4j-mdc`

**def** · `private` · [lines 2278–2278](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2278)

```clojure
(def slf4j-mdc …)
```

*undocumented.*

### `__cljn-host-MDC-getMDCAdapter-0`

**defn** · `public` · [lines 2280–2283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2280-L2283)

```clojure
(defn __cljn-host-MDC-getMDCAdapter-0 [])
```

`(MDC/getMDCAdapter)`: the no-op MDC adapter, always the same object.

### `mdc-noop`

**defn-** · `private` · [lines 2285–2290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2285-L2290)

```clojure
(defn- mdc-noop [a member])
```

Returns nil for MDC adapter `a`; other receivers throw for host member
`member`.

### `__cljn-host-get-1`

**defn** · `public` · [lines 2292–2295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2292-L2295)

```clojure
(defn __cljn-host-get-1 [a _key])
```

`(.get mdc key)`: nil, as the no-op adapter stores nothing.

### `__cljn-host-put-2`

**defn** · `public` · [lines 2297–2300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2297-L2300)

```clojure
(defn __cljn-host-put-2 [a _key _value])
```

`(.put mdc key value)`: does nothing; returns nil.

### `__cljn-host-remove-1`

**defn** · `public` · [lines 2302–2305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2302-L2305)

```clojure
(defn __cljn-host-remove-1 [a _key])
```

`(.remove mdc key)`: does nothing; returns nil.

### `__cljn-host-clear-0`

**defn** · `public` · [lines 2307–2310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2307-L2310)

```clojure
(defn __cljn-host-clear-0 [a])
```

`(.clear mdc)`: does nothing; returns nil.

### `__cljn-host-setContextMap-1`

**defn** · `public` · [lines 2312–2315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2312-L2315)

```clojure
(defn __cljn-host-setContextMap-1 [a _m])
```

`(.setContextMap mdc m)`: does nothing; returns nil.

### `__cljn-host-getCopyOfContextMap-0`

**defn** · `public` · [lines 2317–2320](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2317-L2320)

```clojure
(defn __cljn-host-getCopyOfContextMap-0 [a])
```

`(.getCopyOfContextMap mdc)`: nil, as the no-op adapter returns null.

### `filterv`

**defn** · `public` · [lines 2322–2326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2322-L2326)

```clojure
(defn filterv [pred coll])
```

Eagerly returns a vector of the items of `coll` for which `(pred item)` is
truthy, in order; nil gives an empty vector.

### `*ns*`

**def** · `public` · [lines 2328–2331](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2328-L2331)

```clojure
(def *ns* …)
```

The current namespace at run time: the symbol `user`, as in a JVM program started
through `-main`. Namespaces are their symbols natively.

### `ns-name`

**defn** · `public` · [lines 2333–2336](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2333-L2336)

```clojure
(defn ns-name [n])
```

Returns the name symbol of namespace `n`; natively a namespace is its symbol.

### `gensym`

**defn** · `public` · [lines 2338–2344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2338-L2344)

```clojure
(defn gensym [])
(defn gensym [prefix])
```

Returns a fresh symbol named `prefix` (default `G__`) followed by a number
unique within the running program.

The numbering differs from the JVM's; only uniqueness and the prefix match.

### `subs`

**defn** · `public` · [lines 2346–2354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2346-L2354)

```clojure
(defn subs [s start])
(defn subs [s start end])
```

Returns the substring of string `s` from `start` (inclusive) to `end`
(exclusive, default the end of `s`).

Offsets count UTF-16 units, as on the JVM (#322); a bound inside a character
outside the BMP keeps its surrogate half. Offsets out of range are fatal, where
the JVM throws StringIndexOutOfBoundsException.

### `pr-str`

**defn** · `public` · [lines 2356–2366](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2356-L2366)

```clojure
(defn pr-str [])
(defn pr-str [x])
(defn pr-str [x & more])
```

Returns the `pr` form of the arguments as one string, separated by spaces.

Eager. Strings are quoted with escapes and characters printed by name at every
level, as on the JVM (#350); `*print-readably*` is not supported.

### `print-method`

**defmulti** · `public` · [lines 2376–2385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2376-L2385)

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

### `print-method :default`

**defmethod** · `public` · [lines 2387–2388](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2387-L2388)

```clojure
(defmethod print-method :default …)
```

*undocumented.*

### `print-with-method`

**defn-** · `private` · [lines 2390–2395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2390-L2395)

```clojure
(defn- print-with-method [x])
```

Returns the text `(print-method x w)` writes to a fresh string Writer.

### `__cljn-record-field`

**defn** · `public` · [lines 2399–2407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2399-L2407)

```clojure
(defn __cljn-record-field [r k])
```

`(.field r)` for a field `k` (a keyword) declared by some record of the
program: the value of that field of record `r`. A value that is not a record
with that field throws `ex-info` with `{:kind :unsupported-host-call}`, where
the JVM throws IllegalArgumentException.

### `output-stream-write!`

**defn-** · `private` · [lines 2415–2426](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2415-L2426)

```clojure
(defn- output-stream-write! [out x])
```

Writes `x` to native byte output stream `out` (#413): byte array `x` as is, an
integer as the byte `(mod x 256)` as java.io.OutputStream.write(int) does, and
a string or character as its UTF-8 bytes, for the OutputStreamWriter view.
Returns nil; other arguments throw `:unsupported-host-call`.

### `__cljn-host-write-1`

**defn** · `public` · [lines 2428–2443](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2428-L2443)

```clojure
(defn __cljn-host-write-1 [w x])
```

`(.write writer x)` on a java.io.Writer: writes string `x`, or the character
`x` given as a character or an integer code; returns nil. On a
ByteArrayOutputStream, or an OutputStreamWriter over one, see
`output-stream-write!` (#413): an integer is a byte there, even through the
writer view. On a WritableByteChannel, see `channel-write!` (#422). Another receiver or argument throws `ex-info` with `{:kind
:unsupported-host-call}`, where the JVM throws IllegalArgumentException.

### `piped-input?`

**defn-** · `private` · [lines 2452–2455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2452-L2455)

```clojure
(defn- piped-input? [x])
```

Whether `x` is a java.io.PipedInputStream host object.

### `pipe-error`

**defn-** · `private` · [lines 2457–2460](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2457-L2460)

```clojure
(defn- pipe-error [message])
```

Throws java.io.IOException with `message`, as the JVM pipe does.

### `piped-source!`

**defn-** · `private` · [lines 2462–2476](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2462-L2476)

```clojure
(defn- piped-source! [in])
```

The byte input stream behind PipedInputStream `in`. The first read takes the
bytes written to the connected output so far: with one thread, the writer of
`piped-input-stream` has finished by then, while a JVM reader would block for
later writes. An unconnected or closed pipe throws IOException.

### `native-input`

**defn-** · `private` · [lines 2478–2481](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2478-L2481)

```clojure
(defn- native-input [in])
```

The native byte input stream that input stream `in` reads from.

### `pushback-input?`

**defn-** · `private` · [lines 2483–2486](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2483-L2486)

```clojure
(defn- pushback-input? [x])
```

Whether `x` is a java.io.PushbackInputStream host object.

### `input-stream?`

**defn-** · `private` · [lines 2488–2492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2488-L2492)

```clojure
(defn- input-stream? [x])
```

Whether `x` is a java.io.InputStream view: a native byte input stream, a
PushbackInputStream or a PipedInputStream.

### `read-byte!`

**defn-** · `private` · [lines 2494–2504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2494-L2504)

```clojure
(defn- read-byte! [in])
```

The next byte (0..255) of input stream `in`, or -1 at its end; pushed-back
bytes come first.

### `remaining-bytes!`

**defn-** · `private` · [lines 2506–2513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2506-L2513)

```clojure
(defn- remaining-bytes! [in])
```

A vector of the bytes (0..255) left in input stream `in`, consuming them.

### `__cljn-host-new-PipedInputStream-0`

**defn** · `public` · [lines 2515–2519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2515-L2519)

```clojure
(defn __cljn-host-new-PipedInputStream-0 [])
```

`(PipedInputStream.)`: an unconnected pipe; see `piped-source!` for how it
reads without a second thread (#432).

### `__cljn-host-new-PipedOutputStream-0`

**defn** · `public` · [lines 2521–2525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2521-L2525)

```clojure
(defn __cljn-host-new-PipedOutputStream-0 [])
```

`(PipedOutputStream.)`: a new native byte output stream, without the JVM's
1024-byte pipe buffer, so writes never block (#432).

### `__cljn-host-connect-1`

**defn** · `public` · [lines 2527–2535](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2527-L2535)

```clojure
(defn __cljn-host-connect-1 [in out])
```

`(.connect in out)`: connects PipedInputStream `in` to output stream `out` and
returns nil. A connected pipe throws IOException `Already connected`; other
arguments throw `:unsupported-host-call`.

### `__cljn-host-getBytes-0`

**defn** · `public` · [lines 2537–2541](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2537-L2541)

```clojure
(defn __cljn-host-getBytes-0 [s])
```

`(.getBytes s)`: the UTF-8 bytes of string `s`, the JVM default charset since
JDK 18. Other receivers throw `:unsupported-host-call`.

### `__cljn-host-getBytes-1`

**defn** · `public` · [lines 2543–2549](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2543-L2549)

```clojure
(defn __cljn-host-getBytes-1 [s charset])
```

`(.getBytes s charset)`: see `__cljn-host-getBytes-0`; `charset` must be UTF-8,
by name or as a Charset value (#452); other charsets throw
`:unsupported-host-call` (#432).

### `byte-octet`

**defn-** · `private` · [lines 2556–2559](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2556-L2559)

```clojure
(defn- byte-octet [x])
```

The octet 0..255 of the low 8 bits of number `x`, as Number.byteValue keeps.

### `byte-array`

**defn** · `public` · [lines 2561–2578](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2561-L2578)

```clojure
(defn byte-array [size-or-coll])
(defn byte-array [size init])
```

Returns a new mutable byte array. `(byte-array size)` holds `size` zero bytes;
`(byte-array coll)` the low 8 bits of each number of `coll`; `(byte-array size
init)` `size` copies of number `init`, or the first `size` items of collection
`init` followed by zeros. Eager, O(n). A negative size throws
`:unsupported-host-call`, where the JVM throws NegativeArraySizeException.

### `byte-index!`

**defn-** · `private` · [lines 2580–2587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2580-L2587)

```clojure
(defn- byte-index! [bs i])
```

Throws ArrayIndexOutOfBoundsException with the JVM's message unless integer
`i` indexes byte array `bs`.

### `aget`

**defn** · `public` · [lines 2589–2598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2589-L2598)

```clojure
(defn aget [array i])
```

Returns item `i` of byte array `array` as a signed java.lang.Byte. An index
outside the array throws ArrayIndexOutOfBoundsException; any other array type
throws `:unsupported-host-call`, as byte arrays are the only native arrays.
O(1).

### `aset`

**defn** · `public` · [lines 2600–2610](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2600-L2610)

```clojure
(defn aset [array i v])
```

Stores Byte `v` at index `i` of byte array `array` in place and returns `v`.
An index outside the array throws ArrayIndexOutOfBoundsException. As the JVM's
reflective call, a non-Byte value (such as a long) throws, here
`:unsupported-host-call`; so does any other array type. O(1).

### `alength`

**defn** · `public` · [lines 2612–2616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2612-L2616)

```clojure
(defn alength [array])
```

Returns the number of items of byte array `array`; any other value throws
`:unsupported-host-call`. O(1).

### `decode-utf-8`

**defn-** · `private` · [lines 2618–2622](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2618-L2622)

```clojure
(defn- decode-utf-8 [bs])
```

The string of byte array `bs` decoded as UTF-8, malformed input replaced by
U+FFFD as `new String(bytes, UTF_8)` does.

### `__cljn-host-new-String-1`

**defn** · `public` · [lines 2624–2632](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2624-L2632)

```clojure
(defn __cljn-host-new-String-1 [x])
```

`(String. x)`: byte array `x` decoded as UTF-8 (the JVM default charset), with
malformed input replaced by U+FFFD, or a string `x` itself. Other values throw
`:unsupported-host-call`.

### `__cljn-host-new-String-2`

**defn** · `public` · [lines 2634–2645](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2634-L2645)

```clojure
(defn __cljn-host-new-String-2 [bs charset])
```

`(String. bytes charset)`: byte array `bytes` decoded with UTF-8 `charset`, a
name or a Charset value, with malformed input replaced by U+FFFD. Another
charset name throws UnsupportedEncodingException with the name as message, as
the JVM does only for names it does not support.

### `base64-alphabet`

**def** · `private` · [lines 2647–2648](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2647-L2648)

```clojure
(def base64-alphabet …)
```

ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/

### `__cljn-host-Base64-getEncoder-0`

**defn** · `public` · [lines 2650–2653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2650-L2653)

```clojure
(defn __cljn-host-Base64-getEncoder-0 [])
```

`(Base64/getEncoder)`: the basic Base64 encoder, with padding (RFC 4648).

### `__cljn-host-Base64-getDecoder-0`

**defn** · `public` · [lines 2655–2658](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2655-L2658)

```clojure
(defn __cljn-host-Base64-getDecoder-0 [])
```

`(Base64/getDecoder)`: the basic Base64 decoder (RFC 4648).

### `base64-encode-unit`

**defn-** · `private` · [lines 2660–2671](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2660-L2671)

```clojure
(defn- base64-encode-unit [out bs i k])
```

Appends to vector `out` the four ASCII codes encoding the `k` (1..3) octets of
byte array `bs` at index `i`, padded with `=` (61).

### `__cljn-host-encode-1`

**defn** · `public` · [lines 2673–2684](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2673-L2684)

```clojure
(defn __cljn-host-encode-1 [encoder bs])
```

`(.encode encoder bs)`: a new byte array with the basic Base64 encoding of byte
array `bs`, padded with `=`. Eager, O(n). Other receivers or arguments throw
`:unsupported-host-call`.

### `base64-error`

**defn-** · `private` · [lines 2686–2689](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2686-L2689)

```clojure
(defn- base64-error [message])
```

Throws IllegalArgumentException with the JDK Base64 decoder's `message`.

### `base64-value`

**defn-** · `private` · [lines 2691–2701](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2691-L2701)

```clojure
(defn- base64-value [b])
```

The sextet of ASCII code `b` in the basic alphabet, -2 for `=`, or -1.

### `base64-illegal`

**defn-** · `private` · [lines 2703–2710](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2703-L2710)

```clojure
(defn- base64-illegal [b])
```

Throws the error of illegal input byte `b` (0..255), named in signed
lowercase hex as the JDK's Integer.toString(b, 16).

### `base64-padding-end`

**defn-** · `private` · [lines 2712–2721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2712-L2721)

```clojure
(defn- base64-padding-end [src sp shift])
```

The index after the `=` padding that ends a unit at index `sp` (just past the
first `=`) with `shift` bits pending, as the JDK decoder accepts it; a lone
`=` after two sextets or a `=` opening a unit throws.

### `base64-flush`

**defn-** · `private` · [lines 2723–2731](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2723-L2731)

```clojure
(defn- base64-flush [out bits shift])
```

Appends to `out` the octets left in `bits` when decoding stops with `shift`;
a unit with a single sextet throws.

### `base64-emit`

**defn-** · `private` · [lines 2733–2736](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2733-L2736)

```clojure
(defn- base64-emit [out bits])
```

Appends the three octets of the 24-bit unit `bits` to `out`.

### `base64-decode-octets`

**defn-** · `private` · [lines 2738–2755](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2738-L2755)

```clojure
(defn- base64-decode-octets [src])
```

Decodes vector `src` of input bytes (0..255) as the JDK basic decoder:
returns `[octets end]`, where `end` is the index after the last consumed byte
(padding included). Illegal bytes and malformed padding throw.

### `base64-source`

**defn-** · `private` · [lines 2757–2763](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2757-L2763)

```clojure
(defn- base64-source [x])
```

The input bytes (0..255) of `.decode` argument `x`: a byte array, or a
string encoded as ISO-8859-1 (other characters become `?`); nil otherwise.

### `__cljn-host-decode-1`

**defn** · `public` · [lines 2765–2781](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2765-L2781)

```clojure
(defn __cljn-host-decode-1 [decoder x])
```

`(.decode decoder x)`: a new byte array decoded from the basic Base64 byte
array or string `x`, padding optional. Input of one byte, an illegal byte,
malformed padding or bytes after the padding throw IllegalArgumentException
with the JDK's message. Eager, O(n). Other receivers or arguments throw
`:unsupported-host-call`.

### `__cljn-host-new-StringTokenizer-2`

**defn** · `public` · [lines 2785–2793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2785-L2793)

```clojure
(defn __cljn-host-new-StringTokenizer-2 [s delims])
```

`(StringTokenizer. s delims)`: a tokenizer over string `s` whose delimiters
are the UTF-16 units of string `delims`; a host object with slots `[s
delimiter-set position]`. Delimiters are never returned as tokens. Other
arguments throw `:unsupported-host-call`.

### `tokenizer-skip`

**defn-** · `private` · [lines 2795–2803](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2795-L2803)

```clojure
(defn- tokenizer-skip [s delims i in?])
```

The first index at or after `i` of string `s` whose unit is (when `in?`) or
is not (when not `in?`) in set `delims`, or the length of `s`.

### `tokenizer-start`

**defn-** · `private` · [lines 2805–2813](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2805-L2813)

```clojure
(defn- tokenizer-start [t member])
```

The index of the next token of StringTokenizer `t` for host member `member`,
or the length of its string when no token remains; other receivers throw
`:unsupported-host-call`.

### `__cljn-host-hasMoreTokens-0`

**defn** · `public` · [lines 2815–2818](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2815-L2818)

```clojure
(defn __cljn-host-hasMoreTokens-0 [t])
```

`(.hasMoreTokens t)`: whether StringTokenizer `t` has another token.

### `__cljn-host-nextToken-0`

**defn** · `public` · [lines 2820–2831](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2820-L2831)

```clojure
(defn __cljn-host-nextToken-0 [t])
```

`(.nextToken t)`: the next token of StringTokenizer `t`, a maximal run of
non-delimiter units, advancing past it; with no token left, throws
NoSuchElementException without a message.

### `__cljn-host-new-MapEntry-2`

**defn** · `public` · [lines 2833–2838](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2833-L2838)

```clojure
(defn __cljn-host-new-MapEntry-2 [k v])
```

`(MapEntry. k v)`: the native map entry `[k v]`, a two-item vector as map
entries are natively (RUNTIME_SPEC), so `key` and `val` read it. Unlike the
JVM, its class is the vector class and `map-entry?` is not provided.

### `__cljn-host-new-ByteArrayInputStream-1`

**defn** · `public` · [lines 2840–2844](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2840-L2844)

```clojure
(defn __cljn-host-new-ByteArrayInputStream-1 [b])
```

`(ByteArrayInputStream. b)`: a native byte input stream over byte array `b`.
Another argument throws `:unsupported-host-call`.

### `__cljn-host-new-ByteArrayOutputStream-0`

**defn** · `public` · [lines 2846–2849](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2846-L2849)

```clojure
(defn __cljn-host-new-ByteArrayOutputStream-0 [])
```

`(ByteArrayOutputStream.)`: a new native byte output stream.

### `__cljn-host-new-ByteArrayOutputStream-1`

**defn** · `public` · [lines 2851–2860](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2851-L2860)

```clojure
(defn __cljn-host-new-ByteArrayOutputStream-1 [size])
```

`(ByteArrayOutputStream. size)`: a new native byte output stream; `size` is
only validated. A negative size throws IllegalArgumentException, as on the
JVM, and a non-integer `:unsupported-host-call`.

### `__cljn-host-toByteArray-0`

**defn** · `public` · [lines 2862–2865](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2862-L2865)

```clojure
(defn __cljn-host-toByteArray-0 [out])
```

`(.toByteArray out)`: the bytes written so far to byte output stream `out`.

### `__cljn-host-new-PushbackInputStream-1`

**defn** · `public` · [lines 2867–2873](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2867-L2873)

```clojure
(defn __cljn-host-new-PushbackInputStream-1 [in])
```

`(PushbackInputStream. in)`: a stream reading input stream `in` that can push
one byte back.

### `__cljn-host-read-0`

**defn** · `public` · [lines 2875–2879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2875-L2879)

```clojure
(defn __cljn-host-read-0 [in])
```

`(.read in)`: the next byte (0..255) of input stream `in`, or -1 at its end.
Other receivers throw `:unsupported-host-call`.

### `__cljn-host-unread-1`

**defn** · `public` · [lines 2881–2890](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2881-L2890)

```clojure
(defn __cljn-host-unread-1 [in b])
```

`(.unread in b)`: pushes byte `(mod b 256)` back into PushbackInputStream `in`.
Its buffer holds one byte, as by default on the JVM: a second unread before a
read throws java.io.IOException `Push back buffer is full`.

### `__cljn-host-close-0`

**defn** · `public` · [lines 2892–2903](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2892-L2903)

```clojure
(defn __cljn-host-close-0 [x])
```

`(.close x)`: closes a native stream or writer, or the stream under a
PushbackInputStream or a channel (#422); returns nil. Other receivers throw
`:unsupported-host-call`.

### `__cljn-host-flush-0`

**defn** · `public` · [lines 2905–2908](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2905-L2908)

```clojure
(defn __cljn-host-flush-0 [w])
```

`(.flush w)`: flushes writer or output stream `w`; returns nil.

### `__cljn-host-new-InputStreamReader-2`

**defn** · `public` · [lines 2910–2919](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2910-L2919)

```clojure
(defn __cljn-host-new-InputStreamReader-2 [in charset])
```

`(InputStreamReader. in charset)`: a reader over the rest of input stream `in`
decoded as UTF-8, malformed input replaced by U+FFFD as on the JVM. The bytes
are read eagerly into a native string reader. Charsets other than UTF-8
throw `:unsupported-host-call`.

### `__cljn-host-new-InputStreamReader-1`

**defn** · `public` · [lines 2921–2925](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2921-L2925)

```clojure
(defn __cljn-host-new-InputStreamReader-1 [in])
```

`(InputStreamReader. in)`: see `__cljn-host-new-InputStreamReader-2`; the
default charset is UTF-8, as on JDK 18 and later.

### `__cljn-host-new-PushbackReader-1`

**defn** · `public` · [lines 2927–2931](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2927-L2931)

```clojure
(defn __cljn-host-new-PushbackReader-1 [r])
```

`(PushbackReader. r)`: native reader `r` itself, which already supports
pushing one character back.

### `__cljn-host-new-OutputStreamWriter-2`

**defn** · `public` · [lines 2933–2939](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2933-L2939)

```clojure
(defn __cljn-host-new-OutputStreamWriter-2 [out charset])
```

`(OutputStreamWriter. out charset)`: byte output stream `out` itself, whose
text writes (`*out*` bindings, `.write`) append UTF-8, so the writer has no
buffer of its own. Charsets other than UTF-8 throw `:unsupported-host-call`.

### `__cljn-host-new-OutputStreamWriter-1`

**defn** · `public` · [lines 2941–2945](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2941-L2945)

```clojure
(defn __cljn-host-new-OutputStreamWriter-1 [out])
```

`(OutputStreamWriter. out)`: see `__cljn-host-new-OutputStreamWriter-2`, in
UTF-8.

### `byte-buffer?`

**defn-** · `private` · [lines 2952–2955](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2952-L2955)

```clojure
(defn- byte-buffer? [x])
```

Whether `x` is a java.nio.ByteBuffer host object.

### `writable-channel?`

**defn-** · `private` · [lines 2957–2960](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2957-L2960)

```clojure
(defn- writable-channel? [x])
```

Whether `x` is a channel from `Channels/newChannel` over an output stream.

### `readable-channel?`

**defn-** · `private` · [lines 2962–2965](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2962-L2965)

```clojure
(defn- readable-channel? [x])
```

Whether `x` is a channel from `Channels/newChannel` over an input stream.

### `byte-buffer-of`

**defn-** · `private` · [lines 2967–2970](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2967-L2970)

```clojure
(defn- byte-buffer-of [b])
```

A ByteBuffer over byte array `b`, positioned at 0 with its whole size as limit.

### `buffer-member`

**defn-** · `private` · [lines 2972–2976](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2972-L2976)

```clojure
(defn- buffer-member [bb i member])
```

Slot `i` of ByteBuffer `bb` for member `member`; other receivers throw
`:unsupported-host-call`.

### `__cljn-host-ByteBuffer-wrap-1`

**defn** · `public` · [lines 2978–2982](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2978-L2982)

```clojure
(defn __cljn-host-ByteBuffer-wrap-1 [b])
```

`(ByteBuffer/wrap b)`: a buffer over byte array `b` (shared, as on the JVM,
though native byte arrays are immutable).

### `__cljn-host-ByteBuffer-allocate-1`

**defn** · `public` · [lines 2984–2992](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2984-L2992)

```clojure
(defn __cljn-host-ByteBuffer-allocate-1 [n])
```

`(ByteBuffer/allocate n)`: a buffer of `n` zero bytes. A negative `n` throws
IllegalArgumentException with the JVM message.

### `__cljn-host-position-0`

**defn** · `public` · [lines 2994–2997](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2994-L2997)

```clojure
(defn __cljn-host-position-0 [bb])
```

`(.position bb)`: the index of the next byte ByteBuffer `bb` gives.

### `__cljn-host-limit-0`

**defn** · `public` · [lines 2999–3002](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L2999-L3002)

```clojure
(defn __cljn-host-limit-0 [bb])
```

`(.limit bb)`: the index after the last byte ByteBuffer `bb` gives.

### `__cljn-host-remaining-0`

**defn** · `public` · [lines 3004–3007](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3004-L3007)

```clojure
(defn __cljn-host-remaining-0 [bb])
```

`(.remaining bb)`: the bytes left between position and limit of `bb`.

### `__cljn-host-hasRemaining-0`

**defn** · `public` · [lines 3009–3012](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3009-L3012)

```clojure
(defn __cljn-host-hasRemaining-0 [bb])
```

`(.hasRemaining bb)`: whether ByteBuffer `bb` has bytes left.

### `channel-write!`

**defn-** · `private` · [lines 3014–3024](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3014-L3024)

```clojure
(defn- channel-write! [channel bb])
```

`(.write channel bb)` on a WritableByteChannel: writes the remaining bytes of
ByteBuffer `bb` to the channel's stream, moves `bb`'s position to its limit
and returns the number of bytes written.

### `__cljn-closeable-instance?`

**defn** · `public` · [lines 3026–3032](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3026-L3032)

```clojure
(defn __cljn-closeable-instance? [x])
```

Internal: `(instance? java.io.Closeable x)` (#431): true for native streams,
readers and writers, PushbackInputStream and PipedInputStream objects and
channels.

### `__cljn-host-Channels-newChannel-1`

**defn** · `public` · [lines 3034–3043](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3034-L3043)

```clojure
(defn __cljn-host-Channels-newChannel-1 [stream])
```

`(Channels/newChannel stream)`: a writable channel over native byte output
stream `stream`, or a readable channel over input stream `stream`.

### `__cljn-host-Channels-newInputStream-1`

**defn** · `public` · [lines 3045–3052](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3045-L3052)

```clojure
(defn __cljn-host-Channels-newInputStream-1 [channel])
```

`(Channels/newInputStream channel)`: the input stream under a readable
channel from `Channels/newChannel`, read from its current position; the JVM
returns a new stream over the channel.

### `boolean`

**defn** · `public` · [lines 3054–3057](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3054-L3057)

```clojure
(defn boolean [x])
```

Returns true when `x` is truthy and false for nil and false.

### `boolean?`

**defn** · `public` · [lines 3059–3062](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3059-L3062)

```clojure
(defn boolean? [x])
```

Returns true when `x` is the boolean `true` or `false`.

### `simple-keyword?`

**defn** · `public` · [lines 3064–3067](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3064-L3067)

```clojure
(defn simple-keyword? [x])
```

Returns true when `x` is a keyword without a namespace.

### `ident?`

**defn** · `public` · [lines 3069–3072](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3069-L3072)

```clojure
(defn ident? [x])
```

Returns true when `x` is a keyword or a symbol.

### `simple-ident?`

**defn** · `public` · [lines 3074–3077](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3074-L3077)

```clojure
(defn simple-ident? [x])
```

Returns true when `x` is a keyword or symbol without a namespace.

### `qualified-ident?`

**defn** · `public` · [lines 3079–3082](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3079-L3082)

```clojure
(defn qualified-ident? [x])
```

Returns true when `x` is a keyword or symbol with a namespace.

### `simple-symbol?`

**defn** · `public` · [lines 3084–3087](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3084-L3087)

```clojure
(defn simple-symbol? [x])
```

Returns true when `x` is a symbol without a namespace.

### `qualified-symbol?`

**defn** · `public` · [lines 3089–3092](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3089-L3092)

```clojure
(defn qualified-symbol? [x])
```

Returns true when `x` is a symbol with a namespace.

### `qualified-keyword?`

**defn** · `public` · [lines 3094–3097](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3094-L3097)

```clojure
(defn qualified-keyword? [x])
```

Returns true when `x` is a keyword with a namespace.

### `array-map`

**defn** · `public` · [lines 3099–3108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3099-L3108)

```clojure
(defn array-map [& kvs])
```

Returns a map of the alternating keys and values `kvs`, later keys winning.

Native maps are hash maps; small maps print in insertion order like the JVM's
array maps, but larger ones need not.

### `tap>`

**defn** · `public` · [lines 3110–3114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3110-L3114)

```clojure
(defn tap> [_x])
```

Sends a value to the tap set and returns true. Natively there is no tap set, so
the value is dropped; the JVM returns false only when its queue is full.

### `not=`

**defn** · `public` · [lines 3116–3128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3116-L3128)

```clojure
(defn not= [_])
(defn not= [x y])
(defn not= [x y & more])
```

Returns true when the arguments are not all equal: the negation of `=`.

Accepts one or more arguments of any type; `(not= x)` is false, as on the JVM.
Comparison is eager and stops at the first unequal adjacent pair.

### `comp`

**defn** · `public` · [lines 3130–3145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3130-L3145)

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

### `identity`

**defn** · `public` · [lines 3147–3149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3147-L3149)

```clojure
(defn identity [x])
```

Returns `x` unchanged.

### `second`

**defn** · `public` · [lines 3151–3153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3151-L3153)

```clojure
(defn second [coll])
```

Returns the second item of `coll`, or nil when it is absent.

### `last`

**defn** · `public` · [lines 3155–3160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3155-L3160)

```clojure
(defn last [coll])
```

Eagerly traverses `coll` and returns its final item, or nil when empty.

### `concat`

**defn** · `public` · [lines 3162–3171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3162-L3171)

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

### `mapcat`

**defn** · `public` · [lines 3173–3178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3173-L3178)

```clojure
(defn mapcat [f coll])
```

Eagerly concatenates the collections returned by applying `f` to `coll`.

The result starts as a list and this subset accepts one input collection.

### `count-if`

**defn** · `public` · [lines 3180–3183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3180-L3183)

```clojure
(defn count-if [pred coll])
```

Eagerly counts items in `coll` for which `pred` is truthy.

### `ex-info`

**defn** · `public` · [lines 3185–3196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3185-L3196)

```clojure
(defn ex-info [msg data])
(defn ex-info [msg data cause])
```

Creates a `clojure.lang.ExceptionInfo` with message `msg`, data map `data` and
optional `cause` (#325). A nil `data` throws IllegalArgumentException, as on
the JVM. The value is a native host object: `type` returns its class, `catch`
of ExceptionInfo, RuntimeException, Exception or Throwable selects it, and
`str` gives `clojure.lang.ExceptionInfo: msg {data}`.

### `ex-data`

**defn** · `public` · [lines 3198–3208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3198-L3208)

```clojure
(defn ex-data [e])
```

Returns the data map of an ExceptionInfo, a data map thrown directly as itself,
and nil for other values, including other throwables.

Native runtime errors (for example from `cljn.io`) are thrown as data maps with
a `:kind`, where the JVM throws exceptions of specific classes.

### `ex-message`

**defn** · `public` · [lines 3210–3213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3210-L3213)

```clojure
(defn ex-message [e])
```

Returns the message of throwable `e`, or nil for other values.

### `ex-cause`

**defn** · `public` · [lines 3215–3218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3215-L3218)

```clojure
(defn ex-cause [e])
```

Returns the cause of throwable `e`, or nil for other values.

### `read`

**defn** · `public` · [lines 3223–3230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3223-L3230)

```clojure
(defn read [reader])
(defn read [options reader])
```

Reads one object from a string reader. With an options map, an exhausted
reader yields the map's `:eof` value; without one it raises `:invalid-input`.
Incomplete or unsupported syntax raises `:invalid-input`.

### `get-in`

**defn** · `public` · [lines 3234–3246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3234-L3246)

```clojure
(defn get-in [m ks])
(defn get-in [m ks not-found])
```

Returns the value at the key path `ks` in nested associative `m`.

Returns `not-found` (or nil) when a key is absent; an empty path returns `m`.
Lookups use `get`, so they also index vectors by position.

### `assoc-in`

**defn** · `public` · [lines 3248–3256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3248-L3256)

```clojure
(defn assoc-in [m [k & ks] v])
```

Associates `v` at the key path `ks` in nested associative `m`.

Missing levels are created as maps; vectors are updated by index. The path
must contain at least one key.

### `update`

**defn** · `public` · [lines 3258–3263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3258-L3263)

```clojure
(defn update [m k f & args])
```

Returns `m` with the value at `k` replaced by `(apply f old args)`.

`old` is nil when `k` is absent. Supports any number of extra arguments.

### `update-in`

**defn** · `public` · [lines 3265–3270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3265-L3270)

```clojure
(defn update-in [m ks f & args])
```

Applies `f` with `args` to the value at the key path `ks` in nested `m`.

Missing levels are created as maps, as `assoc-in` does.

### `merge-with`

**defn** · `public` · [lines 3272–3283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3272-L3283)

```clojure
(defn merge-with [f & maps])
```

Returns the maps merged left to right, combining the values of a key present
in several maps with `(f earlier later)`; nil when every map is nil or there
are none. Eager; a nil map is skipped.

### `merge`

**defn** · `public` · [lines 3285–3296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3285-L3296)

```clojure
(defn merge [& maps])
```

Returns a map with the entries of each map in `maps`, later keys winning.

Nil maps are skipped; with no non-nil map the result is nil, as on the JVM.
Eager; copies entries with `assoc`.

### `select-keys`

**defn** · `public` · [lines 3298–3303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3298-L3303)

```clojure
(defn select-keys [m ks])
```

Returns a map with the entries of `m` whose keys are in `ks`.

Keys present with nil values are kept; absent keys are omitted.

### `zipmap`

**defn** · `public` · [lines 3305–3313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3305-L3313)

```clojure
(defn zipmap [ks vs])
```

Returns a map pairing each key of `ks` with the value at the same position of `vs`.

Stops at the shorter collection; a repeated key keeps its last value.

### `reduce-kv`

**defn** · `public` · [lines 3315–3327](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3315-L3327)

```clojure
(defn reduce-kv [f init m])
```

Folds `(f acc k v)` over the entries of map `m`, or the index/value pairs of a vector.

Nil folds to `init`. Map entries follow the map's iteration order; a step
returning `(reduced x)` stops the fold with `x`.

### `group-by`

**defn** · `public` · [lines 3329–3338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3329-L3338)

```clojure
(defn group-by [f coll])
```

Returns a map from each value of `(f x)` to the vector of items `x` that produced it.

Items keep their order inside each group. Eager.

### `sequential?`

**defn** · `public` · [lines 3342–3344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3342-L3344)

```clojure
(defn sequential? [x])
```

Returns true for vectors and native seqs (lists and cons cells).

### `seq`

**defn** · `public` · [lines 3346–3354](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3346-L3354)

```clojure
(defn seq [coll])
```

Returns a seq of `coll`, or nil when it is empty or nil.

Supports lists, vectors, sets, strings (their UTF-16 units, #216/#322) and maps and
records (their `[k v]` entries, #316); the result is eager.

### `key`

**defn** · `public` · [lines 3356–3360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3356-L3360)

```clojure
(defn key [e])
```

Returns the key of map entry `e`. Entries are `[k v]` vectors natively (there
is no MapEntry type), so any two-item vector is accepted.

### `val`

**defn** · `public` · [lines 3362–3365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3362-L3365)

```clojure
(defn val [e])
```

Returns the value of map entry `e`, a `[k v]` vector natively.

### `vec`

**defn** · `public` · [lines 3367–3369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3367-L3369)

```clojure
(defn vec [coll])
```

Returns a vector with the items of `coll`, or an empty vector for nil.

### `compare-with`

**defn-** · `private` · [lines 3371–3380](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3371-L3380)

```clojure
(defn- compare-with [c a b])
```

Applies comparator `c` as the JVM `AFunction.compare` does.

A boolean result means `a` precedes `b` when true; when false, `(c b a)`
decides between 1 and 0. Numeric results are returned unchanged.

### `merge-sorted`

**defn-** · `private` · [lines 3382–3390](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3382-L3390)

```clojure
(defn- merge-sorted [c xs ys])
```

Merges sorted vectors `xs` and `ys` under `c`, keeping `xs` first on ties.

### `merge-sort`

**defn-** · `private` · [lines 3392–3398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3392-L3398)

```clojure
(defn- merge-sort [c v])
```

Stable merge sort of vector `v` under comparator `c`. O(n log n).

### `sort`

**defn** · `public` · [lines 3400–3407](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3400-L3407)

```clojure
(defn sort [coll])
(defn sort [c coll])
```

Returns the items of `coll` sorted by `compare` or comparator `c`.

The sort is stable and eager; the result is a list, `()` when empty.

### `sort-by`

**defn** · `public` · [lines 3409–3414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3409-L3414)

```clojure
(defn sort-by [keyfn coll])
(defn sort-by [keyfn c coll])
```

Returns the items of `coll` sorted by `(keyfn item)`, with `compare` or `c`.

Stable and eager, as `sort`.

### `list*`

**defn** · `public` · [lines 3416–3423](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3416-L3423)

```clojure
(defn list* [args])
(defn list* [a args])
(defn list* [a b args])
(defn list* [a b c & more])
```

Returns a seq of the leading items followed by the items of the last argument.

The last argument is a collection or nil; `(list* nil)` is nil.

### `flatten-into`

**defn-** · `private` · [lines 3425–3428](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3425-L3428)

```clojure
(defn- flatten-into [acc x])
```

Conjoins the leaves of sequential `x` onto vector `acc`, depth first.

### `flatten`

**defn** · `public` · [lines 3430–3436](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3430-L3436)

```clojure
(defn flatten [x])
```

Returns the non-sequential leaves of nested vectors and lists, in order.

Nil and non-sequential arguments give `()`. Eager.

### `interpose`

**defn** · `public` · [lines 3438–3446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3438-L3446)

```clojure
(defn interpose [sep coll])
```

Returns the items of `coll` separated by `sep`. Eager; `()` when empty.

### `partition-with`

**defn-** · `private` · [lines 3448–3462](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3448-L3462)

```clojure
(defn- partition-with [n step opts coll])
```

Collects chunks of `n` items every `step` items of `coll`.

When `opts` contains `:pad`, a final short chunk is completed from it (possibly
still short, and kept even for a nil pad); otherwise incomplete chunks are
dropped.

### `partition`

**defn** · `public` · [lines 3464–3470](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3464-L3470)

```clojure
(defn partition [n coll])
(defn partition [n step coll])
(defn partition [n step pad coll])
```

Returns lists of `n` items taken every `step` items (default `n`) of `coll`.

With `pad`, a final incomplete chunk is completed from it, as on the JVM. Eager.

### `extend-runs`

**defn-** · `private` · [lines 3472–3479](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3472-L3479)

```clojure
(defn- extend-runs [state x kx])
```

Returns `[runs run k]` after adding `x`, whose key is `kx`, to the current run, or
after closing the run and starting a new one when the key changes.

### `partition-by`

**defn** · `public` · [lines 3481–3488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3481-L3488)

```clojure
(defn partition-by [f coll])
```

Returns a seq of lists of consecutive items of `coll` for which `(f item)` returns
the same value; a change of value starts a new list. Calls `f` once per item.
Eager (the JVM's is lazy); empty or nil `coll` gives `()`.

### `juxt`

**defn** · `public` · [lines 3490–3493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3490-L3493)

```clojure
(defn juxt [& fs])
```

Returns a function that applies each of `fs` to its arguments, collecting a vector.

### `fnil`

**defn** · `public` · [lines 3495–3503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3495-L3503)

```clojure
(defn fnil [f x])
(defn fnil [f x y])
(defn fnil [f x y z])
```

Returns `f` with nil leading arguments replaced by the given defaults.

Supports one to three defaults; further arguments pass through.

### `partial`

**defn** · `public` · [lines 3505–3508](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3505-L3508)

```clojure
(defn partial [f])
(defn partial [f & args])
```

Returns `f` with `args` supplied before the arguments of each later call.

### `regex-literals`

**def** · `private` · [lines 3525–3526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3525-L3526)

```clojure
(def regex-literals …)
```

*undocumented.*

### `pattern?`

**defn-** · `private` · [lines 3528–3531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3528-L3531)

```clojure
(defn- pattern? [x])
```

Whether `x` is a native java.util.regex.Pattern.

### `compile-pattern`

**defn-** · `private` · [lines 3533–3543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3533-L3543)

```clojure
(defn- compile-pattern [source])
```

Returns a new Pattern for pattern string `source`. Throws
java.util.regex.PatternSyntaxException, whose Portuguese message names the
problem, its UTF-16 index and the pattern, when `source` is invalid, outside
the ADR-0022 dialect or above its limits (the JVM message differs).

### `__cljn-regex-literal`

**defn** · `public` · [lines 3545–3552](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3545-L3552)

```clojure
(defn __cljn-regex-literal [site source])
```

Internal: the Pattern of the regex literal at site `site` with text `source`,
compiled on first evaluation; the analyzer has already validated it.

### `regex-groups`

**defn-** · `private` · [lines 3554–3561](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3554-L3561)

```clojure
(defn- regex-groups [m])
```

The value of an engine match: the matched string without groups, else the
vector of the whole match and every group (nil when unset), as re-groups.

### `regex-operands`

**defn-** · `private` · [lines 3563–3570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3563-L3570)

```clojure
(defn- regex-operands [fname re s])
```

Throws `:unsupported-host-call` for `fname` unless `re` is a Pattern and `s` a
string (the JVM throws ClassCastException or NullPointerException).

### `regex-search`

**defn-** · `private` · [lines 3572–3577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3572-L3577)

```clojure
(defn- regex-search [re s from])
```

The engine match of Pattern `re` in string `s` at or after cursor `from`, or
nil, also when `from` is nil (the search is exhausted).

### `regex-resume`

**defn-** · `private` · [lines 3579–3586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3579-L3586)

```clojure
(defn- regex-resume [s m])
```

The cursor after match `m` of `s` where the next search starts: its end, or
one code point further for an empty match (nil at the end of `s`), as
Matcher.find advances.

### `re-pattern`

**defn** · `public` · [lines 3588–3598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3588-L3598)

```clojure
(defn re-pattern [s])
```

Returns `s` when it is a Pattern, else a new Pattern compiled from string `s`
at run time. Throws java.util.regex.PatternSyntaxException (an
IllegalArgumentException) for a pattern that is invalid, outside the ADR-0022
dialect, or above its limits; the JVM accepts the constructs outside the
dialect, such as lookarounds and backreferences.

### `re-matches`

**defn** · `public` · [lines 3600–3607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3600-L3607)

```clojure
(defn re-matches [re s])
```

Returns the match of Pattern `re` against the whole string `s`: nil, the
matched string when `re` has no groups, else a vector of the match and each
group (nil for a group that did not participate). Eager. Patterns follow the
ADR-0022 subset of java.util.regex; there is no Matcher arity.

### `re-find`

**defn** · `public` · [lines 3609–3614](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3609-L3614)

```clojure
(defn re-find [re s])
```

Returns the leftmost-first match of Pattern `re` in string `s`, shaped as
`re-matches` returns it, or nil. Eager. The Matcher arity is not supported.

### `regex-matches-from`

**defn-** · `private` · [lines 3616–3624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3616-L3624)

```clojure
(defn- regex-matches-from [re s])
```

The engine matches of `re` in `s` from cursor `from`, in order, with
Matcher.find's advance past empty matches.

### `re-seq`

**defn** · `public` · [lines 3626–3632](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3626-L3632)

```clojure
(defn re-seq [re s])
```

Returns the successive matches of Pattern `re` in string `s`, each shaped as
`re-find` returns it, or nil when there is none. An empty match advances the
search by one code point. Eager natively: the JVM returns a lazy sequence.

### `drop-trailing-empty`

**defn-** · `private` · [lines 3634–3639](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3634-L3639)

```clojure
(defn- drop-trailing-empty [parts])
```

Vector `parts` without its trailing empty strings.

### `split-taken`

**defn-** · `private` · [lines 3641–3646](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3641-L3646)

```clojure
(defn- split-taken [s index parts limit])
```

The parts of a split of `s` whose matches were taken up to cursor `index`,
with the rest of `s` appended, trailing empty strings removed for limit 0.

### `__cljn-regex-split`

**defn** · `public` · [lines 3648–3667](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3648-L3667)

```clojure
(defn __cljn-regex-split [s re limit])
```

Internal: `clojure.string/split` of string `s` around Pattern `re` with
`limit`, following java.util.regex.Pattern.split: at most `limit` parts when
positive, all parts when negative, and without trailing empty strings when 0;
a zero-width match at the start makes no leading empty part, and no match
gives `[s]`. Returns a vector.

### `replacement-error`

**defn-** · `private` · [lines 3669–3673](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3669-L3673)

```clojure
(defn- replacement-error [message])
```

Throws IllegalArgumentException with `message`, as Matcher replacement
parsing does on the JVM.

### `replacement-digit`

**defn-** · `private` · [lines 3675–3681](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3675-L3681)

```clojure
(defn- replacement-digit [c])
```

The value of decimal digit char `c`, or nil for another char or nil.

### `replacement-group`

**defn-** · `private` · [lines 3683–3705](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3683-L3705)

```clojure
(defn- replacement-group [units i m])
```

Reads the group number of a `$` reference starting at index `i` of the
replacement's UTF-16 units `units`, for engine match `m`: the longest digit
run naming an existing group, as on the JVM. Returns `[group next-index]`.
Throws IllegalArgumentException for a missing or non-digit index and for
`${…}` (there are no named groups natively), and IndexOutOfBoundsException
for a group the pattern lacks, as on the JVM.

### `append-escaped`

**defn-** · `private` · [lines 3707–3721](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3707-L3721)

```clojure
(defn- append-escaped [sb replacement units i])
```

Appends the code point after the backslash at index `i` of `replacement`
(UTF-16 units `units`) to `sb`; returns the index after it. Throws
IllegalArgumentException when the backslash ends the replacement.

### `append-group`

**defn-** · `private` · [lines 3723–3732](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3723-L3732)

```clojure
(defn- append-group [sb units i m])
```

Appends the group named by the `$` reference at index `i` of `units` for
engine match `m` to `sb` (nothing for an unset group); returns the index
after the reference.

### `expand-replacement`

**defn-** · `private` · [lines 3734–3752](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3734-L3752)

```clojure
(defn- expand-replacement [sb replacement m])
```

Appends replacement string `replacement` for engine match `m` to string
builder `sb` with Java's rules: `$n` is group n and a backslash takes the
next character literally. Literal runs are copied whole, so surrogate pairs
stay intact. Returns `sb`.

### `replace-match`

**defn-** · `private` · [lines 3754–3764](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3754-L3764)

```clojure
(defn- replace-match [sb replacement m])
```

Appends the replacement of engine match `m` to `sb`: `replacement` expanded
as a Java replacement string, or the string a function returns for the
match's groups, taken literally.

### `__cljn-regex-replace`

**defn** · `public` · [lines 3766–3785](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3766-L3785)

```clojure
(defn __cljn-regex-replace [s re replacement first?])
```

Internal: `clojure.string/replace` (`first?` false) or `replace-first`
(`first?` true) of Pattern `re` in string `s` by `replacement`, a Java
replacement string or a function of the match's groups returning a string.
Returns `s` itself when nothing matches. Eager.

### `__cljn-host-pattern-0`

**defn** · `public` · [lines 3787–3793](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3787-L3793)

```clojure
(defn __cljn-host-pattern-0 [p])
```

`(.pattern p)`: the source string of Pattern `p`. Other receivers throw
`:unsupported-host-call`.

### `__cljn-host-Pattern-compile-1`

**defn** · `public` · [lines 3795–3800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3795-L3800)

```clojure
(defn __cljn-host-Pattern-compile-1 [s])
```

`(Pattern/compile s)`: `re-pattern` of string `s` (flags are not supported).

### `__cljn-host-Pattern-quote-1`

**defn** · `public` · [lines 3802–3808](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3802-L3808)

```clojure
(defn __cljn-host-Pattern-quote-1 [s])
```

`(Pattern/quote s)`: a pattern string matching `s` literally, `\Q…\E`
quoted with each `\E` inside `s` escaped as on the JVM.

### `file-object?`

**defn-** · `private` · [lines 3816–3819](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3816-L3819)

```clojure
(defn- file-object? [x])
```

Whether `x` is a java.io.File host object.

### `file-path`

**defn-** · `private` · [lines 3821–3825](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3821-L3825)

```clojure
(defn- file-path [member f])
```

The path of File `f`, or `:unsupported-host-call` for `member` on another
receiver.

### `file-normalize`

**defn-** · `private` · [lines 3827–3835](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3827-L3835)

```clojure
(defn- file-normalize [path])
```

`path` as java.io.File stores it on Unix: repeated slashes collapse into one
and a trailing slash is dropped, except for the root itself.

### `new-file`

**defn-** · `private` · [lines 3837–3840](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3837-L3840)

```clojure
(defn- new-file [path])
```

A File over `path`, normalized.

### `__cljn-host-new-File-1`

**defn** · `public` · [lines 3842–3847](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3842-L3847)

```clojure
(defn __cljn-host-new-File-1 [path])
```

`(File. path)`: a File over string `path`, normalized; no I/O. A non-string
`path` throws `:unsupported-host-call`, where the JVM throws
NullPointerException for nil.

### `__cljn-host-new-File-2`

**defn** · `public` · [lines 3849–3860](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3849-L3860)

```clojure
(defn __cljn-host-new-File-2 [parent child])
```

`(File. parent child)`: a File over `child` below `parent`, a File, a string
or nil (then `child` alone). An empty parent string resolves `child` against
the root, as on the JVM. No I/O.

### `file-split`

**defn-** · `private` · [lines 3862–3871](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3862-L3871)

```clojure
(defn- file-split [path])
```

`[parent name]` of normalized path `path`: parent is nil without a slash, and
`/` for a child of the root, as java.io.File reports them.

### `__cljn-host-getPath-0`

**defn** · `public` · [lines 3873–3876](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3873-L3876)

```clojure
(defn __cljn-host-getPath-0 [f])
```

`(.getPath f)`: the normalized path of File `f`.

### `file-last-name`

**defn-** · `private` · [lines 3878–3881](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3878-L3881)

```clojure
(defn- file-last-name [f])
```

The last name of File `f`'s path, `getName` on the JVM.

### `__cljn-host-getParent-0`

**defn** · `public` · [lines 3883–3887](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3883-L3887)

```clojure
(defn __cljn-host-getParent-0 [f])
```

`(.getParent f)`: the path of File `f` without its last name, or nil when it
has no parent.

### `__cljn-host-getAbsolutePath-0`

**defn** · `public` · [lines 3889–3894](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3889-L3894)

```clojure
(defn __cljn-host-getAbsolutePath-0 [f])
```

`(.getAbsolutePath f)`: the path of File `f`, resolved against the process
working directory when relative; `..` and `.` are kept, as on the JVM.

### `__cljn-host-getCanonicalPath-0`

**defn** · `public` · [lines 3896–3902](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3896-L3902)

```clojure
(defn __cljn-host-getCanonicalPath-0 [f])
```

`(.getCanonicalPath f)`: the absolute path of File `f` with symbolic links
resolved when it exists. A missing path is normalized lexically (`.` and `..`
removed); the JVM still resolves the links of its existing prefix.

### `__cljn-host-exists-0`

**defn** · `public` · [lines 3904–3907](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3904-L3907)

```clojure
(defn __cljn-host-exists-0 [f])
```

`(.exists f)`: whether the path of File `f` names an existing file.

### `__cljn-host-isDirectory-0`

**defn** · `public` · [lines 3909–3912](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3909-L3912)

```clojure
(defn __cljn-host-isDirectory-0 [f])
```

`(.isDirectory f)`: whether File `f` names an existing directory.

### `__cljn-host-isFile-0`

**defn** · `public` · [lines 3914–3917](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3914-L3917)

```clojure
(defn __cljn-host-isFile-0 [f])
```

`(.isFile f)`: whether File `f` names an existing regular file.

### `file-length`

**defn-** · `private` · [lines 3919–3924](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3919-L3924)

```clojure
(defn- file-length [f])
```

The size in bytes of File `f`, or 0 when it does not exist, as `length` on
the JVM.

### `__cljn-host-lastModified-0`

**defn** · `public` · [lines 3926–3932](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3926-L3932)

```clojure
(defn __cljn-host-lastModified-0 [f])
```

`(.lastModified f)`: the modification time of File `f` in milliseconds since
the epoch, or 0 when it does not exist. The native value has second
precision (a multiple of 1000); the JVM keeps the file system's precision.

### `__cljn-host-delete-0`

**defn** · `public` · [lines 3934–3940](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3934-L3940)

```clojure
(defn __cljn-host-delete-0 [f])
```

`(.delete f)`: deletes the file or empty directory of File `f` and returns
whether it did; a missing path or a failure returns false, as on the JVM.

### `__cljn-host-listFiles-0`

**defn** · `public` · [lines 3942–3949](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3942-L3949)

```clojure
(defn __cljn-host-listFiles-0 [f])
```

`(.listFiles f)`: a vector of Files for the entries of directory `f`, sorted
by name, or nil when `f` is not a directory. The JVM returns an array in file
system order.

### `__cljn-host-File-separator`

**defn** · `public` · [lines 3951–3954](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3951-L3954)

```clojure
(defn __cljn-host-File-separator [])
```

`File/separator`: the name separator, `/` on the supported Unix targets.

### `__cljn-host-File-separatorChar`

**defn** · `public` · [lines 3956–3959](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/core_compiled.clj#L3956-L3959)

```clojure
(defn __cljn-host-File-separatorChar [])
```

`File/separatorChar`: the name separator character, `\/`.
