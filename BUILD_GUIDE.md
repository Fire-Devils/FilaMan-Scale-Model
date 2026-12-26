# FilaMan Scale v2: Parts List, Print Guide and Assembly

Status 2026-12-13 (CAD state). German version: `BAUANLEITUNG.md`.

## Open points

The CAD values (`stueckliste_cad.md`, `cad_bericht.md`) are included. Still open:

1. The M4 screw length depends on the thread depth of the load cell, and some cells have M5 instead of M4 at one end. Check on the cell before buying (16 mm is the CAD value).
2. Only the 63 mm position (clamp bracket `esp_klemmbuegel63`) is modelled and checked. The 55 mm position for the classic ESP32 DevKit is not separately checked.
3. The USB socket depth (1.1 mm behind the recess) is derived from parameters, not measured.
4. The hooks roller ↔ back cover are redesigned (the PLA test print of the old tongues broke; new: in-plane hooks, about 0.5–0.6 % strain, only 2 hooks, retention force calculated at only a few N) and not yet test-printed; check the holding force on the print (otherwise raise `hk_ov` or add glue). Also untested: the 15° detent of the roller (new 45° spring tongue of the console, printable without support, about 1.2 % strain in use and 1.9 % when inserting; check on the print that the holding force is enough and the tongue survives inserting the roller; PETG for the console if in doubt) and sliding the tare sensor into the guide grooves of the slider (step 9; air above the board is intended).
5. The PN532 height parameter `pn_gap` is valid only at about 14–17 mm. Below about 14 the board collides with the lid.
6. Component dimensions come from datasheets and are not compared with real parts. Measure your parts.
7. PETG amount and wire gauge are still open.
8. The buzzer holder (three spring segments, retaining lip, floor slots) is only calculated, not printed. If the buzzer sits loose, reduce `bz_d` in the model. The size of the real buzzer's sound opening is unchecked. The wall holder for a Ø 20 piezo stays in the enclosure as an alternative.

---

## 1. Parts list

### 1.1 Electronics

| Item | Qty | Note |
|---|---|---|
| ESP32 DevKit (55 × 28 mm) **or** ESP32-S3 DevKitC-1 (63 × 28 mm) | 1 | One of the two. The enclosure fits both. |
| Load cell 5 kg, beam 80 × 12.7 × 12.7 mm | 1 | Hole spacing differs between beams (slot covers 10–17 mm). |
| HX711 module (34 × 21 mm) | 1 | Load cell amplifier. |
| PN532 NFC V3 (43 × 41 mm) | 1 | Set the DIP switches to I2C. |
| OLED 0.96″ SSD1306, 128 × 64, I2C | 1 | Board approx. 27.5 × 28 mm, glass 26.7 × 19.3 mm. |
| TTP223 touch sensor | 1 (optional) | For tare by touch. Power from the 3V pin of the ESP. |
| Passive buzzer, cylindrical, Ø 12 × 9.5 mm (legs 7.6 apart) | 1 (optional) | Upside down in the holder at the floor (X −33 / Y 16), held by three spring segments, sound opening facing down through three floor slots. |
| USB cable matching the board | 1 | Micro-USB or USB-C, depending on the board. Plugged in from outside at the connector recess. |

### 1.2 Mechanics and fasteners

| Pos | Part | Standard | Size | Qty | Location |
|---|---|---|---|---|---|
| 1 | Socket head cap screw | ISO 4762 | M4 × 16 | 2 | Fixed load cell end (rear), from below through the base. Counterbore Ø 8.6 × 4.5; 8.5 mm of base above the head, ≈ 7 mm into the cell |
| 2 | Washer | DIN 433 | M4 (Ø 8) | 2 | Under the heads of item 1 (PETG would otherwise creep under the head) |
| 3 | Button head screw | ISO 7380 | M4 × 20 | 2 | Plate → free load cell end (front), from above, head Ø 7.6 × 2.2 in the counterbore. Check the thread of your own cell before buying (many 5 kg cells have M5 at one end; then reset `d_free` 5, `head_free` 9.5, `headh_free` 2.75) |
| 4 | Countersunk screw | ISO 10642 | M3 × 8 | 4 | Lid → enclosure domes (35°/140°/270°/325°). Use A2 (non-magnetic) at the 270° dome, it sits 11 mm in front of the PN532 board |
| 5 | Button head screw | ISO 7380 | M3 × 8 | 2 | Console: from the inside through the enclosure wall (X ±30, Z 14), 3.0 mm wall, 5 mm into the console insert |
| 6 | Button head screw | ISO 7380 | M3 × 8 | 1 | ESP32 clamp bracket → dome next to the tray (3 mm bracket, 5 mm into the insert) |
| 7 | Button head screw | ISO 7380 | M3 × 6 | 2 | Clamp rail → domes in the roller body (OLED) |
| 8 | Heat-set insert | – | M3 × 4, pilot diameter 3.94 (hole Ø 4.24 with 0.4 mm chamfer, depth 7) | 7 | 4 × enclosure domes for the lid, 2 × console (horizontal, in the posts of the cheeks), 1 × ESP dome |
| 9 | Heat-set insert, short | – | M3 × 3, pilot diameter 3.94 (hole Ø 4.24 with 0.4 mm chamfer, depth 4) | 2 | Domes in the roller body |
| 10 | Cable tie | – | 2.5 wide | 2 | Loops in the floor for the PN532 and buzzer wires (opening 4 × 2) |

No nuts, no metal spacers. No metal within 10 mm of the PN532 board.

The length of the M4 screws depends on the thread depth of the load cell: check on the cell before buying (cell height 12.7; 16 mm is the CAD value).

### 1.3 Consumables

| Item | Qty | Note |
|---|---|---|
| PETG filament | amount still open | For enclosure, lid, plate, console, roller. |
| TPU 95A | small amount | For the 4 feet (recommendation). |
| Second PETG colour | optional | NFC symbol and "FilaMan" lettering. |
| Copper tape, self-adhesive | 1 piece | Optional, only if the weight fluctuates: inside the partition wall, connected to GND. |
| Silicone wire, thin | approx. 1 m | 5 cores through the hollow axle of the roller (OLED + tare, sharing 3V3 and GND). Gauge still open. |
| Other hook-up wire | as needed | For the channels, lengths see 3.3. |
| Calibration weight 500 g | 1 | For calibration (the web interface asks for 500 g). |
| Solder, heat-shrink tube, cable ties | as needed | |

---

## 2. Print guide

### 2.1 General settings

- Nozzle 0.4 mm. Line width approx. 0.45 mm.
- Enclosure, plate, console, roller: PETG or PLA. Feet: TPU (95A recommended).
- Print the console bottom down, with support only under the rear corner of the cable slot (set as a support enforcer in the Orca project) (the detent spring in the +X cheek is a 45° tongue, all overhangs at most 45°). PLA is what the detent spring is designed for (about 1.2 % strain in use, 1.9 % when the roller is inserted); PETG is still the safer choice if the roller is removed often. Print the roller body and the tare slider in PETG if possible, too. The new back-cover hooks (about 0.5–0.6 % strain) are also designed for PLA.
- No supports except at the slot corner of the console and the overhanging corner of the tare slider. Largest bridge 17 mm (console).
- Layer height 0.2 mm (recommendation).
- Walls: the CAD walls are multiples of 0.45 mm. Enclosure wall and floor 2.25 mm (5 lines), most others 1.35–1.8 mm. Set at least 5 perimeters (recommendation) so the walls print solid.
- Infill 20–25 % gyroid (recommendation).
- Build volume: every part fits in 220 × 220 × 250 mm in print orientation.
- Sliding fits have 0.3 mm clearance (PETG).

### 2.2 Multi-colour plate

- The plate is printed top side down.
- NFC symbol and "FilaMan" lettering are modelled as separate bodies (inlays).
- `teller.3mf` holds the plate, NFC symbol and lettering as one object with three parts.
- Multi-colour: assign the second colour to the parts `Teller_NFC` and `Teller_Schrift` (plate printed top side down).
- Single colour: give all three parts the same colour.
- The NFC symbol sits exactly above the PN532 (X 0, Y −52). The lettering is opposite (rear).

### 2.3 Parts

All files are in `export/` (3MF). `filaman_waage_druck.3mf` is the finished OrcaSlicer project (Snapmaker U1 profile, 0.4 mm) with 4 plates: 1 small parts and console, 2 enclosure, 3 two-colour plate (filament 2 plate, filament 1 NFC logo and lettering), 4 lid and roller parts. Enclosure, lid, console, roller body and back cover print with filament 2, everything else with filament 1. The tare slider has support (build plate only) enabled. The feet (TPU) and the "M3 direct" variant are not in the project. The `pn_huelsen_oben*`/`pn_huelsen_unten*` files are model-view stacks only and are not printed; print the PN532 spacer set (`pn_satz_*`) instead. Layer height, walls and infill are recommendations (see 2.1).

Two variants for the M3 threads: the default uses heat-set inserts (`gehaeuse.3mf`, `konsole.3mf`, `walze_koerper.3mf`, hole Ø 4.24). To build without inserts, print `gehaeuse_m3direkt.3mf`, `konsole_m3direkt.3mf` and `walze_koerper_m3direkt.3mf` instead (pilot hole Ø 2.8 in the model, about 2.5 mm printed; the M3 screws cut their thread straight into the plastic, do not overtighten). All other parts are the same in both variants. In the model the parameter `ins_d` controls this.

| File (`export/`) | Part | Material | Qty | Print orientation | Size in print orientation (W × D × H) |
|---|---|---|---|---|---|
| `gehaeuse.3mf` | Enclosure base | PETG or PLA | 1 | floor down | 180 × 180 × 28 |
| `deckel.3mf` | Lid | PETG or PLA | 1 | top side down | 180 × 180 × 6.8 |
| `teller.3mf` | Plate with NFC symbol and lettering (one object, 3 parts; for two colours give the inlays the 2nd colour) | PETG or PLA | 1 | top side down | 200 × 200 × 12.3 |
| `teller_unterleger_2mm.3mf` | Plate spacer 2 mm (sits on the free end of the load cell, under the 3 mm spacer) | PETG or PLA | 1 | flat | 16.1 × 29 × 2 |
| `teller_unterleger_3mm.3mf` | Plate spacer 3 mm (between the 2 mm spacer and the plate) | PETG or PLA | 1 | flat | 16.1 × 29 × 3 |
| `konsole.3mf` | Console (solid bottom, detent spring without support) | PETG or PLA | 1 | bottom down, support only under the rear corner of the cable slot | 90 × 35 × 28 |
| `kabelkappe.3mf` | Cable cap, closes the cable slot above the left roller bearing | PETG or PLA | 1 | lying on its flat end face (as exported), no support, 3 mm brim | approx. 9.5 × 11.7 × 15.5 |
| `tara_schieber.3mf` | Tare slider with guide grooves and crush ribs (the TTP223 is slid in) | PETG or PLA | 1 | upright in its installed position (as it sits in the enclosure, as exported), enable support for the overhanging corner only (proven in a test print) | approx. 15.1 × 31.6 × 15.1 |
| `esp_klemmbuegel63.3mf` | Clamp bracket for the ESP32-S3 (25.4 wide), instead of `esp_klemmbuegel` | PETG or PLA | 0 or 1 | on its side (bar side down) | ≈ 41.6 × 16 × 7 |
| `esp_klemmbuegel.3mf` | Clamp bracket ESP32 38 pin (28 wide) | PETG or PLA | 1 | on its side (profile lies on the bed) | 41.6 × 5 × 8 |
| `esp_einleger55.3mf` | Insert, only for the 55 mm board | PETG or PLA | 0 or 1 | on its side (profile lies on the bed) | 19.6 × 15.5 × 7.8 |
| `walze_koerper.3mf` | Roller body | PETG or PLA | 1 | display face down | ≈ 52 × 31 × 13 |
| `walze_rueckdeckel.3mf` | Roller back cover | PETG or PLA | 1 | flat underside down | 46 × 30 × 6.3 |
| `walze_klemmschiene.3mf` | OLED clamp rail | PETG or PLA | 1 | back side down | 42 × 16.5 × 3.7 |
| `pn_satz_scheibe_0p5.3mf` | PN532 washer 0.5 high (bore Ø 4.2, always at the bottom) | PETG or PLA | 4 | flat | Ø 7 × 0.5 |
| `pn_satz_huelse_1.3mf` | PN532 spacer 1 high (bore Ø 3.2) | PETG or PLA | 4 | flat | Ø 7 × 1 |
| `pn_satz_huelse_2.3mf` | PN532 spacer 2 high (bore Ø 3.2) | PETG or PLA | 8 | flat | Ø 7 × 2 |
| `pn_satz_kappe_1p8.3mf` | PN532 cap 1.8 high (bore Ø 3.2, always on top) | PETG or PLA | 4 | flat | Ø 7 × 1.8 |
| `fuss1.3mf` … `fuss4.3mf` | Foot (four files, one each) | TPU (95A recommended) | 4 | flat, peg up | Ø 14 × 8 |

The plate carriers are part of the plate. The cable clip (one, outside left at 125°) is moulded on the enclosure.

---

## 3. Assembly

Tools: soldering iron (fine tip for soldering, matching insert tip for the heat-set inserts), side cutters, wire stripper, hex keys 2 mm (M3) and 3 mm (M4).

Important: no metal (screws, inserts) within 10 mm of the PN532 board.

### 3.1 Steps

1. **Install heat-set inserts.** Press them in straight and flush with the soldering iron: 4 × into the enclosure domes (for the lid), 2 × horizontally into the posts of the console cheeks, 1 × into the ESP dome next to the tray, 2 × short (M3 × 3) into the roller domes. In total 7 × M3 × 4 (hole Ø 4.24, depth 7) and 2 × M3 × 3 (hole Ø 4.24, depth 4). In the model the hole is `hole_comp` (0.3 mm) larger than the 3.94 pilot diameter so that it prints at about 3.94: the insert sits on the hole without melting and no material bulges up. The chamfer takes the rest. Without inserts: print the `*_m3direkt.3mf` files (see 2.3); the M3 screws then go straight into the plastic.
2. **Mount the load cell.** Fixed end at the rear, cable exit to the rear. Fixed end: 2 × M4 × 16 (ISO 4762) from below through the base, one M4 washer (DIN 433) under each head, heads in the counterbores Ø 8.6 × 4.5. Each end has one hole and one slot (covers hole spacing 10–17 mm). The free end sits exactly below the plate centre. Leave 1.0 mm of air between the free end and the stop below it. Check the screw length on the cell (open point 1). The free end is screwed to the plate in step 10.
3. **Shorten and solder the cell cable.** Shorten the cell cable to under 5 cm of path (path in CAD ≈ 25 mm). Lead the four cores through the comb to the HX711 and solder them (colours see 3.2).
4. **Slide in the HX711.** Push it into the two groove rails right next to the fixed cell end until the snap hook latches. Optional shielding, only needed if the weight fluctuates: stick copper tape on the inside of the partition wall and connect it with a wire to the GND of the HX711 (solder a wire, or use conductive-adhesive tape plus a wire).
5. **Press the wires into the channels.** The long runs lie in channels; the short runs (PN532 and buzzer wires) go through one cable-tie loop each in the floor (cable tie 2.5 wide). The target lengths are in 3.3; nothing is embossed in the floor any more. No crossings, nothing routed past the PN532. Lengths see 3.3.
6. **Fit the PN532.** First push the printed spacers (washer 0.5, spacers 1 and 2: `pn_satz_*`) onto the four pegs. Which parts go below and above the board depends on `pn_gap` and is listed in `stueckliste_cad.md` (section PN532 spacer set). The bores are the pin size + 0.4 mm (parameter `pn_spiel`): upper spacers and cap Ø 3.2 (pin Ø 2.8), lower spacers and washer Ø 4.2 (collar Ø 3.8). If they do not push on, set `pn_spiel` to 0.5–0.6. Then place the board through the corner holes. Last, press on the printed caps (`pn_satz_kappe_1p8`, 1.8 high). Distance from board top to plate top 20 mm (parameter `pn_gap`; since 15 Dec 2026 the plate sits 5 mm higher, board and spacers are unchanged, open point 5). Set the DIP switches to I2C first. No metal within 10 mm.
7. **Insert the ESP32.** Front left, rotated −65° (not 45°). The USB end sits at the left wall (approx. X −73). The USB recess is a rectangular cut-out in the enclosure outline, open at the top. Insert the matching clamp bracket (`esp_klemmbuegel` for the 38-pin ESP32, together with `esp_einleger55` for the 55 mm board; `esp_klemmbuegel63` for the ESP32-S3) and screw it with 1 × M3 × 8 (ISO 7380) into the ESP dome; the 55 mm position is not separately checked (open point 2). The antenna points forward to the centre, free of metal. At least 10 mm of air to the PN532. The cable must plug in and out from outside. The socket sits about 1.1 mm behind the recess (derived from parameters, open point 3). The cable clip (one, outside left at 125°, moulded on the enclosure) leads the cable to the rear if needed.
8. **Display into the roller.** Place the OLED in the pocket (0.5 mm of air all round, glass without pressure). Put the clamp rail on from behind and screw it down with 2 × M3 × 6 (ISO 7380) into the short inserts of the roller domes. The domes are offset sideways from the hollow axle, so the axle stays free. The small holes of the display stay unused. Lead five silicone cores (OLED + tare) through the hollow axle. Snap on the back cover. **Order:** First push the tare slider with the TTP223 into the console from behind (step 9). Then insert the roller with its soldered cables from above: the cable bundle (up to about Ø 5.5 mm, without connectors) drops through the slot in the roof of the left cheek, behind the board, and leaves to the rear through the cable window at the bottom. Snap the axle stubs into the console cheeks. Finally hook in the `kabelkappe` (cable cap) at the front at an angle and press it down at the back until it clicks; to release it, lift it at the side facing the roller (cap not yet test-printed). Tilt range 15° to 75°, detent every 15° by the spring tongue, 0.8 mm thick and about 10 mm long, whose nub engages notches in the axle stub (overlap 0.76 mm; reworked, not yet test-printed, open point 4). The roller bearing has 0.125 mm radial clearance (bearing Ø 9.25 instead of 9.6). If the roller binds after printing, raise the model parameter `lag_luft` to 0.15–0.2. Print the tongue with enough walls/gap fill. Screw the console (90 × 35 mm) with 2 × M3 × 8 (ISO 7380) from the inside through the enclosure wall (X ±30, Z 14, 3.0 mm wall) into the horizontal inserts of the console posts (5 mm into the insert). Cables go through the cable window. The console has a solid bottom. The tare marking ring is engraved, not raised.
9. **Tare sensor and buzzer.** Slide the TTP223 (board 11.1 × 14.5 mm, 1.0 mm thick, 3 solder holes on one short edge) from behind into the side guide grooves of the `Tara_Schieber` (solder edge first, components down; groove 1.25 mm for the 1.0 mm board, 2 crush ribs (0.12 mm) hold it by friction, lead-in funnel at the open end). The cable leaves at the upper end and drops freely behind the board to the cable window (the slider is open there). The sensor does not have to touch the wall under the ring: about 1.1 mm of air remains between board and wall, which is intended. Push slider and sensor together from behind through the slider window of the console, while the console is not yet screwed to the enclosure. There is no spring tongue any more (reworked, not yet test-printed, open point 4). Fit the buzzer: press it Ø 12 × 9.5 upside down into the holder at the floor (X −33 / Y 16), sound side down on the ring step. Three spring segments with clamp ribs and a retaining lip hold it, the legs point up, and the two wires lead away upwards (route the wire through a cable-tie loop). The sound opening faces down through the three floor slots.
10. **Lid, plate, feet.** Screw on the lid with 4 × M3 × 8 countersunk screws (ISO 10642). The domes sit at 35°/140°/270°/325° (use A2, non-magnetic, at the 270° dome). Place the plate on the free load cell end and screw it from above with 2 × M4 × 20 (ISO 7380), heads (Ø 7.6 × 2.2) in the counterbores. Check the thread of the cell first (open point 1). Check the gap between plate and lid: 8 mm at the rim, 4 mm under the plate centre (spokes). Push the 4 TPU feet (Ø14 × 8) with the peg into the Ø5 holes.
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
- **Power:** HX711 and PN532 on 5 V (ESP32 DevKit: "VIN" pin, ESP32-S3 DevKitC-1: "5V" pin), OLED and TTP223 on 3V3.
- **ESP32-S3 clones: measure the 5V pin before connecting anything.** On some boards the pin ("5V" or "5Vin") is only an input as shipped and carries only about 2 V instead of roughly 5 V when powered over USB. In that case unplug USB, bridge the "IN-OUT" solder pads on the board with solder and measure again. After that, never connect USB and an external 5 V supply at the same time.
- **Power the TTP223 from the 3V pin of the ESP.**
- Buzzer (passive): between a free GPIO and GND. Choose the GPIO in the web interface under Setup > Buzzer. Off by default.

Load cell on the HX711 (most modules):

| Cell wire | HX711 |
|---|---|
| red | E+ |
| black | E- |
| white | A- |
| green | A+ |

### 3.3 Cable lengths (calculated from the CAD, not checked on a print; nothing embossed in the floor)

| Wire | Route | Length |
|---|---|---|
| Cell → HX711, 4 cores | Comb from the cable exit | < 5 cm (path ≈ 25 mm) |
| HX711 → ESP32, 4 cores | Channel on the right 76 mm, cross channel 100 mm, into the tray ≈ 30 mm | 23 cm |
| PN532 → ESP32, 6 cores | Over a cable-tie loop, ≈ 55 mm | 8 cm |
| OLED + tare → ESP32, 5 cores | Cheek → cable window → channel 30 mm → end of the tray; inside the enclosure ≈ 60 mm | 14 cm from the display, 9 cm from the tare area |
| Buzzer → ESP32, 2 cores | Over a cable-tie loop ≈ 45 mm (not re-measured) | 6 cm |

### 3.4 Flash, calibrate, test

1. Connect the ESP32 by USB and flash the FilaMan firmware (see `README.md`, installation section).
2. Set up Wi-Fi in the web interface Then on "Scale" click "Calibrate Scale": keep the scale empty, wait for the zero point, place the 500 g weight when prompted, then remove it.
3. Check that the display, tare touch and buzzer (if fitted, enabled under Setup > Buzzer) respond.
4. **Test "NFC only when weight is stable":** enable the option "Read NFC only when the weight is stable" under Setup (off by default, applies without restart). The reader then switches its radio field off and only polls in short windows while the weight is steady. Put a spool with a tag on the plate: the tag must be detected within about 10 s, and the weight must not jitter by several grams afterwards. For comparison, switch the option off briefly: if the weight then jitters clearly, the NFC field is disturbing the measurement.
5. If the weight is unsteady: check the HX711 wiring (short cell wires). If that does not help, shield the chamber with copper tape on GND (step 4).
