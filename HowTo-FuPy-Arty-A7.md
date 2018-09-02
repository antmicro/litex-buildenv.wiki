# Arty A7 Setup

This how-to guide is for people who want to get started running MicroPython on a Digilent Arty A7 FPGA board.

By the end of this guide you will have a MicroPython REPL running on the board's FPGA.

You will need:

* A laptop running Linux, or a Linux VM
* A Digilent Art A7 board
* A micro USB cable

This guide will show you how to;

* Configure the FPGA to run a "[[Soft CPU]]"
* Load a [[MicroPython]] interpreter onto the configured FPGA 
* Use the [[MicroPython]] REPL from your laptop

This guide was sourced from Ewen McNeill's [blog post](https://ewen.mcneill.gen.nz/blog/entry/2018-01-17-fupy-fpga-micropython-on-mimas-v2-and-arty-a7/).

All shell commands in this guide use `bash`

## 1. Configure USB Connection

First we need to configure how we connect with the device by creating some rules for [`udev`](https://wiki.debian.org/udev):

```bash
git clone https://github.com/timvideos/HDMI2USB-mode-switch.git
cd HDMI2USB-mode-switch/udev
make install
make reload
```

Next we ensure that your user has permission to access the relevant device files:

```bash
sudo adduser $USER video
sudo adduser $USER dialout
sudo reboot
```

## 2. Download the Build Environment

Next we download and setup the build environment. This environment contains the tools that we need to build the gateware + firmware and load them onto the FPGA.

```bash
git clone https://github.com/timvideos/litex-buildenv.git
cd litex-buildenv/

# Build targets
CPU=lm32  # Soft CPU artictecture
PLATFORM=arty  # Target platform
FIRMWARE=micropython
TARGET=base
export CPU PLATFORM TARGET FIRMWARE

# Download dependencies for the build envrionment
./scripts/download-env.sh
```

Once the download is done you can enter your build environment. You will want to do this every time you use the litex build tools.

```bash
CPU=lm32
PLATFORM=arty
TARGET=base
FIRMWARE=micropython
export CPU PLATFORM TARGET FIRMWARE

source scripts/enter-env.sh
```

The Arty S7 board requires some proprietary tools to configure the FPGA gateware.

For this getting-started guide we will be using a prebuilt gateware config file, so you don't need to download the Xilinx toolkit at this point.

To customise your own gateware you will need the [Xilinx ISE WebPACK synthesis tool](http://ewen.mcneill.gen.nz/blog/entry/2017-03-06-numato-mimas-v2-from-linux/) installed and reachable from `/opt/Xilinx`. We won't do that for this guide. Instead, let's download the prebuilt gateware config:

```bash
sudo apt install subversion
# Download the prebuilt gateware file
./scripts/download-prebuilt.sh
make firmware-cmd  # This is a kludge to fix file paths in the downloaded image
```
If you see segmentation faults and `dmesg` shows that you have vsyscall issues, add `vsyscall=emulate` to your linux CMDLINE and reboot.

## 3. Loading the Board

Now we can load the prebuilt gateware onto the board. Use your micro USB to connect your laptop to the board. The 'send' and 'receive' lights near the board's USB ports should flash yellow when you type.

To load the gateware:

```bash
make gateware-load
```

Next we will build the MicroPython firmware and load it onto the soft CPU:

```bash
./scripts/build-micropython.sh
make firmware-load
```

Hit the enter key, you should see a `BIOS>` prompt. To initialise the MicroPython REPL, run:

```
serialboot
```
