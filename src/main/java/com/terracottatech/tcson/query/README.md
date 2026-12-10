# Query (`com.terracottatech.tcson.query`)

## Overview

The `query` package lets callers pull values out of a SON document with a **dot-notation path**, such as `a.b.[0]` or `orders.[].id`. A path is parsed once into a [`SonDotTraversal`](SonDotTraversal.java:20), which can then be run against any `SonMap` or `SonList`, whether it is mutable or a readable view over a binary buffer.

## Key Components

- [`SonDotParser`](SonDotParser.java:17): Parses a path string into a `SonDotTraversal`. It owns one generated `SonQueryParser` and guards re-initialisation with `synchronized`, so one instance can be shared between threads. [`Son.dotParser()`](../Son.java:159) creates one.
- [`SonDotTraversal`](SonDotTraversal.java:20): A parsed path (a `List<FieldReference>`) plus the evaluator. [`matches(...)`](SonDotTraversal.java:56) takes a `SonMap`, `SonList` or `SonValue` and a `terminalsOnly` flag. It also has a public constructor from a string ([line 23](SonDotTraversal.java:23)) and implements `equals`, `hashCode` and `toString`.
- The step model and the grammar live in the [`parser` package](../parser/README.md): [`FieldReference`](../parser/FieldReference.java:17) (the steps) and [`SonQueryParser.jj`](../../../../../javacc/SonQueryParser.jj).

## How It Works

### Path syntax

```
path   := ['.'] ( step ('.' step)* )? EOF
step   := name | "quoted name" | '[]' | '[' name ']' | '[' "quoted name" ']' | '[' slice (',' slice)* ']'
slice  := int | int ':' int
```

| Path | Meaning |
|---|---|
| `""`, `"."` | The start value itself |
| `a`, `.a` | The map entry `a`. The leading dot is optional |
| `a.b` | Entry `b` inside the map `a` |
| `"x y"` or `["x y"]` | A key that is not a simple identifier. A simple name is a letter followed by letters, digits or `_` |
| `[]` | Wildcard: every value of the current map, or every element of the current list |
| `[2]`, `[-1]` | One list element. A negative index counts from the end |
| `[0,2]` | Several elements |
| `[0:2]` | An inclusive range of indexes (`0`, `1` and `2`) |

Array steps must follow a dot (`a.b.[0]`). `a.b[0]` and `a..b` are `ParseException`s.

### Evaluation

[`matches`](SonDotTraversal.java:56) keeps a *current set* of values, starting with the start value, and applies each step to every value in the set to build the next set:

```
start ──step 1──► set ──step 2──► set ──► ... ──► result
```

- A **name** step applies to maps only. If the key exists, its value joins the next set.
- An **array** step applies to lists only. Each slice adds the elements it selects. Indexes outside the list are dropped, so `[9]` on a three-element list yields nothing, and a range is clamped to the list (`[-9:1]` on a three-element list yields elements `0` and `1`). Positions are de-duplicated and sorted within one slice ([`extractPositions`](../parser/FieldReference.java:60)).
- A **wildcard** step applies to maps (every entry) and lists (every element).
- A step applied to a value of the wrong kind, or to a missing key, simply contributes nothing. There is no error for a path that does not match; the result is an empty list.

At the end, `terminalsOnly = true` removes `MAP` and `LIST` values from the result, leaving only scalars. With `false`, matched maps and lists are returned as well. For example, `l.[].k` returns the `k` of each element of `l`, and `a` with `terminalsOnly = true` returns nothing when `a` is a map.

Results are `SonValue`s from the underlying document. On a readable map they are decoded lazily as the traversal visits them.

### Notes

- A traversal can be reused and is stateless between calls. The parser, not the traversal, is the synchronized part.
- `SonDotTraversal.toString()` renders the path with a leading dot per step and does not re-quote names, so `a."x y"` prints as `.a.x y`. Do not parse that output back.
- The design note in [`overview.adoc`](../../../../../../../overview.adoc) says dot notation walks the structural members of a map or list and cannot "match a literal string or integer". In the code, a path that ends on a scalar (for example `a.b.[0]`) does return that scalar value.

## Tests

`mvn -Dtest=SonDotTraversalTest,SonQueryNotationTest test`.

- [`SonDotTraversalTest`](../../../../../../../src/test/java/com/terracottatech/tcson/query/SonDotTraversalTest.java) (10 tests): builds maps and lists with the builders and evaluates `[0]`, `[]`, `[0,3]`, `[2,1]`, `[1:1]`, `[1:9,1]`, `[-1]`, `[2:-1]`, `.`, `.[]`, `test12`, `im.two`, `im.three.hey`, `il.[2].hey`, `il.[1,2].hey`, `il.[]` (with `terminalsOnly` both `false` and `true`), `[].mappy.[0,1]` and `[0:9].two`. `testPokedex2` runs `pokemon.[7].weaknesses.[]` over the parsed `pokedex.json` and expects `Electric` and `Grass`.
- [`SonQueryNotationTest`](../../../../../../../src/test/java/com/terracottatech/tcson/parser/query/SonQueryNotationTest.java): the grammar side, described in the [`parser` README](../parser/README.md).
- Every traversal test runs on mutable maps and lists. None runs on a readable (binary) map, so lazy evaluation over a buffer is not covered by a test.
- Not covered by any test: a missing key or wrong-kind step returning an empty list, `SonDotTraversal.toString`, `equals` and `hashCode`, and sharing one `SonDotParser` between threads.

## Interactions & Dependencies

- **Dependencies**: [`parser`](../parser/README.md) (`FieldReference` and the generated `SonQueryParser`, `ParseException`), and the core API (`SonMap`, `SonList`, `SonValue`, `SonType`).
- **Consumed By**: [`Son.dotParser()`](../Son.java:159), and `terracotta-enterprise` `store/api`: `StoreMapImpl.find(dotSpec)` and `StoreListImpl.find(dotSpec)` call `new SonDotTraversal(dotSpec).matches(liveMap() / liveList(), false)` (the public string constructor, which creates a new `SonDotParser` on every call, not a shared one from `Son.dotParser()`), convert each result through `SonBridge.typedValueOf`, and wrap a `parser.query.ParseException` in `ComplexData.DotSpecParseException`. The `liveMap()` may be a readable (binary) map, so in production this package runs over buffers even though its tests do not. Tests: `SonDotTraversalTest` and `SonQueryNotationTest`.
- **Impact of changes**: The path syntax is user-visible in the store API. Changing how a step is parsed or evaluated (for example the inclusive range or the negative-index rule) changes the result of existing queries.
