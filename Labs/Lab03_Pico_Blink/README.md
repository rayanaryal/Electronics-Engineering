# Lab 03 – Raspberry Pi Pico Blinks an LED 💡

**Day 6 of learning electronics from zero**

My first program on the **Raspberry Pi Pico (RP2040)**, the board I soldered on Day 5. It blinks an external LED using **MicroPython**.

---

## Parts used

| Part | Qty |
|---|---|
| Raspberry Pi Pico (RP2040 clone, USB-C) | 1 |
| LED | 1 |
| 1kΩ resistor | 1 |
| Breadboard + jumper wires | 1 |
| USB-C cable | 1 |

---

## Circuit
![Pico blink circuit](Pico_Blink_Schematic.png)

```
GP15 → 1kΩ resistor → LED long leg (+)
                      LED short leg (−) → GND
```

### GP numbers vs physical pins
The Pico has **two numbering systems**:
- **GP numbers** (GP0–GP28): used in the **code**
- **Physical pin numbers** (1–40): the position on the board

**GP15 is not physical pin 15!** Always check the labels printed on the board.

### Ohm's law check ⚡

```
Current = (Pico voltage − LED voltage) ÷ resistance
        = (3.3V − 2V) ÷ 1000Ω
        ≈ 1.3 mA
```
Safe, but **dim**. With a **220Ω** resistor it's about **6 mA**, which is brighter. (Never go below 100Ω.)

---

## Step 1 – Put MicroPython on the Pico

1. **Hold the BOOT button** and plug in the USB cable
2. A drive called **RPI-RP2** appears on the laptop
3. Drag the **MicroPython .uf2 file** onto that drive
4. The drive **disappears** and the Pico restarts. ✅ That's normal; it means it worked!

**UF2** = the file format used to load firmware onto the Pico.

---

## Step 2 – Thonny (the code editor)

**Thonny** is a simple Python editor that can talk to the Pico.

1. Install and open **Thonny**
2. Bottom-right corner → choose **MicroPython (Raspberry Pi Pico)**
3. The Shell shows `MPY: soft reboot` → the Pico is connected ✅

---

## The code (MicroPython)

```python
from machine import Pin
import time

led = Pin(15, Pin.OUT)

while True:
    led.toggle()
    time.sleep(0.5)
```

### How it works

- `from machine import Pin` → loads the tool for controlling pins
- `Pin(15, Pin.OUT)` → GP15 is an **output**
- `while True:` → repeat **forever**
- `led.toggle()` → on → off → on → off...
- `time.sleep(0.5)` → wait **half a second**

---

## Problems I hit 🐛

| Problem | Cause / Fix |
|---|---|
| No continuity beep on the multimeter | Normal when probes aren't touching a connection. Probe-to-GND beeped, so the meter worked |
| No USB-C cable | Needed a USB-C cable for this clone board |
| RPI-RP2 drive disappeared after dragging the .uf2 | **Normal!** The Pico restarted into MicroPython |
| Didn't know how to open Thonny | Search **Thonny** in the apps menu |
| LED very dim | 1kΩ only gives ~1.3 mA → use 220Ω for brighter |

### Was soldering needed for the power light?
**No.** The Pico's power LED lights up from the **USB cable alone**. Soldering the header pins was needed to plug the Pico **into the breadboard** and connect our LED.

---

## What I learned

- The Pico is a **3.3V** microcontroller (the Uno is 5V)
- Firmware (UF2) vs code (my program)
- GP numbers vs physical pin numbers
- Using Ohm's law to choose a resistor
- MicroPython basics: `Pin`, `while True`, `sleep`

**Next:** I switched from MicroPython to **C++ (Arduino IDE)** for Day 7 👉 [Lab04](../Lab04_Pico_Button_Toggle)
