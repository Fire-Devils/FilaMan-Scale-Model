# FilaMan Scale v2: Parts List, Print Guide and Assembly

Status 2026-12-12 (CAD state). German version: `BAUANLEITUNG.md`.

## Open points

The CAD values (`stueckliste_cad.md`, `cad_bericht.md`) are included. Still open:

1. The M4/M5 screw length depends on the thread depth of the load cell. Check on the cell before buying (16 mm is the CAD value).
2. Only the 63 mm slide-block position (`esp_steckklotz_63.stl`) is modelled and checked. The 55 mm position for the classic ESP32 DevKit is not separately checked.
3. The USB socket depth (1.1 mm behind the recess) is derived from parameters, not measured.
4. The snap fits roller ↔ back cover and the 15° detent of the roller are untested.
5. The PN532 height parameter `pn_gap` is valid only at about 14–17 mm. Below about 14 the board collides with the lid.
6. Component dimensions come from datasheets and are not compared with real parts. Measure your parts.
7. PETG amount and wire gauge are still open.

---

## 1. Parts list

### 1.1 Electronics

| Item | Qty | Note |
|---|---|---|
| ESP32 DevKit (55 × 28 mm) **or** ESP32-S3 DevKitC-1 (63 × 28 mm) | 1 | One of the two. The enclosure fits both. |
| Load cell 5 kg, beam 80 × 12.7 × 12.7 mm | 1 | Hole spacing differs between beams (slot covers 12–20 mm). |
| HX711 module (34 × 21 mm) | 1 | Load cell amplifier. |
| PN532 NFC V3 (43 × 41 mm) | 1 | Set the DIP switches to I2C. |
| OLED 0.96″ SSD1306, 128 × 64, I2C | 1 | Board approx. 27.5 × 28 mm, glass 26.7 × 19.3 mm. |
| TTP223 touch sensor | 1 (optional) | For tare by touch. Power from the 3V pin of the ESP. |
| Piezo disc Ø 20 or Ø 27 mm, passive | 1 (optional) | Ø 20 upright in the wall pocket, Ø 27 flat in the floor recess. |
| Decoupling capacitor 100 nF, ceramic | 1 | **Recommendation.** At the HX711, between VCC and GND. |
| Decoupling capacitor 10 µF, ceramic or electrolytic, ≥ 10 V | 1 | **Recommendation.** In parallel with the 100 nF. |
| USB cable matching the board | 1 | Micro-USB or USB-C, depending on the board. Plugged in from outside at the connector recess. |

Reason for the capacitors: they stabilise the supply against ripple from the ESP32 Wi-Fi bursts and the PN532 RF field; many modules have only partial decoupling.

### 1.2 Mechanics and fasteners

| Pos | Part | Standard | Size | Qty | Location |
|---|---|---|---|---|---|
| 1 | Socket head cap screw | ISO 4762 | M4 × 16 | 2 | Fixed load cell end (rear), from below through the floor, head recessed (counterbore Ø7.6 × 4.5) |
| 2 | Button head screw | ISO 7380 | M5 × 16 | 2 | Plate → free load cell end (front), from above, head in counterbore Ø10.1 |
| 3 | Countersunk screw | ISO 10642 | M3 × 6 | 4 | Lid → enclosure domes (35°/140°/270°/325°) |
| 4 | Button head screw | ISO 7380 | M3 × 6 | 2 | Console → flange at the front of the enclosure (X ±30, Z 14) |
| 5 | Button head screw | ISO 7380 | M3 × 6 | 2 | Clamp rail → domes in the roller body (OLED) |
| 6 | Heat-set insert | – | M3 × 4 (for hole Ø4.0, depth 5) | 6 | 4 × enclosure domes for the lid, 2 × console flange (horizontal) |
| 7 | Heat-set insert, short | – | M3 × 3 (for hole Ø4.0, depth 4) | 2 | Domes in the roller body |

No nuts, no metal spacers. No metal within 10 mm of the PN532 board.

The length of the M4/M5 screws depends on the thread depth of the load cell: check on the cell before buying (cell height 12.7; 16 mm is the CAD value).

### 1.3 Consumables

| Item | Qty | Note |
|---|---|---|
| PETG filament | amount still open | For enclosure, lid, plate, console, roller. |
| TPU 95A | small amount | For the 4 feet (recommendation). |
| Second PETG colour | optional | NFC symbol and "FilaMan" lettering. |
| Copper tape, self-adhesive | 1 piece | Inside the shield wall, connected to GND. |
| Silicone wire, thin | approx. 1 m | 4 cores through the hollow axle of the roller (OLED + tare). Gauge still open. |
| Other hook-up wire | as needed | For the channels, lengths see 3.3. |
| Calibration weight 500 g | 1 | For calibration (the web interface asks for 500 g). |
| Solder, heat-shrink tube, cable ties | as needed | |

---

## 2. Print guide

### 2.1 General settings

- Nozzle 0.4 mm. Line width approx. 0.45 mm.
- Enclosure, plate, console, roller: PETG. Feet: TPU (95A recommended).
- No supports. Largest bridge 17 mm (console).
- Layer height 0.2 mm (recommendation).
- Walls: the CAD walls are multiples of 0.45 mm. Enclosure wall and floor 2.25 mm (5 lines), most others 1.35–1.8 mm. Set at least 5 perimeters (recommendation) so the walls print solid.
- Infill 20–25 % gyroid (recommendation).
- Build volume: every part fits in 220 × 220 × 250 mm in print orientation.
- Sliding fits have 0.3 mm clearance (PETG).

### 2.2 Multi-colour plate

- The plate is printed top side down.
- NFC symbol and "FilaMan" lettering are modelled as separate bodies (inlays).
- Multi-colour: load `teller_mehrfarbig.3mf` (or the three `teller_*_modellkoord.stl` together), rotate 180° about X and assign the second colour to the inlays.
- Single colour: print `teller.stl`.
- The NFC symbol sits exactly above the PN532 (X 0, Y −52). The lettering is opposite (rear).

### 2.3 Parts

All files are in `stl/`. Layer height, walls and infill are recommendations (see 2.1).

| File (`stl/`) | Part | Material | Qty | Print orientation | Size in print orientation (W × D × H) |
|---|---|---|---|---|---|
| `gehaeuse_unterteil.stl` | Enclosure base | PETG | 1 | floor down | 180 × 186 × 28 |
| `deckel.stl` | Lid | PETG | 1 | top side down | 180 × 180 × 5 |
| `teller.stl` | Plate | PETG | 1 | top side down | 200 × 200 × 12.3 |
| `teller_mehrfarbig.3mf` + `teller_*_modellkoord.stl` | Plate with NFC symbol and lettering as separate bodies | PETG, 2 colours | 1 | load together in the slicer, then rotate 180° about X | 200 × 200 × 12.3 |
| `konsole.stl` | Console | PETG | 1 | top side down | 90 × 38 × 26 |
| `konsolenboden.stl` | Console bottom | PETG | 1 | flat, finger up | 87 × 34 × 23 |
| `walze_koerper.stl` | Roller body | PETG | 1 | display face down | ≈ 52 × 31 × 13 |
| `walze_rueckdeckel.stl` | Roller back cover | PETG | 1 | flat underside down | 46 × 30 × 6.3 |
| `walze_klemmschiene.stl` | OLED clamp rail | PETG | 1 | back side down | 42 × 16.5 × 3.7 |
| `esp_steckklotz_63.stl` | ESP32 slide block | PETG | 1 | on its side (profile down) | ≈ 7.5 × 11.4 × 18 |
| `pn532_huelse_x4.stl` | PN532 spacer | PETG | 4 | upright | Ø6 × 16.4 |
| `pn532_kappe_x4.stl` | PN532 clamp cap | PETG | 4 | top side down | Ø6 × 4 |
| `fuss_tpu_x4.stl` | Foot | TPU | 4 | flat, peg up | Ø14 × 8 |

The plate carriers are part of the plate. The cable clips are ribs moulded on the enclosure.

---

## 3. Assembly

Tools: soldering iron (fine tip for soldering, matching insert tip for the heat-set inserts), side cutters, wire stripper, hex keys 2 mm (M3) and 3 mm (M4, M5).

Important: no metal (screws, inserts) within 10 mm of the PN532 board.

### 3.1 Steps

1. **Install heat-set inserts.** Press them in straight and flush with the soldering iron: 4 × into the enclosure domes (for the lid), 2 × horizontally into the console flange at the front of the enclosure, 2 × short (M3 × 3) into the roller domes. In total 6 × M3 × 4 (hole Ø4.0, depth 5) and 2 × M3 × 3 (hole Ø4.0, depth 4).
2. **Mount the load cell.** Fixed end at the rear, cable exit to the rear. Fixed end: 2 × M4 × 16 (ISO 4762) from below through the floor, heads in the counterbores Ø7.6 × 4.5. Each end has one hole and one slot (covers hole spacing 12–20 mm). The free end sits exactly below the plate centre. Leave 1.0 mm of air between the free end and the stop below it. Check the screw length on the cell (open point 1). The free end is screwed to the plate in step 10.
3. **Shorten and solder the cell cable.** Shorten the cell cable to under 5 cm of path (path in CAD approx. 31 mm). Lead the four cores through the comb (labels embossed) to the HX711 and solder them (colours see 3.2).
4. **Slide in the HX711.** Push it into the two groove rails right next to the fixed cell end until the snap hook latches. Solder the decoupling capacitors (100 nF + 10 µF, recommendation) directly at the module between VCC and GND. Stick copper tape on the inside of the shield wall and connect it with a wire to the GND of the HX711 (solder a wire, or use conductive-adhesive tape plus a wire).
5. **Press the wires into the channels.** Each wire has its own channel with its target length embossed. Only some channels have retaining tabs, and the wire of the Ø 20 piezo has no channel of its own: secure it there with a drop of hot glue (recommendation). No crossings, nothing routed past the PN532. Lengths see 3.3.
6. **Fit the PN532.** First push the printed spacers (`pn532_huelse_x4`) onto the four pegs. Then place the board through the corner holes. Last, press on the printed clamp caps (4 mm high). Distance from board top to plate top 15 mm (parameter `pn_gap`, valid only at about 14–17 mm, open point 5). Set the DIP switches to I2C first. No metal within 10 mm.
7. **Insert the ESP32.** Front left, rotated −65° (not 45°). The USB end sits at the left wall (approx. X −73). The USB recess is a rectangular cut-out in the enclosure outline, open at the top. Insert the 63 mm slide block (`esp_steckklotz_63.stl`); the 55 mm position is not separately checked (open point 2). The antenna points forward to the centre, free of metal. At least 10 mm of air to the PN532. The cable must plug in and out from outside. The socket sits about 1.1 mm behind the recess (derived from parameters, open point 3). The cable clips are ribs on the outside of the left wall and lead the cable to the rear if needed.
8. **Display into the roller.** Place the OLED in the pocket (0.5 mm of air all round, glass without pressure). Put the clamp rail on from behind and screw it down with 2 × M3 × 6 (ISO 7380) into the short inserts of the roller domes. The domes are offset sideways from the hollow axle, so the axle stays free. The small holes of the display stay unused. Lead four silicone cores through the hollow axle. Snap on the back cover. Snap the roller with its axle stubs into the console cheeks from above. Tilt range 15° to 75°, detent every 15° by the spring tongue (untested, open point 4). Screw the console (90 × 38 mm) with 2 × M3 × 6 (ISO 7380) into the horizontal inserts at the flange (X ±30, Z 14). Cables go through the cable window. The console bottom snaps in. The tare marking ring is engraved, not raised.
9. **Tare sensor and piezo.** Put the TTP223 in the 16 × 12 mm pocket under the 1.0 mm wall, the spring finger from the console floor presses it on. Fit the piezo: Ø 20 upright in the wall pocket (slots at the top of the wall, above the USB cable) or Ø 27 flat in the floor recess. Both are clamped at the edge, centre free.
10. **Lid, plate, feet.** Screw on the lid with 4 × M3 × 6 countersunk screws (ISO 10642). The domes sit at 35°/140°/270°/325°. Place the plate on the free load cell end and screw it from above with 2 × M5 × 16 (ISO 7380), heads in the counterbores Ø10.1. Check the 3.0 mm gap between plate and lid. Push the 4 TPU feet (Ø14 × 8) with the peg into the Ø5 holes.
11. **Flash, calibrate, test.** See 3.4.

### 3.2 Wiring

Pin table (from `README.md`):

| Component | ESP32 pin | ESP32-S3 pin |
|---|---|---|
| HX711 DOUT | 16 | 5 |
| HX711 SCK | 17 | 6 |
| OLED SDA | 21 | 8 |
| OLED SCL | 22 | 9 |
| PN532 IRQ | 32 | 15 |
| PN532 RESET | 33 | 16 |
| PN532 SDA | 21 | 8 |
| PN532 SCL | 22 | 9 |
| TTP223 I/O | 25 | 7 |

- The I2C pins are the Arduino defaults of the respective chip.
- **ESP32-S3: do not use GPIO19/GPIO20 for the HX711.** They are the native USB data lines (D-/D+). The HX711 is detected only unreliably there.
- **Set the PN532 DIP switches to I2C.**
- **Power the TTP223 from the 3V pin of the ESP.**
- Piezo: between a free GPIO and GND, no resistor needed. Choose the GPIO in the web interface under Setup > Buzzer. Off by default.

Load cell on the HX711 (most modules):

| Cell wire | HX711 |
|---|---|
| red | E+ |
| black | E- |
| white | A- |
| green | A+ |

### 3.3 Cable lengths (set in CAD, embossed in the floor)

| Wire | Route | Length |
|---|---|---|
| Cell → HX711, 4 cores | Comb from the cable exit | < 5 cm (path ≈ 31 mm) |
| HX711 → ESP32, 4 cores | Right wall to the front, then across under the free cell end to the ESP32 | 20 cm |
| PN532 → ESP32, 6 cores | Between the two boards | 6 cm |
| OLED + tare → ESP32 | Through the cable window into the console, then through the hollow axle | 9 cm inside the enclosure, total < 12 cm |
| Piezo → ESP32, 2 cores | Short, along the left wall | 5 cm |

### 3.4 Flash, calibrate, test

1. Connect the ESP32 by USB and flash the FilaMan firmware (see `README.md`, installation section).
2. Set up Wi-Fi in the web interface Then on "Scale" click "Calibrate Scale": keep the scale empty, wait for the zero point, place the 500 g weight when prompted, then remove it.
3. Check that the display, tare touch and piezo (if fitted, enabled under Setup > Buzzer) respond.
4. **Test "NFC only when weight is stable":** enable the option "Read NFC only when the weight is stable" under Setup (off by default, applies without restart). The reader then switches its radio field off and only polls in short windows while the weight is steady. Put a spool with a tag on the plate: the tag must be detected within about 10 s, and the weight must not jitter by several grams afterwards. For comparison, switch the option off briefly: if the weight then jitters clearly, the NFC field is disturbing the measurement.
5. If the weight is unsteady: check the HX711 wiring (short cell wires, capacitors, copper tape on GND).
