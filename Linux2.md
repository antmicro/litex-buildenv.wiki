# Running Linux on LiteX

LiteX Build Environment currently supports running Linux on:
* mork1kx
* vexriscv
    * using the upstream kernel (without any litex-specific drivers, uart provided by SBI emulation in VexRiscv's emulator)
    * using a patched buildroot 5.0.13 kernel provided by linux-on-litex-vexriscv (with litex-specific drivers)

## Building Linux (the upstream version)

LiteX Build Environment comes with a helper script that configures the environment and automatically clones and builds Linux.

### Download and Configure the Build Environment

First, clone the LiteX Build Environment repository and set it up:

```bash
git clone https://github.com/timvideos/litex-buildenv.git
cd litex-buildenv

# configure target
export CPU=vexriscv
export CPU_VARIANT=linux
export PLATFORM=arty
export FIRMWARE=linux

./scripts/download-env.sh
```

### Enter the Build Environment and build Linux

Follow [the instructions in this section](https://github.com/timvideos/litex-buildenv/wiki/HowTo-LCA2018-FPGA-Miniconf#download--setup-udev-rules) to setup `udev` rules needed to enable access to the USB device.

NOTE: If you have linux sources already cloned you can point to them by setting `LINUX_GITLOCAL` to avoid (time & hard drive space consuming) cloning.

Once udev rules are set up and the environment is configured, enter it and build the firmware:
```bash

source scripts/enter-env.sh
./scripts/build-linux.sh
```

Linux sources, available for further modification, will be cloned to `third_party/linux`.

The pre-built rootfs and DTS files will be downloaded to `build/arty_net_vexriscv.linux/software/linux`.

## Building the bitstream and flashing the FPGA

*Note: Steps in this section can be skipped if you are only interested in simulation in Renode.*

In order to build the gateware for an Arty board, you will need to have the Xilinx Vivado toolchain installed in your system.

Follow [the instructions on the LiteX BuildEnv Wiki](https://github.com/timvideos/litex-buildenv/wiki/Xilinx-Vivado) to download, install and get a license for Vivado.

### Building the gateware

Execute the following command to build the gateware:

```bash

make gateware
```

Note that the above operation might take a while.

### Loading the gateware onto the FPGA

Once you have a synthesized gateware, load it onto the FPGA with:

```bash

make gateware-load
```

As a result your FPGA will contain the LiteX+VexRiscv platform preloaded with the LiteX BIOS bootloader.

## Running Linux

### Simulation in Renode

Execute the following command to start the simulation in Renode:

```bash

./scripts/build-renode.sh
```

This will generate startup scripts for Renode based on your current LiteX configuration and start the simulation. As a result two windows will be opened.

The monitor, used to control the simulation:

![Monitor](screen_shots/litex_linux_monitor.png)

And a UART analyzer displaying messages printed by the software and allowing to interact with the Linux shell:

![UART](screen_shots/litex_linux_uart.png)

For more information on simulating LiteX in Renode (including advanced usage) see [the Renode page on the LiteX BuildEnv wiki](https://github.com/timvideos/litex-buildenv/wiki/Renode).

### Running on Arty Board

Execute the following command:

```bash

make firmware-load
```

This will start an `flterm` tool that connects to the board using `/dev/ttyUSB` and uploads the binary via the `serialboot` option in LiteX BIOS.

Now, press the red `reset` button on the board to reset the CPU, reboot LiteX BIOS and start the process of uploading the Linux image, rootfs file, DTS file and VexRiscv's emulator.

Finally, you should see the prompt of Linux shell:
