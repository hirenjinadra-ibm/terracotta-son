# Mutable (`com.terracottatech.tcson.mutable`)

## Overview

The `mutable` package holds the editable, in-memory form of SON. A `MutableSonMap` is a `LinkedHashMap` of typed entries and a `MutableSonList` is an `ArrayList` of typed values. This is the form the text parser produces, the form you build documents in, and the form `asMutable()` converts a binary (readable) document into. A mutable map or list can be written back to the binary form with `toBuffer(...)`.

The public interfaces ([`MutableSonMap`](../MutableSonMap.java:21), [`MutableSonList`](../MutableSonList.java:20)) live in the root package. This package holds their implementations and helpers.

## Key Components

- [`MutableSonMapImpl`](MutableSonMapImpl.java:28): Backed by a `LinkedHashMap<String, MutableSonValue.MapValue>`, so iteration follows insertion order. Overloaded `put(name, value)` for every type, `putNull`, `remove`, `clear`, `toBuffer(...)` and `appendTo(...)`.
- [`MutableSonListImpl`](MutableSonListImpl.java:29): Backed by an `ArrayList<MutableSonValue>`. `add(idx, value)` inserts and `set(idx, value)` replaces (or appends when `idx == size()`), with the same overload set per type, plus `sort(...)`.
- [`MutableSonValue`](MutableSonValue.java:13): A typed value (`SonType` plus the Java object). Its nested [`MapValue`](MutableSonValue.java:15) adds the key. [`NULL_VALUE`](MutableSonValue.java:32) is a shared null instance.
- [`MutableSonMapBuilder`](MutableSonMapBuilder.java:14) and [`MutableSonListBuilder`](MutableSonListBuilder.java:14): Fluent wrappers returned by `builder()` on the interfaces. `get()` returns the underlying map or list.

## How It Works

### Typed values

Every entry carries its `SonType`, so a `put(name, 3)` is stored as `INT` and `put(name, 3L)` as `LONG`. The `SonValue` constructor calls [`SonType.checkType`](../SonType.java:199), which throws `IllegalArgumentException` if the Java object is not an instance of the class registered for that type, and `NullPointerException` for a null non-`NULL` value. The generic `put(name, SonType, Object)` and `add(idx, SonType, Object)` methods are how the text parser inserts values it has already typed.

Putting a key that already exists replaces the entry. Putting a `null` for the `String`, map or list overloads throws `NullPointerException`; use `putNull(name)` / `addNull(idx)` for an explicit null.

### Thread safety

Nearly every method of both implementations is `synchronized`, and iterators work on a **copy** of the contents ([`iterator()`](MutableSonMapImpl.java:66)), so iterating while another thread modifies the map does not throw `ConcurrentModificationException`. Two exceptions are the `put(name, SonBytes)` and `put(name, byte, ByteBuffer)` methods of `MutableSonMapImpl`, which are not `synchronized` ([line 132](MutableSonMapImpl.java:132) and [line 137](MutableSonMapImpl.java:137)).

### Converting to the binary form

```
toBuffer(NameSource)
   │  Son.streamingMapWriter(ns)           (see the writing package)
   │  appendTo(writer):  for each entry -> entry.getType().mutableMapToBuffered(writer, key, value)
   │  writer.endMap()
   ▼  buffer.flip()  -> ByteBuffer ready to read or send
```

`toBuffer()` (no argument) is the same with no `NameSource`. `toBuffer(NameSource, ManagedBuffer)` writes into a caller-supplied buffer instead. Nested maps and lists are written recursively through `SonType`.

### Java serialization

Both implementations are `Externalizable`. `writeExternal` writes an `int` length followed by the SON binary form ([`writeExternal`](MutableSonMapImpl.java:225)), and `readExternal` reads those bytes and replaces the contents with `Son.readableMap(...).asMutable()` ([`readExternal`](MutableSonMapImpl.java:178)). A map written with `ObjectOutputStream` and read back compares `deepEquals` to the original. External serialization always uses no `NameSource`.

### Equality and copying

`equals` and `hashCode` are the deep versions defined on `SonMap` / `SonList`, so a mutable map equals a readable map with the same content. `deepCopy()` (inherited from `SonMap` / `SonList`) copies recursively, and `SonType.dupValue` duplicates byte arrays.

## Gotchas

These are existing behaviors confirmed by running the code. They are documented here, not changed.

- [`MutableSonListImpl.set(int, UUID)`](MutableSonListImpl.java:225) wraps the value as `SonType.DATE`, so it always throws `IllegalArgumentException` ("Expected: class ...UTCMillisDate got class java.util.UUID"). The default `MutableSonList.add(UUID)` (no index) calls `set(size(), v)`, so it fails the same way. `add(int, UUID)` ([line 63](MutableSonListImpl.java:63)) and `MutableSonListBuilder.add(UUID)` work. `MutableSonListBuilder.set(int, UUID)` goes through the failing method. All `MutableSonMap.put(..., UUID)` variants work.
- [`MutableSonMapImpl.put(String, MutableSonList)`](MutableSonMapImpl.java:158) null-checks the `map` field instead of the `ml` argument, and `putNull` ([line 171](MutableSonMapImpl.java:171)) does the same. A null list still fails with `NullPointerException`, but later and from `MapValue` construction.
- `MutableSonMapBuilder` has no `put(name, signifier, byte[])` overload. Use `put(name, new SonBytes(signifier, bytes))`.
- `set(idx, ...)` on a list throws `IndexOutOfBoundsException` when `idx` is greater than `size()`. `add(idx, ...)` does too.

## Tests

`mvn -Dtest=MutableSonTest,SonRoundTripTest test`.

- [`MutableSonTest`](../../../../../../../src/test/java/com/terracottatech/tcson/MutableSonTest.java) (3 tests): builds a map and a list with `MutableSonMapBuilder` and `MutableSonListBuilder` (every scalar type, nested map in list, `SonBytes` with signifier `10` and zero length, `putNull` / `addNull`, `UUID`, `UTCMillisDate`) and reads each value back with its typed accessor.
- [`SonRoundTripTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonRoundTripTest.java): `asMutable()` on a readable value, `toBuffer()` and `deepEquals` against the readable forms.
- [`SonParserTest`](../../../../../../../src/test/java/com/terracottatech/tcson/parser/SonParserTest.java) and [`SonPrintParseTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonPrintParseTest.java): the parser fills mutable maps and lists, and `deepEquals` is asserted after a print and re-parse.
- Not covered by any test: `Externalizable` serialization, thread safety, `sort`, `deepCopy` of a mutable value, and every behavior under Gotchas.

## Interactions & Dependencies

- **Dependencies**: The core API in the [root package](../README.md) (`SonType`, `SonValue`, `SonMapValue`, `NameSource`, `SonBytes`, `UTCMillisDate`, `Son`), [`writing`](../writing/README.md) for `appendTo` / `toBuffer`, [`printers`](../printers/README.md) for `toString`, and [`reading`](../reading/README.md) for `readExternal`.
- **Consumed By**: [`Son.writeableMap` / `Son.writeableList`](../Son.java:119), the text parser ([`SonParserImpl.jj`](../../../../../javacc/SonParserImpl.jj) builds `MutableSonMapImpl` / `MutableSonListImpl` directly), `reading` (`asMutable`), and `terracotta-enterprise`:
  - `store/api`: `StoreMapImpl` and `StoreListImpl` hold a `MutableSonMap` / `MutableSonList` (a `deepCopy()` of the input) in the field `mmap` / `mlist`. Every `put`, `remove`, `clear`, `add` and `set` goes to it through `MutableSonValue.MapValue` or `add(SonType, Object)`. `SonBridge.writeToMutableMap` and `writeToMutableList` fill it, and `SonBridge.asMutableSonValue` converts a store value to a `MutableSonValue`.
  - `store/clustered/common` and `store/sovereign/impl`: call `liveMap().asMutable().toBuffer()` (no `NameSource`) to serialize. When the store map is backed by a readable map, `asMutable()` first decodes it into a full mutable copy ([`ReadableSonMapImpl.asMutable`](../reading/ReadableSonMapImpl.java:69)), and `toBuffer()` then encodes that copy again. When it is already a `MutableSonMap`, `asMutable()` returns `this`.
- **Impact of changes**: These classes are Java-serializable (`Externalizable`), and they define the semantics of `put` / `add` that the parser relies on. Changing which `SonType` an overload stores, or the external format, affects text parsing, serialization and the `store/api` wrappers.
