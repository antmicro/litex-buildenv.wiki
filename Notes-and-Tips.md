...because it's hard to remember all those command lines...

## Links
* Boundary scan SPI repos: https://github.com/jordens/bscan_spi_bitstreams - set of precompiled bitstreams that allow bscan update of SPI flash.

## Command line tips
* scripts/enter-env.sh # run this before trying anything in litex
* export TARGET=<targetname> # to change which target the environment builds
* ssh pi@151.217.44.31 -L1234:localhost:1234 -v  # forward port to localhost via ssh

## Digging through the design hierarchy's name space
Use ipython or bpython (via pip install bpython) for browsing netlist structure
```python
 from targets.netv2.video import SoC
 from platforms.netv2 import Platform
 s=SoC(Platform())
```
 now you can use dir/completion to nav hierachy via the "s" object. Signals resolve as "signal" and these can be dropped into litescope
