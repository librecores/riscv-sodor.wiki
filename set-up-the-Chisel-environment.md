## Setting up to do the tutorial problems

Chisel is an open-source hardware construction language developed at UC Berkeley that supports advanced hardware design using highly parameterized generators and layered domain-specific hardware languages.

### Getting the Repo

`$ git clone git@bitbucket.org:intensivate/developer_resources.git`

### Executing Chisel

Testing Your System
Please make sure you have the VM installed before you execute the below commands

`$ cd chisel-tutorial/hello`

`$ make`

This will generate and test a simple block `(Hello)` that always outputs the number 42. You should see `[success]` on the last line of output (from sbt) and `PASSED` on the line before indicating the block passed the testcase. If you are doing this for the first time, sbt will automatically download the appropriate versions of Chisel and Scala and cache them `(usually in ~/.ivy2)`.

### Manual Execution

The make file above automatically invokes sbt and uses Chisel's C backend to generate a C emulator and run the testcase. Now do the steps mannually:

`$ sbt "run Hello --backend c --compile --test --genHarness"`

To generate a waveform (Hello.vcd) of the testcase execution:

`$ sbt "run Hello --backend c --compile --test --genHarness --vcd"`

To generate Verilog instead of a C emulator:

`$ sbt "run Hello --backend v --genHarness"`

### Get started with Tutorial Exercises

This tutorial contains a number of exercise problems. The wiki page lists the recommended ones. The rest are included in the repository only as helpful examples.

The exercises are in (/problems) and each contains a comment that indicates where to complete its functionality. If you get stuck, you can compare your work with sample solutions contained in (/solutions).
To get started:

`$ cd problems
$ sbt`

(To speed things up, we will keep sbt running.)
The Mux2 example should already work. Try

`> run Mux2 --backend c --targetDir ../emulator --compile --test --genHarness`

Now, you can instantiate a module with `val foo = Module(new Bar())`. modify Mux4 to do this then run:

`> run Mux4 --backend c --targetDir ../emulator --compile --test --genHarness`

You can conditionally update a value without an explicit mux by using when `(cond) { foo := bar }`

`> run Counter --backend c --targetDir ../emulator --compile --test --genHarness`

You're now ready to go down the [list of recommended problems](https://github.com/librecores/riscv-sodor/wiki/Chisel-hands-on).