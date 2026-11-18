# Day 1: Current, Voltage, Resistance & Ohm's Law

**Date:** 2026-11-18
**Source:** YouTube electronics lessons (whiteboard series)

---

## 1. The three basics

| Quantity | Symbol | Unit | In simple words |
|----------|--------|------|-----------------|
| **Current** | I | Ampere (A) | How much electricity is flowing |
| **Voltage** | V | Volt (V) | The "push" that makes current flow |
| **Resistance** | R | Ohm (Ω) | How much something blocks the flow |

**Water pipe analogy:** voltage is the water pressure, current is how much water flows, and resistance is how narrow the pipe is.

### Current: electron flow vs conventional current
- Electrons actually move from **− to +**.
- But in circuit diagrams we draw current going from **+ to −**. This is called *conventional current* (the "hole current" in the video).
- Both describe the same thing. Just use **+ → −** when drawing circuits.

## 2. DC vs AC
- **DC (Direct Current):** flows in one direction only. Examples: batteries, phone chargers, the 12V supplies used in security systems.
- **AC (Alternating Current):** changes direction back and forth. Example: wall power, which is 230V and 50Hz in Australia.

## 3. Open circuit vs Short circuit
- **Open circuit:** the path is broken (like a cut wire or an open switch), so **no current flows**.
- **Short circuit:** current takes a shortcut that skips the load. Resistance is almost zero, so a **huge current** flows. This causes heat, blown fuses, damaged parts or fire. The load (e.g. a fan) stops working because no current goes through it.

## 4. Circuit components

| Component | What it does |
|-----------|--------------|
| **Battery / voltage source** | Provides the voltage (the push) |
| **Resistor** | Limits current |
| **Capacitor** | Stores energy in an **electric field** between two plates |
| **Inductor** | Stores energy in a **magnetic field** inside a coil |
| **Diode** | Lets current flow **one way only**. It will not allow electricity to move backward |
| **LED** | A diode that gives off light. It has polarity: the long leg goes to + |
| **Transistor** | Works as a **switch** (on/off) or an **amplifier** (makes a small signal bigger) |
| **Transformer** | Steps AC voltage **up or down** (e.g. 230V → 12V) |

## 5. Ohm's Law

> **V = I × R**

Rearranged:
- **V = I × R** to find voltage
- **I = V ÷ R** to find current
- **R = V ÷ I** to find resistance

Trick to remember it: draw a triangle with **V on top** and **I × R on the bottom**. Cover the one you want to find, and what's left is the formula.

### Worked example: two resistors in series
A 12V battery with R1 = 1Ω and R2 = 2Ω in series. The current is 4A.

```
      I = 4A →
  ┌──── R1 (1Ω) ────┐
  │                 │
 (+)               R2 (2Ω)
 12V                │
 (−)                │
  └─────────────────┘
```

- Voltage across R1: V1 = I × R1 = 4 × 1 = **4V**
- Voltage across R2: V2 = I × R2 = 4 × 2 = **8V**
- Check: 4V + 8V = **12V**, which equals the battery voltage ✅

**Lesson:** in a series circuit, the voltages across the parts **add up to the source voltage**. The bigger resistor gets the bigger share.

(Where did 4A come from? Total R = 1 + 2 = 3Ω, so I = V ÷ R = 12 ÷ 3 = 4A.)

### Real-world example: choosing a resistor for an LED
An LED needs a resistor, or it will burn out.

- Power source: **9V**
- LED forward voltage: **3.2V** (the voltage the LED "uses")
- LED current: **24mA = 0.024A** (mA ÷ 1000 = A)

**R = (Source V − LED forward V) ÷ Current**
R = (9 − 3.2) ÷ 0.024 = 5.8 ÷ 0.024 = **≈ 242Ω**

The video rounded this to **240Ω**. If you can't buy the exact value, pick the **next bigger** standard resistor so the LED is safe.

## 6. Power

> **P = V × I** (unit: Watts, W)

Power is how much energy is used per second. It is the same reason resistors get hot.

Example: the LED above uses P = 3.2V × 0.024A ≈ **0.077W**.

---

## What confused me
- Why current is drawn the "wrong" way (+ → −). Answer: it's just a convention from before electrons were discovered.

## Next time
- [ ] Kirchhoff's Current Law (KCL): the current going **into** a point equals the current coming **out**
- [ ] Kirchhoff's Voltage Law (KVL)
- [ ] Series vs parallel resistors
- [ ] Buy a multimeter and starter kit, then actually light an LED with a resistor
