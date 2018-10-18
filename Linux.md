# Running Linux on LiteX

For Linux support an FPGA must have some type of large dynamic ram such as SDRAM, DDR, DDR2, DDR3, LP-DDR, etc.

[LiteX Linux Support Random Notes Google Doc](https://docs.google.com/document/d/1GfWKjrcfA27qbF8F9EtvRP5mzsaBjRzADfZTb5H8irw/edit)

# Linux Patches Upstreaming

Litex requires a set of openrisc linux patches available at https://github.com/timvideos/linux-litex.  These ultimately need to go upstream.  The patches include:

* EVBAR support `arch/openrisc` Supporting kernel not loaded at `0x0`
* Bootvector `arch/openrisc` Support not booting from the openrisc default `0x100`
* LiteUart driver `drivers` 
* LiteEth driver `drivers`
* LitexInfo driver `drivers`