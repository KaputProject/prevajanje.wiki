## Razvijalci

- Klonirajte [repozitorij](https://github.com/KaputProject/prevajanje)
- Odprite v Intellij IDEA ali podobnem IDE
- Zaženite sinhronizacijo z gradle
- Navigirajte do datoteke `src/Main.kt`
- V funkciji main, ki trenutno vsebuje primer uporabe, ki ga lahko prilagodite svojim potrebam.

Primer trenutne main metode:
```kotlin
val code11 = """
    let a = 1
    let b = 2
    fun "hmmm"(a, b) {
        console a
        console (b + a)
    }
    
    console b
""".trimIndent()

val lexer = Lexer(code11)
val tokens = lexer.tokenize().toMutableList()


// Izpis tokenov
var index = 0
for (token in tokens) {
    println(index.toString() + " " + token)
    index++
}

val evaluator = Evaluator2(tokens)
val featList = evaluator.program().values.toList()

val geoJson = Features(featList).toGeoJson()
println(geoJson)
```
