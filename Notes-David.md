# usefull stuff
### setting up Intellij:
* import sbt (use sbt shell for build and import)
* in sbt shell in intellij: ++2.12.4
* set correct sdk version (2.12.4)
* need to rerun ++2.12.4 at startup - haven't figured out workaround yet
### preserve unused signals in simulation
* wrap in dontTouch
# emulator workflow
## make debug
### generate flirtl
`sbt "runMain 
freechips.rocketchip.system.Generator 
/home/david/git/freedom/rocket-chip/emulator/generated-src 
freechips.rocketchip.system 
TestHarness 
freechips.rocketchip.system 
DefaultConfig"`
translates roughly into (doesn't really work; expects some kind of builder context - real version in system/Generator)
```
val targetDir = "/home/david/git/rocket-chip/vsim/generated-src"
val topModuleProject = "freechips.rocketchip.system"
val topModuleClass = "TestHarness"
val configProject = "freechips.rocketchip.system"
val configs = "DefaultConfig"

import freechips.rocketchip.system.TestHarness
import freechips.rocketchip.system.DefaultConfig
val config = new Config(new DefaultConfig)
// implicit is some kind of magic that selects it as default parameter
implicit val params: Parameters = config.toInstance
val module =  new TestHarness()(params)
Driver.elaborate(() => module)
```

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
