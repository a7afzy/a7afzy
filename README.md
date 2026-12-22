# Syed Affan Wakil

<a href="https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md"><img align="right" width="232" src="https://raw.githubusercontent.com/a7afzy/a7afzy/main/assets/supply.jpg" alt="Our 6.2 V power supply prototype on stripboard"></a>

I’m Affan, a second-year Electrical and Electronic Engineering student at **Queen Mary University of London**. I’m interested in RF and communications, embedded systems and power electronics.

I like finding out where the calculations and the bench disagree. When our 6.2 V supply passed one ripple test and missed the limit on the next, I wanted to know how much of the difference came from the circuit and how much came from the way we measured it.

**Seeking a 12-month industrial placement from summer 2027.**  
[LinkedIn](https://www.linkedin.com/in/affanwakil/) · [STM32 test log](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md) · [Power supply test results](https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md#what-we-measured)

<br clear="right">

## Selected projects

| Project | What I built or investigated |
| --- | --- |
| **[STM32 closed-loop motor controller](https://github.com/a7afzy/a7afzy/blob/main/projects/stm32.md)**<br><a href="https://github.com/a7afzy/a7afzy/blob/main/projects/stm32.md"><img width="108" src="https://raw.githubusercontent.com/a7afzy/a7afzy/main/assets/stm32-setup.jpg" alt="My STM32, motor driver and gearmotor on the bench"></a> | I built a MOSFET driver and wrote a PI speed controller in embedded C. The motor held **250 RPM at 84% duty** and needed full duty for 300 RPM. I used the encoder to check tracking at five speeds. [Test data (CSV)](https://github.com/a7afzy/a7afzy/blob/main/projects/stm32-measurements.csv) · [Firmware](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/STM32/DC%20Motor%20STM32/Core/Src/main.c) · [Build log](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md) |
| **[6.2 V DC supply](https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md)** | I helped build and test a two-transistor regulator in a team of five. The output dropped **70 mV** as load current rose from 54 to 477.6 mA. [Measurement data](https://github.com/a7afzy/a7afzy/blob/main/projects/supply-measurements.csv) |
| **[8051 keypad and display](https://github.com/a7afzy/a7afzy/blob/main/projects/keypad-display.md)** | I wrote assembly to scan **16 keys** and multiplex four digits through an 8255. I tested why a delay in the key-release routine made the display flicker. [Watch the keypad in action](https://github.com/a7afzy/a7afzy/blob/main/assets/keypad-demo.gif) |
| **[IPv4 networks and DHCP](https://github.com/a7afzy/a7afzy/blob/main/projects/ipv4-dhcp.md)** | I tested multi-router networks in Packet Tracer and wrote a report on DHCP. I explore why one device can lose connectivity while another on the same network keeps working. |
| **SUMO competition robot** | I took a leading role in our team’s build. I assembled the robot, soldered the driver and sensor circuits and wrote the Arduino code. We tested how the robot responded to its sensors before competing in the arena. |

## Other hands-on work

- **Console controller repairs** — I traced stick drift and damaged connections using schematics and a multimeter, replaced faulty parts and tested each controller before resale.
- **Analogue timing circuit** — I led a team building an astable multivibrator for a buzzer. We used an oscilloscope to check the waveform against a 60% duty-cycle target.
