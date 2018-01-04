This page provides step-by-step instructions on how to install or updating the [HDMI2USB-litex-firmware](https://github.com/timvideos/HDMI2USB-litex-firmware) from the [HDMI2USB prebuilt repository](https://github.com/timvideos/HDMI2USB-firmware-prebuilt) onto your Numato Opsis or Digilent Atlys board.

Currently this is only supported under Linux.

## Numato Opsis

To upgrade the firmware to a stable version:

Install hdmi2usb-mode-switch and its dependencies.  
#### Debian Stretch

#### Ubuntu Xenial
```
sudo apt --assume-yes install software-properties-common
sudo add-apt-repository --yes --update ppa:timvideos/fpga-support
sudo apt install hdmi2usb-mode-switch  hdmi2usb-udev
sudo apt install openocd
```
Get the stable version:
```
sudo apt install subversion 
wget https://raw.githubusercontent.com/timvideos/HDMI2USB-mode-switch/master/download-hdmi2usb-firmware.sh
chmod u+x download-hdmi2usb-firmware.sh
PLATFORM=opsis TRACK=stable ./download-hdmi2usb-firmware.sh
cd firmware/opsis/stable
```
```
@mithro - what should be here?

Get the board into (what state?)
hdmi2usb-mode-switch --mode serial
lsusb sould show: ID 2a19:5442  ??

serial mode ??,
 --flash-gateware will change it to jtag. (i think)
```
flash:
```
hdmi2usb-mode-switch --flash-gateware image-gateware+bios+firmware.bin
```

## Digilent Atlys

 - @CarlFK to put instructions here

## Solutions to common problems

[common-errors](https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/getting-started.md#common-errors)

## Various notes from other Instructions

source /home/juser/HDMI2USB-litex-firmware/scripts/enter-env.sh

```
sudo add-apt-repository --yes --update ppa:timvideos/fpga-support
sudo apt install hdmi2usb-mode-switch  hdmi2usb-udev
git clone https://github.com/timvideos/HDMI2USB-firmware-prebuilt.git  
cd HDMI2USB-firmware-prebuilt/opsis/firmware/testing
hdmi2usb-modeswitch --flash-gateware flash.bin
```
