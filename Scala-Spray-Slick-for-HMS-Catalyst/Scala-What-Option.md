# Functional Programming with Option[T]

### Type-safe way to handle missing fields without null checks

## An abstract class with two subclasses
### Some - When a value is present
### None - When no value is present

### Takes a type parameter T

```Scala
val someString:Option[String] = Some("some string")
val noString:Option[String] = None 
```

[Prev](Scala-What-Code-Style.md) [Next](Scala-What-Code-Style-Fold.md)
