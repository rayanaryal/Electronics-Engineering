# Lab 01: LED with Push Button

**Date:** 2026-11-20
**Goal:** Build my first circuit: press a button to light an LED.

![Circuit working](circuit.jpg)

## Parts
| Part | Value |
|------|-------|
| Battery | 2 × AA = 3V (old TV remote as holder, wires soldered by me) |
| Resistor | 1kΩ |
| LED | Red |
| Push button | Momentary (on only while pressed) |
| Breadboard | Mini, 170 holes |

## Schematic
![Schematic](schematic.png)

**Current path:** + → red wire → LED → jumper → button → resistor → black wire → −

## The maths (Ohm's law)
- Battery = 3V, red LED uses about 2V, so 1V is left across the resistor
- I = V ÷ R = 1 ÷ 1000 = **0.001A = 1mA**

## What went wrong (and how I fixed it)
- **Button not working:** it sat in one half of the breadboard. Fix: put it across the centre gap.
- **Breadboard confusion:** holes connect in columns of 5, at right angles to the centre gap.
- **Checked power first:** measured 3V at the wire ends with my multimeter.

## What I learned
- Open circuit = gap in the loop = LED off
- Closed circuit = complete loop = LED on
- A resistor limits current so the LED doesn't burn out

## Next time
- [ ] Measure the real current with my multimeter (mA mode)
- [ ] Try a 220Ω resistor and compare the brightness
