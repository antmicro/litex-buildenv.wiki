Script to get and load the firmware. 

'''
#!/bin/bash -ex
# fl.sh - Firmware Load

wget -N https://github.com/jahanzeb/HDMI2USB/raw/master/release/R2/pre-build/hdmi2usb.bit
wget -N https://github.com/jahanzeb/HDMI2USB/raw/master/release/R2/pre-build/hdmi2usb.hex

djtgcfg init -d Atlys
djtgcfg prog -d Atlys -i 0 -f \
    hdmi2usb.bit

./libusbx/examples/fxload -vvv -t fx2 -d 1443:0007 -I \
    ./HDMI2USB/development/Phase2/cypress/uvc+cdc/hdmi2usb.hex

echo camorama -d /dev/video1
'''