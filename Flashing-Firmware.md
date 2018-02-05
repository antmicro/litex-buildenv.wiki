This page provides step-by-step instructions on how to update the [HDMI2USB-litex-firmware](https://github.com/timvideos/HDMI2USB-litex-firmware) from the [HDMI2USB prebuilt repository](https://github.com/timvideos/HDMI2USB-firmware-prebuilt) onto your Numato Opsis or Digilent Atlys board.

Currently this is only supported under Linux.

## Numato Opsis

To upgrade the firmware to a stable version:

Install hdmi2usb-mode-switch and its dependencies.  
#### Debian Stretch

#### Ubuntu Xenial

> The version of `openocd` in `zesty` and earlier (0.9.0) does not include appropriate patches.  `artful` and later (0.10.0) is fine.

```
sudo apt --assume-yes install software-properties-common
sudo add-apt-repository --yes --update ppa:timvideos/fpga-support
sudo apt install hdmi2usb-mode-switch  
```
## Digilent Atlys
```
sudo apt install vizzini-dkms
```
Get the stable version:
```
wget https://raw.githubusercontent.com/timvideos/HDMI2USB-mode-switch/master/bin/download-prebuilt-firmware.py
python3 download-prebuilt-firmware.py --platform opsis
hdmi2usb-mode-switch -v --flash-image image-gateware+bios+firmware*.bin
```

## Solutions to common problems

[common-errors](https://github.com/timvideos/HDMI2USB-litex-firmware/blob/master/getting-started.md#common-errors)
