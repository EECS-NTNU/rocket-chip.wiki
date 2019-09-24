### links
* [rocket-chip-read](https://github.com/cnrv/rocket-chip-read/blob/master/tilelink/Bundles.md)
* [talk on tilelink](https://www.youtube.com/watch?v=EVITxp-SEp4)
* [paper on tilelink and diplomacy](https://carrv.github.io/2017/papers/cook-diplomacy-carrv2017.pdf)
* [tilelink spec](https://sifive.cdn.prismic.io/sifive%2F57f93ecf-2c42-46f7-9818-bcdd7d39400a_tilelink-spec-1.7.1.pdf)
### protocol
* 5 channels a-e
* a is lowest priority, e highest
* used as a cache coherent memory  access protocol
* message based
* uses decoupled ready valid interface
* not part of io but separate
* example from ICache
```
  val (tl_out, edge_out) = outer.masterNode.out(0)             //master port
  val (tl_in, edge_in) = outer.slaveNode.in.headOption.unzip   //slave port (unused and not present)
```
