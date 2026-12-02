# Hardware and embedded projects

For RTL, FPGA, ASIC, embedded, and HW/SW systems, contextualize both logical behavior and implementation evidence.

## Consider

- clock domains, reset behavior, timing assumptions, handshakes;
- register maps, bus protocols, signal-level data flow;
- pipeline stages, latency, throughput, buffering, backpressure;
- parameterization, widths, signedness, overflow, fixed-point formats;
- firmware/RTL boundary: who owns which register, ordering and side effects of accesses.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended logic | timing, correctness on hardware |
| Lint / static analysis | rule violations | functional correctness |
| Simulation | behavior for the tested stimuli | corner cases not stimulated, real timing |
| Formal | proved properties only | unstated properties |
| Synthesis | resource use, mapped structure | timing closure unless reports show it |
| Timing analysis | setup/hold at stated constraints | hardware behavior |
| Hardware validation | behavior on the tested board/setup | other boards, conditions, corners |

State which class each claim rests on. Never infer timing closure or hardware correctness from source inspection alone. Never invent utilization, timing, or power numbers; quote tool reports with the tool and run identified.
