Prerequs:

Install [[litex-buildenv|Bootstrap]] 
```
git clone https://github.com/timvideos/HDMI2USB-litex-firmware.git
cd HDMI2USB-litex-firmware
sudo scripts/download-env-root.sh
scripts/download-env.sh
```

Build:
```
export PLATFORM=opsis
source scripts/enter-env.sh
make gateware
make image
```
The built gateware will be in `build/opsis_hdmi2usb_lm32/gateware/`

test:
```
make flash
```
