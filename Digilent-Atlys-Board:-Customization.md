This step is **only required** if you need to "unbrick" a Digilent Atlys board which has been permanently programmed as a HDMI2USB device and has failed.

<br>
<br>
<br>
<br>

First find JP9 next to `USB PROG` connector. 
See image ![board top](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/board-top.jpg)

Turn over the board and look at the bottom of JP9
See image ![board bottom](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/board-bottom.jpg)

You need to break a track joining the two pads for JP9.
![Break Track Here](https://raw.githubusercontent.com/timvideos/HDMI2USB_History/master/release/R1/doc/break-track.png)

Solder a jumper onto the pads.

After following modifications use the listed process below;

1. Remove the JP9 jumper.
2. Turn on the power, the device should appear as an unconfigured Cypress chip
3. Program the Cypress chip EEPROM loading code.
4. Download new firmware into the EEPROM.
5. Put the JP9 jumper back on.
6. Power cycle the board.
