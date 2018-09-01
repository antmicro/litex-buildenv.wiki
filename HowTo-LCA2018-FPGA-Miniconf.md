# Linux.conf.au 2018 FPGA Miniconf Set Up Instructions

https://j.mp/pre-fpga-lca2018

[TOC]

# Aim {#aim}

This aim of these setup instructions are to do the following;

*   Make sure that your hardware meets the minimum requirements to complete the Miniconf work in reasonable amount of time.
*   Get the Xilinx Vivado FPGA toolchain downloaded, installed and set up. The process will check;
    *   You have successfully installed the toolchain and gotten a license.
    *   You are able to produce stuff which can be loaded onto an FPGA.
*   Get LiteX build environment downloaded, installed and set up. The process will check;
    *   The environment set up was successful.
    *   You are able to build basic firmware.
    *   You are able to run the firmware under emulation (and thus the firmware was built correctly).
    *   You are able to netboot the system under emulation (checking your network setup / firewall / etc).
    *   You are able to build Linux and boot it under emulation.

The first thing we will be doing at the Miniconf is confirming these processes also work with your hardware.


# For support please join  \
[#timvideos on irc.freenode.net](http://webchat.freenode.net/?channels=%23timvideos%2C%23linux.conf.au&uio=d4)


# Requirements {#requirements}

**<span style="color:#ff0000;">To do this tutorial you will need;</span>**



*   A x86-64bit computer running modern Linux Distro **(ARM and x86-32bit is not supported)**,
    *   Tested distros include;
        *   Ubuntu 16.04, 17.04 & Ubuntu 18.04
        *   Arch Linux
        *   Fedora 26
        *   Debian "testing" on 2017-11-11 (Debian Sid /may/ also work)
    *   Your shell must be bash (for now)
*   Your computer must be fast enough to do the following quickly (under 10mins).
    *   Compile FPGA "gateware" with Vivado - [see the Test building gateware section](#test-building-gateware).
    *   Compile the or1k Linux kernel configuration from scratch - [see the "Try downloading and building Linux for OpenRISC 1000" section](#try-downloading-and-building-linux-for-openrisc-1000).
    *   **_These times can be measured and checked as part of the setup process [described in the "Pre-work for the Miniconf" section below](#pre-work-for-the-miniconf) and are clearly marked in red._**
*   **~50gb** of free disk space
*   **8gb** of RAM
*   Using a virtual machine may work but is **<span style="color:#ff0000;">*not* recommended</span>**.
*   Either
    *   Option 1
        *   1 * free USB-C port
        *   Ordered kit for USB-C computer.
    *   Option 2
        *   1 * free USB-A (3.0 compatible) port
        *   Ordered kit for USB-A computer.


#


# Pre-work for the Miniconf {#pre-work-for-the-miniconf}

Everyone attending the tutorial must have completed this pre-work before the tutorial. The pre-work will be checked at the start of the tutorial and anyone who hasn't done the pre-work will be asked to leave, even if they have a valid ticket (no refund will be given).


## Download & Install Vivado {#download-&-install-vivado}

**The Xilinx Vivado toolchain is 16GB and may take many hours to download. **

Follow the [instructions on the LiteX BuildEnv Wiki to download, install and get a license to Vivado](https://github.com/timvideos/litex-buildenv/wiki/Xilinx-Vivado).


## Download & Install LiteX Dependencies {#download-&-install-litex-dependencies}

Install bash, wget and realpath (part of coreutils in newer Ubuntu / Debian).


## Download & setup udev rules {#download-&-setup-udev-rules}


```
$ git clone https://github.com/timvideos/HDMI2USB-mode-switch.git


$ cd HDMI2USB-mode-switch/udev
$ make install
```


Reload udev rules:


```
$ sudo udevadm control --reload-rules
```


Get the right permissions


```
$ sudo adduser $USER video
$ sudo adduser $USER dialout
$ sudo reboot
```



## Download & setup the LiteX Build Environment {#download-&-setup-the-litex-build-environment}


```
$ git clone https://github.com/timvideos/litex-buildenv.git
$ cd litex-buildenv
$ export CPU=or1k PLATFORM=arty TARGET=net
$ ./scripts/download-env.sh
$ source ./scripts/enter-env.sh
(LX P=arty C=or1k) $
```


You should have "**<code>(LX P=arty C=or1k)</code>**" in your bash prompt now.

**NOTE:** if you see an error like "bash: lm32-elf-ld: command not found..." you probably forgot to do the exports above.


## Resuming Development {#resuming-development}

So you walked away and now need to start a new session. Here's how:


```
$ cd litex-buildenv
$ export CPU=or1k PLATFORM=arty TARGET=net
$ source ./scripts/enter-env.sh
(LX P=arty C=or1k) $
```


**NOTE:** if you see an error like "bash: lm32-elf-ld: command not found..." you probably forgot to do the exports above.


## Test building gateware {#test-building-gateware}

This tests that you have Vivado successfully installed and are able to build gateware for the FPGA within a reasonable amount of time.

Enter the LiteX Build Environment and then type;


```
(LX P=arty C=or1k) $ make gateware
…
Creating bitstream load up from address 0x00000000
Loading bitfile top.bit
Writing file ./top.bin
Writing log file ./top.prm
===================================
Configuration Memory information
===================================
File Format        BIN
Interface          SPIX4
Size               16M
Start Address      0x00000000
End Address        0x00FFFFFF

Addr1         Addr2         Date                    File(s)
0x00000000    0x0021728B    Nov 14 23:11:26 2017    top.bit
0 Infos, 0 Warnings, 0 Critical Warnings and 0 Errors encountered.
write_cfgmem completed successfully
# quit
INFO: [Common 17-206] Exiting Vivado at Tue Nov 14 23:11:28 2017...

real    10m29.385s
user    25m22.864s
sys     1m47.932s
```


**NOTE:** Get a segfault? Check dmesg for mention of `vsyscall`s. If you see them, reboot with the `vsyscall=emulate` kernel option.

**NOTE:** Get complaints about missing .so files, you need to install ncurses

NOTE : If you get an error about missing vers, that means your vivado has not been installed correctly. The script checks for Vivado in /opt/Xilinx/Vivado. Either reinstall vivado in that location or soft link your installation directory, if installed somewhere else, by doing the following:



*   (LX P=arty C=or1k) $ mkdir /opt/Xilinx
*   (LX P=arty C=or1k) $ mkdir /opt/Xilinx/Vivado
*   (LX P=arty C=or1k) $ ln -s $current_installation_dir_vivado /opt/Xilinx


```
(LX P=arty C=or1k) $ ls -l build/arty_net_or1k/gateware/top.bin
-rw-rw-r-- 1 mithro mithro 2192111 Nov  2 05:17 build/arty_net_or1k/gateware/top.bin
(LX P=arty C=or1k) $ make image
…
Gateware @ 0x00000000 (   2192012 bytes) build/arty_net_or1k//gateware/top.bin                        - Xilinx FPGA Bitstream
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 00 00 bb 11 22 00 44 ff ff ff ff ff ff ff ff aa 99 55 66 20 00 00 00 30 03 e0 01 00 00 02 6b
    BIOS @ 0x00220000 (     32600 bytes) build/arty_net_or1k//software/bios/bios.bin                  - LiteX BIOS with CRC
18 00 00 00 18 20 00 00 18 40 00 00 18 60 00 00 18 80 00 00 18 a0 00 00 18 c0 00 00 18 e0 00 00 19 00 00 00 19 20 00 00 19 40 00 00 19 60 00 00 19 80 00 00 19 a0 00 00 19 c0 00 00 19 e0 00 00
Firmware @ 0x00228000 (     74816 bytes) build/arty_net_or1k//software/firmware/firmware.fbi          - HDMI2USB Firmware in FBI format (loaded into DRAM)
00 01 24 38 29 45 bc 39 18 00 00 00 18 20 00 00 18 40 00 00 18 60 00 00 18 80 00 00 18 a0 00 00 18 c0 00 00 18 e0 00 00 19 00 00 00 19 20 00 00 19 40 00 00 19 60 00 00 19 80 00 00 19 a0 00 00
----------------------------------------
       Remaining space   14441408 bytes (110 Megabits, 13.77 Megabytes)
           Total space   16777216 bytes (128 Megabits, 16.00 Megabytes)

Flash image: build/arty_net_or1k//image-gateware+bios+firmware.bin
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 00 00 bb 11 22 00 44 ff ff ff ff ff ff ff ff aa 99 55 66 20 00 00 00 30 03 e0 01 00 00 02 6b
(LX P=arty C=or1k) $ ls -l build/arty_net_or1k/*.bin
-rw-rw-r-- 1 mithro mithro 2334580 Nov  2 05:17 build/arty_net_or1k/image-gateware+bios+firmware.bin
```


After the build has completed, you should have a **<code>image-gateware+bios+firmware.bin</code>** inside the <strong><code>build/arty_net_or1k/</code></strong> directory.

**Building the gateware will be run multiple times during the miniconf.** It will be impossible to complete the tasks required during the day if this process takes too long. There is also no form of "incremental" build for FPGA gateware at the moment.

 \
**<span style="color:#ff0000;">Please make sure the number shown in red <span style="text-decoration:underline;"><span style="color:#ff0000;">above<span style="color:#ff0000;">  \
is less than 15 minutes<span style="color:#ff0000;">! </span></span></span></span></span>**


## Try running test firmware inside QEMU {#try-running-test-firmware-inside-qemu}

This tests you are able to run the firmware under emulation and thus the firmware was built correctly and your networking is working correctly.


### Dependencies {#dependencies}


#### Ubuntu / Debian {#ubuntu-debian}

You need atftpd net boot images inside QEMU


```
$ sudo apt-get install atftpd
```


You also need some build dependencies;


```
$ sudo apt-get install libpixman-1-dev pkg-config libglib2.0-dev python-minimal libftdi-dev uml-utilities openvpn net-tools
$ sudo apt install bison flex
$ sudo apt build-dep qemu # maybe?
```


You may also need to add an app exclusion for ufw, to allow inbound tftp connections:


```
$ sudo ufw allow tftp
$ sudo ufw allow 6069
```



### Fedora {#fedora}

You need tftpd to net boot images inside QEMU


```
$ sudo dnf install tftp-server
```



    You also need some build dependencies;


```
    $ sudo dnf install glib2-devel pixman-devel libftdi-devel uml_utilities openvpn bison flex
```



    On Fedora you may need to configure your firewall with;


```
    $ sudo firewall-cmd --zone=FedoraWorkstation --add-service tftp
    $ sudo firewall-cmd --zone=FedoraWorkstation --add-port 6069/udp
```



### Note about tftp setup {#note-about-tftp-setup}

If you already have a tftpd installed and configured, you're going to have problems here. This can include things started by inetd. You'll know this is the case if you get a "`cannot bind to 192.168.100.100 port 69 udp`" error from the below steps.

If you get this error, check out the contents of your **<code>/etc/inetd.conf</code>** and comment out the line (by prepending it with '<code>#</code>') which might look similar to this:


```
    tftp          dgram   udp4    wait    nobody /usr/sbin/tcpd /usr/sbin/in.tftpd --tftpd-timeout 300 --retry-timeout 5 --mcast-port 1758 --mcast-addr 239.239.239.0-255 --mcast-ttl 1 --maxthread 100 --verbose=5 /srv/tftp
```


If you needed to edit **<code>/etc/inetd.conf </code>**(or similar) then you will also need to reload the inetd configuration, eg, "service inetutils-inetd reload" to cause it to re-read the changed configuration.

**NOTE**: A Litex BIOS change around 2018-01-18 allowed it to support both TFTP boot from a high-numbered port (UDP/6069 was chosen in timvideos/litex-buildenv) and also to fall back to the well known UDP/69.  If you installed/updated your litex-buildenv on/after 2018-01-18 try checking for tftpd running on UDP/6069 instead (which will hopefully reduce the conflicts with tftpd running as a system daemon).

**_<span style="color:#ff0000;">FIXME: We need better detection and set up of tftpd. See this [github issue](https://github.com/timvideos/litex-buildenv/issues/3)<span style="color:#ff0000;">.</span></span>_**


### Net booting firmware in QEmu {#net-booting-firmware-in-qemu}

Enter the LiteX Build Environment and then type


```
(LX P=arty C=or1k) $ ./scripts/build-qemu.sh
```


This will build QEmu, and create the tap interface (shared between the host and QEmu) the first time, and then start the tftp server on that interface.

If you need to manually stop or start the tftp server (e.g. after a reboot), then you can use


```
(LX P=arty C=or1k) $ make tftpd_stop          # Stop any previously run tftp server
(LX P=arty C=or1k) $ make tftpd_start         # Start the tftp server again
```


After running **<code>./scripts/build-qemu.sh</code>**, If you see something like this:


```
    Reading value 00000000 fr MDIO PHY 00000000 REG 0000001f
    reg 31: 0000
    Datasync
    Reading value 0000bc00 fr MDIO PHY 00000000 REG 00000011
    MDIO mode: 1000Mbps / link: up
    uIP init done with ip 192.168.100.50
    Etherbone listening on port 1234
    Telnet listening on port 23
    H2U 00:00:00>
```


Then you're good to go. Now you should check that you can telnet to the firmware:


```
    $ telnet 192.168.100.50 23
    Trying 192.168.100.50...
    Connected to 192.168.100.50.
    Escape character is '^]'.

    <hit enter a couple of times>
    H2U 00:00:42>
```


Exit telnet by typing "ctrl-] q" in the telnet session to exit telnet, and "ctrl-c" in the build-qemu session to exit qemu.


## Try downloading and building Linux for OpenRISC 1000 {#try-downloading-and-building-linux-for-openrisc-1000}

This tests you are able to build Linux and boot it under emulation.


### Dependencies {#dependencies}

Install the tools required to build the Linux kernel on your computer.

On Ubuntu, you can get these tools by running:


```
$ sudo apt-get install build-essential libncurses5-dev gcc make git exuberant-ctags bc libssl-dev
```


On Red Hat based systems like Fedora, Scientific Linux, and CentOS you can run:


```
$ sudo yum install gcc make git ctags ncurses-devel openssl-devel
```


And on SUSE based systems (like SLES and Leap), you can run:


```
$ sudo zypper in git gcc ncurses-devel libopenssl-devel ctags cscope
```



### Doing the build of Linux {#doing-the-build-of-linux}

Enter the environment and run the ./scripts/build-linux.sh, notice the two new exports in red!

**Note:** If you already have a local Linux git checkout, you can make this step faster by doing a "`export LINUX_GITLOCAL=<.git directory of Linux checkout>`" - otherwise the script below will clone you a new Linux repo from scratch.


```
(LX P=arty C=or1k) $ export CPU=or1k CPU_VARIANT=linux PLATFORM=arty TARGET=net FIRMWARE=linux

(LX P=arty C=or1k.linux F=linux) $
(LX P=arty C=or1k.linux F=linux) $ ./scripts/build-linux.sh
...
  AR      built-in.o
  LD      vmlinux.o
  MODPOST vmlinux.o
  LD      vmlinux
  SYSMAP  System.map
  OBJCOPY arch/openrisc/boot/vmlinux.bin
  Kernel: arch/openrisc/boot/vmlinux.bin is ready
make[1]: Leaving directory '/home/tansell/github/timvideos/HDMI2USB-litex-firmware/build/arty_net_or1k.linux/software/linux'

real	1m20.355s
user	3m35.120s
sys	0m15.816s
+ ls -l .../build/arty_net_or1k.linux//software/linux/arch/openrisc/boot/vmlinux.bin
-rwxr-xr-x 1 tansell eng 3739100 Jan  3 18:12 .../build/arty_net_or1k.linux//software/linux/arch/openrisc/boot/vmlinux.bin
+ ln -sf .../build/arty_net_or1k.linux//software/linux/arch/openrisc/boot/vmlinux.bin .../build/arty_net_or1k.linux//software/linux/firmware.bin
(LX P=arty C=or1k.linux F=linux) $
```


After the build has completed, you should have a **<code>firmware.bin</code>** inside the <strong><code>build/arty_net_or1k.linux/software/linux</code></strong> directory.

**<span style="color:#ff0000;">Please make sure the number shown \
 in red <span style="text-decoration:underline;"><span style="color:#ff0000;">above<span style="color:#ff0000;"> is less than 5 minutes.</span></span></span></span>**

Then try making an image by running make image like so;


```
(LX P=arty C=or1k.linux F=linux) $ make image
...
Gateware @ 0x00000000 (   2192012 bytes) build/arty_net_or1k.linux//gateware/top.bin                  - Xilinx FPGA Bitstream
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 00 00 bb 11 22 00 44 ff ff ff ff ff ff ff ff aa 99 55 66 20 00 00 00 30 03 e0 01 00 00 02 6b
    BIOS @ 0x00220000 (     32600 bytes) build/arty_net_or1k.linux//software/bios/bios.bin            - LiteX BIOS with CRC
18 00 00 00 18 20 00 00 18 40 00 00 18 60 00 00 18 80 00 00 18 a0 00 00 18 c0 00 00 18 e0 00 00 19 00 00 00 19 20 00 00 19 40 00 00 19 60 00 00 19 80 00 00 19 a0 00 00 19 c0 00 00 19 e0 00 00
Firmware @ 0x00228000 (   3739108 bytes) build/arty_net_or1k.linux//software/linux/firmware.fbi       - HDMI2USB Firmware in FBI format (loaded into DRAM)
00 39 0d dc 8b a5 25 11 00 00 00 40 15 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
----------------------------------------
       Remaining space   10777116 bytes (82 Megabits, 10.28 Megabytes)
           Total space   16777216 bytes (128 Megabits, 16.00 Megabytes)

Flash image: build/arty_net_or1k.linux//image-gateware+bios+linux.bin
ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff 00 00 00 bb 11 22 00 44 ff ff ff ff ff ff ff ff aa 99 55 66 20 00 00 00 30 03 e0 01 00 00 02 6b
(LX P=arty C=or1k.linux F=linux) $
```


After the image creation has completed, you should have a **<code>image-gateware+bios+linux.bin</code>** inside the <strong><code>build/arty_net_or1k.linux/</code></strong> directory.


## Run Linux in QEMU {#run-linux-in-qemu}

Enter the LiteX environment and run the ./scripts/build-qemu.sh script

For Centos-7, you will need to run  ./scripts/build-linux.sh"./scripts/build-linux.sh"require centos,


```
(LX P=arty C=or1k.linux F=linux) $ ./scripts/build-qemu.sh
...
Welcome to Buildroot
buildroot login:
```


Once at the "`buildroot login:`" screen, you should be able to login with the username "`root`";


```
Welcome to Buildroot
buildroot login: root
Jan  1 00:00:08 login[63]: root login on 'console'
# ls /
bin      init     linuxrc  opt      run      tmp
dev      lib      media    proc     sbin     usr
etc      lib32    mnt      root     sys      var
#
```


If you need to manually stop or start the tftp server (e.g. after a reboot), then you can use;


```
(LX P=arty C=or1k.linux F=linux) $ make tftpd_stop    # Stop any previously run tftp server
(LX P=arty C=or1k.linux F=linux) $ make tftpd_start   # Start the tftp server again
```



# The instructions from here can only be done  \
**after you receive hardware. ** \
You can stop here if completing the prework.


#


# Set up at the Miniconf {#set-up-at-the-miniconf}


## Re-enter LiteX Environment {#re-enter-litex-environment}

If you have exited the LiteX environment, you will need to re-enter it.


```
See "Resuming Development" above.

$ export CPU=or1k CPU_VARIANT=linux PLATFORM=arty TARGET=net FIRMWARE=linux
(LX P=arty C=or1k.linux F=linux) $
```



## Test loading the gateware {#test-loading-the-gateware}

**_This step will only work if you have a FPGA attached to your machine._**


```
(LX P=arty C=or1k.linux F=linux) $ make gateware-load
openocd -f board/digilent_arty.cfg -c "init; pld load 0 build/arty_net_or1k//gateware/top.bit; exit"
...
Info : clock speed 10000 kHz
Info : JTAG tap: xc7.tap tap/device found: 0x0362d093 (mfg: 0x049 (Xilinx), part: 0x362d, ver: 0x0)
loaded file build/arty_net_or1k//gateware/top.bit to pld device 0 in 1s 838755us

(LX P=arty C=or1k.linux F=linux) $ make firmware-load
…
make[1]: Leaving directory '/home/joel/dev/timvideos/HDMI2USB-litex-firmware/build/arty_net_or1k/software/firmware'

real	0m1.302s
user	0m1.228s
sys	0m0.083s
flterm --port=/dev/ttyUSB1 --kernel=build/arty_net_or1k//software/firmware/firmware.bin --speed=115200
[FLTERM] Starting...
Booting from serial...
Press Q or ESC to abort boot completely.
sL5DdSMmkekro
[FLTERM] Received firmware download request from the device.
[FLTERM] Uploading kernel (73524 bytes)...
[FLTERM] Upload complete (7.7KB/s).
[FLTERM] Booting the device.
[FLTERM] Done.
Executing booted program at 0x40000000
HDMI2USB firmware booting...


hardware version info
===============================================
           DNA: 014c75483229085c
           MAC: Unknown

gateware version info
===============================================
      platform: arty
        target: net
      revision: 0611a4881c6912b761014eb696f591859f477a7c
```


If you see no output, press 'Enter' a few times. You can then kick off the firmware loading process again:


```
BIOS> serialboot
Booting from serial...
```



## Get Ethernet to bare metal firmware working {#get-ethernet-to-bare-metal-firmware-working}

Due to the Ethernet link being reset multiple times during the FPGA programming and booting sequence, your network needs to be manually configured to remain up rather than using automated management with network manager or systemd.

You have been provided a USB Hub with an inbuilt Ethernet controller for connecting to the Arty. This should mean you don't need to break or affect your normal networking set up.


### Debian Network Setup {#debian-network-setup}

Debian uses /etc/network/interfaces to control static configurations.

Add the following to your  **<code>/etc/network/interfaces</code>** file. <strong>Note:</strong> Your interface name (shown in <strong><code>red</code></strong>) is unique to each USB hub. Make sure you are using your own value.


```

iface enx00e04c680b24 inet static
	address 192.168.100.100
	netmask 255.255.255.0
```


After changing this file, restart Network Manager with;


```
$ sudo service network-manager restart
```


You should then check that network manager is not managing the **<code>enx00e04c680b24</code>** interface using the following and look for a status of "unmanaged"; if you see a status of "connected" or "unavailable" that means that Network Manager is trying to manage that interface (and it either has ethernet carrier or does not have carrier respectively).


```
$ nmcli dev status
DEVICE           TYPE      STATE         CONNECTION
docker0          bridge    connected     docker0
wlp4s0           wifi      disconnected  --
enp0s31f6        ethernet  unavailable   --
enx00e04c680b24  ethernet  unmanaged     --
lo               loopback  unmanaged     --
tap0             tun       unmanaged     --
```


Delete the tap interface (or reboot)


```
$ sudo ip link delete dev tap0
```


Bring up the Ethernet device with ifup;


```
$ sudo ifup enx00e04c680b24
```



### RedHat / Fedora Setup {#redhat-fedora-setup}

Redhat / Fedora uses `/etc/sysconfig/network-scripts/ifcfg-INTERFACE` script files to control static network interface configurations.

Create an <code>/etc/sysconfig/network-scripts/ifcfg-<strong>enx00e04c680b24</strong></code> file. <strong>Note:</strong> Your interface name (shown in <strong><code>red</code></strong>) is unique to each USB hub. Make sure you are using your own value in the name of the file, and below.


    DEVICE=**<code>enx00e04c680b24</code></strong>


```
    NM_CONTROLLED=no
ONBOOT=no
    BOOTPROTO=static
    IPADDR=192.168.100.100
    NETMASK=255.255.255.0
```


After creating (or changing) this file, restart Network Manager with:


```
$ sudo systemctl restart NetworkManager
```


You should then check that network manager is not managing the **<code>enx00e04c680b24</code>** interface using the following and look for a status of "unmanaged"; if you see a status of "connected" or "unavailable" that means that Network Manager is trying to manage that interface (and it either has ethernet carrier or does not have carrier respectively).


```
$ nmcli dev status
DEVICE           TYPE      STATE         CONNECTION
docker0          bridge    connected     docker0
wlp4s0           wifi      disconnected  --
enp0s31f6        ethernet  unavailable   --
enx00e04c680b24  ethernet  unmanaged     --
lo               loopback  unmanaged     --
tap0             tun       unmanaged     --
```


Delete the tap interface (or reboot)


```
$ sudo ip link delete dev tap0
```


Bring up the Ethernet device with ifup;


```
$ sudo ifup enx00e04c680b24
```



### Manual Network Configuration {#manual-network-configuration}

If you don't have network manager installed, you can just manually configure the network interface using ifconfig or ip. **Note:** Your interface name (shown in **<code>red</code>**) is unique to each USB hub. Make sure you are using your own value.

Using ifconfig


```
$ sudo ifconfig enx00e04c680b24 inet 192.168.100.100 up
```


Using IP


```
$ sudo ip addr add 192.168.100.100/24 dev enx00e04c680b24
$ sudo ip link set enx00e04c680b24 up
```



## Boot Linux via tftp {#boot-linux-via-tftp}

After you have configured your network, you should be able to boot Linux via tftp on your hardware!


```
$ export CPU=or1k CPU_VARIANT=linux PLATFORM=arty TARGET=net FIRMWARE=linux
(LX P=arty C=or1k.linux F=linux) $
```


Restart tftpd server to make sure it is running;


```
(LX P=arty C=or1k.linux F=linux) $ make tftpd_stop
(LX P=arty C=or1k.linux F=linux) $ make tftpd_start

(LX P=arty C=or1k.linux F=linux) $ make tftp
(LX P=arty C=or1k.linux F=linux) $ make gateware-load
(LX P=arty C=or1k.linux F=linux) $ make firmware-connect
```


You should get to a buildroot: login prompt.  You can login as "root" with no password.

Note that the disk image served over TFTP does not include IP networking, telnetd, etc, so you will not be able to telnet to the Linux image booted via TFTP (only log in on the console).


#


# Advanced Setup {#advanced-setup}

These set up instructions are **optional** and should only be attempted by advanced users!

<span style="color:#434343;">Setting up Bridge Config</span>

If can be useful to have the 192.168.100.100 on both your ethernet interface *and* inside QEmu so you can quickly switch back and forth between them. You can do this by using the Linux bridge interface.

Create a bridge

**<code>$</code>** <strong><code>sudo brctl addbr br0</code></strong> \


Add interfaces to the bridge


```
$ sudo brctl addif br0 tap0
$ sudo brctl addif br0 enx00e04c680b24
```


Configure the bridge to be 192.168.100.100


```
$ sudo ifconfig br0 192.168.100.100 netmask 255.255.255.0
```
