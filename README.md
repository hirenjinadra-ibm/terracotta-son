# Terracotta SON (`com.terracottatech:terracotta-son`)

A dependency-free Java 8 library for **SON** ("So, Complex Data Types"): a typed, JSON-like data model with a compact binary wire format that can be read in place without deserializing, a mutable in-memory form, and a human-readable text form.

---

## What It Does

SON models JSON-like data (maps and lists nested to any depth) but adds the types JSON lacks (`byte`, `short`, `int`, `float`, `char`, UUID, UTC date, tagged byte arrays). Every value has one of the 15 [`SonType`](src/main/java/com/terracottatech/tcson/SonType.java:18) values. A document lives in one of three forms, and the library converts between them:

| Form | Classes | Purpose |
|---|---|---|
| **Binary (readable)** | `ReadableSonMap` / `ReadableSonList` | A zero-copy view over a `ByteBuffer`. Values are decoded only when asked for. This is the wire and storage form. |
| **Mutable** | `MutableSonMap` / `MutableSonList` | Plain Java collections of typed values. Used to build, edit and parse documents. |
| **Text** | SON text or JSON | Produced by the printers and consumed by the JavaCC parser. |

The design rationale (by Chris Schanck, January 2020) is in [`overview.adoc`](overview.adoc).

---

## Architectural Map & Module Directory

This is a single Maven module. The structure is made of Java packages under `com.terracottatech.tcson`, plus two JavaCC grammars. Each package has a `README.md` that describes what it does, how it works, what it depends on and what depends on it. Read the package README before changing a package, and update it in the same change.

```
terracotta-son/
├── pom.xml                              # com.terracottatech:terracotta-son:1.2-SNAPSHOT, Java 8, JavaCC + checkstyle
├── overview.adoc                        # Original design note
├── config/                              # checkstyle rules and suppressions for generated parser code
├── src/main/javacc/
│   ├── SonParserImpl.jj                 # SON/JSON text grammar   -> parser.SonParserImpl
│   └── SonQueryParser.jj                # dot-path query grammar  -> parser.query.SonQueryParser
└── src/main/java/com/terracottatech/tcson/
    ├── (root package)                   # Public API: Son, SonType, SonMap/SonList, Readable*/Mutable*, NameSource
    ├── pile/                            # Typed packed-array primitive (the binary container)
    ├── writing/                         # Streaming writers that emit SON binary
    ├── reading/                         # Lazy readers that decode SON binary in place
    ├── mutable/                         # Mutable in-memory maps and lists
    ├── printers/                        # SON text and JSON output
    ├── parser/                          # Hand-written support for the generated SON parser
    └── query/                           # Dot-notation traversal of SON documents
```

### Detailed Module Documentation

- [Core API (root package)](src/main/java/com/terracottatech/tcson/README.md)
- [`pile`: binary container](src/main/java/com/terracottatech/tcson/pile/README.md)
- [`writing`: streaming writers](src/main/java/com/terracottatech/tcson/writing/README.md)
- [`reading`: lazy readers](src/main/java/com/terracottatech/tcson/reading/README.md)
- [`mutable`: mutable maps and lists](src/main/java/com/terracottatech/tcson/mutable/README.md)
- [`printers`: SON text and JSON output](src/main/java/com/terracottatech/tcson/printers/README.md)
- [`parser`: text parser and JavaCC grammar](src/main/java/com/terracottatech/tcson/parser/README.md)
- [`query`: dot-notation traversal](src/main/java/com/terracottatech/tcson/query/README.md)

---

## How The Pieces Fit Together

```
                         Son  (static factory / entry point)
                          │
    ┌─────────────┬───────┼──────────────┬──────────────┬─────────────┐
    ▼             ▼       ▼              ▼              ▼             ▼
  parser/      mutable/  reading/     writing/       printers/      query/
 (text -> )   (edit in  (binary ->   (streaming     (-> SON text   (dot paths
  mutable      memory)   lazy view)   -> binary)      or JSON)       over any
                  │         │            │                           SonMap)
                  │         │            │
                  └─────────┴─────┬──────┘
                                  ▼
                               pile/   (typed packed arrays: the actual byte layout)
```

Common conversion paths:

```
text  --SonParser-->  MutableSonMap/List  --toBuffer(NameSource)-->  ByteBuffer (SON binary)
                              ▲                                            │
                              └────────────── asMutable() ─────────────────┤
                                                                           ▼
                                                      Son.readableMap/readableList  -> ReadableSonMap/List
                                                                           │
   printers (SON / JSON)  <───────────── any SonMap / SonList ─────────────┘
```

The packages are **not** strictly layered. The core types reference their implementations: `Son` constructs the mutable, readable and writing classes, and `SonType` calls the streaming writers directly.

### The Binary Format In One Picture

Everything is built from *piles*: packed arrays of typed values with a type directory at the tail. The detailed byte layout is in the [`pile` README](src/main/java/com/terracottatech/tcson/pile/README.md).

```
top-level map   = PILE1 [ value 0 | value 1 | ... | key-id pile | name table pile | directory | footer ]
nested map      = PILE1 [ value 0 | value 1 | ... | key-id pile | directory | footer ]
list            = PILE2 [ value 0 | value 1 | ... | (top-level list only: name table pile) | directory | footer ]
```

- The **key-id pile** holds, for each value in order, the id of its key (ZIGZAG32).
- The **name table** exists once per document, at the top level only. It lists each distinct key name once, and a name's id is its position in the table. Ids are shared by every nested map.
- If a [`NameSource`](src/main/java/com/terracottatech/tcson/NameSource.java:11) is supplied, names it knows are stored as numeric ids (ZIGZAG64) instead of strings. **The reader must be given the same `NameSource`** to decode them.

---

## Quick Examples

```java
// Build, then serialize to the binary form
MutableSonMap m = Son.writeableMap();
m.put("name", "widget").put("count", 3).put("tags", Son.writeableList().add(0, "a"));
ByteBuffer wire = m.toBuffer();                   // no NameSource: names stored as strings

// Read it back without deserializing
ReadableSonMap r = Son.readableMap(wire);
String name = r.get("name").stringValue();

// Print as SON text or JSON
String text = Son.SONPrinters.SON.pretty().printMap(r);

// Parse JSON or SON text
MutableSonMap parsed = Son.parser().use("{\"a\": 1}").map();

// Query with dot notation
List<SonValue> hits = Son.dotParser().parse("tags.[0]").matches(r, false);
```

---

## Build & Test

| Item | Detail |
|---|---|
| Coordinates | `com.terracottatech:terracotta-son:1.2-SNAPSHOT` ([`pom.xml`](pom.xml:14)) |
| Parent POM | `org.terracotta.forge:forge-parent:4.15` ([`pom.xml`](pom.xml:7)) |
| Java level | source/target 1.8 |
| Runtime dependencies | None. Test only: JUnit 4.12 and Hamcrest 2.1 |
| Compiler flags | `-Xlint:all,-serial` and `-Werror` ([`pom.xml`](pom.xml:34)). Any new javac warning fails the build |
| Code generation | `ph-javacc-maven-plugin` 4.1.5 runs in `generate-sources` over [`src/main/javacc`](src/main/javacc), writing to `target/generated-sources/javacc` |
| Style | `maven-checkstyle-plugin` runs `check` in `process-classes` with [`config/checkstyle.xml`](config/checkstyle.xml). The rules are no tabs, LF line endings and no trailing whitespace. Test sources are excluded and generated parser files are suppressed ([`config/checkstyle-suppressions.xml`](config/checkstyle-suppressions.xml)) |
| CI | [`Jenkinsfile`](Jenkinsfile) just calls the shared `mavenBuild()` pipeline |
| Tests | `mvn test`. JUnit 4 tests live under `src/test/java/com/terracottatech/tcson`; sample inputs are in `src/test/resources`. See [Tests](#tests) |

Build notes:

- The parent POM and the `repositories` entry in `pom.xml` point at internal Terracotta/Software AG Maven repositories, so a build needs access to them.
- `-Werror` combined with a newer JDK can fail the build, because javac emits an "obsolete source/target 8" warning. This was observed when building with JDK 21. A JDK 8 toolchain matches the declared level.

### Defaults

| Item | Value | Where |
|---|---|---|
| Initial streaming-writer buffer | 1024 bytes | [`Son`](src/main/java/com/terracottatech/tcson/Son.java:127) and the `SonStreamingMapWriter` / `SonStreamingListWriter` constructors, via `new ManagedBuffer(1024)` |
| `ManagedBuffer()` default capacity | 1024 bytes | [`ManagedBuffer`](src/main/java/com/terracottatech/tcson/pile/ManagedBuffer.java:15) |
| Buffer growth step | `capacity + max(2048, bytes needed)` | [`ManagedBuffer.ensureRemaining`](src/main/java/com/terracottatech/tcson/pile/ManagedBuffer.java:32) |
| Date / UUID signifiers | `-1` / `-2` | [`SonWriter`](src/main/java/com/terracottatech/tcson/writing/SonWriter.java:9) |
| Byte order | Big-endian only | [`PileReaderImpl`](src/main/java/com/terracottatech/tcson/pile/PileReaderImpl.java:25) |

---

## Tests

Run all tests with `mvn test`, or one class with `mvn -Dtest=PileTest test`. The full run is 52 tests with 1 skipped (`SonPrintParseTest.testGenerate` is `@Ignore`d). [`SonParserTest`](src/test/java/com/terracottatech/tcson/parser/SonParserTest.java) takes about 25 seconds, because it parses the 2.6 MB `xmas-recipes.json` and builds strings and byte arrays up to 2^24 - 1 bytes.

| Test class | Tests | Covers | Package README |
|---|---|---|---|
| [`PileTest`](src/test/java/com/terracottatech/tcson/pile/PileTest.java) | 6 | All 13 scalar pile types in one pile (`testEvery`), nested piles, empty piles, ten piles in one shared growing buffer | [`pile`](src/main/java/com/terracottatech/tcson/pile/README.md) |
| [`VarIntsTest`](src/test/java/com/terracottatech/tcson/pile/VarIntsTest.java) | 1 | 1,000,000 random `long` values round-trip through `zigzagEncode` / `zigzagDecode` | [`pile`](src/main/java/com/terracottatech/tcson/pile/README.md) |
| [`ReadableSonTest`](src/test/java/com/terracottatech/tcson/ReadableSonTest.java) | 5 | Streaming-write then lazy-read: key reuse across nested maps, mixed maps and lists, `NameSource`, `deepCopy` / `deepEquals` | [`reading`](src/main/java/com/terracottatech/tcson/reading/README.md), [`writing`](src/main/java/com/terracottatech/tcson/writing/README.md) |
| [`NameSourceTest`](src/test/java/com/terracottatech/tcson/NameSourceTest.java) | 1 | `NameSource.Naive(3)`: names beyond the limit stay strings and every value still reads back | [core](src/main/java/com/terracottatech/tcson/README.md) |
| [`SonRoundTripTest`](src/test/java/com/terracottatech/tcson/SonRoundTripTest.java) | 4 | Streaming write, then readable, then `asMutable()`, then `toBuffer()`, then readable again, with `deepEquals` in every direction | [`reading`](src/main/java/com/terracottatech/tcson/reading/README.md), [`mutable`](src/main/java/com/terracottatech/tcson/mutable/README.md) |
| [`MutableSonTest`](src/test/java/com/terracottatech/tcson/MutableSonTest.java) | 3 | Building maps and lists with the builders and reading them back | [`mutable`](src/main/java/com/terracottatech/tcson/mutable/README.md) |
| [`SonDateTest`](src/test/java/com/terracottatech/tcson/SonDateTest.java) | 2 | `UTCMillisDate` is truncated to milliseconds and is always UTC | [core](src/main/java/com/terracottatech/tcson/README.md) |
| [`SonPrintParseTest`](src/test/java/com/terracottatech/tcson/SonPrintParseTest.java) | 2 (1 skipped) | Parses `simplemap.son`, `simplelist.son` and `mapandlist.son`, prints each in `SON` and `SON_VERBOSE`, compact and pretty, re-parses, and asserts `deepEquals` | [`printers`](src/main/java/com/terracottatech/tcson/printers/README.md), [`parser`](src/main/java/com/terracottatech/tcson/parser/README.md) |
| [`SonParserTest`](src/test/java/com/terracottatech/tcson/parser/SonParserTest.java) | 13 | Grammar productions, every value form, NaN and infinity, UUIDs, special characters, `pokedex.json`, `death.tcson`, `xmas-recipes.json` (1617 maps) and large strings and byte arrays | [`parser`](src/main/java/com/terracottatech/tcson/parser/README.md) |
| [`SonQueryNotationTest`](src/test/java/com/terracottatech/tcson/parser/query/SonQueryNotationTest.java) | 5 | The dot-query grammar productions (`angleStep`, `simpleStep`, `stringStep`, `dotSpec`) | [`parser`](src/main/java/com/terracottatech/tcson/parser/README.md), [`query`](src/main/java/com/terracottatech/tcson/query/README.md) |
| [`SonDotTraversalTest`](src/test/java/com/terracottatech/tcson/query/SonDotTraversalTest.java) | 10 | Evaluating paths over maps, lists, nested values, ranges, discrete indexes, negative indexes and `pokedex.json` | [`query`](src/main/java/com/terracottatech/tcson/query/README.md) |

Test resources in [`src/test/resources`](src/test/resources): `simplemap.son`, `simplelist.son`, `mapandlist.son` (small SON samples), `death.tcson`, `pokedex.json` and `xmas-recipes.json`.

Not covered by any test (checked by searching `src/test`): the JSON printers (`JSON_STRICT`, `JSON_LOSSY`, `JSON_EXTENDED`; two commented-out lines in `SonParserTest` only), `Externalizable` serialization of the mutable types, `VarInts.varEncode` / `varDecode` and reading a buffer that was written with a `NameSource` without supplying it. The Gotchas below were found by running code, and none has a regression test. There is no dedicated test class for `writing` or `printers`. `writing` is exercised by every test that builds a buffer, and `printers` through the round-trip tests.

---

## Interactions With Other Repositories

### What this library depends on

Nothing at runtime. It only uses the JDK (`java.nio`, `java.time`, `java.util`, `java.io`).

### What depends on it

The consumer confirmed in this analysis is **`terracotta-enterprise`**, which declares it in `gradle/terracotta.versions.toml` as `son = "org.terracotta:terracotta-son:1.2.1"`. Note that this is group `org.terracotta` and version `1.2.1`, while this repository's POM declares `com.terracottatech` and `1.2-SNAPSHOT`. The release and publishing step that connects the two is not defined in this repository.

Direct Gradle dependents in `terracotta-enterprise` (`implementation terracotta.son`). The first three modules below are the only ones whose Java sources import `com.terracottatech.tcson`. `store/import-export/api` uses it indirectly:

| Module | Classes | How it uses SON |
|---|---|---|
| `store/api` | `StoreMapImpl`, `StoreListImpl` | Wraps a deep copy of a `MutableSonMap` / `MutableSonList`, or, through the `ReadableSonMap` / `ReadableSonList` constructors, a read-only view (`mutable=false`, so `put` and the other writes are rejected by `checkMutable`). Uses `Son.writeableMap()` / `writeableList()`, `deepCopy`, `deepEquals`, `deepHashCode`, `new SonDotTraversal(spec).matches(...)` for `find(dotSpec)`, and `Son.SONPrinters.SON_VERBOSE.printer(skipWhitespace)` for `toString` |
| `store/api` | `StoreMap`, `StoreList`, `ComplexDataParser` | Parse text with `Son.parser().use(...)`: `map()` / `list()` for the static `of(...)` factories, and `tc()` for `ComplexDataParser.nextMap()` / `nextList()`. `ComplexDataParser` then prunes every value whose `SonType` has no store equivalent (`SonBridge.isTCSon`) |
| `store/api` | `SonBridge` | Maps the store's 9 `Type.Enum` values onto `SonType` (`STRING`, `BOOL`, `BYTES`, `CHAR`, `INT`, `LONG`, `DOUBLE`, `MAP`, `LIST`). The `BYTE`, `SHORT`, `FLOAT`, `DATE`, `NULL` and `UUID` types have no store equivalent. Store bytes are wrapped as `new SonBytes((byte) 0, bytes)` |
| `store/clustered/common` | `StoreStructures`, `StreamStructures` | Encode with `liveMap().asMutable().toBuffer()` and decode with `Son.readableMap(buffer)` / `Son.readableList(buffer)` on buffers carried in client/server messages |
| `store/sovereign/impl` | `ValuePoolWriter`, `ValuePileBufferWriter` | Encode with `liveMap().asMutable().toBuffer()` (list: `liveList()`). `ValuePoolWriter` prefixes the bytes with an `int` length |
| `store/sovereign/impl` | `ValuePoolReader`, `ValuePileBufferReader` | Decode with `Son.readableMap(...)` / `Son.readableList(...)` into `StoreMapImpl` / `StoreListImpl` |
| `store/import-export/api` | `TSONDatasetExport`, `TSONDatasetImport` | No direct import of `tcson`. They use `ComplexDataParser` (`KeyedCellCollectionWriter` writes `StoreMap.toString(compact)`, which is the `SON_VERBOSE` text, one record per line) to read and write the TSON text format |

Findings that matter for compatibility:

- Every consumer calls `toBuffer()` with no argument and `Son.readableMap(buffer)` / `Son.readableList(buffer)` with no `NameSource`. `NameSource` does not appear in any `terracotta-enterprise` Java source, so no stored or transmitted SON data uses it today. The two `store/api` tests call `Son.streamingMapWriter()` without one.
- Outside `store/api`, the only `tcson` class the consumers import is `Son`. `store/api` main code imports the public interfaces (`MutableSonMap`, `ReadableSonList`, `SonValue`, `SonType`, `SonBytes`, ...), `mutable.MutableSonValue`, `query.SonDotTraversal` and the two `ParseException` classes (`parser` and `parser.query`). Its tests also import `reading.ReadableSonMapImpl` and `writing.SonStreamingMapWriter`.
- Many other `terracotta-enterprise` modules pick it up transitively (they list `terracotta-son:1.2.1` in their Gradle lockfiles), and its `store-client` jar bundles the `com/terracottatech/tcson/` classes.

### Impact of changes here

| If you change... | Be aware that... |
|---|---|
| The binary layout (`pile`, `writing`, `reading`) | Serialized buffers cross the client/server boundary and are stored by `sovereign`. Old data must stay readable, and old and new nodes must interoperate |
| `SonType` (values, checked classes) or the date/UUID signifiers (`-1`, `-2`) | The type-to-wire mapping and the `store/api` `SonBridge` depend on them. `SonType` ordinals are also what `SonValue.compareTo` orders by |
| `NameSource` semantics | Writers and readers must agree on the same `NameSource`. A buffer written with one and read without it fails (see the [`reading` README](src/main/java/com/terracottatech/tcson/reading/README.md)) |
| The text grammar or printers | `store/api` parses and prints SON text (`ComplexDataParser`, `SON_VERBOSE`), so text round-trips matter |
| Public method signatures | The Gradle consumers compile against them directly |

---

## Gotchas (verified against the code)

These are existing behaviors, not changes proposed here. Each was confirmed by running the code. Details are in the per-package READMEs.

- `SonValue` typed accessors such as `intValue()` accept several `SonType`s in `checkType` but cast the stored boxed value directly, so they **do not widen**. For example `intValue()` on a `BYTE` value throws `ClassCastException` ([core README](src/main/java/com/terracottatech/tcson/README.md)).
- `MutableSonListImpl.set(int, UUID)` and the default `MutableSonList.add(UUID)` (which calls it) wrap the value as a `DATE` and fail with `IllegalArgumentException`. `add(int, UUID)` works ([mutable README](src/main/java/com/terracottatech/tcson/mutable/README.md)).
- `SonParser.tc()` is currently identical to `son()`, and a bare `F` is not usable as a boolean token ([parser README](src/main/java/com/terracottatech/tcson/parser/README.md)).
- `VarInts.varDecode` returns wrong values from about 2^31 upward. Its only caller decodes small directory sizes ([pile README](src/main/java/com/terracottatech/tcson/pile/README.md)).
- Reading a buffer that was written with a `NameSource` without supplying one throws a bare `NullPointerException` ([reading README](src/main/java/com/terracottatech/tcson/reading/README.md)).
- `ManagedBuffer.reset()` decides whether to shrink from `remaining()`, so the result depends on whether the buffer was flipped ([pile README](src/main/java/com/terracottatech/tcson/pile/README.md)).
