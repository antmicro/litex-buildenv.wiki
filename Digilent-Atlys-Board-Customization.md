Digilent Atlys uses [Cypress EZ-USB FX2LP](http://www.cypress.com/?id=193) for FPGA configuration and other communication through Digilent Adept or Xilinx impact. Cypress EZ-USB is a microcontroller based USB peripheral controller. It can be configured as any USB peripheral the configuration required for this purpose is stored in EEPROM. If this configuration is not available in EEPROM or EEPROM is not connected to EZ-USB It boots as Cypress Vendor specific device. This Vendor specific device/driver can be used to reprogram the EEPROM connected with EZ-USB. Or it can also be used to reprogram RAM of EZ-USB to define it as any USB device. More information on booting process is given in Section 3 of [EZ-USB Technical Reference Manual](http://www.cypress.com/?docID=27095)

The Digilent needs a slight modification so that it can be HDMI2USB.

First find JP9 next to Digilent USB connector. 
See image ![board top](https://raw.github.com/timvideos/HDMI2USB/jahanzeb/release/R1/doc/board-top.jpg)

Turn over the board and look at the bottom of JP9
See image ![board bottom](https://raw.github.com/timvideos/HDMI2USB/jahanzeb/release/R1/doc/board-bottom.jpg)

You need to break a track joining the two pads for JP9.
![Break Track Here](https://raw.github.com/timvideos/HDMI2USB/jahanzeb/release/R1/doc/break-track.png)

Solder a jumper onto the pads.