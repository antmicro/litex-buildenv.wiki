### Naming

`<platform>-<gateware>-<firmware>`

 `<board>[.<variant>][+<expansion module>]`
 `+<expansion module>@<on connector>[.<board>]`

Examples;

---

 * opsis+lsio@tofe

---

An Opsis board with;
 * a LowSpeedIO (liso) in the TOFE socket
   * An XYZ module on the LowSpeedIO's *Arduino* header.
   * A pmoduart module on the LowSpeedIO's *pmod1* header.

opsis+
 * lsio@tofe+
   * xyz@arduino.lsio+
   * pmoduart@pmod1.lsio

---

Board with two TOFE sockets which are both populated with LowSpeedIO boards.

 * b2+
   * liso@tofe1+
      * xyz@arduino.liso.tofe1+
   * liso@tofe2+
      * xyz@arduino.liso.tofe2
---

 * opsis+tofe.axiom+a

---

The two minispartan6 variants;

 * minispartan6.lx9
 * minispartan6.lx25+xyz
