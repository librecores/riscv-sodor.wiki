# Introduction

The LazyModule and Mixins are the basis underneath Cake Pattern.  What Cake does is make “twins” -- an outer twin and an inner twin..  In the June 2017 version we discuss here, there is also a “bundle”

Here, we're using a non-standard term "twin" because we need an easy name, when talking about these things.  And they always have to be in pairs.. so “twin” is a natural word to use.. `Module` is too overloaded, used in many different ways, so is `Implementation`, and it’s awkward language.. `twin` is intuitive.

Okay.. so the twins are used in an inheritance graph -- the inheritance is the mixin mechanism..
Here’s some code:
class RocketTile(val rocketParams: RocketTileParams, val hartid: Int)(implicit p: Parameters) extends BaseTile(rocketParams)(p)
    with HasLazyRoCC  // implies CanHaveSharedFPU with CanHavePTW with HasHellaCache
    with CanHaveScratchpad { // implies CanHavePTW with HasHellaCache with HasICacheFrontend

So, HasLazyRoCC is a cake outer twin, and CanHaveScratchpad is also an outer twin
RocketTile itself, is also an outer twin!

These twins being mixed-in, is how circuit code gets placed inside a RocketTile.
Here’s one path through the code:
trait HasLazyRoCC extends CanHaveSharedFPU with CanHavePTW with HasTileLinkMasterPort {
This mixes in three more outer twins.  One of them is CanHavePTW:
trait CanHavePTW extends HasHellaCache {
Which mixes in yet another outer twin: HasHellaCache:
trait HasHellaCache extends HasTileLinkMasterPort with HasTileParameters {
This time, the mixed-in twins are just Rocket plumbing -- they’re not circuit related..
BUT, inside HasHellaCache is this:
 val dcache = HellaCache(hartid, tileParams.dcache.get.nMSHRs == 0, findScratchpadFromICache _)

This is where an actual circuit is created!
So, that is how a cache gets included inside RocketTile.
Separately, that cache has to be wired up..

This wiring happens back inside RocketTile:
  dcachePorts += core.io.dmem

And that’s how the cake pattern works..
We’re created a diagram of the code:
http://dev1.intensivate.com:8080/intensivate/?https=0#G1w5LD3RJFXGNl2pRhaX_F-cp3cP_5GdMW

This shows the cake pattern linkages -- the double lined boxes with sharp edges are outer twins
The doubled line boxes with rounded corners are inner twins
And the rounded corner single line boxes are actual circuit instantiation code.

So, each arrow corresponds one-to-one with “extends” or “with” keyword
The red arrows are for outer twins inheritance
The thin black arrows are for inner twin inheritance.

Make sense?

This diagram provides quick navigation of the code, to find the spot that you need to modify -- so if you’re in RocketTile and see “dcache.something” then you can look in the diagram, and find “val dcache = “ and then you know where the code for dcache is.

And if you’re thinking about making a change, you can look at the diagram and see what will have to be changed, and then go straight to those spots, then fix up the diagram after.



# Scala

A very basic, step-by-step, introduction (with plenty of examples) to the Scala Cake Pattern is given [here](http://www.warski.org/blog/2014/02/using-scala-traits-as-modules-or-the-thin-cake-pattern/).

# Chisel

A brief explanation of a design that uses Cake Pattern and an example in Chisel are given [here](https://github.com/cnrv/rocket-chip-read/blob/master/other/cake_pattern.md).

# References

[1] Adam Warski, *[Using Scala traits as modules](http://www.warski.org/blog/2014/02/using-scala-traits-as-modules-or-the-thin-cake-pattern/)*, 2014
[2] Wei Song, *[Cake pattern](https://github.com/cnrv/rocket-chip-read/blob/master/other/cake_pattern.md)*, 2017