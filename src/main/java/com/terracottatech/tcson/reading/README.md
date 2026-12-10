# Reading (`com.terracottatech.tcson.reading`)

## Overview

The `reading` package is the read side of the SON binary form. It provides `ReadableSonMap` / `ReadableSonList` implementations that sit directly on a `ByteBuffer` and **decode a value only when it is asked for**. Nothing is copied or deserialized up front: opening a map reads only the pile directories and the name table pointer, and a lookup by key reads just the entry that was requested. This is what makes SON buffers cheap to inspect on the client/server boundary and in storage.

## Key Components

- [`ReadableSonMapImpl`](ReadableSonMapImpl.java:27): A map view over a `PILE1`. Constructors take a `ByteBuffer` and an optional [`NameSource`](../NameSource.java:11). `get(name)`, `iterator()`, `size()`, `asMutable()`, `toBuffer()` and `reset(...)` for re-pointing the same object at another buffer.
- [`ReadableSonListImpl`](ReadableSonListImpl.java:21): A list view over a `PILE2`. `get(idx)`, `iterator()`, `size()`, `asMutable()` and `toBuffer()`.
- [`ReadableSonValue`](ReadableSonValue.java:19) and its [`MapValue`](ReadableSonValue.java:21): The decoded value wrappers. [`typeFromSignifier`](ReadableSonValue.java:42) and [`formFromBytes`](ReadableSonValue.java:53) turn a tagged byte array back into a date, UUID or plain bytes.
- [`GlobalNameMapReader`](GlobalNameMapReader.java:16): Reads the name table and answers `lookupId(name)`. It is built lazily on first use.
- [`IntIntMap`](IntIntMap.java:13): A small open-addressing `int` to `int` hash map, used to map a key id to the index of its value.

## How It Works

### Opening a buffer

[`ReadableSonMapImpl.init`](ReadableSonMapImpl.java:47) wraps the buffer in a `PileReader` and uses the layout described in the [`writing` README](../writing/README.md):

```
root PILE1:  [ value 0 .. value n-1 | key-id pile (cnt-2) | name table pile (cnt-1) ]
```

The last entry of the root pile is the name table and the one before it is the key-id pile. A list ([`ReadableSonListImpl`](ReadableSonListImpl.java:30)) takes its name table from the last entry, and its element count is `size - 1`.

Nested maps and lists are not opened from a buffer. They are created by the parent through the constructors that take an existing `GlobalNameMapReader` and `PileReader` ([line 61](ReadableSonMapImpl.java:61)), so every nested value shares the top-level name table.

### Looking up a key

```
get("name")
   │  nameToIndexCache hit? ─────────────────────────────► index
   ▼ no
GlobalNameMapReader.lookupId("name")    (name table scanned once, then a HashMap)
   ▼ id
IntIntMap  id -> index                  (built once from the key-id pile)
   ▼ index
indexedGetAt(index)                     (decode only that one value)
```

All three structures (the name map, the id to index map and the per-name cache) are created lazily on first lookup. `get` returns `null` for a missing key.

### Decoding a value

[`indexedGetAt`](ReadableSonMapImpl.java:124) switches on the pile type:

| Pile type | SON value |
|---|---|
| `PILE1` / `PILE2` | nested `ReadableSonMapImpl` / `ReadableSonListImpl` |
| `INT8` / `INT16` | `BYTE` / `SHORT` |
| `INT32` or `ZIGZAG32` | `INT` |
| `INT64` or `ZIGZAG64` | `LONG` |
| `FLOAT32` / `FLOAT64` | `FLOAT` / `DOUBLE` |
| `BOOLEAN`, `CHAR`, `STRING`, `NULL` | `BOOL`, `CHAR`, `STRING`, `NULL` |
| `BYTE_ARRAY` | signifier `-1` gives `DATE`, `-2` gives `UUID`, anything else is `BYTES` |

Byte arrays are returned as views over the original buffer rather than copies, so the buffer must not be modified while a `SonBytes` from it is in use. `ReadableSonMapImpl.asMutable()` duplicates byte arrays with `SonBytes.dup()` ([line 84](ReadableSonMapImpl.java:84)), but `ReadableSonListImpl.asMutable()` ([line 48](ReadableSonListImpl.java:48)) copies the `SonBytes` reference as is, so byte arrays inside a list stay views over the original buffer.

### NameSource must match the writer

If the buffer was written with a `NameSource`, the name table holds numeric ids, and [`populateNamesToId`](GlobalNameMapReader.java:40) calls `nameSource.nameOf(id)` to turn each back into a string. Reading such a buffer without supplying the `NameSource` fails with a `NullPointerException` (from `nameSource.nameOf`) on the first lookup or iteration, for both maps and lists. Names that the writer's `NameSource` could not map were stored as strings and are read as strings. No `terracotta-enterprise` code path uses a `NameSource`.

### Other behaviors worth knowing

- **Byte order.** The buffer must be `BIG_ENDIAN` (the default for a new `ByteBuffer`). A little-endian buffer throws `IllegalArgumentException` from the pile reader.
- **List index.** `ReadableSonListImpl.get` throws `ArrayIndexOutOfBoundsException` for an index at or beyond the size ([`indexedGetAt`](ReadableSonListImpl.java:117)). A negative index also throws `ArrayIndexOutOfBoundsException`, from the pile layer. A map `get` of a missing key returns `null`.
- **Iteration order** follows the order of the values in the buffer, which is the order they were written.
- **`toBuffer()`** returns a view of the same bytes (no copy). `toBuffer(ByteBuffer dest)` copies them into `dest`.
- **Equality.** `equals` and `hashCode` are the deep versions from `SonMap` / `SonList`, so a readable map equals a mutable map with the same content.

## Gotchas

- Reading a buffer written with a `NameSource` without supplying one throws a bare `NullPointerException` (see [NameSource must match the writer](#namesource-must-match-the-writer)).
- `asMutable()` handles byte arrays differently for maps (duplicated) and lists (shared view).
- The lazy lookup caches are filled without synchronization (by reading the source, not by a concurrency test), so do not share a `ReadableSonMap` or `ReadableSonList` between threads without external synchronization, even for reads.

## Tests

There is no `reading`-only test class. Reading is verified through these tests:

- [`ReadableSonTest`](../../../../../../../src/test/java/com/terracottatech/tcson/ReadableSonTest.java) (5 tests): reads maps and lists written by the streaming writers. It covers key lookup in nested maps, every scalar type, tagged byte arrays (including zero-length ones), null values, and a `NameSource.Naive(100)` round trip. In `testMapAndArrayNameSource` it also checks that `deepCopy()` of a readable map equals it, and that removing an element from the copy does not change the readable original.
- [`NameSourceTest`](../../../../../../../src/test/java/com/terracottatech/tcson/NameSourceTest.java): writes 11 distinct key names through `NameSource.Naive(3)`, so some names are ids and the rest are strings, reads them back with the same `NameSource`, and asserts that `get` of an unknown key returns `null`.
- [`SonRoundTripTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonRoundTripTest.java) (4 tests): `Readable` to `asMutable()` to `toBuffer()` to `Readable`, with `deepEquals` asserted in all six directions between the three forms.
- Not covered by any test: reading without the writer's `NameSource` (the `NullPointerException` above), a little-endian buffer, an out-of-range or negative list index, `reset(...)`, `toBuffer(ByteBuffer)`, and thread safety.

## Interactions & Dependencies

- **Dependencies**: [`pile`](../pile/README.md) (`Pile`, `PileReader`), the core API types (`SonType`, `SonValue`, `SonMapValue`, `NameSource`, `SonBytes`, `UTCMillisDate`), [`mutable`](../mutable/README.md) (for `asMutable`) and the `SonWriter` signifier constants from [`writing`](../writing/README.md).
- **Consumed By**: [`Son.readableMap` / `Son.readableList`](../Son.java:103) and the readers in `terracotta-enterprise`. All of them call the one-argument form with no `NameSource`: `StoreStructures` and `StreamStructures` (`store/clustered/common`, decoding client/server messages), and `ValuePileBufferReader` and `ValuePoolReader` (`store/sovereign/impl`, decoding stored record values). `store/api` wraps the result in `StoreMapImpl` / `StoreListImpl` and reads it through `SonMap.get`, iteration, `asMutable()` and the dot traversal. The [`MutableSonMapImpl.readExternal`](../mutable/MutableSonMapImpl.java:178) and `MutableSonListImpl.readExternal` methods use it to rebuild a mutable value from bytes.
- **Impact of changes**: The decoding here is the contract with the layout written by [`writing`](../writing/README.md). Because readable values are produced from stored data, a change that makes the reader stricter or changes how a pile type maps to a `SonType` can break reading existing records.
