
Shows parameterization system used in Sodor:

https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala
line 25 create a new "case class" called MasterConfig, and then add cases to it.  One case is ExtMem.  The ExtMem object is fetched from the MasterConfig case class via MasterConfig.ExtMem

MasterConfig is implicitly sent everywhere, 
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/memtotl.scala#L52

so, p(ExtMem) performs lookup, to return MasterConfig.. then use .Foo to get Foo value out of MasterConfig

Use to pass external mem values -- pass parameter -- ExtMem

hand parameters
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala#L41

mem to tile link:
line 32 -- define class, include an implicit, called "p" of type Parameters, which carries a case object with Parameters interface
https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/memtotl.scala#L52
use p(ExtMem) to extract the value needed -- p(ExtMem) extracts the object ExtMem, and then access its fields

ExtMem base address was changed between [past](https://github.com/librecores/riscv-sodor/blob/ba2a84e0ae995147dd2749fde350471454474a43/src/fpgatop/top.scala#L30) and [present](https://github.com/librecores/riscv-sodor/blob/fpga/src/fpgatop/top.scala#L32) 
