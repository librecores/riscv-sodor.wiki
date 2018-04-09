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

## Options for Parameters with Defaults
When objects or functions have a lot of parameters, it can be tedious and error-prone to fully specify them all the time. In module 1, you were introduced to named arguments and parameter defaults. Sometimes, a parameter doesn't have a good default value. Option can be used with a default value of None in these situations.

**Example: Optional Reset**
The following shows a block that delays its input by one clock cycle. If resetValue = None, which is the default, the register will have no reset value and be initialized to garbage. This avoids the common but ugly case of using values outside the normal range to indicate "none", like using -1 as the reset value to indicate that this register is not reset.

In [ ]:
class DelayBy1(resetValue: Option[UInt] = None) extends Module {
    val io = IO(new Bundle {
        val in  = Input( UInt(16.W))
        val out = Output(UInt(16.W))
    })
    val reg = if (resetValue.isDefined) { // resetValue = Some(number)
        RegInit(resetValue.get)
    } else { //resetValue = None
        Reg(UInt())
    }
    reg := io.in
    io.out := reg
}

println(getVerilog(new DelayBy1))
println(getVerilog(new DelayBy1(Some(3.U)))) //adds a default for reset value, which is "3"

See: https://github.com/ucb-bar/generator-bootcamp/blob/464f6bd7d314a99af3aa74ff5be56da971dafc8b/3.1_parameters.ipynb
