
Shows parameterization system used in Sodor:

Sodor uses a global SodorConfiguration class to pass parameters around implicitly.

For example:
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala
line 25 creates a new "case class" called MasterConfig, and then adds cases to it.  One case is ExtMem.  The ExtMem object is extracted from the MasterConfig case class by the syntax: MasterConfig.ExtMem

MasterConfig is sent implicitly:
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/memtotl.scala#L24
shows the definition of a class that has an implicit "conf" of type SodorConfiguration and an implicit "p" of type Parameters: "(implicit conf: SodorConfiguration, p: Parameters)"

The "implicit" means you don't have to pass that parameter, instead the compiler searches the code, and assigns a value to the parameter that way.  It searches to find the first definition of an object with the same type as the parameter, and that's the one bound to the parameter.  "Implicit" means you pass the object just by defining the object someplace else in the code.

On line 28: 
class WithZynqAdapter extends Config((site, here, up) => {

and line 32:
  case ExtMem => MasterConfig(base= 0x10000000L, size= 0x10000000L, beatBytes= 4, idBits= 4)

An object of type Config is defined, so the implicit can now find this WithZynqAdapter object and match to it.  Inside this object, the case ExtMem is also defined.  It's given concrete values.  Now, when a class is declared whose constructor takes an implicit parameter, and that parameter's type matches to "Config" and that class declaration has "WithZyncAdapter" in its scope, then any objects created from that class will receive a WithZyncAdapter object, and can use "ExtMem" to extract "MasterConfig(base= 0x10000000L, size= 0x10000000L, beatBytes= 4, idBits= 4)" from that parameter.

As an example, consider the mem to tile link file:
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/memtotl.scala#L24

it has "(implicit conf: SodorConfiguration, p: Parameters)"


line  -- define class, include an implicit, called "p" of type Parameters, which carries a case object with Parameters interface
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/memtotl.scala#L52
use p(ExtMem) to extract the value needed -- p(ExtMem) extracts the object ExtMem, and then access its fields

ExtMem base address was changed between [past](https://github.com/librecores/riscv-sodor/blob/ba2a84e0ae995147dd2749fde350471454474a43/src/fpgatop/top.scala#L30) and [present](https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala#L32) 


Then, to get the value out of the 
so, p(ExtMem) performs lookup, to return MasterConfig.. then use .Foo to get Foo value out of MasterConfig

Use to pass external mem values -- pass parameter -- ExtMem

hand parameters
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala#L41
