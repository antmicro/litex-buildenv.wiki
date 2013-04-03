The HDMI2USB device has **two different** firmwares.

### >>>[Current prebuilt firmware](https://github.com/timvideos/HDMI2USB/tree/jahanzeb/release/R1/pre-build)<<<

![Firmware Diagram](https://docs.google.com/drawings/d/1P58VsKORP1Oz_vFs9JJhyA9552kZEnOq1pQ-ArjCa3g/pub?w=480&h=360)

## Cypress USB Chip Firmware

libusb fxload comes from https://github.com/pbatard/fxload
```
./fxload -vvv -t fx2 -D 1443:0007 -I uvc_bulk.hex
```

You should also be able to use http://www.makestuff.eu/wordpress/software/fx2tools/
```
./fx2loader --vidpid=1443:0007 uvc.hex ram
```

## Xilinx Spartan FPGA Firmware

Use impact to program the hdmi2usb_onboard.bit device to the FPGA.
