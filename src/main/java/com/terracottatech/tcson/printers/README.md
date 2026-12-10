# Printers (`com.terracottatech.tcson.printers`)

## Overview

The `printers` package renders any `SonMap` or `SonList` (mutable or readable) as text. There are two families: **SON text**, which is lossless and carries explicit type markers where a value's type cannot be inferred, and **JSON**, which is for interchange with ordinary JSON tooling. Each can print on one line (compact) or indented (pretty).

Callers do not normally construct these classes. They pick a mode through the [`Son.SONPrinters`](../Son.java:31) enum and call `compact()` or `pretty()`.

## Key Components

- [`SonPrinter`](SonPrinter.java:13): The interface. `printMap(Iterable<? extends SonMapValue>, Writer)`, `printList(Iterable<? extends SonValue>, Writer)`, `String`-returning defaults for both, and `indention(int spaces)`. The static [`escapeStringAndDoubleQuote`](SonPrinter.java:15) handles string escaping for both printers.
- [`SonPrettyPrinter`](SonPrettyPrinter.java:38): Prints SON text. Constructed with `(oneLine, verbose)`.
- [`JSONPrettyPrinter`](JSONPrettyPrinter.java:24): Prints JSON. Constructed with the `SONPrinters` mode (which decides how non-JSON types are handled) and `compact`.

## How It Works

### Choosing a printer

| `Son.SONPrinters` | Class | Behavior |
|---|---|---|
| `SON` | `SonPrettyPrinter` | Explicit type marker only for types that need one |
| `SON_VERBOSE` | `SonPrettyPrinter` | Type marker on every value |
| `JSON_STRICT` | `JSONPrettyPrinter` | Throws `IllegalArgumentException("<TYPE> value seen!")` on any type that is not strict JSON |
| `JSON_LOSSY` | `JSONPrettyPrinter` | Silently skips entries whose type is not strict JSON |
| `JSON_EXTENDED` | `JSONPrettyPrinter` | Prints everything. Dates, UUIDs and byte arrays are written as quoted strings, and the other non-JSON numeric types as plain numbers |

Which types count as "strict JSON" is defined by [`SonType.isStrictlyJSON`](../SonType.java:214): `LONG`, `DOUBLE`, `STRING`, `BOOL`, `MAP`, `LIST` and `NULL`.

### SON text

A SON value is written bare when its type is the default for its syntax, and with a `type:` prefix when it is not ([`needsType`](SonPrettyPrinter.java:201)):

| Type | Bare (no prefix) | Needs prefix |
|---|---|---|
| `STRING`, `LONG`, `DOUBLE`, `BOOL`, `CHAR`, `NULL`, `MAP`, `LIST` | yes | no |
| `INT`, `FLOAT`, `BYTE`, `SHORT`, `BYTES`, `DATE`, `UUID` | no | yes |

Examples of compact output (the prefix names are `int`, `byte`, `short`, `float`, `bytes`, `utc`, `uuid`, from [`typeString`](SonPrettyPrinter.java:48)):

```
{"i":int:1,"l":2,"s":"x","b":byte:1,"d":1.5d,"f":float:1.5f,"t":utc:5,"y":bytes:3#AQI=,"n":null,"c":'z'}
```

Details visible in the output:

- A `LONG` prints as a plain number, a `DOUBLE` has a `d` suffix and a `FLOAT` has an `f` suffix. NaN and infinities are printed without a suffix.
- A `DATE` prints as epoch milliseconds, a `BYTES` value as `[signifier#]base64`, and a `CHAR` as a single-quoted character.
- `SON_VERBOSE` puts a prefix on every value, so it also adds `long:`, `string:`, `double:`, `char:`, `bool:`, `map:`, `list:` and `null:null`.

The output is designed to be re-read by the [`parser`](../parser/README.md). The `SonParserTest` round-trip tests print and re-parse large documents.

### JSON

[`JSONPrettyPrinter`](JSONPrettyPrinter.java:24) first asks [`isVisible`](JSONPrettyPrinter.java:55) whether each value should be printed, which is where `JSON_STRICT` throws and `JSON_LOSSY` skips. For a printed value:

| SON type | JSON output |
|---|---|
| `INT`, `BYTE`, `SHORT`, `LONG`, `FLOAT`, `DOUBLE`, `BOOL` | The number or boolean as written by Java |
| `STRING`, `CHAR` | A quoted, escaped string |
| `NULL` | `null` |
| `DATE` | A quoted string of the epoch milliseconds |
| `BYTES` | A quoted string `"<signifier>#<base64>"` (the signifier is always included) |
| `UUID` | A quoted string |
| `MAP`, `LIST` | Nested object or array |

Only `JSON_EXTENDED` reaches the non-JSON types, because `JSON_STRICT` and `JSON_LOSSY` stop at them first. The extended output cannot be read back to the original types: a date becomes a string, an `int` and a `long` are indistinguishable, and a `NaN` or infinity is written as a bare token, which is not valid JSON.

### Printing from the types

`toString()` on the mutable and readable maps and lists uses `Son.SONPrinters.SON.pretty()`, so logging one of them produces SON text.

## Tests

There is no printers-only test class. The `SON` and `SON_VERBOSE` printers are tested only through print-then-parse round trips:

- [`SonPrintParseTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonPrintParseTest.java): `testAll` parses `simplemap.son`, `simplelist.son` and `mapandlist.son`. For every map and list it prints with `SON.compact()`, `SON.pretty()`, `SON_VERBOSE.compact()` and `SON_VERBOSE.pretty()`, re-parses each result, and asserts `deepEquals`. `testGenerate` is `@Ignore`d.
- [`SonParserTest`](../../../../../../../src/test/java/com/terracottatech/tcson/parser/SonParserTest.java): `testParsePrintRoundTripOneMap` (every type, nested maps and lists, both `SON` and `SON_VERBOSE`), `testRoundTripChars`, `testRoundTripStrings`, `testRoundTripSpecialCharacters` (quotes, `\n`, `\r`, `\t`, `\b`, `\f`, backslash, a non-ASCII `\u02cb`), `testNanInfinity`, `testUUIDParse`, and the large-file round trips of `pokedex.json` (151 maps) and `xmas-recipes.json` (1617 maps).
- Not covered by any test: `JSON_STRICT`, `JSON_LOSSY` and `JSON_EXTENDED` (the only references are two commented-out lines in `SonParserTest`), so the JSON output rules above were confirmed by running the code, not by the test suite.

## Interactions & Dependencies

- **Dependencies**: The core API types (`Son`, `SonType`, `SonValue`, `SonMapValue`, `SonBytes`, `UTCMillisDate`). The printers only iterate; they work on any `Iterable` of values and do not care whether the source is mutable or readable.
- **Consumed By**: [`Son.SONPrinters`](../Son.java:31), every `toString()` in [`mutable`](../mutable/README.md) and [`reading`](../reading/README.md), the tests, and `terracotta-enterprise` `store/api`: `StoreMapImpl.toString(boolean)` and `StoreListImpl.toString(boolean)` call `Son.SONPrinters.SON_VERBOSE.printer(skipWhitespace)` on `liveMap()` / `liveList()`. `ComplexDataParser.KeyedCellCollectionWriter` writes that text, one record per line, and `TSONDatasetExport` / `TSONDatasetImport` in `store/import-export/api` use it as the TSON file format. No consumer uses the JSON printers.
- **Impact of changes**: The SON text format is the counterpart of the grammar in [`SonParserImpl.jj`](../../../../../javacc/SonParserImpl.jj). Changing a type marker or number suffix here without changing the grammar breaks round-trips. Because the store wrappers print with `SON_VERBOSE`, its exact text is visible to their users.
