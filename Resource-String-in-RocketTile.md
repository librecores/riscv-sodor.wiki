
in the June 2017 version of Rocket Chip.  This revision: 
https://github.com/freechipsproject/rocket-chip/tree/1f18a37f01f1034b501a7f4c2edaaffb292d7186
In / src / main / scala / rocket / RocketTiles.scala
There is a bunch of conversion, with things like:"ResourceBinding"
 a
        "d-tlb-size"           -> ofInt(d.nTLBEntries),
Which I don't entirely understand -- but it looks like it's part of building the Device Tree (ie, machine configuration string).  Is that right?
Here's more: 
```scala
val cpuDevice = new Device {
   def describe(resources: ResourceBindings): Description = {
     val block =  p(CacheBlockBytes)
     val m = if (rocketParams.core.mulDiv.nonEmpty) "m" else ""
     val a = if (rocketParams.core.useAtomics) "a" else ""
     val f = if (rocketParams.core.fpu.nonEmpty) "f" else ""
...
  ResourceBinding {
   Resource(cpuDevice, "reg").bind(ResourceInt(BigInt(hartid)))
   Resource(intcDevice, "reg").bind(ResourceInt(BigInt(hartid)))

   intNode.edgesIn.flatMap(_.source.sources).map { case s =>
     for (i <- s.range.start until s.range.end) {
      csrIntMap.lift(i).foreach { j =>
         s.resources.foreach { r =>
           r.bind(intcDevice, ResourceInt(j))
         }
       }
     }
   }
 }
```

it makes it easier and will not break tilelink as long as you conform to tilelink requirements like non-overlapping address and other assertions set up in tlmonitor
messing up with resource stuff should not break diplomacy
because generally the parameters you give to tilelink will be reused in "resource" stuff