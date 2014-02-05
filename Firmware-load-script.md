Script to get and load the firmware. 

```
#!/bin/bash -ex
# fl.sh - Firmware Load

wget -N https://github.com/jahanzeb/HDMI2USB/raw/master/release/R2/pre-build/hdmi2usb_mjpeg.bit
wget -N https://github.com/jahanzeb/HDMI2USB/raw/master/release/R2/pre-build/hdmi2usb_mjpeg.hex

djtgcfg init -d Atlys
djtgcfg prog -d Atlys -i 0 -f \
    hdmi2usb_mjpeg.bit

./libusbx/examples/fxload -vvv -t fx2 -d 1443:0007 -I \
    hdmi2usb_mjpeg.hex

# grab 2 pngs - 2 becuase my cam often gives garbage on the first frame
mplayer -tv device=/dev/video1 tv://  -frames 2 -vo png
echo camorama -d /dev/video1

```