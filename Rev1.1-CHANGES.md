# Rev 1.1 changes

Course updates based on member feedback after working through the course. All content changes are in `index.html`, plus one new image and one CSS size class. Section numbers match the site.

## Footprints

- **2.4.1 Schematic rules:** new card. Confirm every symbol's footprint in its properties before layout. `fsae` parts usually come with one, and passives still need theirs set explicitly.
- **2.4.4 Schematic review & cleanup:** new step. Open **Tools → Assign Footprints** one more time and fix any blank rows before asking for review.
- **2.4.5 Footprint checklist (new subsection):**
  - `fsae` parts already carry the team footprint. KiCad passives use `R_0603` / `C_0603` unless the course says otherwise (for example the 0805 LDO output cap).
  - Copied Proteus blocks bring their footprints along, but confirm none reverted to a generic placeholder.
  - Run **Tools → Assign Footprints** as a last check that every part has the correct footprint.

## MCU pinout (Table 13)

- **2.4.2 MCU block, step 3:** explains matching each net to its *function name* in Table 13 (`USB_DM` / `USB_DP`, `NRST`, `BOOT0`, `SWDIO`, `SWCLK`, `CAN_TX` / `CAN_RX`) instead of the pin label. It still doesn't give away which pins CAN uses.
- **2.4.2 MCU block, new note "Reading Table 13 for analog and timers":**
  - Analog nets (thermistor and scaled ADC) go on pins listing `ADC_IN0`–`ADC_IN9` (pins 10–19). There is no `ADC_EXT`.
  - Timer capture and the status LED data line need `TIMx_CHy`, not `TIMx_CHyN`.
  - SPI needs SCK/MISO/MOSI from the same peripheral.
- **2.4.2 Signal inputs:** scaled ADC nets get routed to an `ADC_INx` pin.
- **2.5.3 Placement flow, step 07:** the GPIO assignment list now names the exact Table 13 functions for:
  - analog inputs (including the thermistor)
  - timer inputs and the LED data line
  - SD card SPI

## Power polygons

- **2.6.1 Routing rules:**
  - **POWER BETWEEN ISLANDS:** names the regulator zones as power polygons and clarifies that input and bypass caps for other blocks get power from the plane through vias, not a long trace from the LDO.
  - **POWER POLYGONS (new):** draw pours with **Place → Add Filled Zone**, use solid pad connections for power, set overlap priority in **Tools → Zone Manager**, and refill with <kbd>B</kbd> (**Edit → Fill All Zones**). In2.Cu has one pour per rail. F.Cu pours are only used around the regulator.
  - **ZONE PROPERTIES (new):** layer and net, clearance, minimum width, pad connections, thermal relief gap and spoke width, and remove islands. Includes a screenshot (`assets/zone-properties.png`) and a note on when we use **Reliefs for PTH** for pours that also connect through-hole pins.
  - **PAD CONNECTIONS (new):** solid vs thermal reliefs vs reliefs for PTH vs none, and their trade-offs. Power pours on this board use solid.
- **2.6.2 Routing flow:**
  - **Step 01:** it's typical practice to draw F.Cu pours around the LDO: `VBUS` on the input side and `+3V3` on the output side, solid pad connections, several vias down to In2.Cu.
  - **Step 05:** one In2.Cu pour per rail covering every power via and pad, solid connections. After refilling, check each power zone in **Tools → Zone Manager** for islands and for bottlenecks where via clearances nearly cut the pour apart.

## KiCad efficiency

- **2.5.2 Align parts in rows and columns:** added **Distribute Horizontally / Vertically** for even spacing.

## Styling

- `styles.css`: new `.concept-figure-md` class (460 px max width) for medium-size screenshots, used by the zone properties image.

## Publishing

Pushing this branch doesn't change the live site. The Pages workflow only deploys on pushes to `main`, so these changes go live when the PR is merged. This file isn't published, since the workflow only copies `index.html`, `styles.css`, `app.js` and `assets/`.
