This page provides step-by-step instructions on how to install or updating the [HDMI2USB-litex-firmware](https://github.com/timvideos/HDMI2USB-litex-firmware) from the [HDMI2USB prebuilt repository](https://github.com/timvideos/HDMI2USB-firmware-prebuilt) onto your Numato Opsis or Digilent Atlys board.

Currently this is only supported under Linux.

## Numato Opsis

 - @CarlFK to put instructions here

## Digilent Atlys

 - @CarlFK to put instructions here

## Solutions to common problems

 - @CarlFK to put instructions here


## Old Instructions

#### Quick Start Instructions

```
sudo add-apt-repository --yes --update ppa:timvideos/fpga-support
sudo apt install hdmi2usb-mode-switch  hdmi2usb-udev
git clone https://github.com/timvideos/HDMI2USB-firmware-prebuilt.git  
cd HDMI2USB-firmware-prebuilt/opsis/firmware/testing
hdmi2usb-modeswitch --flash-gateware flash.bin
```
