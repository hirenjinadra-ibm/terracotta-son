# Parser (`com.terracottatech.tcson.parser`, grammars in `src/main/javacc`)

## Overview

This component turns **text into SON values**. It has two JavaCC grammars:

1. [`SonParserImpl.jj`](../../../../../javacc/SonParserImpl.jj) parses SON text and plain JSON into `MutableSonMap` / `MutableSonList` / `MutableSonValue`. Its generated class is `com.terracottatech.tcson.parser.SonParserImpl`.
2. [`SonQueryParser.jj`](../../../../../javacc/SonQueryParser.jj) parses dot-notation paths such as `a.b.[0]` into a list of `FieldReference` steps. Its generated class is `com.terracottatech.tcson.parser.query.SonQueryParser`. The [`query` package](../query/README.md) uses it.

The `.java` files in this package are only the **hand-written support code**. The parsers themselves, plus `ParseException`, `Token`, `TokenMgrException`, `SimpleCharStream` and the token manager for each grammar, are **generated at build time** into `target/generated-sources/javacc` by `ph-javacc-maven-plugin`. They are not checked in, and checkstyle suppresses them ([`config/checkstyle-suppressions.xml`](../../../../../../../config/checkstyle-suppressions.xml)). Edit the `.jj` files, never the generated output.

Users do not call `SonParserImpl` directly. They use the public wrapper [`SonParser`](../SonParser.java:18), obtained from [`Son.parser()`](../Son.java:99).

## Key Components

- [`SonParser`](../SonParser.java:18) (root package): The facade over `SonParserImpl`. Entry points: [`map()`](../SonParser.java:37), [`list()`](../SonParser.java:33), [`son()`](../SonParser.java:41) (any single value), [`stream()`](../SonParser.java:45) (a lazy `Stream` of consecutive values), [`tc()`](../SonParser.java:79) and `use(String | Reader)` ([line 83](../SonParser.java:83)) to point the parser at new input.
- [`ParserSupport`](ParserSupport.java:13): Helpers called from the grammar actions. [`unescapeQuoted`](ParserSupport.java:15) strips the surrounding quotes and processes escapes (`\n`, `\r`, `\b`, `\t`, `\f`, `\uXXXX`, and any other escaped character taken literally), and [`parseB64`](ParserSupport.java:105) decodes base64. `unescapeUnquoted` and `parseArraySpec` exist but are not called by the grammars.
- [`FieldReference`](FieldReference.java:17): One step of a dot path. Its `Type` ([line 175](FieldReference.java:175)) is `MAP` (a field name, via [`MapReference`](FieldReference.java:18)), `ARRAY` (one or more [`ArraySlice`](FieldReference.java:52) wrapped in an [`ArraySpec`](FieldReference.java:113)) or `WILD` (`[]`). It is produced by the query grammar and consumed by `SonDotTraversal`.
- [`SonParserImpl.jj`](../../../../../javacc/SonParserImpl.jj) and [`SonQueryParser.jj`](../../../../../javacc/SonQueryParser.jj): The grammars.

## How It Works

### SON/JSON text grammar

The keywords and the typed-value tokens (`int :`, `uuid :`, `true`, and so on) are case-insensitive (`TOKEN [IGNORE_CASE]` blocks). `//` and `#` start a comment that runs to the end of the line. The top-level productions are:

| Production | Used by | Behavior |
|---|---|---|
| [`sonNext`](../../../../../javacc/SonParserImpl.jj:552) | `son()`, `stream()` | One `sonValue()`, or `null` at EOF |
| [`nextMap`](../../../../../javacc/SonParserImpl.jj:563) | `map()` | One `sonMap()`, or `null` at EOF |
| [`nextList`](../../../../../javacc/SonParserImpl.jj:574) | `list()` | One `sonList()`, or `null` at EOF |
| [`nextTC`](../../../../../javacc/SonParserImpl.jj:585) | `tc()` | Calls `sonValue()`, exactly like `sonNext` |

None of them requires end of input, so **text after the first value is ignored** (`{"a":1} garbage` parses as `{"a":1}`). `stream()` is how several concatenated values are read. A duplicate key in a map literal is not an error; the later value wins.

#### Value forms

[`sonValue`](../../../../../javacc/SonParserImpl.jj:382) accepts the forms below. Anything not in the "bare" column needs an explicit `type : value` prefix, which is the same text the SON printer writes.

| SON type | Written as | Notes |
|---|---|---|
| `LONG` | `5`, `5L`, `long : 5` | A bare integer is a `LONG`, not an `INT` |
| `INT` | `int : 5` | |
| `SHORT` | `short : 5` | |
| `BYTE` | `byte : 5` | |
| `DOUBLE` | `1.5`, `1.5d`, `double : 1.5` | A bare decimal is a `DOUBLE` |
| `FLOAT` | `1.5f`, `float : 1.5` | |
| `STRING` | `"text"`, `string : "text"` | Double quotes only |
| `CHAR` | `'x'`, `char : 'x'` | One character in single quotes |
| `BOOL` | `true`, `false`, `bool : true` | See the `T` / `F` quirk below |
| `NULL` | `null`, `null : null` | |
| `DATE` | `utc : 1580000000000` | Epoch milliseconds |
| `UUID` | `uuid : 123e4567-e89b-12d3-a456-426614174000` | Hex digits may be upper or lower case |
| `BYTES` | `bytes : AQI=`, `bytes : 3#AQI=` | Base64, with an optional numeric signifier before `#` |
| `LIST` | `[ v, v, ... ]`, `list : [ ... ]` | |
| `MAP` | `{ "k": v, ... }`, `map : { ... }` | Keys may use double quotes, single quotes or a single-character literal. Values may **not** be single-quoted strings |

Every type printed by [`printers`](../printers/README.md) in SON mode can be parsed back by this grammar, which the `SonParserTest` and `SonPrintParseTest` round-trip tests rely on.

### Dot-query grammar

[`dotSpec`](../../../../../javacc/SonQueryParser.jj:72) is a leading optional `.`, then steps separated by `.`, then EOF. A step is a bare name (`[a-zA-Z][a-zA-Z0-9_]*`), a double-quoted name (`"my key"`), `[]` (wildcard), `[ "name" ]`, or an index list such as `[0]`, `[-1]`, `[1,3]` and `[0:2]`. See the [`query` README](../query/README.md) for how the steps are evaluated.

```
 text ──► SonQueryParser.dotSpec() ──► List<FieldReference> ──► SonDotTraversal.matches(...)
```

### Build integration

```
src/main/javacc/*.jj ──(ph-javacc-maven-plugin, generate-sources)──► target/generated-sources/javacc/**
                                                                             │
                                                      compiled together with src/main/java
```

The plugin is configured in [`pom.xml`](../../../../../../../pom.xml:39) with the output directory `${project.build.directory}/generated-sources/javacc`. Because the build uses `-Xlint:all -Werror`, any change to a grammar that makes the generated code emit a javac warning will fail the build.

## Gotchas

These were confirmed by running the code. They are documented here, not changed.

- **`tc()` is the same as `son()`.** `nextTC` calls `sonValue()`. The `tcValue`, `tcList` and `tcMap` productions ([line 408](../../../../../javacc/SonParserImpl.jj:408)) exist, but nothing reaches them.
- **A bare `F` is not usable as a boolean.** `T` parses as `true`, but `F` is also the float-suffix keyword (`KW_FLOAT_SIGNIFIER`), which is declared first, so `[F]` and `{"a":F}` throw `ParseException`. Use `false`.
- **`Nan` does not parse.** The grammar's `SPECIAL_FLOATS` token spells it `Nan`, which the lexer accepts, but `Double.parseDouble("Nan")` then throws `NumberFormatException`. The printer writes `NaN` (via `Double.toString`), and `NaN` **does** parse, so printed output still round-trips. `Infinity` and `-Infinity` parse.
- **Lexical errors are unchecked.** A character the lexer cannot tokenize (for example `@`) throws `TokenMgrException`, which extends `RuntimeException`, while grammar errors throw the checked `ParseException`. `stream()` wraps a `ParseException` in a `RuntimeException`.
- **Empty input** gives `null` from `map()`, `list()`, `son()` and `tc()`.

## Tests

`mvn -Dtest=SonParserTest,SonQueryNotationTest,SonPrintParseTest test`. `SonParserTest` takes about 25 seconds.

- [`SonParserTest`](../../../../../../../src/test/java/com/terracottatech/tcson/parser/SonParserTest.java) (13 tests): calls the generated `SonParserImpl` productions `sonList`, `sonMap` and `sonValue` directly for the typed forms (for example `[ int : 10 ]`, `list: [ ... ]`, `map: { 'foo' : int : 10 }`, and one case per value type in `testSimpleValues`), and the `SonParser` facade for the rest. It also covers escapes in strings and keys, NaN and infinities, UUIDs, `death.tcson`, 151 maps from `pokedex.json`, 1617 maps from `xmas-recipes.json`, and `testLargeStringsAndByteArrays` (strings and base64 byte arrays of 2^i - 1 bytes for i from 0 to 24, parsed inline and also read back from a file of line-delimited `{"$key":long:2,"$cells":map:{...}}` records, the deprecated field names of the `terracotta-enterprise` TSON format, whose current names are `key` and `cells`). A failure reports the random seed.
- [`SonQueryNotationTest`](../../../../../../../src/test/java/com/terracottatech/tcson/parser/query/SonQueryNotationTest.java) (5 tests): drives the generated `SonQueryParser` productions `angleStep`, `simpleStep`, `stringStep` and `dotSpec` and checks the resulting `FieldReference` fields for names, `[]`, `[10]`, `[1:-1]`, `[ 13, 1:10 ]`, `.foo.[0:1].[4]` and `[some list].[]`. It also asserts that `some list.[]` is a `ParseException`.
- [`SonPrintParseTest`](../../../../../../../src/test/java/com/terracottatech/tcson/SonPrintParseTest.java): parses the three `.son` resources with `stream()` and checks the print and re-parse round trip.
- Not covered by any test: `tc()` (and so its equivalence with `son()`), the `F` boolean quirk, the `Nan` spelling, trailing text after the first value, and `TokenMgrException`.

## Interactions & Dependencies

- **Dependencies**: [`mutable`](../mutable/README.md) (the grammar builds `MutableSonMapImpl`, `MutableSonListImpl` and `MutableSonValue`), the core types `SonType`, `SonBytes` and `UTCMillisDate`, and the JavaCC runtime classes generated into this package. No runtime library dependency.
- **Consumed By**: [`SonParser`](../SonParser.java:18) and [`Son.parser()`](../Son.java:99), the [`query`](../query/README.md) package (`SonDotParser` uses the generated `SonQueryParser` and `FieldReference`), and `terracotta-enterprise` `store/api` (`ComplexDataParser`, `StoreMap` and `StoreList` parse text with `Son.parser()`).
- **Impact of changes**: The grammar is the inverse of [`SonPrettyPrinter`](../printers/SonPrettyPrinter.java:38). Changing token spellings, number suffixes or type prefixes in one without the other breaks round-trips. A new `SonType` needs a production in `sonValue`, a printer case, and a writer case in `SonType`.
