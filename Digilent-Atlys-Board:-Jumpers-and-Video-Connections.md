The important parts of the Digilent Atlys boards are;

#### Top edge of the board

 * `PGOOD LED` - Green LED right under the power switch.
 * `HDMI Output 0` - Labelled J2, found just right of the power switch and left of the audio jacks.
 * `HDMI In 0` - Labelled J3, found between the audio and Ethernet port
 * `JP8` - Found next to the HDMI In 0
 * `JP6 & JP7` - Found just below JP8 next to each other. They are also labelled SCL and SDA, but the labels are quite hard to read.

#### Right edge of the board

 * `JP12` - Found next to the VHDCI connector
 * `DONE Led` - Found between the RESET switch and the VHDCI connector

#### Bottom edge of the board

 * `HDMI Output 1` - A small HDMI-D connector on the underside of the PCB in the lower left corner.
 * `JP3` - Also labelled with 5V0 found next to the PMOD header.
 * `JP2` - This header is suppose to be labelled JP2 but is not. It is only labeled SCL and SDA.

#### Left edge of the board

 * `JP5` - Next to that
 * `HDMI In 1` - Labeled J1, found under the USB UART bridge
 * `JP4` - Roughly between `HDMI In 1` and the `UART Port`
 * `UART Port` - A micro USB Port labelled UART
 * `JP11` - Found just below the full size USB port
 * `JP9` - Between the PROG Micro USB Port and the full size USB port
 * `PROG Port` - A micro USB Port labelled PROG

## Notes

 * `PGOOD LED` - This LED must be lit green for anything to work. If it does not light up green then your Atlys board has probably been damaged.

 * `JP12` must have a jumper connecting to either the 3V3 or 2V5 side. If no jumper is connected, the FPGA *will not boot*. From the Digilent Atlys manual;

> Always keep JP12 loaded (either on 3.3V or 2.5V). If JP12 is not loaded, bank 2 of the FPGA is not supplied, and neither are the pull-ups for CCLK, DONE, PROGRAM_B and INIT_B. The FPGA is held in the Reset state, so it is not seen in the JTAG chain, neither can be programmed from the serial FLASH.

 * `JP11` is used to disable the FPGA from loading the configuration from the onboard SPI flash. This header may *not* be populated on your board. During normal operation this should *not* have a jumper on it. This jumper is only needed when loading the HDMI2USB firmware onto the board **permanently** for the **first time**. From the Digilent Atlys manual;

> An on-board mode jumper (JP11) selects between JTAG/USB and ROM programming modes. If JP11 is not loaded, the FPGA will automatically configure itself from the ROM. If JP11 is loaded, the FPGA will remain idle after power-on until configured from the JTAG or Serial programming port.


## Configuration need for MiSoC Firmware

Make sure the jumpers in the `Notes` section above are set. Then you need the following configuration;

 * `JP4` must be **connected** (connects 5Vs to `HDMI In 0`).
 * `JP8` must be **connected** (connects 5Vs to `HDMI In 1`).
 * `JP3` must be **disconnected** (removes 5Vs to `HDMI Out 1`).

 * `JP6 & JP7` must be **disconnected** (means `HDMI In 0` and `HDMI Out 0` EDID operate independently.
 * `JP2` must be **connected** (connects EDID to `HDMI In 1` and `HDMI Out 1`).
   - Care must be taken to put the jumpers on JP2 in the right direction. They should be XXXX not XXXX.
   - Due to the EDID lines of `HDMI Out 1` and `HDMI In 1` being connected together, using `HDMI Out 1` and `HDMI In 1` at the same time can **not** be done reliably. Only use *one*.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

<hr>
<hr>
<hr>

# Old stuff
This seems to indicate that;

For EDID to work on J1 IN

JP2 must be connected.
No monitor must be connected to JA
EDID will be on SCL:C13, SDA:A13
For EDID to work on J2 OUT

JP6 and JP7 must be disconnected.
EDID will be on SCL:D9, SDA:C9
For EDID to work on J3 IN

JP6 and JP7 must be disconnected.
EDID will be on SCL:M16, SDA:M18




## Stuff from the "Atlys Cabling" page

![Ports](https://googledrive.com/host/0B5VlNZ_Rvdw6dHRnNzgtZHVWYW8)


```
USB Micro PROG --> Capture Computer

Presenters Laptop --> HDMI Input 0 
Capture Computer  --> HDMI Input 1

HDMI Output 0 --> Projector
HDMI Output 1 --> Confidence Monitor
```

Notes: 
 * HDMI Input 0 is the *primary input*, it 
 * HDMI Output 1 on the Atlys board is **unamplified** use cables of 1m or less!

![Jumpers](http://www.enjoy-digital.fr/open_hardware/hdmi2usb/atlys_input0_config.jpg)










## Open questions

 * Where the fuck is JP2!? - Nothing on the Atlys board seems to be labeled JP2..... The two possibilities seem to be; <img src="https://drive.google.com/uc?id=0B5VlNZ_Rvdw6dUtRWnlza0k1MTA" width=500> or <img src="https://drive.google.com/uc?id=0B5VlNZ_Rvdw6anZEYjMzaWxfc3M" width=500>


### HDMI Connectors

|              | J1: IN         |  J2: Out      |    J3: IN        |             | JA: BiDi | 
| ------------ | -------------- | ------------- | ---------------- | ----------- | -------- |
| **Type** | HDMI Type A | HDMI Type A | HDMI Type A | - | HDMI Micro D |
| **Location** |  | | | - | |
| **Pin / Signal** | **FPGA Pin** | **FPGA Pin** | **FPGA Pin** | **Pin/Signal** | **FPGA Pin** |
|  1: D2+      | B12            |  B8           |    J16           |  1: HPD     | JP3*     | 
|  2: D2_S     | GND            |  GND          |    GND           |  2: RES     | VCCB2    | 
|  3: D2-      | A12            |  A8           |    J18           |  3: D2+     | N5       | 
|  4: D1+      | B11            |  C7           |    L17           |  4: D2_S    | GND      | 
|  5: D1_S     | GND            |  GND          |    GND           |  5: D2-     | P6       | 
|  6: D1-      | A11            |  A7           |    L18           |  6: D1+     | T4       | 
|  7: D0+      | G9             |  D8           |    K17           |  7: D1_S    | GND      | 
|  8: D0_S     | GND            |  GND          |    GND           |  8: D1-     | V4       | 
|  9: D0-      | F9             |  C8           |    K18           |  9: D0+     | R3       | 
| 10: Clk+     | D11            |  B6           |    H17           | 10: D0_S    | GND      | 
| 11: Clk_S    | GND            |  GND          |    GND           | 11: D0-     | T3       | 
| 12: Clk-     | C11            |  A6           |    H18           | 12: Clk+    | T9       | 
| 13: CEC      | NC             |  0K to Gnd    |    NC            | 13: Clk_S   | GND      | 
| 14: RES      | NC             |  NC           |    NC            | 14: Clk-    | V9       | 
| 15: SCL      | C13            |  D9           |    M16           | 15: CEC     | VCCB2    | 
| 16: SDA      | A13            |  C9           |    M18           | 16: Gnd     | GND      | 
| 17: Gnd      | GND            |  GND          |    GND           | 17: SCL     | C13[2]   | 
| 18: 5V       | JP4[1]         |  5V           |    JP8[1]        | 18: SCA     | A13[2]   | 
| 19: HPD      | 1K to 5V       |  NC           |    1K to 5V      | 19: 5V      | JP3      | 

  * [1]: jumper can disconnect Vdd
  * [2]: shared with J1 I2C signals via jumper JP2

For HDMI Input (HDMI Sink)

 * HPD should be pulled high.
 * 5V pin should **disconnected**.

 * There is some indication that crappy computers use the 5V pin for detection rather than HPD. Hence maybe we need to connect the 5V?

For HDMI Output (HDMI Source)

 * HPD should be pulled low.
 * 5V pin should be **connected**.

## Atlys HDMI EDID diagram

![Atlys HDMI EDID Diagram](https://reference.digilentinc.com/_media/atlys:atlys:hdmi.png)

 * JP2 connects the EDID lines from J1 IN to JA OUT.
 * JP6 and JP7 connects the EDID lines from J2 OUT to J3 IN.


This seems to indicate that;

 * For EDID to work on J1 IN
   * JP2 must be **connected**.
   * No monitor must be connected to JA
   * EDID will be on SCL:C13, SDA:A13

 * For EDID to work on J2 OUT
   * JP6 and JP7 must be **disconnected**.
   * EDID will be on SCL:D9, SDA:C9

 * For EDID to work on J3 IN
   * JP6 and JP7 must be **disconnected**.
   * EDID will be on SCL:M16, SDA:M18

