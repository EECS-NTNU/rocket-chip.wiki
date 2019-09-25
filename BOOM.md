## Development environment
Chipyard vs boom-template. Chipyard is not well documented yet, but boom-template is being deprecated. I am currently using boom-template. 

## Design-flow
1. Edit boom source code with intellij
2. Compile, eloborate and build verilator simulator with the Makefiles.
make debug inside the verisim folder generates the verilator executable that also generates waveform output.
4. Run code on the verilator executable
3. Analyze waveform outputs with gtkwave
4. => 1.

## Running your own tests

## Understanding the BOOM
The main file is 

### ROB

### LSU
LSU has multiple interfaces to multiple parts of the pipeline.

#### Decode stage iface
- When a load/store arrives in the Decode Stage a place in the LAQ/SAQ is already allocated.
- When the LSU is full this signal is sent to the Decode Stage to stall the pipeline

#### EXE stage iface
- The addresses for load/store is calculated by the EXE stage and the result is passed into the LSU.

#### Eager Delay iface
- The ReleaseQueue has a configurable number of ports that can flip the is_shadowed bit of the LAQ
- Setting the bit is done in the same CC as the LAQ entry is allocated
- Unsetting the bit is done when a wb to the ROB passes through the Shadow Buffer and then an instruction shadowing the load gets marked as not speculative.

#### How does it work?
1. When loads/stores get to Decode stage an entry is allocated in the LAQ/SAQ
2. When the address is calculated in the EXE stage this address is:
2a. Translated by the TLB
2b. Loads =>  sent to D$ if shadowed => put to sleep
2c. Stores => put on SAQ queue
3. TLB misses are put to sleep and woken up later to retry the translation
4. Loads are fired to D$ before we know if we have memory ordering conflicts. Those loads are then killed in the next CC



### Exceptions and flushing the pipeline
The Branch Unit deals with branch predictions and mispredictions. Most modules have an interface to the branch unit to kill mispredicted instructions. Our Shadow Buffer also implemented this

## Eager Delay implementation
The Eager Delay for hiding speculative loads is an improvement of the Naive Delay method. The Naive Delay only allows loads to fire to D$ when they are at the head of the ROB. I.e. no loads can fire out of order.  The Eager delay improves upon this, we will stall any load until it is not speculative, i.e. stall the load until it is not "shadowed" by another instruction. It requires the following components

### Shadow Buffer
The Shadow Buffer stores the shadow-casting instructions in-order. If the Shadow Buffer is not-empty, it means that the load is currently speculative (this could change by the time the address of the load is calculated). When a instruction write-backs to the ROB the SB also updates.

### Release Queue
If a load passes through the Decode stage and the SB is NOT empty, we will make a new entry in the Release Queue. The Release Queue maps LAQ => SB_idx. The RQ will also signal the LSU that the incoming load allocation is shadowed. When an instruction is marked as not-speculative anymore in the SB it will signal the RQ which will, in turn, signal the LSU of any loads that now safely can be fired off to D$

### ROB
The SB is really an extension of the ROB which keeps track of all the instructions in the pipeline, in-order. 

### Release Queue

### LSU