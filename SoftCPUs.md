# Supported SoftCPUs

Currently the supported SoftCPUs are:

*   `lm32` -- a [LatticeMico32](https://en.wikipedia.org/wiki/LatticeMico32) soft core

*   `or1k` -- an [OpenRISC 1000](https://openrisc.io/or1k.html) soft core (see also [Open RISC on Wikipedia](https://en.wikipedia.org/wiki/OpenRISC))

and two [RISC V](https://en.wikipedia.org/wiki/RISC-V) based soft CPUs:

*   `riscv32`

*   `vexriscv`

(Of these two, the `vexriscv` is slightly better tested, but both are work in progress.)

The RISC V soft CPUs support `rv32i` on smaller FPGAs, and `rv32im` on larger FPGAs -- the `rv32im` adds hardware multiplication and division (see [RISC V ISA base and extensions on Wikipedia](https://en.wikipedia.org/wiki/RISC-V#ISA_base_and_extensions) for more detail).