## https://github.com/timvideos/litex-buildenv/wiki

[The LiteX Build Environment](https://github.com/timvideos/litex-buildenv)
is a tool for easily developing
[LiteX](https://github.com/enjoy-digital/litex) based systems. It was
originally designed to make the [TimVideos' HDMI2USB](https://hdmi2usb.tv) easy
to develop, but has now expanded to support multiple projects.

These include;

 * [TimVideos' HDMI2USB.tv System - Hardware for recording conferences and user groups](https://hdmi2usb.tv)
 * [FuPy - Running MicroPython on FPGA based systems](https://fupy.github.io)
 * NeTV2 System
 * Others...

## Important Terminology

 * [[Gateware]] - The FPGA configuration.
 * [[Soft CPU]] - A CPU running inside the FPGA.
 * [[Firmware]] - The software running on the `soft CPU` inside the FPGA.

## Structure

![LiteX BuildEnv Structure Image](https://docs.google.com/drawings/d/e/2PACX-1vTBLRTHW08kZJ87Nm_y8IDuxZR4HsUBOnfgdy-dab_3jHS_gZWhlRJEip97BqlDZKKJ9Ij4F1_MJnaW/pub?w=1222&h=747)

## [[Boards]]

The LiteX Build Environment supports a
[large number of FPGA boards](https://docs.google.com/spreadsheets/d/1XTHfdYXuvwoYdPXm4M6qDA0D2fZCPy220-9q6qZpTw4/edit?usp=sharing), but not all boards can be used for
all projects.

## [[Firmware]]

 * [[HDMI2USB]] - The firmware currently used for the HDMI2USB project.
 * [[Bare Metal]] - Your own firmware running directly on the soft CPU in the FPGA.
 * [[Zephyr]] - Support for [Zephyr RTOS](https://www.zephyrproject.org/).
 * [[Linux]] - Support for Linux.

## [[Gateware]]

FIXME: Put stuff here.

## [[Environment]]

FIXME: Put stuff here.

## [[Applications]]

FIXME: Put stuff here.

![LiteX Application Relationship](https://docs.google.com/drawings/d/e/2PACX-1vTLVQXwkH3p5ZvN-7nIMxRXOyFEsg2x5_yrd3wREw3vaWr3Mc-_P7kfTbeQ--BN0k5VjQgxHchliyno/pub?w=1398&h=838)

## [[Other Topics]]

FIXME: Put stuff here.
