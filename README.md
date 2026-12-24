# FilaMan Scale Model

3D/CAD model of the FilaMan scale (version 2): a filament spool scale for the FilaMan filament management system. The spool sits on a 200 mm plate carried by a 5 kg load cell. An ESP32 reads the weight through an HX711, identifies the spool tag with a PN532 NFC reader and shows the result on a small OLED display.

![FilaMan scale v2](renders/gesamt_iso.png)

## Build page and wiring diagrams

The website has the illustrated version of this project ([German version](https://www.filaman.app/scale.de.html)):

| Topic | Website | In this repository |
|---|---|---|
| Overview with pictures and exploded view | [filaman.app/scale.html](https://www.filaman.app/scale.html) | `renders/` |
| **Wiring diagrams**, pin table and cable routing | [Wiring](https://www.filaman.app/scale.html#wiring) | [ESP32](docs/schaltplan_esp32.svg), [ESP32-S3](docs/schaltplan_esp32s3.svg) |
| Parts list | [Parts list](https://www.filaman.app/scale.html#parts) | [BUILD_GUIDE.md](BUILD_GUIDE.md) |
| Printing | [Printing](https://www.filaman.app/scale.html#print) | [BUILD_GUIDE.md](BUILD_GUIDE.md), `export/` |
| Assembly | [Assembly](https://www.filaman.app/scale.html#assembly) | [BUILD_GUIDE.md](BUILD_GUIDE.md) |
| Firmware and calibration | [Firmware](https://www.filaman.app/scale.html#firmware) | [FilaMan-System-ESP32](https://github.com/Fire-Devils/FilaMan-System-ESP32) |

## Key features

- Load cell and HX711 sit at the rear in a shielded chamber. Everything that transmits or clocks (ESP32, PN532, display) sits at the front. Only four wires (VCC, GND, DOUT, SCK) run between the two zones.
- Plate Ø 200 mm, fits 220 mm print beds. Enclosure Ø 180 mm; the console is a separate part. Every part fits in 220 x 220 x 250 mm.
- NFC symbol on the plate sits directly above the PN532. The PN532 is fixed in the enclosure (not weighed) and its height above the tag is adjustable with printed spacers (20 mm from the board to the plate surface by default).
- Supports the classic ESP32 DevKit (55 x 28 mm) and the ESP32-S3 DevKitC-1 (63 x 28 mm). The USB cable is plugged in from outside at a connector recess.
- 0.96" SSD1306 OLED in a rotating roller at the plate edge, with detents every 15 degrees. The soldered display cable drops in from above through a slot in the console, which a printed cable cap then closes (cap not yet test-printed).
- Optional TTP223 touch sensor for tare and optional buzzer.
- The plate rests on two separately printed spacers (2 mm and 3 mm) on the load cell.
- Optional two-colour plate (NFC symbol and "FilaMan" lettering as separate bodies).
- Printed in PETG or PLA (console preferably PETG because of its spring tongue; feet in TPU 95A) with a 0.4 mm nozzle, no supports (except the overhanging corner of the tare slider). No metal within 10 mm of the PN532.

## Repository layout

| Path | Contents |
|---|---|
| `filaman_scale_v2.sc` | Main CAD file (SolidCraft format, stored with Git LFS). |
| `export/` | One `.3mf` per printed part (enclosure, lid, plate, 2 mm and 3 mm plate spacers, console, roller parts, feet, ESP clamp and insert, PN532 spacer set, tare slider, cable cap) plus `filaman_waage_druck.3mf`, the ready-made OrcaSlicer project. Files ending in `_m3direkt` are for M3 screws without heat-set inserts. |
| `docs/` | Wiring diagrams for the ESP32 and ESP32-S3 (SVG and PNG, labelled in German and English). |
| `renders/` | Pictures of the model. |
| `BUILD_GUIDE.md` | Parts list, print guide and assembly (English). |
| `BAUANLEITUNG.md` | Same guide in German. |
| `stueckliste_cad.md` | Parts list taken from the CAD (German): screws, inserts, printed parts, cable lengths, PN532 spacer set. |
| `bauteilmasse.md` | Dimensions of the electronic components, measured from the CAD tabs (German). |
| `konzept.html` | Design concept page (German). |


## Getting started

The `.sc` files are tracked with Git LFS, so install it before cloning:

```sh
git lfs install
git clone https://github.com/Fire-Devils/FilaMan-Scale-Model.git
```

### About Git LFS

Git LFS (Large File Storage) keeps large binary files out of the normal Git history. The repository only stores a small pointer file (hash and size); the real file lives on the LFS server and is downloaded on checkout. This keeps clones small, even though the CAD file is about 30 MB and changes often. Which files use LFS is set in `.gitattributes` (here: all `*.sc` files).

If Git LFS is not installed, you only get the pointer file (about 130 bytes, starting with `version https://git-lfs.github.com/spec/v1`). SolidCraft then fails to open it, for example with `expected value at line 1 column 1`. To fix this:

```sh
# install Git LFS (macOS with Homebrew; see https://git-lfs.com for other systems)
brew install git-lfs
git lfs install

# inside the cloned repository: download and check out the real files
git lfs pull

# check: lists the LFS files ("*" = real file present, "-" = only the pointer)
git lfs ls-files
```

If the files were already downloaded but are still pointers, `git lfs checkout` replaces them without downloading again.

### Using the files

- Open `filaman_scale_v2.sc` in SolidCraft to view or edit the model.
- Printable parts: `export/` holds one `.3mf` per part. Print orientation, material and quantity for each part are listed in section 2.3 of `BUILD_GUIDE.md`.
- Build instructions: [BUILD_GUIDE.md](BUILD_GUIDE.md) (English), [BAUANLEITUNG.md](BAUANLEITUNG.md) (German).

## Bill of materials

Summary (full tables with positions and locations in [BUILD_GUIDE.md](BUILD_GUIDE.md) and [stueckliste_cad.md](stueckliste_cad.md)):

- Electronics: ESP32 DevKit or ESP32-S3 DevKitC-1, 5 kg load cell (beam 80 x 12.7 x 12.7 mm), HX711 module, PN532 NFC V3 (DIP switches to I2C), 0.96" SSD1306 OLED (I2C), optional TTP223 and piezo, USB cable.
- Fasteners: M4 x 16 screws for the fixed end of the load cell, M4 x 20 for the plate (length depends on the thread depth of your cell, check before buying), M3 countersunk and button head screws, M3 heat-set inserts. No nuts, no metal spacers.
- Consumables: PETG, TPU 95A for the four feet, optional second PETG colour, copper tape, thin silicone wire, 500 g calibration weight.

If the two documents differ, `BUILD_GUIDE.md` applies: it already includes the plate raised by 5 mm on 15.12.2026 (plate screws M4 x 20), while `stueckliste_cad.md` still lists M4 x 16.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (Attribution, NonCommercial, ShareAlike), see [LICENSE](LICENSE). You may build, share and adapt the model for non-commercial purposes. Commercial use requires written permission.
