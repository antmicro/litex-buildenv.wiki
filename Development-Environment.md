## FPGA Tools

### Xilinx ISE Webpack

Version 14.2 of ISE has been used to develop the FPGA firmware. ISE is supported on both Windows and Linux. Download ISE from the Xilinx website, and select the free Webpack licence option when installing:

http://www.xilinx.com/support/download

### Diligent ADEPT

Download and install the Digilent ADEPT tools so that the FPGA can be programmed from Xilinx iMPACT.

http://www.digilentinc.com/Products/Detail.cfm?NavPath=2,66,828&Prod=ADEPT2

## Cypress FX2 Tools

### fxload
The fxload that comes with Ubuntu, Debian and Fedora does not support the -D VID:PID syntax. It is recommended that you use the one from git. You must have the development headers for libusb-1.0 installed.

```
$ git clone https://github.com/pbatard/fxload
$ cd fxload
$ make
$ sudo make install
```