# Supported SoftCPUs

Currently the supported SoftCPUs are:

*   `lm32` -- a [LatticeMico32](https://en.wikipedia.org/wiki/LatticeMico32) soft core

*   `or1k` -- an [OpenRISC 1000](https://openrisc.io/or1k.html) soft core (see also [Open RISC on Wikipedia](https://en.wikipedia.org/wiki/OpenRISC))

and two [RISC V](https://en.wikipedia.org/wiki/RISC-V) based soft CPUs:

*   `riscv32` -- a [Small RISC V core by Clifford Wolf](https://github.com/cliffordwolf/picorv32), implementing the `rv32imc` instruction set (or configured subsets)

*   `vexriscv` -- an [FPGA Friendly RISC V core by SpinalHDL](https://github.com/SpinalHDL/VexRiscv), implementing the `rv32im` instruction set (hardware multiply optional)

(Of these two, the `vexriscv` is slightly better tested, but both are work in progress.)

The RISC V soft CPUs support `rv32i` on smaller FPGAs, and `rv32im` on larger FPGAs -- the `rv32im` adds hardware multiplication and division (see [RISC V ISA base and extensions on Wikipedia](https://en.wikipedia.org/wiki/RISC-V#ISA_base_and_extensions) for more detail).

# Soft CPUs

All LiteX SoCs need some type of CPU to operate correctly. Most use an "Soft CPU" embedded in the gateware for this purpose, but in some cases a host computer is used instead (for example this can be true in the PCIe card case).

## Working Soft CPUs

 * [[lm32]] - Lattice Mico 32
 * [[mor1k]] - Open RISC 1k

## Pending Soft CPUs

 * [[picrorv32]] - Small RISC-V

## To be added Soft CPU

 * [[VexRiscv]] - A FPGA friendly 32 bit RISC-V CPU implementation - (https://github.com/SpinalHDL/VexRiscv)
 * [[J-Core]] - SH2
