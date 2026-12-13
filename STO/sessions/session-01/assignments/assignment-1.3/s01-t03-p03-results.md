# Assignment 1.3 – RC response

**Pair:** 03

## Prediction and settings

Two 10 kΩ resistors in series give a total resistance of 20 kΩ. With a 100 µF capacitor, the predicted time constant is τ = RC = 20,000 Ω × 0.000100 F = **2.00 s**.

| Setting | Value | Rationale |
|---|---:|---|
| `SAMPLE_MS` | 100 ms | Gives 20 sampling intervals per predicted time constant and meets the maximum interval of τ/10 = 200 ms. |
| `PHASE_MS` | 10,000 ms | Gives each phase five predicted time constants for charging or discharging. |

## Captured response

The ESP32 log contains 99 samples per phase at 100 ms intervals and ends with the `done` marker. The [SVG plot](s01-t03-p03-plot.svg) shows both phases on a common time axis. Discharge timestamps are offset by 10 s because the firmware restarts the timestamp at the phase change.

## Measured time constant

Using the reported multimeter supply reading U_S = 3.270 V, the charging threshold is 0.632 × 3270 mV = **2066.64 mV**.

| Charging sample | Time | ADC voltage |
|---|---:|---:|
| Below the threshold | 2.100 s | 2026 mV |
| Above the threshold | 2.200 s | 2078 mV |

Linear interpolation gives τ = 2.100 s + (2066.64 − 2026) / (2078 − 2026) × 0.100 s = **2.178 s**.

The deviation is (2.178 − 2.00) / 2.00 × 100% = **+8.9%**, within the required ±20%.

## Measurement limitations

The repeated 3134 mV readings from 7.5 to 9.9 s in the charging phase and 142 mV readings from 7.6 to 9.9 s in the discharge phase suggest upper and lower ADC clipping. Both plateaus are marked on the plot. The charging threshold lies between those plateaus and is bracketed by changing readings.

Resistor and capacitor tolerances affect the actual time constant. The 100 ms sampling interval limits the resolution of the threshold crossing. Interpolation estimates its position between the two adjacent samples.
