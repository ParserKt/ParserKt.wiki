ParserKt have some `Pattern`s that have `private var` fields depend by their `read` implementation, thus could not be used among threads.

## Cannot be used concurrently

> Each thread must have own `Pattern` instance for listing below

+ `LazyPairedTrie.currentPath` [source](https://github.com/ParserKt/ParserKt/blob/master/parserkt-ext/src/commonMain/kotlin/org/parserkt/pat/ext/TriePatternMisc.kt#L24)
+ `GreedyPairedTrie._isEOS` [source](https://github.com/ParserKt/ParserKt/blob/master/parserkt-ext/src/commonMain/kotlin/org/parserkt/pat/ext/TriePatternMisc.kt#L40)

## Cannot be mutated in lifetime

> `Pattern`s with mutable state and should not be changed during instance's lifetime (give-in-constructor only)

+ `TriePattern.reverseMap` [source](https://github.com/ParserKt/ParserKt/blob/master/src/commonMain/kotlin/org/parserkt/pat/complex/TriePattern.kt#L39)
