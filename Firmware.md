### >>>[Current prebuilt firmware](https://github.com/timvideos/HDMI2USB/tree/jahanzeb/release/R1/pre-build)<<<

There are multiple ways to program the board; select from the below;

 * I just want to use the device - Entirely Open Source
 * I just want to use the device - Digilent Tools
 * I'm using the Xilinx development environment

The HDMI2USB device has **two different** firmware, one for the FPGA and one for the Cypress FPGA chip.


![Firmware Diagram](https://docs.google.com/drawings/d/1P58VsKORP1Oz_vFs9JJhyA9552kZEnOq1pQ-ArjCa3g/pub?w=480&h=360)

# General Process
 * Step 0 - Connect up and power on the Digilent board
 * *Step 1 - Flash the Cypress FX2 chip with firmware suitable for flashing the FPGA*<sup>1</sup> 
 * Step 2 - Flash the Xilinx Spartan-6 FPGA with HDMI2USB firmware
 * Step 3 - Flash the Cypress FX2 chip with HDMI2USB firmware *(nothing happens until you complete the following steps)*
 * Step 4 - Pull USB plug out of the computer, plug the USB plug back into the computer, the HDMI2USB device should appear.

<sup>1</sup>: *This step is not needed if using the Digilent tools.*

# I just want to use the device - Digilent Tools

To use this method you must have the [Adept 2.XX.XX Utilities](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,66,828&Prod=ADEPT2) installed and [Adept 2.XX.XX Runtime](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,66,828&Prod=ADEPT2) installed.

### Stage 1 - Program the Xilinx FPGA chip

 * Step 1 - Plug the power from your power pack into the POWER port.
 * Step 2 - Plug the micro-USB cable from your computer into the PROG port.
 * Step 3 - Run `djtgcfg enum`, output should be as follows;
```bash
$ djtgcfg enum
No devices found
$
```
 * Step 4 - Toggle the POWER switch to the ON position
 * Step 5 - Run `djtcfg enum`, output should be as follows; If it doesn't, see the [[Troubleshooting Digilent Adept tools]] section
```bash
$ djtgcfg enum
Found 1 device(s)

Device: Atlys
    Product Name:   Atlys
    User Name:      Atlys
    Serial Number:  210178440327
$
```
 * Step 6 - Run `djtcfg init -d Atlys`, output should be as follows; If it doesn't, see the [[Troubleshooting Digilent Adept tools]] section
```bash
$ djtgcfg init -d Atlys
Initializing scan chain...
Found Device ID: 44008093

Found 1 device(s):
    Device 0: XC6SLX45
```
 * Step 7 - Run `djcfg prog -d Atlys -i 0 -f hdmi2usb.bit`, output should be as follows; If it doesn't, see the [[Troubleshooting Digilent Adept tools]] section
```bash
$ djtgcfg prog -d Atlys -i 0 -f hdmi2usb.bit 
Programming device. Do not touch your board. This may take a few minutes...
Programming succeeded.
$
```
 * Step 8 - The DONE light near the red RESET button should light up. 

You have now completed Stage 1 - continue to Stage 2 to program the Cypress FX2 chip.

### Stage 2 - Programming the Cypress FX2 chip using `fxload`

**WARNING: The version of fxload that comes with Ubuntu/Debian is too old***

You can download `fxload` from https://github.com/pbatard/fxload or you can use a prebuilt version found at the same location as the prebuild hdmi2usb firmware.

 * Step 1 - Check your `fxload` binary is new enough;

**Too old**
```bash
$ fxload -V
Jun  3 2010 (development)
$
```

**Okay***
```bash
$ ./fxload -V
Mar 12 2013 (development)
$
```

 * Step 2 - Load the Cypress chip with the firmware using `./fxload -vvv -t fx2 -D 1443:0007 -I uvc_bulk.hex`. **This command will appear to return instantly!**

 * Step 3 - Unplug the USB micro-cable connected to PROG. **DO NOT DISCONNECT THE POWER**

 * Step 4 - Plug the USB micro-cable back into the PROG port.

 * Step 5 - Check your kernel logs via `dmesg` to see if the device is found. It should look something like;
```bash
$ dmesg
....
[2248378.275226] USB Video Class driver (1.1.1)
[2248383.716221] usb 2-1.2.2: USB disconnect, device number 8
[2248386.504681] usb 2-1.2.2: new high-speed USB device number 9 using ehci_hcd
[2248386.616200] uvcvideo: Found UVC 1.00 device HDMI2USB (fb9a:fb9a)
[2248386.616463] uvcvideo: UVC non compliance - GET_DEF(PROBE) not supported. Enabling workaround.
[2248386.617060] cdc_acm 2-1.2.2:1.2: This device cannot do calls on its own. It is not a modem.
[2248386.617078] cdc_acm: probe of 2-1.2.2:1.2 failed with error -22
```

 * Step 6 - Use the device as required. 
    * See [[Viewing]] for how to view the output on Linux.
    * See [[Cabling]] for how to connect the cables to the device.











```
./fxload -vvv -t fx2 -D 1443:0007 -I uvc_bulk.hex
```
Note: the fxload version that ships with Ubuntu, Debian and possibly other Linux distributions (0.0.20081013-1) does not support the `-D` syntax as above.

You should also be able to use http://www.makestuff.eu/wordpress/software/fx2tools/
```
./fx2loader --vidpid=1443:0007 uvc.hex ram
```

Once programmed, you'll need to unplug the USB and plug it back in for the computer to see the new UVC camera device.

**!!!WARNING!!! - Only program to RAM.** Programming to Flash/EEPROM will cause you to lose the ability to program to the FPGA permanently!

Once you program the Cypress Firmware you will be unable to program the FPGA without a power cycle.














 <sup>1</sup> - You are programming the FX2 chip which runs the PROG port on the board. This means that you won't be able to reprogram the FPGA until power-cycle the FPGA board.

## Xilinx Spartan FPGA Firmware

Use impact to program the hdmi2usb_onboard.bit device to the FPGA.

Impact must be installed, along with the [Digilent ADEPT tools](http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,66,828&Prod=ADEPT2). To avoid having to use the Impact GUI, the following script can be used https://gist.github.com/shenki/5387626

```
impact -batch download.cmd
```

## Cypress USB Chip Firmware