### Naming


Platform

<platform>-<gateware>-<firmware>

 `<board>[.<variant>][+<expansion module>]`
 `+<expansion module>@<on connector>[.<board>]`

Examples;
 * opsis+lsio@tofe
 * opsis+
   * lsio@tofe+
     * xyz@arduino.lsio+
     * pmoduart@pmod1.lsio
 * b2+
   * liso@tofe1+
      * xyz@arduino.liso.tofe1+
   * liso@tofe2+
      * xyz@arduino.liso.tofe2
 * opsis+tofe.axiom+a
 * minispartan6.lx9
 * minispartan6.lx25+xyz
