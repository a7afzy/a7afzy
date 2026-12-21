[Affan Wakil](https://github.com/a7akz) / Analogue electronics

# Testing a 6.2 V linear power supply

We built a supply to turn 12 V RMS AC at 50 Hz into a regulated 6.2 V DC output. The interesting part was finding out how well that voltage held up when the load changed.

**My part in the team of five** was to review the specification and design options, help build the prototype, plan and carry out tests, analyse the results and contribute to the report. Teammates handled the detailed design calculations and circuit simulation.

## How the circuit works

The bridge rectifier charges a 4,700 µF reservoir capacitor twice per input cycle. Between peaks, the capacitor supplies the load. Drawing more current causes a greater voltage drop between peaks, which shows up as ripple at the regulator input.

Our regulator uses a 4.7 V Zener reference, a feedback divider and two transistors. When the output falls, the feedback voltage falls with it. The control transistor draws less current from the pass transistor’s base drive, so the pass transistor can supply more current to the load.

## What we measured

We measured DC voltage and load current with a multimeter. For ripple, we used AC coupling on the oscilloscope and recorded peak-to-peak voltages. These are our first set of measurements.

| Quantity | Lighter load | Heavier load |
| --- | ---: | ---: |
| Load current | 54.0 mA | 477.6 mA |
| DC output | 6.13 V | 6.06 V |
| Regulator input ripple | 360 mV p-p | 960 mV p-p |
| Output ripple | 8.0 mV p-p | 24.8 mV p-p |

The output fell by 70 mV. Relative to the lighter-load voltage, that gives **1.14% load regulation** over the measured interval.

```text
(6.13 − 6.06) / 6.13 × 100 = 1.14%
```

Both DC readings fell inside the 6.2 V ±10% voltage band. The highest recorded current was 477.6 mA, so these tests leave the 520 mA design point unverified.

## Why I would repeat the ripple test

A later heavy-load trace showed about 32 mV p-p after several minutes, up from 24.8 mV p-p. That puts the two readings on opposite sides of our 31 mV p-p target. We also found that the point where we referenced the probe affected what appeared on the scope.

I would repeat the test at a fixed load, keep the probe directly across the output with the same scope settings, and record elapsed time and temperature. That would help distinguish changes in the circuit from changes in the measurement setup. A separate input-voltage sweep at fixed load would let me assess line regulation independently.

[Back to projects](https://github.com/a7akz)
