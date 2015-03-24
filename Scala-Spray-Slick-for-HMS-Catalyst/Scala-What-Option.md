# Option

## An abstract class with two subclasses
### Some - When a value is present
### None - When no value is present

## Takes a type parameter T - Option[T]
## Type-safe way to handle missing fields without null checks

```Scala
val someString:Option[String] = Some("some string")
val noString:Option[String] = None //There's no string
```

[Prev](Scala-What-Code-Style.md) [Next](Scala-What-Code-Style-Fold.md)
