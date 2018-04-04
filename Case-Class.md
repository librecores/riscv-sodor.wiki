# Description

A `case class` represents a special type of class in Scala with some additional features:
1. external access to the class parameters,
1. eliminates the need to use `new` when instantiating the class
1. automatically creates an `unapply` method that supplies access to all of the class Parameters,
1. cannot be subclassed from.

# Examples

From `RocketTiles.scala` line 15:

```scala
case class RocketTileParams(
    ...
```