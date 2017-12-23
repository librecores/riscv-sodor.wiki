Chisel is an open-source hardware construction language developed at UC Berkeley that supports advanced hardware design using highly parameterized generators and layered domain-specific hardware languages.

### Dependencies Installation

Please make sure to have installed the following:
1. [Java](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
1. [Scala Build Tool](http://www.scala-sbt.org/)
1. [Verilator](https://www.veripool.org/wiki/verilator)

As the official release of Verilator is outdated at this moment, please also make sure to have installed tools needed for building from source, such as: `git`, `make`, `autoconf`, `g++`, `flex`, `bison`.

Exact instructions to install Chisel3 are provided at the the [original repo](https://github.com/freechipsproject/chisel3#installation), so only comments concerning the selected OS will be provided here. On that very same page, please scroll to the installation instructions for [(Ubuntu-like) Linux](https://github.com/freechipsproject/chisel3#ubuntu-like-linux) and follow them. Don't get confused because those instructions mention Firrtl - as we are building from the release branch of Chisel3, the required `jar` is taken care of by `sbt`, so just ignore that part for now.

### Chisel Tutorial Set-up

The steps to obtain the current release of the tutorial are provided at the [Chisel3 Tutorial](https://github.com/ucb-bar/chisel-tutorial#getting-the-repo) repository and just briefly repeated here:

```
$ git clone https://github.com/ucb-bar/chisel-tutorial.git
$ cd chisel-tutorial
$ git fetch origin
$ git checkout release
```

### Testing Your System

Once the dependencies have been successfully installed and the tutorial repository obtained, please test if everything is fine, running (remaining inside the directory `chisel-tutorial`):

```scala
$ sbt run
```

That step is supposed to generate and test a simple block `(Hello)` that always outputs the number 42 (its value in hexadecimal being 0x2a). You should see `[success]` on the last line of output (from `sbt`) and `PASSED` on the line before indicating the block passed the testcase, as follows:

```
[info] Running hello.Hello 
[info] [0.011] Elaborating design...
[info] [0.270] Done elaborating.
Total FIRRTL Compile Time: 2238.9 ms
Total FIRRTL Compile Time: 27.6 ms
End of dependency graph
Circuit state created
[info] [0.010] SEED 1514026331022
test Hello Success: 1 tests passed in 6 cycles taking 0.036811 seconds
[info] [0.017] RAN 1 CYCLES PASSED
[success] Total time: 90 s, completed Dec 23, 2017 11:52:15 AM
```

Since this is the first time you are this, `sbt` will automatically download the appropriate versions of Chisel3 and Scala and cache them (usually in `~/.ivy2)`. That's why this first run might take a while.

### Next Steps

Please take a moment to comment the steps above if you've bumped into problems. Kindly use [[User Experiences]] section to let us know what went wrong so that we can improve the explanations. Of course, even if all the steps went fine and you would like to share a thought, please do. Finally, if you are happy with everything, please proceed to [[Chisel Introductory Examples]] or take a look at the comprehensive list of Chisel [[Documentation]].