# Texte für Thingiverse, Printables, MakerWorld

Stand 14.12.2026. Englisch zuerst (Hauptsprache der Plattformen), darunter die deutsche Fassung.
Platzhalter in `<…>` vor dem Hochladen ersetzen.

---

## Titel

- EN: **FilaMan Scale v2 – NFC Filament Spool Scale (ESP32, HX711, PN532, OLED)**
- DE: **FilaMan Waage v2 – NFC-Filamentspulen-Waage (ESP32, HX711, PN532, OLED)**

Kurzfassung (MakerWorld „Summary“, Printables „Summary“, max. ~150 Zeichen):

- EN: Smart spool scale for the FilaMan filament manager: weighs your spool, reads its NFC tag and updates the remaining filament automatically.
- DE: Smarte Spulenwaage für das FilaMan-Filamentmanagement: wiegt die Spule, liest ihren NFC-Tag und bucht das Restgewicht automatisch.

---

## Beschreibung (EN)

**Put a spool on the plate – FilaMan knows which one it is and how much is left.**

The FilaMan Scale is a compact spool scale for the FilaMan filament management system. An ESP32 reads the weight from a 5 kg load cell via an HX711, identifies the spool by its NFC tag with a PN532 reader and shows the result on a small OLED display. The remaining weight goes straight into FilaMan – no typing, no guessing.

### Highlights

- **Ø 200 mm plate** – fits all common spools; every part fits a 220 × 220 mm print bed.
- **NFC reader built in** – the NFC symbol on the plate sits exactly above the PN532. The reader is mounted in the enclosure (not weighed), its distance to the tag is adjustable with printed spacers.
- **Clean signal layout** – load cell and HX711 sit in a separate chamber at the rear, everything that transmits (ESP32, NFC, display) at the front. The chamber can also be shielded if needed. Only four wires cross between the zones.
- **Tilting display roller** – 0.96" OLED in a roller at the plate edge, adjustable from 15° to 75° with a detent every 15°.
- **Optional touch tare** (TTP223) and **buzzer**.
- **Optional two-colour plate** – NFC symbol and "FilaMan" lettering as separate parts in the plate file.
- **Two board options** – classic ESP32 DevKit (38 pin) or ESP32-S3 DevKitC-1, each with its own clamp bracket. USB plugs in from outside.
- **With or without heat-set inserts** – `*_m3direkt` variants let the M3 screws cut straight into the plastic.
- **No supports** (except one small corner each on the tare slider and the console), no nuts, no metal spacers.

### What you need

**Electronics**
- ESP32 DevKit (38 pin) or ESP32-S3 DevKitC-1
- 5 kg load cell (beam 80 × 12.7 × 12.7 mm) + HX711 module
- PN532 NFC module V3 (set to I2C)
- 0.96" SSD1306 OLED (I2C)
- optional: TTP223 touch sensor, Ø 12 mm piezo buzzer
- USB cable, thin silicone wire
- optional: a piece of copper tape (shield, to GND)

**Hardware**
- 2 × M4 × 16 socket head (ISO 4762) + 2 × M4 washers – load cell to base
- 2 × M4 × 20 button head (ISO 7380) – plate to load cell
  *Check the thread of your load cell first – some cells have M5 at one end.*
- 4 × M3 × 8 countersunk (ISO 10642) – lid (use stainless A2 at the dome next to the NFC reader)
- 3 × M3 × 8 + 2 × M3 × 6 button head (ISO 7380)
- 7 × M3 × 4 + 2 × M3 × 3 heat-set inserts (or print the `m3direkt` variant)
- 500 g calibration weight

### Print settings

- Material: PETG or PLA. Roller body and tare slider preferably PETG (spring tongues). Feet: TPU 95A.
- Nozzle 0.4 mm, layer height 0.2 mm
- At least 5 walls (the CAD walls are multiples of 0.45 mm)
- Infill 20–25 % gyroid
- No supports – except the tare slider: print it upright as exported, support on the build plate for the overhanging corner only; and the console: support only under the rear corner of the cable slot.
- A ready-to-print OrcaSlicer project (`filaman_waage_druck.3mf`, 4 plates) is included.

### Parts

| File | Qty | Note |
|---|---|---|
| gehaeuse (enclosure) | 1 | or `gehaeuse_m3direkt` |
| deckel (lid) | 1 | |
| teller (plate) | 1 | one file with plate, NFC symbol and lettering as 3 parts – give the inlays a 2nd colour for two colours |
| teller_unterleger_2mm / teller_unterleger_3mm (plate spacers) | 1 each | go between the load cell and the plate |
| konsole (console) | 1 | or `konsole_m3direkt` |
| walze_koerper / walze_rueckdeckel / walze_klemmschiene (display roller) | 1 each | body also as `m3direkt` |
| kabelkappe (cable cap) | 1 | closes the cable slot next to the display roller |
| tara_schieber (tare slider) | 1 | optional |
| esp_klemmbuegel / esp_klemmbuegel63 / esp_einleger55 | as needed | ESP32 38 pin / ESP32-S3 / 55 mm board |
| pn_satz_* (NFC spacer set) | 4 / 4 / 8 / 4 | washer, 1 mm, 2 mm, cap |
| fuss1–4 (feet) | 4 | TPU |

### Assembly, wiring, firmware

Full parts list, wiring diagrams (ESP32 and ESP32-S3) and step-by-step assembly:
**<GitHub-Link: https://github.com/Fire-Devils/FilaMan-Scale-Model>**

Firmware and the FilaMan system: **<Link zur Firmware / FilaMan>**

### Status

Version 2 is test-printed in large parts. A few details (roller detent, roller back-cover hooks, buzzer holder) are calculated but not yet confirmed on every printer – feedback and makes are very welcome!

### License

CC BY-NC-SA 4.0 – build it, remix it, share it, but not commercially. Commercial use only with written permission.

---

## Beschreibung (DE)

**Spule auf den Teller – FilaMan weiß, welche es ist und wie viel noch drauf ist.**

Die FilaMan-Waage ist eine kompakte Spulenwaage für das FilaMan-Filamentmanagement. Ein ESP32 liest über einen HX711 eine 5-kg-Wägezelle aus, erkennt die Spule mit einem PN532 an ihrem NFC-Tag und zeigt das Ergebnis auf einem kleinen OLED. Das Restgewicht landet direkt in FilaMan – ohne Abtippen, ohne Schätzen.

### Highlights

- **Teller Ø 200 mm** – passt für alle üblichen Spulen; jedes Teil passt auf ein 220 × 220-mm-Druckbett.
- **NFC-Leser eingebaut** – das NFC-Symbol auf dem Teller liegt genau über dem PN532. Der Leser sitzt fest im Gehäuse (wird nicht mitgewogen), sein Abstand zum Tag lässt sich mit gedruckten Distanzstücken einstellen.
- **Saubere Signaltrennung** – Wägezelle und HX711 in einer getrennten Kammer hinten, alles Funkende (ESP32, NFC, Display) vorn. Bei Bedarf kann die Kammer auch abgeschirmt werden. Nur vier Leitungen laufen dazwischen.
- **Kippbare Display-Walze** – 0,96"-OLED in einer Walze am Tellerrand, 15° bis 75° verstellbar, rastet alle 15°.
- **Optional Touch-Tara** (TTP223) und **Summer**.
- **Optional zweifarbiger Teller** – NFC-Symbol und „FilaMan“-Schriftzug als eigene Teile in der Tellerdatei.
- **Zwei Boards** – klassischer ESP32 DevKit (38 Pin) oder ESP32-S3 DevKitC-1, jeweils mit eigenem Klemmbügel. USB wird von außen eingesteckt.
- **Mit oder ohne Einschmelzmuttern** – bei den `*_m3direkt`-Varianten schneiden die M3-Schrauben direkt ins Plastik.
- **Kein Support** (außer je einer kleinen Ecke am Tara-Schieber und an der Konsole), keine Muttern, keine Metall-Distanzhülsen.

### Das brauchst du

**Elektronik**
- ESP32 DevKit (38 Pin) oder ESP32-S3 DevKitC-1
- 5-kg-Wägezelle (Balken 80 × 12,7 × 12,7 mm) + HX711-Modul
- PN532-NFC-Modul V3 (auf I2C gestellt)
- 0,96"-SSD1306-OLED (I2C)
- optional: TTP223-Touchsensor, Piezo-Summer Ø 12 mm
- USB-Kabel, dünne Silikonlitze
- optional: ein Stück Kupferband (Schirm, an GND)

**Schrauben & Co.**
- 2 × M4 × 16 Zylinderkopf (ISO 4762) + 2 × M4-Scheiben – Wägezelle an Boden
- 2 × M4 × 20 Linsenkopf (ISO 7380) – Teller an Wägezelle
  *Vorher das Gewinde deiner Wägezelle prüfen – manche haben an einem Ende M5.*
- 4 × M3 × 8 Senkkopf (ISO 10642) – Deckel (am Dom neben dem NFC-Leser Edelstahl A2)
- 3 × M3 × 8 + 2 × M3 × 6 Linsenkopf (ISO 7380)
- 7 × M3 × 4 + 2 × M3 × 3 Einschmelzmuttern (oder die `m3direkt`-Variante drucken)
- 500-g-Kalibriergewicht

### Druckeinstellungen

- Material: PETG oder PLA. Walzenkörper und Tara-Schieber am besten PETG (Federzungen). Füße: TPU 95A.
- Düse 0,4 mm, Schichthöhe 0,2 mm
- Mindestens 5 Wände (die CAD-Wände sind Vielfache von 0,45 mm)
- Infill 20–25 % Gyroid
- Kein Support – außer am Tara-Schieber: stehend wie exportiert drucken, Support nur vom Druckbett für die überstehende Ecke; und an der Konsole: Support nur unter der hinteren Ecke des Kabelschlitzes.
- Ein fertiges OrcaSlicer-Projekt (`filaman_waage_druck.3mf`, 4 Platten) liegt bei.

### Aufbau, Verdrahtung, Firmware

Vollständige Stückliste, Schaltpläne (ESP32 und ESP32-S3) und Schritt-für-Schritt-Aufbau:
**<GitHub-Link: https://github.com/Fire-Devils/FilaMan-Scale-Model>**

Firmware und FilaMan-System: **<Link zur Firmware / FilaMan>**

### Stand

Version 2 ist in großen Teilen testgedruckt. Einige Details (Walzen-Rastung, Haken des Walzen-Rückdeckels, Summerhalter) sind berechnet, aber noch nicht auf jedem Drucker bestätigt – Rückmeldungen und Makes sind sehr willkommen!

### Lizenz

CC BY-NC-SA 4.0 – nachbauen, remixen, teilen ja, kommerziell nein. Kommerzielle Nutzung nur mit schriftlicher Genehmigung.

---

## Tags

filament, spool, scale, filament scale, spool scale, NFC, RFID, PN532, ESP32, ESP32-S3, HX711, load cell, OLED, SSD1306, filament management, FilaMan, Spoolman, smart home, 3D printer accessory, workshop

(Thingiverse: max. ~20 Tags; MakerWorld: max. 10 – dort die ersten 10 nehmen.)

## Kategorie

- Thingiverse: 3D Printing → 3D Printer Accessories
- Printables: 3D Printers → 3D Printer Accessories (oder Gadgets → Electronics)
- MakerWorld: Tools & Gadgets → Electronics bzw. 3D Printer Accessories

## Lizenz-Auswahl

Überall **Creative Commons – Attribution – Noncommercial – Share Alike (CC BY-NC-SA 4.0)** wählen.

## Bilder (Reihenfolge)

1. `renders/gesamt_iso.png` – Titelbild
2. `renders/gesamt_vorn.png`
3. `renders/explosion_labels.png`
4. `renders/innen_ohne_teller_deckel.png`
5. `renders/detail_konsole_walze.png`
6. `renders/detail_teller_nfc.png`
7. `renders/detail_tara_schieber.png`
8. `docs/schaltplan_esp32.png`
9. Foto vom echten Druck (falls vorhanden – Plattformen ranken echte Fotos höher)
