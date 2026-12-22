[Affan Wakil](https://github.com/a7afzy) / Embedded systems

# Scanning a keypad without making the display flicker

**[8051 keypad and display lab report (PDF, 3 pages)](https://github.com/a7afzy/a7afzy/blob/main/reports/8051-Keypad-Display.pdf)**

<img align="right" width="210" src="../assets/keypad-demo.gif" alt="Bench demonstration showing four presses of E and F clearing all four digits">

I wrote an 8051 assembly program to read a 4 × 4 keypad and drive four seven-segment digits through an 8255 programmable peripheral interface. I wanted one entry per press, even when I kept a finger on the key.

A delay helped confirm that a key had been released, but the display still needed regular updates. I tested what happened when I replaced the display routine with a plain delay. Pressing a key made the display flicker.

**Bench demo** · I press E four times, then F to clear the display. The clip runs at half speed so you can follow each entry.

<br clear="right">

![Worked example for the number 4, showing the keypad, port reads, segment lookup and four-digit display](../assets/keypad-scan.svg)

## Interface

| 8255 port | Connection | Job |
| --- | --- | --- |
| A | Segment lines | Write the pattern for a single character |
| B | Digit selects | Enable one digit at a time |
| C, upper four bits | Keypad rows | Drive the row being scanned |
| C, lower four bits | Keypad columns | Read the active column |

### Following the 4 key through the circuit

1. With all four rows high, pressing 4 pulls column 0 high. Port C reads `F1h`. That identifies the column, but 1, 4, 7 and A all share it.
2. I drive one row high at a time. When row 1 is high, Port C reads `21h`, identifying row 1 and column 0.
3. The lookup table gives the segment pattern `66h` for 4. The previous entries shift left, and the new digit appears on the right.

The F key clears all four digits.

## Keeping the display refreshed

The program checks for release twice, with one display scan between the checks. That gives the contacts time to settle while each digit gets a turn. Before changing the segment pattern, I blank all four digits, write the next pattern and then enable its digit.

I estimated a complete scan at about 8.4 ms, or roughly 120 Hz, assuming a conventional 12 MHz, 12-clock 8051. That figure comes from instruction timing.

| Hardware check | Observation |
| --- | --- |
| Press each of the 16 keys | Each gave the expected character or clear action |
| Enter 1, 2, 3, 4 slowly and quickly | The digits appeared in the expected order |
| Hold a single key | One entry until release |
| Press a second key while holding the first | The second key could be ignored |

## What happens if I hold down two keys?

*From my lab report, section 3.4*

> If I press ‘1’ and ‘2’ simultaneously, the MCU displays the key it scans and detects first. If I hold ‘1’ and then repeatedly press ‘2’, nothing changes because hiflag is still 0. The program does not register another key until it detects a release, since it was designed primarily for single-key input. This also means that if F is pressed while another key remains held, it may be ignored until both keys are released and F is pressed again.

The release check prevents a held key from repeating, but it leaves the first contact undebounced. If I wanted the clear key to work during another press, I’d need to keep scanning for F while waiting for the first key to be released.

For more consistent refresh timing, I would test a timer-driven display routine and make sure it could never interrupt a keypad transaction halfway through an 8255 bus operation.

[Back to projects](https://github.com/a7afzy)
