# usefull stuff
### setting up Intellij:
* import sbt (use sbt shell for build and import)
* in sbt shell in intellij: ++2.12.4
* set correct sdk version (2.12.4)
* need to rerun ++2.12.4 at startup - haven't figured out workaround yet
### preserve unused signals in simulation
* wrap in dontTouch
### debugging
* ~20s to generate fir
* ~35s to compile fir to v

# rocket
* s1, s2,...sn delayed by n cycles in relation to req
* register file = rf in RocketCore
* ICache -> IBuf -> decode
* how is ICache connected to mem??
* difference between DCache and NBDcache??
    * DCache when nMSHRs == 0 (for all default CPU configs) => ignore NBDCache

* hartId = hardware thread id
