# Core API (`com.terracottatech.tcson`)

## Overview

The root package is the **public API** of SON. It defines the value model (`SonType`, `SonValue`, `SonMap`, `SonList`), the three forms a document can take (readable, mutable, text), the single static entry point [`Son`](Son.java:27), and the small value types SON adds on top of Java (`SonBytes`, `UTCMillisDate`). The implementations of the interfaces live in the sub-packages ([`mutable`](mutable/README.md), [`reading`](reading/README.md)), and the byte-level format lives in [`pile`](pile/README.md) and [`writing`](writing/README.md).

The project-level picture is in the [root README](../../../../../../README.md).

## Key Components

### Entry point

- [`Son`](Son.java:27): A static-only interface that creates everything.

| Method | Returns |
|---|---|
| [`parser()`](Son.java:99) | A [`SonParser`](SonParser.java:18) for SON or JSON text |
| [`readableMap(...)` / `readableList(...)`](Son.java:103) | A lazy view over a `ByteBuffer`, with or without a `NameSource` |
| [`writeableMap()` / `writeableList()`](Son.java:119) | An empty mutable map or list |
| [`streamingMapWriter(...)` / `streamingListWriter(...)`](Son.java:127) | A streaming binary writer, optionally with a `NameSource` and a `ManagedBuffer` |
| [`dotParser()`](Son.java:159) | A [`SonDotParser`](query/SonDotParser.java:17) |
| [`of(...)`](Son.java:163) | A single typed `SonValue` for a Java value, including `ofNull()` |
| [`SONPrinters`](Son.java:31) | The printer enum: `SON`, `SON_VERBOSE`, `JSON_STRICT`, `JSON_LOSSY`, `JSON_EXTENDED`, each with `compact()` and `pretty()` |

### Value model

- [`SonType`](SonType.java:18): The 15 value types: `BYTE`, `SHORT`, `INT`, `CHAR`, `LONG`, `FLOAT`, `DOUBLE`, `STRING`, `BOOL`, `MAP`, `LIST`, `BYTES`, `DATE`, `NULL`, `UUID`. Each constant carries its expected Java class ([`checkType`](SonType.java:199)), whether it is strictly JSON ([`isStrictlyJSON`](SonType.java:214)), and the code that writes it into a streaming writer ([`mutableMapToBuffered`](SonType.java:220) / [`mutableListToBuffered`](SonType.java:218)). [`dupValue`](SonType.java:222) supports deep copies.
- [`SonValue`](SonValue.java:13): A `(SonType, Object)` pair with typed accessors (`intValue()`, `stringValue()`, `mapValue()`, ...). [`SonMapValue`](SonMapValue.java:14) adds the key.
- [`SonMap<V>`](SonMap.java:18) and [`SonList<E>`](SonList.java:13): Read access (`get`, `size`, iteration) plus the shared defaults `deepCopy`, `deepEquals`, `deepHashCode`, `keys()` and `opt()`. They are deliberately not `java.util.Map` / `List`.
- [`OptSonMap`](OptSonMap.java:17) / [`OptSonList`](OptSonList.java:16): Null-safe navigation that returns `Optional` instead of throwing, returned by `opt()`.

### The three forms

- [`ReadableSonMap`](ReadableSonMap.java:15) / [`ReadableSonList`](ReadableSonList.java:14): Interfaces for the lazy binary views. They add `toBuffer()`, `getNameSource()`, and for maps `footprint()` and `reset(...)`. Implemented in [`reading`](reading/README.md).
- [`MutableSonMap`](MutableSonMap.java:21) / [`MutableSonList`](MutableSonList.java:20): Interfaces for editable documents. They are `Externalizable`, expose `put` / `add` / `set` overloads for each type, `builder()`, and `toBuffer(...)`. Implemented in [`mutable`](mutable/README.md).
- [`SonParser`](SonParser.java:18): The text form, as a facade over the generated parser. See the [`parser` README](parser/README.md).

### Support types

- [`SonBytes`](SonBytes.java:16): A byte array plus a `byte` signifier. It holds a read-only view of its buffer (`asArray()` copies, `dup()` makes an independent copy). Signifiers `-1` and `-2` are reserved for dates and UUIDs ([`SonWriter`](writing/SonWriter.java:7)).
- [`UTCMillisDate`](UTCMillisDate.java:25): A date that is always UTC and always truncated to milliseconds, so it fits in one `long` ([`utcMillis()`](UTCMillisDate.java:72)). It can be built from a `ZonedDateTime` ([line 29](UTCMillisDate.java:29)) or from epoch millis ([line 39](UTCMillisDate.java:39)).
- [`NameSource`](NameSource.java:11): An optional two-way map between key names and numeric ids, used to shrink the name table in the binary form ([`idOf`](NameSource.java:66), [`nameOf`](NameSource.java:68)). [`NameSource.Naive`](NameSource.java:12) is a bounded, thread-safe implementation: it hands out ids `1, 2, 3, ...` in order of first request, and once `max` distinct names are known it returns `null` for any further new name, so those names stay as strings in the buffer.
- [`package-info.java`](package-info.java): Package Javadoc describing the model.

## How It Works

### Moving between forms

```
                   Son.parser().use(text).map()/list()
        text ───────────────────────────────────────────────►  MutableSonMap / MutableSonList
         ▲                                                              │   ▲
         │  Son.SONPrinters.X.pretty()/compact()                        │   │ asMutable()
         │          .printMap / printList                    toBuffer(ns)    │
         │                                                              ▼   │
         └────────────────────── any SonMap / SonList ◄────────  ReadableSonMap / ReadableSonList
                                                                 Son.readableMap(ns, buffer)
```

- `toBuffer()` with no argument writes with no `NameSource`. `toBuffer(NameSource)` writes names as ids where the source knows them.
- `asMutable()` on a readable value copies it into a fully independent in-memory form.
- `Son.streamingMapWriter()` writes the binary form directly, without a mutable tree.

### Type checking

A `SonValue` is constructed through [`SonType.checkType`](SonType.java:199): a null for a non-`NULL` type throws `NullPointerException`, a non-null for `NULL` or an object of the wrong Java class throws `IllegalArgumentException`. The check can be switched off with the package-private flag `SonType.TYPE_CHECKING` ([line 186](SonType.java:186)), which nothing in the library clears.

### Typed accessors do not convert

The typed getters on [`SonValue`](SonValue.java:36) check that the stored `SonType` is acceptable, but then cast the boxed object directly. **A numeric accessor therefore works only when the stored Java type is exactly the accessor's type**, although `checkType` lists wider sets of types:

| Call | On a value of type | Result |
|---|---|---|
| `intValue()` | `INT` | works |
| `intValue()` | `BYTE` or `SHORT` | `ClassCastException` |
| `longValue()` | `LONG` | works |
| `longValue()` | `INT`, `SHORT`, `BYTE` | `ClassCastException` |
| `shortValue()` | `BYTE` | `ClassCastException` |
| `doubleValue()` | `DOUBLE` | works |
| `doubleValue()` | `FLOAT` | `ClassCastException` |
| `numberValue()` | any numeric type | works (returns the boxed `Number`) |
| any accessor | a different, non-listed type | `ClassCastException` |

`uuidValue()` has no type check at all, so it fails with a bare cast error on a non-UUID. The `Opt*` views are stricter: [`OptSonMap.intValue(key)`](OptSonMap.java:61) returns `Optional.empty()` unless the stored type is exactly `INT`, and `numberValue` has no `FLOAT` case, so it returns empty for a float.

The widening that the design note describes exists one level down, in the pile reader (`int32` / `int64` accept narrower integer pile types), not in `SonValue`.

### Equality and ordering

- `SonValue.equals` requires the same `SonType` and equal values (maps and lists compare deeply), so `Son.of(3)` does **not** equal `Son.of(3L)`. A map or list value equals another one regardless of implementation, readable or mutable.
- `SonValue.compareTo` orders by `SonType` first (enum order), then by the value's own `compareTo`. It only works for types whose values are `Comparable`: comparing two maps or two lists, or two nulls, throws.

### Parsing and printing symmetry

Text printed in `SON` or `SON_VERBOSE` mode can be parsed back to an equal document by `SonParser`. The JSON modes are for output only and lose type information. See the [`printers`](printers/README.md) and [`parser`](parser/README.md) READMEs.

## Gotchas

- The typed accessors do not widen (see above).
- `SonParser` has two package-private constructors, so it can be created only through `new SonParser()` or `Son.parser()`, and it must be pointed at input with `use(...)`.

## Tests

`mvn -Dtest=NameSourceTest,SonDateTest,MutableSonTest test` runs the tests that target this package directly. The tests are in [`src/test/java/com/terracottatech/tcson`](../../../../../../src/test/java/com/terracottatech/tcson).

- [`NameSourceTest`](../../../../../../src/test/java/com/terracottatech/tcson/NameSourceTest.java): `NameSource.Naive(3)` with more than three distinct names. The names past the limit stay strings, and every value still reads back through `ReadableSonMapImpl`.
- [`SonDateTest`](../../../../../../src/test/java/com/terracottatech/tcson/SonDateTest.java): `UTCMillisDate` has no sub-millisecond part and its offset is `ZoneOffset.UTC`.
- [`MutableSonTest`](../../../../../../src/test/java/com/terracottatech/tcson/MutableSonTest.java): every typed accessor (`boolValue`, `shortValue`, `intValue`, `longValue`, `floatValue`, `doubleValue`, `charValue`, `stringValue`, `bytesValue`, `dateValue`, `uuidValue`, `isNullValue`) on values of the exact stored type.
- Only indirectly covered: `Son.of(String)` and `SonValue.equals` are used by [`SonDotTraversalTest`](../../../../../../src/test/java/com/terracottatech/tcson/query/SonDotTraversalTest.java) (`hasItems(Son.of("Electric"), Son.of("Grass"))`).
- Not covered by any test: the non-widening accessors described above, `SonValue.compareTo`, `Opt*` navigation and `SonType.checkType` failures.

## Interactions & Dependencies

- **Dependencies**: None outside the JDK. Internally this package is coupled to its own implementations: `Son` instantiates [`MutableSonMapImpl`](mutable/MutableSonMapImpl.java:28), [`MutableSonListImpl`](mutable/MutableSonListImpl.java:29), [`ReadableSonMapImpl`](reading/ReadableSonMapImpl.java:27), [`ReadableSonListImpl`](reading/ReadableSonListImpl.java:21), the streaming writers, the printers and [`SonDotParser`](query/SonDotParser.java:17), and `SonType` calls the streaming writers directly.
- **Consumed By**: Every other package in this module, and in `terracotta-enterprise` the Gradle modules `store/api`, `store/clustered/common` and `store/sovereign/impl`. See the [root README](../../../../../../README.md) for the per-class list. The parts of this package they call:

  | Consumer | API used |
  |---|---|
  | `store/api` `StoreMapImpl` / `StoreListImpl` | `Son.writeableMap()` / `writeableList()`, `deepCopy`, `deepEquals`, `deepHashCode`, `SonMap.get`, `Son.SONPrinters.SON_VERBOSE.printer(boolean)` |
  | `store/api` `StoreMap` / `StoreList` / `ComplexDataParser` | `Son.parser().use(...)` then `map()`, `list()` or `tc()` |
  | `store/api` `SonBridge` | `SonType` (nine of its values), `SonBytes(byte, byte[])`, `SonValue.mapValue()` / `listValue()` / `bytesValue()` / `getValue()`, `asMutable()` |
  | `store/clustered/common`, `store/sovereign/impl` | `Son.readableMap(ByteBuffer)` / `Son.readableList(ByteBuffer)`, and `asMutable().toBuffer()` to write |

  `SonBridge` maps only 9 of the 15 `SonType` values (it has no `BYTE`, `SHORT`, `FLOAT`, `DATE`, `NULL` or `UUID`), and `ComplexDataParser` prunes values of any other type after parsing. Adding, removing or reordering `SonType` constants still has an effect there, because `sonToType` is an `EnumMap` keyed by `SonType`.
- **Impact of changes**:
  - `SonType`: the enum order is the `compareTo` order, and the date/UUID mapping depends on the signifiers `-1` / `-2`.
  - Signatures of `Son`, `SonMap`, `SonList`, `MutableSon*` and `ReadableSon*` are compiled against directly by the consumers.
  - Anything that changes how a value is written or read must be checked against [`writing`](writing/README.md) and [`reading`](reading/README.md) together.
