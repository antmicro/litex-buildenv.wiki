The Atlys board includes a USB-UART bridge(Exar XR21V1410) which allows serial communication between FPGA and Host. The driver provided by Exar is outdated and does not work on newer Linux Kernel.
Driver compatible with latest linux kernel can be found [here](https://github.com/shenki/exar-uart-driver).

Download driver
```bash
git clone https://github.com/shenki/exar-uart-driver.git
```
To install first remove old driver. Disconnect the USB-UART if it is already connected.
```bash
sudo rmmod cdc-acm
sudo rmmod vizzini
sudo modprobe -r usbserial
```

Install Drivers
```bash
cd exar-uart-driver
sudo modprobe usbserial
sudo insmod ./vizzini.ko
```

Connect the UART-USB bridge. The device should enumerated as dev/ttyUSBx.

To check whether the driver is successfully installed:
```bash
dmesg | grep -i tty
```
Ouput
```bash
......
[10118.569307] vizzini 3-2.3:1.0: ttyUSB0: XR21v14x usb uart device
.....
```