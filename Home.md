Welcome to the riscv-sodor wiki!

### Code
Currently there are two development branches
- [master](https://github.com/librecores/riscv-sodor)
- [fpga](https://github.com/librecores/riscv-sodor/tree/fpga)

Apart from the above main repository changes have also been to made to the following forked repositories
to get support for not supported features:
- [riscv-fesvr](https://github.com/codelec/riscv-fesvr)
- [glip](https://github.com/codelec/glip)

### Current Feature Set
- priv1.10
- chisel3
- debug spec v0.13
- Tilelink integration (code reuse from rocket)
- Port to FPGA
- Microarchitecture diagrams
- Communicate between sodor on [pynq-z1](https://reference.digilentinc.com/reference/programmable-logic/pynq-z1/reference-manual) and fesvr(x86) using xsdb 

### Future Work / To-Do
1. Integrate glip into sodor on fpga to help establish a communication link with fesvr(x86) for use with [arty](https://reference.digilentinc.com/reference/programmable-logic/arty/reference-manual)
2. Refactor source that was used to get support for sodor on fpga to make it more understandable as it is currently in a deep mess
3. Documentation along with comments to source
4. Pull request for code not yet merged upstream i.e. tilelink,fpga related,documentation with microarchitecture diagrams
5. Get changes in riscv-fesvr upstream
6. Support for Open Soc Debug because otherwise its difficult to debug target especially if its running on fpga  
 
### Learning the Chisel Code
[[Chisel Learning Journey]]

[[Parameterization]]
