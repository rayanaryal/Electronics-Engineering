# Soldering 101 🔥

**Days 4–5 of learning electronics from zero**

Day 4: soldering **really sucked**. The solder wouldn't even melt. 😩
Day 5: **the rematch**. I fixed my iron and soldered header pins onto my Raspberry Pi Pico. 💪

---

## My tools

| Tool | What it's for |
|---|---|
| **Weller WE1010** soldering station | Heats the iron (230V in → 23V transformer inside) |
| Solder | Melts to join metal parts |
| **Flux** | Cleans the metal so solder flows and sticks |
| **Brass wool** | Cleans the tip without scratching it |
| **Tip tinner** | Revives a dirty/black tip |
| Multimeter | Checks joints and shorts (continuity mode) |

---

## Temperature guide 🌡️

**What I use: 250–280°C** (my boss's recommended setting) ✅

| Solder type | Melts at | Typical iron setting |
|---|---|---|
| Leaded solder (63/37) | ~183°C | 250–340°C |
| Lead-free solder | ~217–220°C | 330–370°C |
| ⚠️ Avoid | | **above 400°C** (burns the tip and flux, can damage parts) |

**Lower temperature = longer tip life and less risk of damaging parts.**
If solder melts slowly or the joint looks dull and grainy, go up 10–20°C at a time.

---

## Day 4: why my solder wouldn't melt

Even at 350°C, nothing melted. The problem was the **tip**, not the temperature.

**Cause: an oxidised tip.** The tip had turned **black**. Black oxide doesn't pass heat, so the solder can't melt.

**Fix:**
1. Heat the iron
2. Wipe the tip in **brass wool**
3. Dip it in **tip tinner** (or flux + fresh solder)
4. Repeat until the tip is **shiny silver** ✨
5. Make sure the tip is **pushed in fully** (a loose tip doesn't heat properly)

**Keep it shiny:** always leave a little blob of solder on the tip when you finish. This is called **tinning**, and it protects the tip from oxidising.

### Brass wool vs steel wool
- ✅ **Brass wool:** soft, cleans without damage
- ❌ **Steel wool:** too hard, scratches off the tip's protective plating and kills the tip

### Flux vs "magnetic flux"
Same word, totally different things!
- **Soldering flux** = a chemical paste that cleans metal so solder flows
- **Magnetic flux** = a physics term for the amount of magnetic field passing through an area

---

## Day 5: how to solder a header pin (the rematch)

1. **Push the header pins into a breadboard** to hold them straight, with the board on top
2. Touch the iron to the **pad AND the pin together** (1–2 seconds)
3. Feed solder into the **joint**, not onto the iron tip
4. Remove the **solder** first, then the **iron**
5. The whole thing takes about **3 seconds**

### Good joint vs bad joint

| ✅ Good | ❌ Bad |
|---|---|
| Shiny, smooth **cone/volcano** shape | Big **blob** sitting on top |
| Covers the pad completely | **Thin** joint, with the pad still visible |
| Each pin separate | **Bridge** (solder joining two pins) |

---

## Testing with a multimeter (continuity mode 🔊)

- Probe touching probe → **BEEP** (the meter works)
- **3V3 to GND → silent** ✅ means **no short circuit**. Good!
- If it **beeps** between two neighbouring pins → there's a **solder bridge**. Reheat and remove the extra solder.

---

## Safety ⚠️

- Always put the iron back in its **stand**
- Work with **fresh air** (don't breathe the smoke)
- **Wash your hands** after soldering, especially with leaded solder
- Switch the station **off** when you're done

---

## What I learned

- A dirty tip is the #1 reason solder won't melt
- Heat the **joint**, not the solder
- Brass wool, not steel wool
- Always test for shorts before powering up
- Practice makes it MUCH better (compare Day 4 vs Day 5 😄)
