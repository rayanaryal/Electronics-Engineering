# Lab 02 – Arduino Uno on Linux + Candle Flicker 🕯️

**Day 3 of learning electronics from zero**

First time using a **microcontroller**! I set up the Arduino IDE on Ubuntu Linux and made the Uno's built-in LED flicker like a candle.

---

## Parts used

| Part | Qty |
|---|---|
| Arduino Uno (CH340 USB chip) | 1 |
| USB cable | 1 |
| Laptop running Ubuntu Linux | 1 |

No wiring needed. This uses the Uno's **built-in LED** (marked **L**, connected to pin 13).

---

## Installing the Arduino IDE on Ubuntu

The Arduino IDE comes as an **AppImage** (one file that runs without installing).

```bash
cd ~/Downloads
chmod +x arduino-ide_2.3.11_Linux_64bit.AppImage
sudo apt install libfuse2t64
./arduino-ide_2.3.11_Linux_64bit.AppImage --no-sandbox
```

- `chmod +x` → makes the file allowed to run
- `libfuse2t64` → needed for AppImages on newer Ubuntu
- `--no-sandbox` → lets the IDE start on Ubuntu

💡 **Tip:** type `./ard` and press **Tab**, and the terminal fills in the file name (avoids typos like the version number!).

### Let Linux talk to the Uno (USB permission)

```bash
sudo usermod -a -G dialout $USER
```
Then **log out and back in**.

### In the IDE
- **Tools → Board →** Arduino AVR Boards → **Arduino Uno**
- **Tools → Port →** `/dev/ttyUSB0` (or `/dev/ttyACM0`)

---

## The code

```cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
  randomSeed(analogRead(A0));
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(random(40, 140));
  digitalWrite(LED_BUILTIN, LOW);
  delay(random(10, 50));
}
```

### How it works

- `setup()` → runs **once** when the Uno starts
- `loop()` → runs **forever**, over and over
- `pinMode(LED_BUILTIN, OUTPUT)` → the LED pin is an **output** (we control it)
- `randomSeed(analogRead(A0))` → reads electrical "noise" from an empty pin so the random numbers are different every time
- `digitalWrite(..., HIGH)` → LED **on**
- `digitalWrite(..., LOW)` → LED **off**
- `random(40, 140)` → a random number between 40 and 139
- `delay(...)` → wait that many **milliseconds**

Random on/off times = it looks like a **flickering candle flame** 🕯️

**Language:** C++ (Arduino uses C++ with some ready-made functions).

---

## Errors I hit 🐛

| Error | Cause | Fix |
|---|---|---|
| `wget` 404 error | Typo in the download link | Check spelling, use Tab completion |
| FUSE error when opening AppImage | Missing library | `sudo apt install libfuse2t64` |
| IDE won't start (sandbox) | Ubuntu security setting | Run with `--no-sandbox` |
| `No such file or directory` | Wrong version number (2.3.10 vs **2.3.11**) | Use the real file name (Tab completion) |
| `redefinition of 'void setup()'` | Two programs pasted in one sketch | Only **one** `setup()` and **one** `loop()` per sketch |
| Port not showing | `brltty` (a braille program) grabs the CH340 chip | `sudo apt remove brltty`, then replug |

---

## Upgrade idea: change the colour 🎨

The built-in LED's colour **can't be changed**, because it's fixed on the board. To pick your own colour (e.g. a warm **yellow/orange** candle):

1. Connect an external LED to **pin 9** through a **220Ω resistor**, with the short leg to **GND**
2. In the code, change `LED_BUILTIN` to `9`

---

## What I learned

- What a **microcontroller** is (a tiny computer that runs one program)
- Installing software on Linux from the terminal
- `setup()` vs `loop()`
- Digital output: HIGH / LOW
- Random numbers and delays
- Reading error messages instead of panicking 😅
