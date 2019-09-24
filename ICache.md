```
ICacheModule.io = freechips.rocketchip.rocket.ICacheBundle{
  hartid = Input(UInt((1.W)))                            // id of the thread/processor
  req = chisel3.util.DecoupledIO{                        // read request
    ready = Output(Bool())
    valid = Input(Bool())
    bits = freechips.rocketchip.rocket.ICacheReq{
      addr = Input(UInt((39.W)))
    }
  }
  s1_paddr = Input(UInt((38.W)))                         // physical address delayed one cycle w.r.t. req
  s2_vaddr = Input(UInt((39.W)))                         // virtual address delayed two cycles w.r.t. req
  s1_kill = Input(Bool())
  s2_kill = Input(Bool())
  s2_prefetch = Input(Bool())
  resp = chisel3.util.Valid{                             // read response
    valid = Output(Bool())
    bits = freechips.rocketchip.rocket.ICacheResp{
      data = Output(UInt((32.W)))
      replay = Output(Bool())
      ae = Output(Bool())
    }
  }
  invalidate = Input(Bool())
  errors = freechips.rocketchip.rocket.ICacheErrors{
  }
  perf = freechips.rocketchip.rocket.ICachePerfEvents{
    acquire = Output(Bool())
  }
  clock_enabled = Input(Bool())
  keep_clock_enabled = Output(Bool())
}
```