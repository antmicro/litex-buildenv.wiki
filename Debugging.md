Quickstart to debugging VexRiscv:

1. When you instantiate your CPU core, set a `cpu_variant` of `"debug"`:
```python
        SoCSDRAM.__init__(self, platform, clk_freq,
            cpu_type="vexriscv",
            cpu_variant="debug",
            **kwargs)
```
2. Ensure your device is available via some litex bridge (UART, Ethernet, or PCIe.)
3. Run `litex_server` to connect to it.
4. Run `vexriscv_debug`.
5. Build and run openocd:
```sh
git clone https://github.com/SpinalHDL/openocd_riscv.git
cd openocd_riscv
./bootstrap
./configure --enable-ftdi --enable-dummy
make
./src/openocd -c 'set VEXRISCV_YAML [path-to-litex]/litex/soc/cores/cpu/vexriscv/verilog/cpu0.yaml' -f tcl/target/vexriscv_sim.cfg
```
6. Connect gdb:
```sh
$ riscv64-unknown-elf-gdb -ex 'target remote localhost:3333' ./build/software/bios/bios.elf
```

Notes:

1. Currently resetting is a bit weird.  It's recommended to do `mon reset halt` followed by `mon resume`.  Other methods of resetting don't currently work.  This is actively being investigated, and a fix should be ready soon.
2. Breakpoints work, as long as they're in RAM.  That means that you can't add breakpoints in the bios, but you can add breakpoints in the firmware.
3. Occasionally the system locks up, and is generally unstable.  Occasionally Etherbone stops responding.  This is still being investigated.
4. It is possible to load code via gdb!  This is done via the "load" command.
5. 32-bit CSRs give you a 4x speedup in terms of network debugging performance.