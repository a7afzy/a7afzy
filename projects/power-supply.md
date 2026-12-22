[Affan Wakil](https://github.com/a7afzy) / Analogue electronics

# Testing a 6.2 V linear power supply

**[6.2 V power supply test report (PDF, 3 pages)](https://github.com/a7afzy/a7afzy/blob/main/reports/6V2-Power-Supply.pdf)**

Our five-person team built a regulated DC supply from a 12 V RMS, 50 Hz AC input. The output fell by just **70 mV** between the two loads. The ripple test was less clear. Our first reading was below the 31 mV peak-to-peak limit, but a later reading exceeded it.

**My contribution** included comparing design options, assembling the prototype, planning and running tests, analysing the measurements and writing the report. My teammates carried out the detailed design calculations and circuit simulation.

| Regulated supply | Resistive test loads |
| :---: | :---: |
| ![Bridge rectifier, reservoir capacitor and two-transistor regulator on stripboard](../assets/supply.jpg) | ![Load board with eighteen parallel 220 ohm resistors and two 56 ohm resistors in series](../assets/load-board.png) |

*Prototype photographs from our team’s lab report.*

## Why the load needed its own board

At 6.2 V, a 12 Ω load dissipates about **3.2 W**. To share that dissipation, we connected eighteen 220 Ω resistors in parallel for a nominal 12.2 Ω load. The lighter load used two 56 Ω resistors in series. These are nominal resistance values. The results below use measured current.

## How the circuit works

The full-wave bridge charges a 4,700 µF reservoir capacitor twice per input cycle. Between peaks, the capacitor supplies the load. Increasing the current makes the capacitor discharge further, increasing ripple at the regulator input.

The regulator uses a 4.7 V Zener reference, a feedback divider and two transistors. When the output falls, the divider voltage falls with it. The control transistor then draws less current from the pass transistor’s base drive, allowing the pass transistor to supply more current to the load.

## What we measured

We used a multimeter for the DC output and load current, and an AC-coupled oscilloscope for peak-to-peak ripple.

![Both DC levels and the initial and repeat output ripple measurements compared with the 31 mV limit](../assets/supply-results.svg)

| First test | Lighter load | Heavier load |
| --- | ---: | ---: |
| Load current | 54.0 mA | 477.6 mA |
| DC output | 6.13 V | 6.06 V |
| Regulator input ripple | 360 mV p-p | 960 mV p-p |
| Output ripple | 8.0 mV p-p | 24.8 mV p-p |

[Open the measurement data (CSV)](supply-measurements.csv) · Blank repeat-test fields indicate values omitted from this comparison.

Using the lighter-load voltage as the reference, **load regulation was 1.14%** across the measured interval.

```text
(6.13 − 6.06) / 6.13 × 100 = 1.14%
```

Both outputs were inside the 6.2 V ±10% band, and the measured regulation was below our 5% limit. Our highest measured current was 477.6 mA, so the 520 mA design point remains unverified.

## Why I would repeat the ripple test

At the heavier load, we initially measured 24.8 mV p-p. Several minutes into a later test we saw about 32 mV p-p. Those two readings sit on opposite sides of the 31 mV limit. We also saw that the probe reference affected the trace, so the measurements alone cannot tell us how much of the change came from warming up.

I would repeat the test at a fixed load with the probe directly across the output, hold the scope settings constant and record elapsed time and temperature. I would assess line regulation separately by varying the input voltage at a fixed load.

[Back to projects](https://github.com/a7afzy)
