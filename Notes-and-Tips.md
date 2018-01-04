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

## Using your own verilog modules
If you want to use an existing verilog module you've written in a LiteX project, you need to first import it by calling add_source for every file in your module's heirarchy, e.g.
```python
 self.platform.add_source("full/path/to_module/module1.v") 
 self.platform.add_source("full/path/to_module/module2.v") 
```
By "full/path/to_module" I mean the full path from the directory where you type "make", e.g. the top level of the build, no the absolute path relative to the filesystem.

You want to put those calls in your "target" file, inside the __init__ function of your top-level SoC (not in the file with the list of pin mappings).

Then, you use the "specials" construct to instantiate the module. This can be done at any level in the LiteX hierarchy once the source files are incorporated in your target file. 

The python syntax:
```python
 self.specials += Instance("module1",
    i_port1=litex_signal1,
    o_port2=litex_signal2
 )
```
Would correspond to this verilog template:
```verilog
  module module1 (
      input wire signal1,
      output wire signal2
  );
```
The "i_" and "o_" prefixes are automatically added to the beginning of signal names from the verilog template.
