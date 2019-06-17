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
export CPU_VARIANT=lite
export PLATFORM=arty
export FIRMWARE=zephyr
export TARGET=base

./scripts/download-env.sh
```

The script will download and install Zephyr SDK (if not detected in the system) together with all necessary python modules.
The SDK will be installed in `zephyr_sdk` folder located under `build/arty_net_vexriscv.lite`.

**NOTE**: You need to select `CPU_VARIANT` for `vexriscv`. Supported values are:

* lite / lite+debug,
* standard / standard+debug,
* full / full+debug,
* linux.

### Enter the Build Environment and build Zephyr

Once the environemnt is configured, enter it and build the firmware:

```bash

source scripts/enter-env.sh
./scripts/build-zephyr.sh
```

Zephyr sources, available for further modification, will be downloaded to `third_party/zephyr/zephyr`.

The selected application (`shell_module` by default) will be built in `build/arty_net_vexriscv.lite/software/zephyr`.

You can select another sample by setting `ZEPHYR_APP` environment variable.
Before switching to another sample, clean the build directory:

```bash

rm -rf build/arty_net_vexriscv.lite/software/zephyr
ZEPHYR_APP=hello_world ./scripts/build-zephyr.sh
```

As a result you will find `firmware.bin` in the build directory.

