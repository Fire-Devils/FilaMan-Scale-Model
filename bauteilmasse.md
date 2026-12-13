# Bauteilmaße (gemessen aus den CAD-Modell-Tabs, alle Werte in mm)

Koordinaten: "relativ zur Mitte" = Platinenmitte in der Platinenebene. Quelle "Tab X" = SolidCraft-Modell, rein lesend gemessen (body_topology/measure). Höhen "über/unter Platine" = gemessen von Platinen-Oberseite bzw. -Unterseite.

## 1. ESP32-DevKit 38 Pin ("PCB_ESP32-38Pines")

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 55,0 x 28,0 x 1,5 | Tab PCB_ESP32-38Pines |
| Montagelöcher | 4 Stück, Ø 2,25, an den Ecken | Tab PCB_ESP32-38Pines |
| Lochlage rel. Mitte (X/Länge) | (±12,5 / ±26,0), Rand-Abstand 1,5 | Tab PCB_ESP32-38Pines |
| Lochabstände | 25,0 (Breite) x 52,0 (Länge) | Tab PCB_ESP32-38Pines |
| Stiftleisten | 2 x 19 Stifte, Raster 2,5 (Modell, real 2,54), Reihenabstand 26,0, Loch Ø 0,5, Stifte 0,5 x 0,5 | Tab PCB_ESP32-38Pines |
| Stiftleiste nach unten | 5,5 unter Platinenunterseite (Y 0 bis -5,5), oben bündig | Tab PCB_ESP32-38Pines |
| Höchstes Bauteil oben | ESP-Modul (Schirmblech), 3,12 über Platine (Gesamt oben 4,62) | Tab PCB_ESP32-38Pines |
| USB (Micro) Kante | kurze Kante +Z (gegenüber der Antenne) | Tab PCB_ESP32-38Pines |
| USB Breite x Höhe | 7,6 x 3,5 (Oberkante 2,6 über Platine, Unterkante 0,9 unter Platinenoberseite, Modellfehler/Lötlage) | Tab PCB_ESP32-38Pines |
| USB Überstand über Platinenkante | 0,48 | Tab PCB_ESP32-38Pines |
| USB-Lage seitlich | mittig (X ±3,8) | Tab PCB_ESP32-38Pines |
| Taster | 2 Stück, 2,5 x 3,9, Oberkante 1,7 über Platine, neben USB (X ±6,2 bis 8,7) | Tab PCB_ESP32-38Pines |
| Antenne | am -Z-Ende, Modul Z -27,4 bis -2,0, Antennenbereich ca. 7 mm (Z -27,4 bis -20,3), bündig mit Platinenkante | Tab PCB_ESP32-38Pines |

Plausibilität: 28 x 55 passt zum 38-Pin-DevKit (28 x 52-55). OK. Reihenabstand 26 statt real 25,4 und Raster 2,5 statt 2,54: Modell leicht idealisiert.

## 2. ESP32-DevKit (Tab "ESP-WROOM32": Board + separates Modul)

Dieser Tab enthält ein DevKit-Board (Körper "6.ESP-32_Predeterminado", 30 Pin, 15 je Seite) plus das Modul "ESP-WROOM-32" und einen Micro-USB-Körper.

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 50,5 x 28,5 x 1,5 (Ecken leicht gefast ca. 1) | Tab ESP-WROOM32 |
| Montagelöcher | 4 Stück, Ø 3,0 | Tab ESP-WROOM32 |
| Lochlage rel. Mitte | (±12,25 / ±23,25), Rand-Abstand 2,0 | Tab ESP-WROOM32 |
| Lochabstände | 24,5 (Breite) x 46,5 (Länge) | Tab ESP-WROOM32 |
| Stiftleisten | 2 x 15 Stifte, Raster 2,54, Reihenabstand ca. 25,5 | Tab ESP-WROOM32 |
| Stiftleiste nach unten | 8,0 unter Platinenunterseite | Tab ESP-WROOM32 |
| Modul ESP-WROOM-32 | 25,5 x 18,0 x 3,0, mittig auf Breite, bündig mit -Z-Kante (Antenne dort), Oberkante 2,9 über Platine | Tab ESP-WROOM32 |
| USB Micro | 8,0 breit, 3,0 hoch (Oberkante 2,7 über Platine), mittig, Überstand 0,43 über +Z-Kante | Tab ESP-WROOM32 |

Plausibilität: Modul 25,5 x 18 passt exakt zum ESP-WROOM-32. Board 28,5 x 50,5 passt zum 30-Pin-DevKit-V1.

Zu Frage 5: "ESP-WROOM32" = DevKit-Board mit aufgelötetem Modul (Modul ist ein eigener Körper darin). "PCB_ESP32-38Pines" = DevKit-Board 38 Pin (längere Platine, 55 mm). Beide sind komplette Boards, kein nacktes Modul.

## 3. HX711 Breakout v8 ohne Pinheader (Tab ...-23)

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 34,0 x 21,0 x 1,6 | Tab HX711 Breakout v8 |
| Montagelöcher | 2 Stück, Ø 3,2 | Tab HX711 Breakout v8 |
| Lochlage rel. Mitte | (+12,3 / ±7,4), also beide am +X-Ende, 4,7 vom Rand | Tab HX711 Breakout v8 |
| Lochabstand | 14,8 (nur in Breite) | Tab HX711 Breakout v8 |
| Anschlussreihen | links (X -13): 6 Löcher Ø 1,0, Raster 2,54, Y -6,35 bis +6,35; rechts (X +12,3): 4 Löcher Ø 1,0, Y ±1,27 und ±3,81 | Tab HX711 Breakout v8 |
| Bauteile oben | alle SMD, max. 0,85 über Platine (Gesamt 2,45) | Tab HX711 Breakout v8 |
| Unterseite | flach, keine Pins (Version ohne Pinheader) | Tab HX711 Breakout v8 |

Plausibilität: 34 x 21 passt zur Vorgabe. OK.

## 4. HX711 (Tab ...-27, kleine Variante mit Pins)

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 25,0 x 16,0 x 1,0 | Tab HX711 |
| Montagelöcher | keine | Tab HX711 |
| Stiftleisten | zwei Kunststoff-Blöcke an den Schmalseiten, je 2,5 x 11,5 x 3,0 (3 mm über Platine); links 4 Pins, rechts 6 Pins | Tab HX711 (Screenshot, Kanten) |
| Pins | Länge gesamt 11 (von 2 unter Platine bis 9 darüber) | Tab HX711 |

Plausibilität: 25 x 16 ist die kleine rote HX711-Variante (nicht die 34 x 21). Unsicher: Pinzahl links/rechts nur per Screenshot gezählt.

## 5. PN532 v5 (Tab ...-36)

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 42,7 (Y) x 40,2 (X) x 1,2, Ecken R 3,0 | Tab PN532 v5 |
| Montagelöcher | 2 Stück, Ø 3,0, mit Ø 5,0-Ring (0,2 hoch) oben, diagonal | Tab PN532 v5 |
| Lochlage rel. Mitte (X/Y) | (+12,67 / +14,02) und (-12,75 / -14,05) | Tab PN532 v5 |
| Lochabstände | dx 25,4, dy 28,1, diagonal 37,9 | Tab PN532 v5 |
| Bauteile oben | 4-Pin-Header am Rand (-Y), Kunststoff ca. 1,5 über Platine, Stiftspitzen 2,9 über Platine (Gesamt Z 4,13); große Bauteile max. ca. 1,5 | Tab PN532 v5 |
| Unten | 4 Header-Pins ragen 0,8 unter die Platine, sonst flach | Tab PN532 v5 |
| Antennenbereich | umlaufende Antennenschleife auf fast der ganzen Platine (Rand ca. 3 mm), frei von hohen Bauteilen im Mittelfeld | Tab PN532 v5 (Screenshot) |

## 6. PN532_NFC_Assembly_Cleaned (Tab ...-40)

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 42,7 (X) x 40,4 (Z) x 2,0 bis 2,1, Ecken R 3,4 | Tab PN532_NFC_Assembly |
| Montagelöcher | 2 Stück, Ø 3,05, Kupferring Ø 5,08 | Tab PN532_NFC_Assembly |
| Lochlage rel. Mitte (X/Z) | (+13,85 / +12,6) und (-13,95 / -12,6) | Tab PN532_NFC_Assembly |
| Lochabstände | dx 27,8, dz 25,2, diagonal 37,5 | Tab PN532_NFC_Assembly |
| Höchstes Bauteil | DIP-Schalter, 4,45 über Platinenoberseite (Y 2,0 bis 6,45) | Tab PN532_NFC_Assembly |
| Unten | flach, nichts steht über | Tab PN532_NFC_Assembly |
| Header | 4 Löcher Ø 1,0 (Raster 2,54) am -X-Rand, weitere Lochreihen (8 und 10) bei Z -13,7 und +10,5 | Tab PN532_NFC_Assembly |

Web, Quelle: https://easyelecmodule.com/product/pn532-nfc-rfid-v3-module nennt 42,7 x 40,4 mm (Elechouse V3/V4 gleiches Lochbild).

Plausibilität: 42,7 x 40,4 passt zum PN532-V3 (Vorgabe 43 x 41). Bestätigt: nur 2 Löcher, diagonal. Beide Modelle zeigen dasselbe Lochbild (Differenz unter 0,3 mm, im Assembly-Tab um 90 Grad gedreht).

## 7. Weewooday I2C OLED 0,98" 128x64 (Tab ...-52)

Orientierung im Modell: Platine in der XZ-Ebene, Glas auf der -Y-Seite (Vorderseite), Bauteile auf +Y. Pinleiste liegt an der +Z-Kante, Flexkabel an der -Z-Kante.

| Maß | Wert | Quelle |
|---|---|---|
| Platine L x B x D | 27,5 x 27,8 x 1,2 | Tab OLED |
| Montagelöcher | 4 Stück, Ø 2,0 (in Hülse/Ring Ø 3,0) | Tab OLED |
| Lochlage rel. Mitte | (±11,75 / ±11,9), Rand-Abstand 2,0 | Tab OLED |
| Lochabstände | 23,5 x 23,8 | Tab OLED |
| Glas (Außenmaß) | 26,7 x 19,3, Dicke 1,8 (Stapel Y 15,8 bis 17,6) | Tab OLED |
| Glas Lage rel. Platine | mittig (X +0,0, Z +0,0), Rand 0,4 links/rechts, 4,3 oben/unten | Tab OLED |
| Aktiver Bereich | 21,9 x 10,9, Mitte 2,1 Richtung +Z (Pinleistenseite) aus Platinenmitte, X mittig (-0,1) | Tab OLED |
| Zwischenstufe (Rahmen) | 24,0 x 12,9 | Tab OLED |
| Flexkabel | 22 breit, Z 16,9 bis 24,6, an der -Z-Kante um den Rand nach hinten gebogen, dort Ausschnitt in Platine ca. 14,6 breit x 2,0 tief | Tab OLED + Screenshot |
| Pinleiste | 4 Löcher Ø 2,0 (GND eckig, VCC, SCL, SDA), Raster 2,54, mittig, Z 41,7 (1,7 vom +Z-Rand); keine Pins im Modell | Tab OLED |
| Gesamtdicke | 4,3 (Glasvorderseite bis höchstes Rückseitenbauteil, Spannungsregler) | Tab OLED |
| Rückseitenbauteile | max. 1,3 über Platine | Tab OLED |

Plausibilität: 27,5 x 27,8 passt zum 0,96"-Modul (Vorgabe 27 x 27). Aktiver Bereich 21,9 x 10,9 passt zum 0,96"-Display. OK.

## ESP32-S3-DevKitC-1

Koordinaten im DXF: Ursprung = linke untere Ecke der Platine (x quer, y Richtung Antenne). "Mitte" = Platinenmitte (x 12,70 / y 31,44). Ansicht von oben, USB-Kante unten. Kennzeichnung: **M** = gemessen (DXF), **A** = abgelesen (PDF/Datenblatt), **ang.** = angenommen, nicht belegt.

| Maß | Wert | Art | Quelle |
|---|---|---|---|
| Platine L x B | 62,87 x 25,40 (Ecken R0,5) | M | DXF-Layer BOARD_OUTLINE, v1.1: https://dl.espressif.com/dl/schematics/esp_idf/DXF_ESP32-S3-DevKitC-1_V1.1_20220429.dxf |
| Platinendicke | 1,6 üblich, nicht belegt | ang. | nicht in DXF/PDF |
| v1.0 vs. v1.1 | Außenmaße, Headerlage, Modul identisch (62,87 x 25,40; Überstand USB 0,87, Antenne 69,14) | M | v1.0-DXF: https://dl.espressif.com/dl/DXF_ESP32-S3-DevKitC-1_V1_20210312CB.dxf |
| Montagelöcher | keine (kein Kreis, keine Bohrung außer Steckverbinder-/Header-Pads) | M | DXF, Layer DRILLHOLE nur im USB-Bereich, y 1,55..5,77 |
| USB-Buchse 1 (UART, links) | Mitte x = 6,00, also -6,70 von Mitte | M | DXF, Pads/Positionierpins x 2,42/9,57 und 4,00/8,00 |
| USB-Buchse 2 (USB/OTG, rechts) | Mitte x = 19,40, also +6,70 von Mitte | M | DXF, Pads x 15,82/22,98, Pins 17,40/21,40 |
| USB Breite | 8,16 (Kontur inkl. Schirm); Körper 7,4 | M | DXF, Layer 2DLINES_1 (x 1,92..10,08 bzw. 15,32..23,48) |
| USB Überstand über Kante | 0,87 (Körpervorderkante 0,22) | M | DXF, 2DLINES_1 min y = -0,87 (Gehäusekontur, Zuordnung zur Buchse abgeleitet) |
| USB Höhe über Platine | ca. 3,3 (USB-C-Buchse typ. 3,2..3,3) | ang. | nicht in DXF; Typ-Annahme, Bauteil aus Schaltplan/BOM prüfen |
| Stiftleisten | 2 Reihen x 22 Pins, Raster 2,54 | M | DXF, Pads x 1,27 und 24,13 (je 0,64 versetzt gepaart), y 7,96..61,30 |
| Reihenabstand | 22,86 (Reihen bei x = 1,27 und 24,13, je 1,27 vom Rand; -/+11,43 von Mitte) | M | DXF |
| Lage der Pins in Länge | erster Pin 7,96, letzter 61,30 von USB-Kante; -23,48..+29,87 von Mitte | M | DXF |
| Leistenkörper | 3,04 breit x 56,38 lang (y 6,44..62,82), Höhe nicht belegt | M | DXF PLACEMENT_OUTLINE_BOTTOM (liegt laut Layername an der Unterseite) |
| Modul | 18,0 breit, mittig (x 3,75..21,75, Mitte 12,75), 25,5 lang, y 43,65..69,15 | M/A | DXF Layer TOP; WROOM-1 Datenblatt 18 x 25,5: https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf |
| Antenne (WROOM-1, PCB-Antenne) | Ende gegenüber USB; ragt 6,28 über die Platine (62,87 auf 69,15) | M | DXF TOP/2DLINES_1; Text MINI-ANT-TYPEB. WROOM-1U: gleiche Außenform, Antennenbereich ohne Leiterbahn, Buchse für externe Antenne |
| Gesamtlänge inkl. Überstände | 70,02 (-0,87 .. 69,15) | M | DXF |
| Höchstes Bauteil Oberseite | Modul 3,2 +-0,15 über Platine (Schirm); USB ca. 3,3 | A/ang. | WROOM-1U-Datenblatt Abb. 10-2 (Seitenansicht 3,2 +-0,15), WROOM-1 gleiche Baureihe |
| Gesamthöhe Oberseite | ca. 4,8..4,9 ab Platinenunterseite (1,6 + 3,2) | ang. | Summe aus Annahme Dicke und Modulhöhe |
| Unterseite | Header-Lötstellen/-Körper; Höhe nicht belegt (typ. Stiftleiste 2,5 + Pinüberstand) | ang. | DXF liefert nur Grundriss |

Hinweise: Die Espressif-Seiten nennen die UART-Buchse im Text "Micro-USB" (Textbaustein); DXF-Breite 8,16 passt eher zu USB-C. Die Höhen der Buchsen und Leisten stehen nicht in den Zeichnungen und sind vor dem Gehäusebau am realen Board nachzumessen.
