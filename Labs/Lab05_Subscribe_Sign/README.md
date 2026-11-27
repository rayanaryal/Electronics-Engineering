# Lab 05 – Push Button "PLEASE SUBSCRIBE" Sign 🔴🔔

![Push button subscribe sign on my wall](subscribe_sign.png)

**Day 8 of learning electronics from zero**

Press one button → a giant, flashing, red **"Please ★SUBSCRIBE★ Rajan Says"** appears on my wall through a projector, with a bell sound.

---

## How it works

```
Push button → Arduino Uno → USB (Serial) → Laptop (web page) → HDMI → Projector → Wall
```

1. The **Arduino Uno** watches the push button.
2. When pressed, the Uno sends a message to the laptop over USB (**Serial communication**).
3. A **web page** (HTML + CSS + JavaScript) listens to the Uno using the **Web Serial API**.
4. The page shows a big flashing sign and plays a bell sound.
5. The laptop screen is mirrored to a **projector** with HDMI.

---

## Parts used

| Part | Qty |
|---|---|
| Arduino Uno (CH340 USB) | 1 |
| Push button | 1 |
| Breadboard | 1 |
| Jumper wires (male-to-male) | 2 |
| USB cable (Uno → laptop) | 1 |
| Laptop (Ubuntu) + Brave browser | 1 |
| Projector + HDMI cable | 1 |
| MAX7219 8×8 LED matrix (Part 1) | 1 |

---

## Part 1 – LED Matrix (MAX7219)

First I tried showing "PLEASE SUBSCRIBE" on an 8×8 LED matrix.

### Wiring

| Matrix pin | Uno pin |
|---|---|
| VCC | 5V |
| GND | GND |
| DIN | 12 |
| CS | 10 |
| CLK | 11 |

### Library
Installed from the official Arduino **Library Manager**: `MD_Parola` (+ dependency `MD_MAX72XX`).

### Code – words one after another (arrays)

```cpp
#include <MD_Parola.h>
#include <MD_MAX72xx.h>
#include <SPI.h>

#define HARDWARE_TYPE MD_MAX72XX::FC16_HW
#define MAX_DEVICES 1
#define DATA_PIN 12
#define CLK_PIN 11
#define CS_PIN 10

MD_Parola P = MD_Parola(HARDWARE_TYPE, DATA_PIN, CLK_PIN, CS_PIN, MAX_DEVICES);

const char *words[] = {"PLEASE", "SUBSCRIBE"};
int current = 0;

void setup() {
  P.begin();
  P.setIntensity(5);
  P.displayText(words[current], PA_CENTER, 80, 1000, PA_SCROLL_LEFT, PA_SCROLL_LEFT);
}

void loop() {
  if (P.displayAnimate()) {
    current = current + 1;
    if (current > 1) {
      current = 0;
    }
    P.displayText(words[current], PA_CENTER, 80, 1000, PA_SCROLL_LEFT, PA_SCROLL_LEFT);
    P.displayReset();
  }
}
```

### What I found out
An 8×8 matrix is only **8 dots wide**, and one letter needs about 5–6 dots, so a whole word can't show at once. It has to scroll. A bigger display (4-in-1 or 8-in-1 matrix) is needed for whole words. So I moved to the projector idea 👇

---

## Part 2 – Button → Laptop (Serial)

### Wiring
- **Uno pin 2** → one leg of the push button
- **Diagonal leg** of the button → **Uno GND**
- The button must **straddle the centre gap** of the breadboard

### Arduino code

```cpp
const int BUTTON_PIN = 2;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    Serial.println("PLEASE SUBSCRIBE!");
    delay(500);
  }
}
```

- `INPUT_PULLUP` → the pin reads HIGH normally, LOW when pressed
- `Serial.begin(9600)` → starts talking to the laptop at 9600 baud
- `Serial.println()` → sends a message to the laptop
- `delay(500)` → stops one press sending lots of messages

---

## Part 3 – The Subscribe Sign (web page)

Saved as `subscribe.html` and opened in **Brave** (Chrome-based browsers and Firefox 151+ support Web Serial).

```html
<!DOCTYPE html>
<html>
<head>
<style>
body { margin: 0; background: black; height: 100vh; display: flex; align-items: center; justify-content: center; }
#sign { color: red; font-family: Impact, sans-serif; font-weight: bold; font-size: 10vw; text-align: center; text-shadow: 0 0 40px red; visibility: hidden; animation: flash 0.5s infinite; }
@keyframes flash { 50% { opacity: 0.3; } }
button { position: fixed; top: 20px; left: 20px; font-size: 20px; }
</style>
</head>
<body>
<button id="connect">Connect to Uno</button>
<div id="sign">Please<br>★SUBSCRIBE★<br>Rajan Says</div>

<script>
const sign = document.getElementById("sign");
const btn = document.getElementById("connect");
let timer;
let audio;

function bellNote(freq, delay) {
  const start = audio.currentTime + delay;
  const ratios = [1, 2, 3, 4.2];
  const volumes = [0.25, 0.12, 0.06, 0.03];
  for (let i = 0; i < ratios.length; i++) {
    const osc = audio.createOscillator();
    const gain = audio.createGain();
    osc.type = "sine";
    osc.frequency.value = freq * ratios[i];
    gain.gain.setValueAtTime(volumes[i], start);
    gain.gain.exponentialRampToValueAtTime(0.001, start + 2);
    osc.connect(gain);
    gain.connect(audio.destination);
    osc.start(start);
    osc.stop(start + 2);
  }
}

function ding() {
  bellNote(1047, 0);
  bellNote(1568, 0.15);
}

btn.onclick = async () => {
  audio = new AudioContext();
  const port = await navigator.serial.requestPort();
  await port.open({ baudRate: 9600 });
  btn.style.display = "none";
  const reader = port.readable.getReader();
  while (true) {
    await reader.read();
    if (sign.style.visibility !== "visible") {
      ding();
    }
    sign.style.visibility = "visible";
    clearTimeout(timer);
    timer = setTimeout(() => sign.style.visibility = "hidden", 5000);
  }
};
</script>
</body>
</html>
```

### The 3 languages
- **HTML** → what's on the page (text, button)
- **CSS** → how it looks (big red glowing letters, flashing)
- **JavaScript** → what it does (listens to the Uno, plays the bell)

### How the bell sound works 🔔
A real bell is **several tones ringing together** that fade out. The code mixes **4 tones** (ratios 1, 2, 3, 4.2). The odd 4.2 makes it sound metallic. Two notes (C = 1047 Hz, then G = 1568 Hz) make the "ding-DING!"

---

## How to run it

1. Upload the Arduino code to the Uno.
2. **Close the Arduino IDE** (only one program can use the USB port at a time).
3. Open `subscribe.html` in Brave.
4. Click **Connect to Uno** → pick the Uno → **Connect**.
5. Press **F11** for full screen.
6. Laptop → HDMI → projector, then **Super + P → Mirror**.
7. Press the button 🔴🔔

---

## Errors I hit (and fixed) 🐛

| Error | Cause | Fix |
|---|---|---|
| Button did nothing | Typo `getElementByIs` | Correct spelling: `getElementById` |
| `SyntaxError: Unexpected string` | Mismatched quotes `'visible"` | Use matching quotes `"visible"` |
| `Failed to open serial port` | Another program/tab was using the Uno | Close the IDE and other tabs, replug USB, refresh |
| `No port selected by the user` | Closed the popup without choosing | Click Connect and pick the Uno |
| `Cannot set properties of undefined` | Typo when creating the oscillator | `audio.createOscillator()` |
| `function ding(0 {` | Typed `0` instead of `)` | `function ding() {` |

**Tip:** press **Ctrl + Shift + J** in the browser to open the Console. It shows the error and the line number.

---

## What I learned

- Installing libraries from the Arduino Library Manager
- **Arrays** and making my own **functions**
- **Serial communication**: a board talking to a computer
- HTML, CSS and JavaScript basics
- Making sounds with code (oscillators, frequency, volume fade)
- Debugging with the browser Console
- The difference between a microcontroller (Uno, Pico) and a computer (Raspberry Pi 4)

---

## Next steps
- 🎯 Turn this into a **trivia-night buzzer system** (first team to press wins)
- 📺 Use the **Raspberry Pi 4** to plug straight into the projector without a laptop

👈 Previous: [Lab04 – Pico Button Toggle](../Lab04_Pico_Button_Toggle)
