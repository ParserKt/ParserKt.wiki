Recommended order for reading source:

- [parserkt-util](https://github.com/ParserKt/ParserKt/tree/master/parserkt-util/src/commonMain/kotlin/org/parserkt/util)
  - CommonDefs: `typealias` like `typealias Cnt = Int`, and other misc helper
  - AnyBy&RecDetect: Misc helper for `kotlin.Any` value and `abstract class RecursionDetect`
  - ArrangeModel: `Sized`, `Slice`, `Tuple`
  - FoldModel: `EffectFold`, `ConvertFold`, and `JoinFold`, `asList`, `asString`...
  - TextPreety: for `PreetyAny`, `Preety.Doc`, etc.
  - NumOps: `IntOps`, `LongOps`, ...
  - RangeMap: Map-like collection with `get(N): T` and `set(ExclusiveRange<N>, T)`
  - Trie: Map-like collection for `a/b/c` pathes
