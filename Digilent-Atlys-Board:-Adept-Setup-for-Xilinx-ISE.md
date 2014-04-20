These instructions are for setting up Adept tools for usage with Digilent Atlys board and the Xilinx ISE tools.

These instructions are based off of the instructions found at http://lighttomorrow.wordpress.com/2011/12/18/how-to-install-digilent-cable-driver-for-xilinx-design-suite-on-ubuntu-11-10/ and http://wiki.gentoo.org/wiki/Xilinx_USB_JTAG_Programmers#Digilent_Xilinx_USB_JTAG_cable but updated to use the latest Adept information.

```
digilent.adept.runtime_2.13.1-x86_64
digilent.adept.utilities_2.1.1-x86_64
libCseDigilent_2.5.2-x86_64
```

```bash
# This assumes that ISE was installed to /opt/Xilinx/
tar -zxvf libCseDigilent_2.5.2-x86_64.tar.gz
cd libCseDigilent_2.5.2-x86_64/ISE14x
sudo mkdir -p /opt/Xilinx/14.4/ISE_DS/ISE/lib/lin64/plugins/Digilent/libCseDigilent/
sudo cp plugin/* /opt/Xilinx/14.4/ISE_DS/ISE/lib/lin64/plugins/Digilent/libCseDigilent/
```

Running IMPACT
```bash
. /opt/Xilinx/14.4/ISE_DS/settings64.sh
impact
```

If you get errors like `WARNING:iMPACT - Module windrvr6 is not loaded. Please reinstall the cable drivers. See Answer Record 22648.` or `WARNING:iMPACT:923 - Can not find cable, check cable setup !` then the Digilent Adept plugin is not been successfully found. Try following the install instructions again.

You should get an image which looks like this;
