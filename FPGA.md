# exisiting projects
* https://github.com/ucb-bar/fpga-zynq - original zynq repository
* https://www.lowrisc.org/docs/refresh-v0.6/ - modified (sv shell?) rocket running on zynq 
* https://github.com/sifive/freedom - supports virtex 7 and atrix 7
* https://github.com/cnrv/fpga-rocket-chip -seems to have a good description of the whole boot process
# parallella-riscv
* https://github.com/eliaskousk/parallella-riscv
* updated for zynq
* zedboard & parallella
* apparently rocket changed from using HTIF to new debug protocol - making new versions incompatible
    * why could it be updated in 2018?? New fesvr version??
## changes needed for pynq
### linux image??
### uboot??
### bitstream??
## versions used
* rocket: 04.2018
* testchipip: 04.2018

# Alternative
* build simple system with only uart, jtag and axi-ram
## Advantages: 
* jtag seems to be using the new debugging interface => possibly able to track rocket repository
* no need to deal with linux on zynq - only uboot necessary for ram
* uart and jtag should be mappable to gpio - use external jtag tool for debugging
* might be less work than figuring out how to deal with all the deprecated stuff needed for fesvr
## Things to figure out:
### Is booting over jtag possible??
* probably - since afaik the emulator uses same interface to load binaries
##TODO checklist
* build minimal rocket config using diplomacy
    * done
* build minimal vivado project that has access to ram
    * adjusting the existing design
        * connect reset to jtag_reset?
    * had to modify vivado init script to use US number format to get clock to work: 
        https://www.xilinx.com/support/answers/53090.html
        /home/david/Xilinx/Vivado/2019.1/scripts/Vivado_init.tcl
* find/build suitable uboot image
* modify bootrom to start into debug mode??
    * uart output in bootloader??
* figure out how to debug using jtag
    * openocd??
        * basic procedure: https://github.com/riscv/riscv-isa-sim
    * try it using emulator with suitable config
        * described in https://github.com/chipsalliance/rocket-chip/issues/1339
* step by step instructions:
    * generate verilog
    * generate bitstream
    * flash bitstream
    * connect jtag
    * start openocd
    * start gdb
    * load desired elf file
* ???
* profit