# GPR RF Front-End Simulation

An LTspice project exploring how an RF receive signal can be mixed with a local oscillator and low-pass filtered to recover a lower-frequency beat. The repository includes the original circuit schematic and a separate behavioral reference testbench.

![Simulated RF reference testbench output showing a 10 Hz beat](docs/rf-reference-result.svg)

## Files

| File | Purpose |
| --- | --- |
| [`sim/rf-chain-original.asc`](sim/rf-chain-original.asc) | Original LTspice schematic, preserved byte-for-byte |
| [`sim/rf-chain-reference.cir`](sim/rf-chain-reference.cir) | Standalone behavioral mixer and RC filter with reproducible inputs |
| [`docs/validation.md`](docs/validation.md) | Reference results and issues to check in the original schematic |

## Circuit design

The original schematic contains a voltage-controlled behavioral source, LT1077 and OP777 amplifier stages, a behavioral multiplier, and a low-pass output. The multiplier computes `V(rx_signal)*V(lo_signal)`. Multiplying two sinusoids produces a sum and a difference component. The low-pass stage retains the difference component when it lies within the filter passband.

The reference bench drives the multiplier with two fixed tones at 10,000 Hz and 10,010 Hz. These scaled carrier frequencies make the demonstration practical while retaining the original 10 kΩ and 1 µF RC values. The cutoff is approximately 15.9 Hz. The calculated mixing products are 10 Hz and 20,010 Hz.

## Run the reference bench

1. In LTspice, open `sim/rf-chain-reference.cir` and choose **Simulate → Run**.
2. In the waveform window, add `V(rx_signal)`, `V(lo_signal)`, `V(mixed)`, and `V(lpf_out)` as needed. Zoom into a short time window to see the carrier waveforms.
3. View `V(lpf_out)` between 200 and 500 ms. The expected period is 100 ms.
4. Open the SPICE Error Log for `output_pp` and `beat_period`. The reference values below were obtained in ngspice 44.2.

The reference simulation gave **10 Hz** and **0.212 V peak-to-peak** at the filtered output. These results characterize the behavioral bench only. The original schematic is available for inspection in LTspice. See the [validation notes](docs/validation.md) before attempting to run it.

