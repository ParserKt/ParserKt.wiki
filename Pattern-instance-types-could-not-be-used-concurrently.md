ParserKt have some `Pattern`s that have `private var` fields depend by their `read` implementation, thus could not be used among threads.

