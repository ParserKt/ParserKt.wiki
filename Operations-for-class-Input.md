> See [InputModel.kt](https://github.com/ParserKt/ParserKt/blob/master/src/commonMain/kotlin/org/parserkt/InputModel.kt), inputs are just `Feed` with `ErrorListener` (and here `CharInput` is `SourceLocated`)

`Input`/`CharInput` can be created directly like `Input(feed)`

If you want to run certain action when char consumed, use `CharInput(feed).OnItem { op(it) }`

There are overloads for `fun inputOf`:
+ `(String, file: String)`
+ `(Reader, file: String)` (JVM only)
+ `(Iterator)`, `(Iterable)`
+ `(vararg items)`

## Error with `sourceLoc`

```kotlin
typealias Cnt = Int

// file:line:column #position
data class SourceLocation(val file: String, var line: Cnt, var column: Cnt, var position: Cnt)

interface SourceLocated { val sourceLoc: SourceLocation }
```

All feeds have optional (`feed as? SomeExtension`) fields: `sourceLoc`, `tag`, `error(mesage)`

where `tag` means `sourceLoc?.tag`, standard `file:line:column` tag for IDEs

> when invoking `error` on non-`ErrorListener` like raw `SliceFeed`, `IllegalStateException` will be thrown with `message`

## More EOL couting methods

Plesase override `CharInput.eol: Char` and `CharInput.isCRLF`, see [source](https://github.com/ParserKt/ParserKt/blob/master/src/commonMain/kotlin/org/parserkt/InputModel.kt#L50)

e.g. char input for `CR` line-ending

```kotlin
class CharInputCR(feed: Feed<Char>, file: String): CharInput(feed, line) {
  override val isCRLF = false
  override val eol = '\r'
}
```

## Filter input

When creating "delegate" for existing `Input` instance from `Feed`, use `FilterInput(parent, feed)`

`FilterInput` will inherit error handler from `parent`

