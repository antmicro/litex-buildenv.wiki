# Running Zephyr on LiteX

Currently LiteX+VexRiscv configuration is supported in mainstream Zephyr.

## Building Zephyr

LiteX Build Environment comes with a helper script that configures the environment and automatically builds sample applications shipped with Zephyr.

### Download and Configure the Build Environment

First, clone the LiteX Build Environment repository and set it up:

```bash
git clone https://github.com/timvideos/litex-buildenv.git
cd litex-buildenv

# configure target
export CPU=vexriscv
export CPU_VARIANT=full
export PLATFORM=arty
export FIRMWARE=zephyr
export TARGET=base

./scripts/download-env.sh
```

The script will download and install Zephyr SDK (if not detected in the system) together with all necessary python modules.
The SDK will be installed in `zephyr_sdk` folder located under `build/arty_base_vexriscv.full`.

### Enter the Build Environment and build Zephyr

Once the environment is configured, enter it and build the firmware:

```bash

source scripts/enter-env.sh
./scripts/build-zephyr.sh
```

Zephyr sources, available for further modification, will be downloaded to `third_party/zephyr/zephyr`.

The selected application (`shell_module` by default) will be built in `build/arty_base_vexriscv.full/software/zephyr`.

You can select another sample by setting `ZEPHYR_APP` environment variable.
Before switching to another sample, clean the build directory:

```bash

rm -rf build/arty_base_vexriscv.full/software/zephyr
ZEPHYR_APP=hello_world ./scripts/build-zephyr.sh
```

As a result you will find `firmware.bin` in the build directory.

## Preparing FPGA

Note: Steps in this section can be skipped if you are only interested in the simulation in Renode.

In order to build gateware for Arty board, you will need to have the Xilinx Vivado toolchain installed in your system.

Follow [the instructions on the LiteX BuildEnv Wiki](https://github.com/timvideos/litex-buildenv/wiki/Xilinx-Vivado) to download, install and get a license to Vivado.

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

As a result your FPGA will contain the LiteX+VexRiscv platform together with LiteX BIOS software.

The LiteX BIOS bootloader will be used in the next section to upload a binary with Zephyr image to the board.

