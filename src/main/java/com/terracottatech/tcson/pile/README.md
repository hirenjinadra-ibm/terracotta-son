# Pile (`com.terracottatech.tcson.pile`)

## Overview

The `pile` package is the lowest layer of SON. A **pile** is a packed array of typed values written into a `ByteBuffer`, followed by a small directory that records the type and byte length of each value. It gives random access by index without decoding the other values. Every SON map and list is a pile (or a nest of piles); the package knows nothing about names, maps or SON types.

## Key Components

- [`Pile`](Pile.java:9): Static entry point (`Pile.writer(...)`, `Pile.reader(...)`) and the [`Pile.Type`](Pile.java:26) enum of the 15 value types: `INT8`, `INT16`, `INT32`, `INT64`, `FLOAT64`, `FLOAT32`, `BOOLEAN`, `CHAR`, `NULL`, `ZIGZAG32`, `ZIGZAG64`, `STRING`, `BYTE_ARRAY`, `PILE1`, `PILE2`. The type tag is 4 bits ([`bitWidth()`](Pile.java:70)).
- [`PileWriter`](PileWriter.java:14) / [`PileWriterImpl`](PileWriterImpl.java:10): Appends values in order. `pile(type)` opens a nested pile and `endPile()` closes it and writes its directory. Only `PILE1` and `PILE2` are accepted as pile types ([`checkType`](PileWriterImpl.java:36)).
- [`PileWriterMetaData`](PileWriterMetaData.java:14): Collects the type and size of each appended value and writes the directory in [`writeDirectory`](PileWriterMetaData.java:59).
- [`PileReader`](PileReader.java:14) / [`PileReaderImpl`](PileReaderImpl.java:14): Random-access reads by index, `pile(idx)` for a nested pile, plus `typeOf`, `lengthOf`, `size` and `footprint`.
- [`PileMetaData`](PileMetaData.java:11): Decodes a directory into one packed `int[]` of (type, offset), so lookups need no further scanning.
- [`ManagedBuffer`](ManagedBuffer.java:10): A growable `ByteBuffer` holder shared by a writer and all its nested writers.
- [`VarInts`](VarInts.java:16): Varint and zigzag-varint encoding and decoding.
- [`StringTool`](StringTool.java:53): Modified UTF-8 string encode and decode (`putEncoded`, `decodeString`).

## How It Works

### Layout of one pile

```
 start                                                                      limit
   │                                                                           │
   ▼                                                                           ▼
   ┌────────┬────────┬────────┬─────┬─────────────────────────────┬────────────┐
   │ value 0│ value 1│ value 2│ ... │ directory (1 entry per value)│ footer     │
   └────────┴────────┴────────┴─────┴─────────────────────────────┴────────────┘
```

A pile is read **from the end**. [`PileMetaData`](PileMetaData.java:20) looks at the last byte first, which tells it how large the directory is, then decodes the directory forwards.

### The footer

The footer is 1, 2 or 4 bytes. Its low two bits select the width, and the remaining bits hold the directory size in bytes ([`writeDirectory`](PileWriterMetaData.java:59), footer logic at lines 79-86):

| Low 2 bits | Footer width | Directory size limit |
|---|---|---|
| `00` | 1 byte | under 64 bytes |
| `01` | 2 bytes | under 16384 bytes |
| `10` | 4 bytes | larger |

### The directory

There is one entry per value, in order. The low 4 bits of each entry are the `Pile.Type` ordinal.

- **Fixed-size types** (`INT8`, `INT16`, `INT32`, `INT64`, `FLOAT32`, `FLOAT64`, `BOOLEAN`, `CHAR`, `NULL`) have a known size, so the entry is one byte holding just the type.
- **Variable-size types** (`ZIGZAG32`, `ZIGZAG64`, `STRING`, `BYTE_ARRAY`, `PILE1`, `PILE2`) also need a length. If `size + 1 <= 15` ([`maxInlineValue()`](Pile.java:66)), the length is stored in the upper 4 bits of the same byte as `size + 1`. The `+ 1` is needed so that a stored zero can mean "no inline size". Otherwise the entry is the bare type byte followed by the size as a varint ([`varEncode`](VarInts.java:18)).

For example, a 14-byte string is stored as a single directory byte, while a 15-byte string needs the type byte plus a varint length.

### Value encodings

| Pile type | Bytes |
|---|---|
| `INT8` / `INT16` / `INT32` / `INT64` | Big-endian fixed width |
| `FLOAT32` / `FLOAT64` | IEEE 754, big-endian |
| `BOOLEAN` | 1 byte, `1` or `0` |
| `CHAR` | 2 bytes |
| `NULL` | 1 byte (`0`) |
| `ZIGZAG32` / `ZIGZAG64` | Zigzag mapping, then 7 bits per byte with a continuation bit ([`zigzagEncode`](VarInts.java:62)) |
| `STRING` | Modified UTF-8 bytes of the string ([`StringTool.putEncoded`](StringTool.java:145)), with the length held in the directory. `NUL` is written as a 2-byte sequence |
| `BYTE_ARRAY` | One signifier byte, then the raw bytes. The directory length includes the signifier ([`byteArray`](PileWriterImpl.java:82)) |
| `PILE1` / `PILE2` | A complete nested pile (its own values, directory and footer) |

`PILE1` and `PILE2` are structurally the same. The `writing` package uses `PILE1` for maps and `PILE2` for lists, which is how a reader tells them apart.

### Reading and widening

[`PileReaderImpl`](PileReaderImpl.java:14) rejects any buffer that is not big-endian with `IllegalArgumentException` ([line 25](PileReaderImpl.java:25)). Typed reads such as `int8`, `int16`, `bool` and `str` require an exact type match and throw `ClassCastException` otherwise ([`checkType`](PileReaderImpl.java:165)). The integer readers are more tolerant at this level:

- [`int32(idx)`](PileReaderImpl.java:119) accepts `INT8`, `INT16`, `INT32` and `ZIGZAG32`.
- [`int64(idx)`](PileReaderImpl.java:136) accepts `INT8`, `INT16`, `INT32`, `INT64`, `ZIGZAG32` and `ZIGZAG64`.

### Buffer growth

[`ManagedBuffer.ensureRemaining`](ManagedBuffer.java:32) allocates a new buffer of `capacity + max(2048, need)` bytes and copies the old contents. The writer calls it before every append, and nested writers share the same `ManagedBuffer`, so a nested pile always writes into the buffer that is current at the time. [`reset()`](ManagedBuffer.java:48) clears the buffer and replaces it with a smaller one only when `buffer.remaining() < max / 2`. It tests `remaining()`, not the number of bytes written, so the outcome depends on the buffer position: a flipped buffer with 10 bytes used shrinks, while an unflipped buffer with a few bytes written does not (checked with a 11024-byte buffer). The new size is the next power of two of `remaining()`, but never below the initial size.

### Strings

`StringTool` has a long Javadoc that describes "format designators" (`0x00` to `0x04`). **The encode path in this repository does not write them.** [`putEncoded`](StringTool.java:145) writes only the modified-UTF-8 bytes, and the directory carries the length. Treat the Javadoc as historical.

## Gotchas

- [`VarInts.varDecode`](VarInts.java:32) does not decode values of about 2^31 and above correctly. It shifts an `int` (`b << shift`) before widening. This was observed by round-tripping `2147483653` and `Long.MAX_VALUE`. It is harmless today because its only caller, [`PileMetaData`](PileMetaData.java:56), decodes directory sizes, which are small. The zigzag methods use `long` arithmetic and round-trip correctly across the full `long` range.
- [`ManagedBuffer.reset()`](ManagedBuffer.java:48) shrinks the buffer based on `remaining()`, so a buffer that was written to but not flipped is usually not shrunk (see [Buffer growth](#buffer-growth)).

## Tests

`mvn -Dtest=PileTest,VarIntsTest test`. Both run in well under a second.

- [`PileTest`](../../../../../../../src/test/java/com/terracottatech/tcson/pile/PileTest.java) (6 tests): `testEvery` writes `zigzag32`, `zigzag64`, `str`, `int8`, `int16`, `int32`, `int64`, `float32`, `float64`, `bool`, `chr`, `nullValue` and `byteArray` into one `PILE1` and reads all 13 back. It reads the `zigzag32`, `int8`, `int16` and `int32` entries through `int32(idx)`, and the `zigzag64` and `int64` entries through `int64(idx)`. `testNested` and `testUnnested` check nested piles and reads by index. `testEmpty` checks `size() == 0`. `testSimple` pins the size of a pile of two `int8` values and one `int64` at 14 bytes, which matches 10 value bytes, a 3-byte directory and a 1-byte footer. `test10InASharedBuffer` writes ten piles into one 64-byte `ManagedBuffer`, asserts it grew, and reads each back with `new PileReaderImpl(buffer, start, limit)`.
- [`VarIntsTest`](../../../../../../../src/test/java/com/terracottatech/tcson/pile/VarIntsTest.java) (1 test): 1,000,000 random `long` values through `zigzagEncode` then `zigzagDecode`, with both the sliced and the indexed decode overloads.
- Not covered by any test: `varEncode` / `varDecode` (so the `varDecode` overflow under Gotchas is untested), the footer widths other than 1 byte, the 4-bit type check, and `StringTool`.

## Interactions & Dependencies

- **Dependencies**: JDK only (`java.nio`, `java.io`).
- **Consumed By**: [`writing`](../writing/README.md) (`SonStreamingMapWriter` and `SonStreamingListWriter` drive a `PileWriter`), [`reading`](../reading/README.md) (`ReadableSonMapImpl` and `ReadableSonListImpl` wrap a `PileReader`), and [`Son`](../Son.java:135) for the `ManagedBuffer` overloads.
- **Impact of changes**: This package defines the bytes that are stored and sent over the wire by `terracotta-enterprise` consumers. Changing the type ordinals, the directory or footer encoding, or the string encoding breaks compatibility with existing data. The type tag is 4 bits, and the static check in [`Pile.Type`](Pile.java:43) prints an error to `System.err` (it does not throw) if the enum ever grows beyond 15 values.
