# Writing (`com.terracottatech.tcson.writing`)

## Overview

The `writing` package turns data into the SON binary form. It provides **streaming, builder-style writers** that append values one at a time directly into a [`pile`](../pile/README.md), without first building an in-memory tree. It also decides how map keys are stored: each distinct key name is written once per document in a shared name table, and every map entry refers to its key by a numeric id.

## Key Components

- [`SonStreamingMapWriter<E>`](SonStreamingMapWriter.java:20): Writes a map into a `PILE1`. `append(name, value)` has overloads for every scalar type, and `map(name)` and `list(name)` open nested writers. `endMap()` closes the map and returns the parent writer (`E`), or `null` at the top level.
- [`SonStreamingListWriter<E>`](SonStreamingListWriter.java:17): The list counterpart, writing into a `PILE2`. `append(value)`, `appendNull()`, `map()` and `list()` for nesting, and `endList()`.
- [`GlobalNameMapWriter`](GlobalNameMapWriter.java:15): Allocates key ids in order of first use ([`allocateId`](GlobalNameMapWriter.java:23)) and remembers the names in insertion order. One instance is shared by a whole document, including all nested writers.
- [`SonWriter`](SonWriter.java:7): Holds the byte signifiers [`DATE_SIGNIFIER`](SonWriter.java:9) (`-1`) and [`UUID_SIGNIFIER`](SonWriter.java:10) (`-2`) used to tag special byte arrays. Its `end()` method is not implemented by either writer.

## How It Works

### Writing a document

Writers are created from the [`Son`](../Son.java:127) factories (`Son.streamingMapWriter(...)`, `Son.streamingListWriter(...)`), or indirectly by `toBuffer` on a mutable map or list. A nested writer carries a reference to its parent, so calls chain:

```java
Son.streamingMapWriter()
   .append("id", 7)
   .list("tags").append("a").append("b").endList()   // returns the map writer
   .map("owner").append("name", "x").endMap()        // returns the map writer
   .endMap();                                        // top level returns null
```

### Mapping Java values to pile types

| Java value | Pile type written |
|---|---|
| `byte` | `INT8` |
| `short` | `INT16` |
| `int` | `ZIGZAG32` |
| `long` | `ZIGZAG64` |
| `float` / `double` | `FLOAT32` / `FLOAT64` |
| `boolean` / `char` / `String` | `BOOLEAN` / `CHAR` / `STRING` |
| null | `NULL` |
| `UTCMillisDate` | `BYTE_ARRAY`, signifier `-1`, 8 bytes (epoch millis) |
| `UUID` | `BYTE_ARRAY`, signifier `-2`, 16 bytes (most then least significant bits) |
| Any other byte array | `BYTE_ARRAY` with the caller's signifier |
| nested map / list | `PILE1` / `PILE2` |

Because a date and a UUID are just tagged byte arrays, the signifier values `-1` and `-2` are reserved. A user byte array written with one of those signifiers reads back as a date or UUID. [`overview.adoc`](../../../../../../../overview.adoc) states that `-1` to `-128` are reserved for internal SON use, `0` means a plain byte array, and positive values are free for users; the code only assigns `-1` and `-2`.

### Resulting layout

```
top-level map : PILE1 [ v0 | v1 | ... | PILE1 key-ids | PILE1 name table ]
nested map    : PILE1 [ v0 | v1 | ... | PILE1 key-ids ]
list          : PILE2 [ v0 | v1 | ... | (top level only) PILE1 name table ]
```

- **Key ids.** [`endMap`](SonStreamingMapWriter.java:234) writes a `PILE1` of `ZIGZAG32` ids, one per value, in the same order as the values. Value `i` has key id `ids[i]`.
- **Name table.** Only a top-level writer (`parent == null`) calls [`writeGlobalMap`](SonStreamingMapWriter.java:253) to append the name table. The id of a name is its position in the table, because ids are allocated sequentially. Ids are shared across nested maps, so a key that appears in many nested maps is stored once.
- **Duplicate keys.** A key used twice in the same map throws `IllegalArgumentException` ([`idOf`](SonStreamingMapWriter.java:95)). The same key in different (nested) maps is fine.

### NameSource

If a [`NameSource`](../NameSource.java:11) was passed in, `writeGlobalMap` asks it for an id for each name. A name it can map is written as a `ZIGZAG64` id instead of a string. A name it returns `null` for (for example, [`NameSource.Naive`](../NameSource.java:12) once its `max` is reached) is still written as a string. The reader must be given the same `NameSource` to translate the ids back.

### Buffer management

The writers write into a [`ManagedBuffer`](../pile/ManagedBuffer.java:10) that grows on demand. `Son.streamingMapWriter(ManagedBuffer)` lets a caller reuse a buffer, and `reset()` clears the writer state for reuse. After `endMap()` / `endList()` at the top level, the caller `flip()`s `buffer().getBuffer()` to get the bytes ([`MutableSonMapImpl.toBuffer`](../mutable/MutableSonMapImpl.java:197) does this).

## Tests

There is no test class dedicated to this package. Every test that builds a buffer goes through it, and these assert the layout indirectly by reading the result back:

- [`ReadableSonTest`](../../../../../../../src/test/java/com/terracottatech/tcson/ReadableSonTest.java): `testKeyReuse` writes the same key names in the top-level map and a nested map in a different order, and reads every value back, which exercises the shared name table and key-id pile. `testMapAndArray` and `testMapAndArrayNameSource` write maps, lists, nested maps in lists, tagged byte arrays (signifier `1`, and `0` with zero length) and nulls, with and without a `NameSource`.
- [`NameSourceTest`](../../../../../../../src/test/java/com/terracottatech/tcson/NameSourceTest.java): the `NameSource.Naive(3)` limit.
- [`SonRoundTripTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonRoundTripTest.java): writes every scalar type, including `UTCMillisDate` and `UUID`, with `SonStreamingListWriter` and `SonStreamingMapWriter`.
- [`PileTest`](../../../../../../../src/test/java/com/terracottatech/tcson/pile/PileTest.java): the pile layer underneath.
- Not covered by any test: the duplicate-key `IllegalArgumentException` in `SonStreamingMapWriter.idOf`, and the exact bytes of the name table.

## Interactions & Dependencies

- **Dependencies**: [`pile`](../pile/README.md) (`PileWriter`, `PileWriterImpl`, `ManagedBuffer`, `Pile.Type`), plus the core types `NameSource` and `UTCMillisDate`.
- **Consumed By**:
  - [`Son`](../Son.java:127), which exposes the factory methods.
  - [`SonType`](../SonType.java:18), whose `mutableMapToBuffered` / `mutableListToBuffered` push each mutable value into a writer.
  - [`MutableSonMapImpl`](../mutable/MutableSonMapImpl.java:206) and [`MutableSonListImpl`](../mutable/MutableSonListImpl.java:317), which use `appendTo` to serialize themselves.
  - `terracotta-enterprise` reaches this package only through `asMutable().toBuffer()` (no `NameSource`): `StoreStructures` and `StreamStructures` for messages, and `ValuePoolWriter` and `ValuePileBufferWriter` for stored values. Its `store/api` tests also call `Son.streamingMapWriter()` directly.
- **Impact of changes**: The layout produced here is read by [`reading`](../reading/README.md). Any change to the order of the sections, the id encoding or the signifier values must be made in both packages together and must keep old buffers readable.
