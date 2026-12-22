[Affan Wakil](https://github.com/a7afzy) / Embedded systems and control

# Closed-loop motor speed control on an STM32

I wanted to type a speed into a terminal and have the motor hold it without having to guess the PWM duty. I soldered a MOSFET driver for a 6 V N20 gearmotor and wrote the feedback controller in C on a NUCLEO-G474RE.

**[Engineering log](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md) · [Test results (CSV)](stm32-measurements.csv) · [Controller code](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/STM32/DC%20Motor%20STM32/Core/Src/main.c) · [Project repository](https://github.com/a7afzy/dc-motor-controller-stm32)**

## From encoder pulses to RPM

| Bench setup | Encoder check |
| :---: | :---: |
| <img width="290" src="../assets/stm32-setup.jpg" alt="The Nucleo board wired to my soldered motor driver and N20 gearmotor on the bench"> | <img width="470" src="../assets/stm32-encoder.png" alt="Two encoder channels on an oscilloscope with a measured phase difference of 89.06 degrees"> |
| The motor, driver and STM32 during closed-loop testing. | The two Hall encoder signals are about a quarter of a cycle apart. |

I recorded **58,757 encoder counts over 41 turns** of the output shaft. That gave me about 1,433 counts per revolution. I used the change in count and the actual elapsed time to calculate RPM, since serial input could delay a nominal 50 ms update.

The proportional term responds to the current speed error. The integral term keeps track of past error, so the motor can keep running at the required duty even when the speed error reaches zero.

## What happened on the bench

![Final PWM duties at 0, 100, 150, 200, 250 and 300 RPM were 0, 29, 42.1, 59.7, 84 and 100 percent respectively.](../assets/stm32-results.svg)

At **250 RPM** the controller could still increase duty if the motor slowed down. At **300 RPM** it was already driving the motor at full duty. That matters if the load increases.

Across the five running targets, the encoder readings typically stayed within about **±1 RPM** of the target after settling. This measures tracking against the controller’s own feedback. The log gives no independent measurement of absolute speed.

The [CSV](stm32-measurements.csv) summarises the [six recorded operating points](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md?plain=1#L971-L978), including a stop command.

## Changing the target

<img width="360" src="../assets/stm32-step.png" alt="Serial terminal showing target and measured speeds of 252 RPM and then 100 RPM">

I changed the target from 252 to 100 RPM over UART. The terminal shows the two readings either side of the change. I saw brief overshoot on larger changes, so a useful next test would be to record speed and duty against time under a known load.

One bug was a single line of C. My first correction used `(1 / 6) * error`. Integer division made the gain zero, so even a large speed error produced no correction. I switched to floating-point arithmetic and checked the response on the bench.

[Original photos and captures](https://github.com/a7afzy/dc-motor-controller-stm32/tree/main/photos/Stage%208%20Evidence) · [Full build log](https://github.com/a7afzy/dc-motor-controller-stm32/blob/main/docs/project_logs.md) · [Back to my projects](https://github.com/a7afzy#selected-projects)
