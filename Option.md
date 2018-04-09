# Description

Main purpose of `Option` is to allow the user to use a `match` statement to check Scala types and values.

Function may be defined in such a way that it returns a value at certain cases, whereas it does not in other cases. Scala mechanism to protect against errors caused by function not returning values is using the `get` method of `Map`. In this case, `get` returns a value of `abstract class Option`, which has two subclasses: `Some` and `None`.


# Examples

from `RocketTiles.scala`, lines: 17-18 & 20

```scala
    icache: Option[ICacheParams] = Some(ICacheParams()),
    dcache: Option[DCacheParams] = Some(DCacheParams()),
    ...
    btb: Option[BTBParams] = Some(BTBParams()),
```