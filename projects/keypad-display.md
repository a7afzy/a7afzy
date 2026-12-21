[Affan Wakil](https://github.com/a7akz) / Embedded systems

# Why a held key made my display flicker

I wrote an 8051 assembly program to read a 4 × 4 keypad and drive four seven-segment digits through an 8255 programmable peripheral interface. I wanted one entry per press, even when I kept a finger on the key.

The keypad and display shared a timing problem. The software had to wait for a key to be released while still giving every display digit a turn.

## Interface

| 8255 port | Connection | Job |
| --- | --- | --- |
| A | Segment lines | Write the pattern for a single character |
| B | Digit selects | Enable one digit at a time |
| C, upper four bits | Keypad rows | Drive the row being scanned |
| C, lower four bits | Keypad columns | Read the active column |

I first checked for a press with every row high. That told me the column, but several keys shared each column. Driving one row at a time let me identify the key and look up its segment pattern. Each new character shifted the previous entries one place along. The F key cleared all four digits.

## A useful comparison

With a plain delay in the key-handling path, the display visibly flickered when I pressed or held a key. Using the display routine during the wait kept the digits refreshing. I disabled all digits before changing the segment pattern, then selected the next digit.

I estimated a complete scan at about 8.4 ms, or roughly 120 Hz, assuming a conventional 12 MHz, 12-clock 8051. That figure comes from instruction timing.

| Hardware check | Observation |
| --- | --- |
| Press each of the 16 keys | Each gave the expected character or clear action |
| Enter 1, 2, 3, 4 slowly and quickly | The digits appeared in the expected order |
| Hold a single key | One entry until release |
| Press a second key while holding the first | The second key could be ignored |

## Design limit

The release check suppresses repeated entries while a key is held. It does not independently debounce the first contact. For more consistent refresh timing, I would test a timer-driven display routine and make sure it could never interrupt a keypad transaction halfway through an 8255 bus operation.

[Back to projects](https://github.com/a7akz)
