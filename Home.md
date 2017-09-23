Welcome to the riscv-sodor wiki!

[[Parameterization]]

### Code
Currently there are two development branches and my commits to either of them
- [master](https://github.com/librecores/riscv-sodor/commits/master?author=codelec)
- [fpga](https://github.com/librecores/riscv-sodor/commits/fpga?author=codelec)

Apart from the above main repository changes have also been to made to the following forked repositories
to get support for not supported features:
- [riscv-fesvr](https://github.com/codelec/riscv-fesvr)
- [glip](https://github.com/codelec/glip)

Pull request with following deliverables has already been merged upstream : https://github.com/ucb-bar/riscv-sodor/pull/23 
- priv1.10
- chisel3
- support for limited features of debug spec v0.13

### Deliverables
Completed
- priv1.10
- chisel3
- debug spec v0.13
- Tilelink integration (code reuse from rocket)
- Port to FPGA
- Microarchitecture diagrams

Not completed
- Support to detect misaligned address 
- Documentation along with comments to source

### Future work
1. Integrate glip into sodor on fpga to help establish a communication link with fesvr(x86)
2. Refactor source that was used to get support for sodor on fpga to make it more understandable as it is currently in a deep mess
2. Complete deliverables, pending tasks as listed above
3. Pull request for code not yet merged upstream i.e. tilelink,fpga related,documentation with microarchitecture diagrams
4. Get changes in riscv-fesvr upstream
5. Support for Open Soc Debug because otherwise its difficult to debug target especially if its running on fpga  

Detailed description about the key learnings and challenges would be available here https://codelec.github.io/  