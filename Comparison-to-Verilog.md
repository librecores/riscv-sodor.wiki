
| Verilog | Example in Verilog | Chisel | Example in Chisel |
|---|---|---|---|
| create a module | `module full_adder (a, b, y);`<br/>`...`<br/>`endmodule` | Scala class definition | `class FullAdder(...) extends Module {`<br/>`...`<br/>`}` |
| input/output ports | `input a, b;`<br/>`output z;` | create interfaces within a `Bundle` | `val io = IO(new Bundle {`<br/>`val a = Input(...)`<br/>`val b = Input(...)`<br/>`val y = Output(...)`<br/>`})` |
| specify synchronous logic | `always @ (posedge clk);` | operation performed **when**<br/>the condition is true | `when (condition) { expression }` |