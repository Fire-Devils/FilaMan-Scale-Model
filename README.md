# FilaMan Scale Model

3D/CAD model of the FilaMan scale (version 2): a filament spool scale for the FilaMan filament management system. The spool sits on a 200 mm plate carried by a 5 kg load cell. An ESP32 reads the weight through an HX711, identifies the spool tag with a PN532 NFC reader and shows the result on a small OLED display.

## Key features

- Load cell and HX711 sit at the rear in a shielded chamber. Everything that transmits or clocks (ESP32, PN532, display) sits at the front. Only four wires (VCC, GND, DOUT, SCK) run between the two zones.
- Plate Ø 200 mm, fits 220 mm print beds. Enclosure Ø 180 mm; the console is a separate part. Every part fits in 220 x 220 x 250 mm.
- NFC symbol on the plate sits directly above the PN532. The PN532 is fixed in the enclosure (not weighed) and its height above the tag is adjustable with printed spacers (about 15 mm by default).
- Supports the classic ESP32 DevKit (55 x 28 mm) and the ESP32-S3 DevKitC-1 (63 x 28 mm). The USB cable is plugged in from outside at a connector recess.
- 0.96" SSD1306 OLED in a rotating roller at the plate edge, with detents every 15 degrees.
- Optional TTP223 touch sensor for tare and optional piezo/buzzer.
- Optional two-colour plate (NFC symbol and "FilaMan" lettering as separate bodies).
- Printed in PETG (feet in TPU 95A) with a 0.4 mm nozzle, no supports. No metal within 10 mm of the PN532.

Status (see "Open points" in `BUILD_GUIDE.md`): component dimensions come from datasheets and CAD tabs and are not compared with real parts; the snap fits of the roller and its 15 degree detent are untested; the cable lengths are calculated from the CAD, not checked on a print.

## Repository layout

| Path | Contents |
|---|---|
| `filaman_scale_v2.sc` | Main CAD file (SolidCraft format, stored with Git LFS). |
| `filaman_scale_v2_vor_buzzer.sc`, `filaman_scale_v2_vor_kehlen.sc` | Backups of the model at earlier states (before the buzzer holder / before the fillets). |
| `export/` | One `.3mf` per printed part (enclosure, lid, plate variants, console, roller parts, feet, ESP clamp and insert, PN532 spacer set, tare slider) plus `filaman_waage_druck.3mf`. |
| `stl/` | STL files of the printable parts (enclosure base, lid, plate, console, roller, ESP slide blocks, PN532 spacers and caps, TPU feet). See the note below. |
| `skripte_r4/` | Python and shell scripts used to generate and inspect the model (the paths inside still point to the original working folder). |
| `review/` | Review screenshots of the model (`r4_*.png` and later rounds) and `befunde_manuel.md`. |
| `archiv/` | Earlier model state (`filaman_scale_v2_runde3.sc`). |
| `referenz/` | Reference CAD file `FilaMan_Revamped.sc`. |
| `BUILD_GUIDE.md` | Parts list, print guide and assembly (English). |
| `BAUANLEITUNG.md` | Same guide in German. |
| `stueckliste_cad.md` | Parts list taken from the CAD (German): screws, inserts, printed parts, cable lengths, PN532 spacer set. |
| `bauteilmasse.md` | Dimensions of the electronic components, measured from the CAD tabs (German). |
| `cad_bericht.md` | CAD report per working round (German). |
| `konzept.html` | Design concept page (German). |
| `AUFTRAG_CAD.md`, `AUFTRAG_DOCU.md` | Task briefs used for the CAD and documentation work (German). |

Note on `stl/`: `stueckliste_cad.md` and `cad_bericht.md` (13.12.2026) state that `stl/` still holds the state of rounds 2/3, does not match the current model and must not be printed, and that no new STLs were exported at that time. `export/` is newer than `stl/` by file date, but the docs do not describe it, so check it against the model before printing.

## Getting started

The `.sc` files are tracked with Git LFS, so install it before cloning:

```sh
git lfs install
git clone https://github.com/Fire-Devils/FilaMan-Scale-Model.git
```

- Open `filaman_scale_v2.sc` in SolidCraft to view or edit the model.
- Printable parts: see `stl/` and `export/` and the note above. Print orientation, material and quantity for each part are listed in section 2.3 of `BUILD_GUIDE.md`.
- Build instructions: [BUILD_GUIDE.md](BUILD_GUIDE.md) (English), [BAUANLEITUNG.md](BAUANLEITUNG.md) (German).

## Bill of materials

Summary (full tables with positions and locations in [BUILD_GUIDE.md](BUILD_GUIDE.md) and [stueckliste_cad.md](stueckliste_cad.md)):

- Electronics: ESP32 DevKit or ESP32-S3 DevKitC-1, 5 kg load cell (beam 80 x 12.7 x 12.7 mm), HX711 module, PN532 NFC V3 (DIP switches to I2C), 0.96" SSD1306 OLED (I2C), optional TTP223 and piezo, 100 nF and 10 uF decoupling capacitors, USB cable.
- Fasteners: M4 x 16 screws for the load cell (length depends on the thread depth of your cell, check before buying), M3 countersunk and button head screws, M3 heat-set inserts. No nuts, no metal spacers.
- Consumables: PETG, TPU 95A for the four feet, optional second PETG colour, copper tape, thin silicone wire, 500 g calibration weight.

The two documents differ in details (for example M5 versus M4 for the plate screws, M3 x 6 versus M3 x 8): `stueckliste_cad.md` is newer (13.12.2026) than `BUILD_GUIDE.md` (12.12.2026).

## License

MIT, see [LICENSE](LICENSE).
