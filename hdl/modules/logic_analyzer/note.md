# Notes on the logic analyser

## `lacReadAddress` is only 1 bit wide in the Verilog reference

`verilog/logicAnalyserBus.v` declares

```verilog
wire lacReadAddress = ADDR_I[10:2];
```

without a range, so the wire is 1 bit wide and only keeps `ADDR_I[2]`. It drives the 9-bit
`readAddress` port of `logicAnalyserCore`, which therefore receives `{8'b0, ADDR_I[2]}`: only the
first two sample words of each RAM can be read over the bus. The VHDL (`vhdl/logicAnalyserBus.vhdl`)
declares `lacReadAddress` as `std_logic_vector(8 downto 0)` and passes all 9 address bits.

Neither side was changed. The intended declaration is most likely `wire [8:0] lacReadAddress`.

## Why the equivalence checks don't show it

The `logicAnalyserBus` check proves 20 cycles after reset. A reset puts the core into its RAM
clearing phase, which lasts 512 cycles, so within the proven cycles both RAMs contain only zeros and
every read address returns the same data. The same limit applies to the `logicAnalyserCore` check:
it covers reset and RAM clearing, not sampling and triggering. Proving those would need more than
512 cycles, or a way to shorten the clearing phase for verification.
