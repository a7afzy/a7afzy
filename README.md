# Syed Affan Wakil

I’m Affan, a second-year Electrical and Electronic Engineering student at **Queen Mary University of London**. I’m looking for an **internship, industrial placement or degree apprenticeship starting in summer 2027**.

I like building things and finding out where my calculations and measurements disagree. When our power supply passed one ripple test and missed the next, I wanted to find out how much of the difference came from the circuit and how much came from the way we measured it.

[LinkedIn](https://www.linkedin.com/in/affanwakil/) · [Motor controller repository](https://github.com/a7afzy/dc-motor-controller-stm32) · [Engineering log](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md)

## Selected projects

| [STM32 motor control](https://github.com/a7afzy/dc-motor-controller-stm32) | [6.2 V linear supply](https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md) | [8051 keypad and display](https://github.com/a7afzy/a7afzy/blob/main/projects/keypad-display.md) |
| :---: | :---: | :---: |
| <a href="https://github.com/a7afzy/a7afzy/blob/main/projects/stm32.md"><img height="184" src="https://raw.githubusercontent.com/a7afzy/a7afzy/main/assets/stm32-setup.jpg" alt="Nucleo, MOSFET driver and 6 V gearmotor under test"></a> | <a href="https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md"><img height="184" src="https://raw.githubusercontent.com/a7afzy/a7afzy/main/assets/supply.jpg" alt="Our rectifier and two-transistor regulator on stripboard"></a> | <a href="https://github.com/a7afzy/a7afzy/blob/main/projects/keypad-display.md"><img height="184" src="https://raw.githubusercontent.com/a7afzy/a7afzy/main/assets/keypad-demo.gif" alt="Keypad demo showing four E key presses and F clearing the display"></a> |
| I built the MOSFET driver and wrote the PI controller in C. The motor held **250 RPM at 84% duty** and needed full duty for 300 RPM. | I helped build and test our team’s supply. The output fell **70 mV** as load current rose from 54 to 477.6 mA. | I wrote assembly to scan **16 keys** and drive four digits through an 8255. I traced a display flicker to a delay in the key-release routine. |
| [Bench tests](https://github.com/a7afzy/a7afzy/blob/main/projects/stm32.md) · [Code](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/STM32/DC%20Motor%20STM32/Core/Src/main.c) · [CSV](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/data/stage-8.csv) | [Ripple tests](https://github.com/a7afzy/a7afzy/blob/main/projects/power-supply.md#what-we-measured) · [CSV](https://github.com/a7afzy/a7afzy/blob/main/projects/supply-measurements.csv) · [Report (PDF)](https://github.com/a7afzy/a7afzy/blob/main/reports/6V2-Power-Supply.pdf) | [Key scanning](https://github.com/a7afzy/a7afzy/blob/main/projects/keypad-display.md) · [Demo](https://github.com/a7afzy/a7afzy/blob/main/assets/keypad-demo.gif) · [Report (PDF)](https://github.com/a7afzy/a7afzy/blob/main/reports/8051-Keypad-Display.pdf) |

## More engineering work

- **[IPv4 networks and DHCP](https://github.com/a7afzy/a7afzy/blob/main/projects/ipv4-dhcp.md)** — I configured multi-router networks in Packet Tracer and wrote about why a device with an IP address can still lose connectivity. [Report (PDF)](https://github.com/a7afzy/a7afzy/blob/main/reports/IPv4-and-DHCP.pdf)
- **SUMO competition robot** — I took a leading role in our team’s build, soldered the driver and sensor circuits, assembled the robot and wrote Arduino code. We tested its response to sensors before competing.
- **Console controller repairs** — I traced stick drift and damaged connections using schematics and a multimeter, replaced faulty parts and tested each controller before resale.
- **[Traffic-light system specification](https://github.com/a7afzy/a7afzy/blob/main/projects/traffic-lights.md)** — I led the research and specification for a group project on pedestrian crossings. We looked at how to give emergency vehicles priority while allowing people enough time to cross.
- **Astable multivibrator and buzzer** — I led the team that built and soldered the circuit. We used an oscilloscope to check the output frequency and compare the duty cycle with our 60% target.
