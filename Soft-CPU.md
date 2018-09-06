All LiteX SoCs need some type of CPU to operate correctly. Most use an "Soft CPU" embedded in the gateware for this purpose, but in some cases a host computer is used instead (for example this can be true in the PCIe card case).

## Supported Soft CPUs

Currently the supported Soft CPUs are:

*   [`lm32`](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu/lm32) -- a [LatticeMico32](https://en.wikipedia.org/wiki/LatticeMico32) soft core (with an optional [`minimal` variant](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu/lm32/verilog/config_minimal))

*   [`or1k`](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu/mor1kx) -- an [OpenRISC 1000](https://openrisc.io/or1k.html) soft core (see also [Open RISC on Wikipedia](https://en.wikipedia.org/wiki/OpenRISC))

The `lm32` is the better tested of the two (and also can be configured to be a smaller CPU core).

## Pending Soft CPUs

Two [RISC V](https://en.wikipedia.org/wiki/RISC-V) based soft CPUs:

*   [`picorv32`](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu/picorv32) -- a [Small RISC V core by Clifford Wolf](https://github.com/cliffordwolf/picorv32), implementing the `rv32imc` instruction set (or configured subsets)

*   [`vexriscv`](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu/vexriscv) -- an [FPGA Friendly RISC V core by SpinalHDL](https://github.com/SpinalHDL/VexRiscv), implementing the `rv32im` instruction set (hardware multiply optional)

(Of these two, the `vexriscv` is slightly better tested, but both are work in progress.)

The RISC V soft CPUs support `rv32i` on smaller FPGAs, and `rv32im` on larger FPGAs -- the `rv32im` adds hardware multiplication and division (see [RISC V ISA base and extensions on Wikipedia](https://en.wikipedia.org/wiki/RISC-V#ISA_base_and_extensions) for more detail).

## Other possible Soft CPUs to consider

 * [J-Core Open Processor](http://j-core.org/) -- a [Hitachi SuperH](https://en.wikipedia.org/wiki/SuperH) instruction set clean room implementation

 * [`darkrisc`](https://github.com/darklife/darkriscv) -- a work in progress minimal RISC V instruction set CPU, implementing *most of* `rv32i`

## LiteX CPU cores

The [LiteX CPU core definitions](https://github.com/enjoy-digital/litex/tree/master/litex/soc/cores/cpu) are the definitive list of possibly supported CPUs, but some additional support may be needed in the `litex-buildenv` in order to actually use some of those CPU cores.
# SoftCPU options

 * lm32 - [LatticeMico32](https://github.com/m-labs/lm32)
   - Currently supported under MiSoC
   - Not upstream Linux, very old Linux port
   - Upstream GCC
   - Upstream Binutils
   - No current new activity

 * [mor1k - OpenRISC](https://github.com/openrisc/mor1kx)
   - Currently supported under MiSoC
   - Upstream Linux
   - No upstream GCC. Needs clean room reimplementation.
   - Upstream Binutils
   - (maybe) Upstream clang?
   - Reasonable amount of activity.

 * ???? - RISC-V
   - [picorv32](https://github.com/cliffordwolf/picorv32/)
   - [VexRiscv](https://github.com/SpinalHDL/VexRiscv)
   - Unknown Linux?
   - Upstream GCC
   - Upstream Binutils
   - Lots of current activity

 * J2 - J-Core / SH2
   - Is the implementation any good?
   - Some upstream Linux
   - Some upstream GCC
   - Some upstream Binutils?
   - Some activity? 

 * ZPU - 
   - Is the implementation any good?  
   - Unknown Linux
   - Unknown upstream GCC
   - Unknown upstream Binutils
   - Not much activity
  
