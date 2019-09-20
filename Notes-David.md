# usefull stuff
### setting up Intellij:
* import sbt (use sbt shell for build and import)
* in sbt shell in intellij: ++2.12.4
* set correct sdk version (2.12.4)
* need to rerun ++2.12.4 at startup - haven't figured out workaround yet
### preserve unused signals in simulation
* wrap in dontTouch

# rocket
* register file = rf in RocketCore
* ICache -> IBuf -> decode
* difference between DCache and NBDcache??