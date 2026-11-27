# Lab 04 – Pico Button Toggle (C++) 🔘💡

**Day 7 of learning electronics from zero**

Press the button once → LED **ON**. Press again → LED **OFF**.
This time in **C++** using the **Arduino IDE** instead of MicroPython. It took me HOURS 😩 but it works!

---

## Parts used

| Part | Qty |
|---|---|
| Raspberry Pi Pico (RP2040 clone) | 1 |
| Push button (4 legs) | 1 |
| LED | 1 |
| Resistor (220Ω–1kΩ) | 1 |
| Breadboard + jumper wires | 1 |
| USB-C cable | 1 |

---

## Circuit

```
LED:     GP15 → resistor → LED long leg (+)
                           LED short leg (−) → GND

Button:  GP14 → button leg
                button diagonal leg → GND
```

### Rules I learned the hard way ⚠️
1. The button must **straddle the centre gap** of the breadboard
2. Use **diagonal legs** of the button (the 4 legs are 2 pairs that are always connected)
3. The **button circuit and LED circuit must never share a row**
4. Keep the Pico's **4-pin debug (SWD) header out** of the breadboard

---

## Setting up the Pico in the Arduino IDE

1. **Tools → Board → Boards Manager**
2. Search **"Arduino Mbed OS RP2040 Boards"** (the official Arduino package) → **Install**
3. **Tools → Board →** Arduino Mbed OS RP2040 Boards → **Raspberry Pi Pico**

### Uploading (BOOT mode)
1. **Hold BOOT**
2. **Press and release RST**
3. **Release BOOT**
4. Click **Upload** →

Linux USB permission fix (run once):
```bash
sudo ~/.arduino15/packages/arduino/hardware/mbed_rp2040/<VERSION>/post_install.sh
```

**Port:** `/dev/ttyACM0`

---

## Version 1 – LED on while holding the button

```cpp
const int LED_PIN = 15;
const int BUTTON_PIN = 14;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    digitalWrite(LED_PIN, HIGH);
  } else {
    digitalWrite(LED_PIN, LOW);
  }
}
```

### INPUT_PULLUP explained
- The Pico has a built-in resistor (~50kΩ) that pulls the pin **HIGH** when nothing is happening
- Pressing the button connects the pin to **GND** → it reads **LOW**
- So: **pressed = LOW**, **not pressed = HIGH** (called "active-low")

---

## Version 2 – Toggle (final) ✅

```cpp
const int LED_PIN = 15;
const int BUTTON_PIN = 14;
bool ledOn = false;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    delay(50);
    if (digitalRead(BUTTON_PIN) == LOW) {
      ledOn = !ledOn;
      if (ledOn) {
        digitalWrite(LED_PIN, HIGH);
      } else {
        digitalWrite(LED_PIN, LOW);
      }
      while (digitalRead(BUTTON_PIN) == LOW) { }
      delay(50);
    }
  }
}
```

### How it works

- `bool ledOn = false;` → a **variable** (memory) that remembers if the LED is on or off
- `ledOn = !ledOn;` → `!` means **NOT**, which flips true ↔ false
- `delay(50)` + checking again → **debouncing** (see below)
- `while (... == LOW) { }` → **wait until the button is released**, so one press = one toggle

### What is button bounce?
When you press a button, the metal contacts **bounce** for a few milliseconds:
**ON-OFF-ON-OFF-ON**. The Pico is so fast it sees several presses! Without debouncing, the LED flips twice and looks like nothing happened. Waiting 50ms and checking again fixes it.

---

## Problems I hit 🐛

| Problem | Cause | Fix |
|---|---|---|
| `exit status 1` on upload | Pico not in BOOT mode | Hold BOOT, press RST, release BOOT, then upload |
| "Could not detect the port after upload" | The Pico restarted after uploading | Usually **means it worked**! |
| LED backwards (on, press = off) | LED/resistor row shared with the GP14 wire, and the button not across the gap | Separate the rows, straddle the gap |
| LED never lit | Bad connection | Tested the LED on **3V3** first to find the problem |
| Toggle looked dead | **Button bounce** flipped the LED twice | Debounce + wait-for-release code |

---

## What I learned

- C++ on the Pico with the Arduino IDE
- `INPUT_PULLUP` and active-low buttons
- Variables as memory (`bool`)
- The `!` (NOT) operator
- Button bounce and debouncing
- `while` loops
- Breadboard rows matter. One wrong row = backwards circuit!

**Next:** 👉 [Lab05 – Push Button Subscribe Sign](../Lab05_Subscribe_Sign)
