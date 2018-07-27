Quickstart to debugging VexRiscv:

1. When you instantiate your CPU core, set a `cpu_variant` of `"debug"` and register the debug bus on Wishbone:
```python
        SoCSDRAM.__init__(self, platform, clk_freq,
            cpu_type="vexriscv",
            cpu_variant="debug",
            **kwargs)
        self.register_mem("vexriscv_debug", "0xf00f0000", self.cpu_or_bridge.debug_bus, 0x10)
```
2. Ensure your device is available via some litex bridge (UART, Ethernet, or PCIe.)
3. Run `litex_server` to connect to it.  This is the same bridge used to access CSRs, so verify that it works.
4. Build and run `openocd`:
```sh
git clone https://github.com/SpinalHDL/openocd_riscv.git
cd openocd_riscv
wget https://raw.githubusercontent.com/m-labs/VexRiscv-verilog/master/cpu0.yaml
./bootstrap
./configure --enable-dummy
make
./src/openocd -c 'interface dummy' \
              -c 'adapter_khz 1' \
              -c 'jtag newtap fpga_spinal cpu -irlen 4' \
              -c 'target create fpga_spinal.cpu0 vexriscv -endian little -chain-position fpga_spinal.cpu -dbgbase 0xF00F0000'
              -c 'vexriscv cpuConfigFile cpu0.yaml' \
              -c 'vexriscv networkProtocol etherbone'
```
6. Connect gdb:
```sh
riscv64-unknown-elf-gdb -ex 'target remote localhost:3333' ./build/software/bios/bios.elf
```

Notes:

1. Breakpoints work, as long as they're in RAM.  That means that you can't add breakpoints in the bios, but you can add breakpoints in the firmware.
2. Watchpoints don't work.  Yet.
3. It should be more stable now!  If it crashes, that's a bug.
4. It is possible to load code via gdb!  This is done via the "load" command.
5. You can reset the board with "mon reset halt" followed by "continue".