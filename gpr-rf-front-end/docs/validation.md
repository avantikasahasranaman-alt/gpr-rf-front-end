# Simulation validation

## Behavioral reference testbench

Simulator used for verification is ngspice 44.2. LTspice is the intended schematic editor. Open the reference netlist in LTspice to reproduce the run, or use `ngspice -b sim/rf-chain-reference.cir` from the repository root.

| Check | Expected | Observed |
| --- | ---: | ---: |
| Beat period at the low-pass output | 100 ms | 100 ms |
| Filtered output, 200–500 ms | About 0.212 V peak-to-peak | 0.2119 V peak-to-peak |

The mixer produces a 0.125 V peak component at 10 Hz. The 10 ms RC time constant gives approximately 0.847 magnitude response at 10 Hz. That predicts roughly 0.212 V peak-to-peak at the output. The plot shows the actual simulated reference waveform.

## Original schematic review

- The B1 expression references `V(control)`, but there is no matching node label in the supplied schematic.
- V1 has no saved waveform value. The `PULSE(...)` entry is standalone schematic text marked as a SPICE directive. Assign the intended waveform on the source itself when revising the design.
- Verify supply pin connectivity and biasing for each op-amp with the generated netlist before interpreting results. The schematic uses LT1077 and OP777 library symbols.
- The original transient directive specifies a 50 µs stop time. A revised run needs a duration long enough to resolve its intended beat frequency and a timestep fine enough for the highest-frequency content.
- A continuous frequency sweep requires a phase consistent with the integral of instantaneous frequency. The reference bench uses fixed tones so the expected beat is unambiguous.

The reference run covers ideal frequency translation and RC filtering. Antenna behavior, propagation, target echoes, op-amp bandwidth, and hardware measurements are outside this test.
