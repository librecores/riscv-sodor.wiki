### Lazy `val` in Scala

Sometimes you might want to let the system sort out how things should be initialized late in the run, after other things have been computed already. This can be achieved by making your `val` definitions lazy. If you prefix a `val` definition with a `lazy` modifier, the initializing expression on the right-hand side will **only be evaluated at the time** the `val` **is used** (which can be long after the system was initialized and after other computation has completed, such as computation that figured out how you want to initialize the value).

For an example, define an object `Demo` with a `val` as follows:

```scala
object Demo {
  val x = { println("initializing x"); "done" }
}
```
Now, first refer to `Demo`, then to `Demo.x`:

```scala
>Demo
initializing x
res3: Demo.type = Demo$@2129a843
Chapter 20 · Abstract Members
>Demo.x
res4: String = done
```
As you can see, the moment you use `Demo`, its `x` field becomes initialized.

The initialization of `x` forms part of the initialization of Demo. The situation changes, however, if you define the `x` field to be lazy:
```scala
object Demo {
    lazy val x = { println("initializing x"); "done" }
}
defined object Demo
> Demo
res5: Demo.type = Demo$@5b1769c
> Demo.x
initializing x
res6: String = done
```

Now, initializing Demo does not involve initializing `x`. The initialization of `x` will be deferred until the first time `x` is used. This is similar to the situation where `x` is defined as a parameterless method, using a `def`. However, unlike a `def`, a `lazy val` is **never evaluated more than once**. In fact, after the first evaluation of a `lazy val` the result of the evaluation is stored, to be reused when the same `val` is used subsequently.

Looking at this example, it seems that objects like `Demo` themselves behave like `lazy val`s, in that they are also initialized on demand, the first time they are used. This is correct. In fact an object definition can be seen as a shorthand for the definition of a `lazy val` with an anonymous class that describes the object’s contents.

More detailed explanation of `lazy val` usage in Scala examples may be found [here](https://www.scala-exercises.org/scala_tutorial/lazy_evaluation).

### LazyModule
LazyModules leverage the Lazy val concept, extending it to Chisel Modules.  The reason is that the parameterization system needs to do computation before it figures out the interface to a particular module.  For example the interface to RocketTile changes dramatically based on what parameter choices are made.  The Diplomacy system is responsible for figuring out the interfaces.  So, it needs to run for a bit before initializing RocketTile..  but..  the scala language needs a place holder, that is created when the language initializes!  Hence, LazyModule splits things into two pieces.  Once piece is the placeholder class, that initializes when the program starts.. and the second piece is an internal module that initializes after Diplomacy has figured out its interface.

`LazyModule` is an abstract class of `rocket-chip` whose complete code is contained in `LazyModule.scala` found [here](https://github.com/freechipsproject/rocket-chip/blob/master/src/main/scala/diplomacy/LazyModule.scala)

**`LazyModule` represents the base for [`diplomacy`](Diplomacy) and cake pattern, as this abstract class is a module generator that allows postponed (*lazy*) module elaboration [3].**

Classes children of `LazyModule` are classes that are instantiated only when they are accessed for the first time.

Here are examples found in `RocketTile.scala`:

```scala
val rocket = LazyModule(new RocketTile(rtp, hartid)) // @L158
~
val xing = LazyModule(new IntXing(3)) // @L173
~
val intXbar = LazyModule(new IntXbar) // @L176
~
lazy val module = new LazyModuleImp(this) { // @L183
```

## Point of Lazy Modules in Rocket Chip

The point of making modules "lazy" (read: "not instantiated until accessed for the first time") is to allow the Diplomacy and TileLink to negotiate during the elaboration phase about creating interfaces between those modules.  The modules are written in a generic way.  Separately, a user will choose parameters, such as which features to include.  Then during the elaboration phase, Diplomacy and TileLink "calculate" exactly what is needed for communication between those modules, given the configuration chosen, and instantiate the modules with the appropriate interface.

RocketTile is a LazyModule, the actual implementation is instantiated [here](https://github.com/freechipsproject/rocket-chip/blob/20a88768560ca810c0dbe79f1a33604268d921c7/src/main/scala/tile/RocketTile.scala#L95)

RocketTile uses [Diplomacy](https://github.com/librecores/riscv-sodor/wiki/Diplomacy)

### References

1. M. Odersky, *Programming in Scala*
1. K. Bhimani, *[Updates to Sodor](https://codelec.github.io/gsoc/gsoc3/)*
3. W. Song, *[Notes for Rocket-Chip](https://github.com/cnrv/rocket-chip-read/)*