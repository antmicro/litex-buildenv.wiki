<br>
<br>
<br>
<br>

**Using the "fxload" command on Linux system Digilent Atlys Board Customization can be skipped.**

<br>
<br>
<br>
<br>

Digilent Atlys uses [Cypress EZ-USB FX2LP](http://www.cypress.com/?id=193) for FPGA configuration and other communication through Digilent Adept or Xilinx impact. Cypress EZ-USB is a microcontroller based USB peripheral controller. It can be configured as any USB peripheral the configuration required for this purpose is stored in EEPROM. If this configuration is not available in EEPROM or EEPROM is not connected to EZ-USB It boots as Cypress Vendor specific device. This Vendor specific device/driver can be used to reprogram the EEPROM connected with EZ-USB. Or it can also be used to reprogram RAM of EZ-USB to define it as any USB device. More information on booting process is given in Section 3 of [EZ-USB Technical Reference Manual](http://www.cypress.com/?docID=27095)

The Digilent needs a slight modification so that it can be HDMI2USB.

First find JP9 next to Digilent USB connector. 
See image ![board top](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/board-top.jpg)

Turn over the board and look at the bottom of JP9
See image ![board bottom](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/board-bottom.jpg)

You need to break a track joining the two pads for JP9.
![Break Track Here](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/break-track.png)

Solder a jumper onto the pads.

After following modifications use the listed process to configure Digilent Atlys as HDMI2USB

1. Plug in power to board with JP9 jumpered.
2. Plug the USB cable into the computer, the device should appear as a Diglient device
3. Program the FPGA EEPROM
4. Turn off the power.
5. Remove the JP9 jumper.
6. Turn on the power, the device should appear as an unconfigured Cypress chip
7. Program the Cypress chip.
8. Remove the USB cable.
9. Plug the USB cable back into the computer, the device should appear as a UVC Camera.
