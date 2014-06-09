## Build libFPGAlink

```bash
# Install prerequisites:
sudo apt-get install \
  build-essential libreadline-dev libusb-1.0-0-dev python-yaml
wget -qO- http://makestuff.eu/bil | tar zxf -

# Fetch flcli/fx2loader
cd makestuff
./scripts/msgit.sh makestuff/common
cd apps
../scripts/msgit.sh makestuff/flcli
../scripts/msgit.sh makestuff/fx2loader

# Build flcli/fx2loader
cd flcli
make deps
cd ..

cd fx2loader
make deps
cd ..
```

## Set up udev

As root
```bash
cat > /etc/udev/rules.d/52-hdmi2usb.rules <<EOF
# Grant permission to makestuff usb devices.
ATTR{idVendor}=="1d50", MODE:="666"

# Grant permissions to hdmi2usb usb devices.
ATTR{idVendor}=="fb9a", MODE:="666"
EOF

udevadm control --reload-rules
```

## Load the firmware

```bash
git clone git://github.com/timvideos/HDMI2USB-firmware-prebuilt
```

### First Time
```bash
flcli=makestuff/apps/flcli/lin.x64/rel/flcli
fx2loader=makestuff/apps/fx2loader/lin.x64/rel/fx2loader

$flcli -v 1d50:602b:9994 -i 1443:0007
$flcli -v 1d50:602b:9994 -p J:D0D2D3D4:HDMI2USB-firmware-prebuilt/hdmi2usb.xsvf
$fx2loader -v 1d50:602b HDMI2USB-firmware-prebuilt/hdmi2usb.hex ram
```

### Second time

This requires the patch at https://github.com/makestuff/libusbwrap/pull/1

You may need to do `sudo modprobe -r uvcvideo`.

```bash
flcli=makestuff/apps/flcli/lin.x64/rel/flcli
fx2loader=makestuff/apps/fx2loader/lin.x64/rel/fx2loader

$flcli -v 1d50:602b:9994 -i fb9a:fb9a
$flcli -v 1d50:602b:9994 -p J:D0D2D3D4:HDMI2USB-firmware-prebuilt/hdmi2usb.xsvf
$fx2loader -v 1d50:602b HDMI2USB-firmware-prebuilt/hdmi2usb.hex ram
```
