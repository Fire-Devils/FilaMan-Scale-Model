# FilaMan-Waage v2: Materialliste, Druck- und Bauanleitung

Stand 2026-12-12 (CAD-Stand). Englische Fassung: `BUILD_GUIDE.md`.

## Offene Punkte

Die CAD-Werte (`stueckliste_cad.md`, `cad_bericht.md`) sind eingearbeitet. Noch offen:

1. Die Länge der M4-/M5-Schrauben hängt von der Gewindetiefe der Wägezelle ab. Vor dem Kauf an der Zelle prüfen (16 mm ist der CAD-Wert).
2. Nur die 63-mm-Position des Steckklotzes (`esp_steckklotz_63.stl`) ist modelliert und geprüft. Die 55-mm-Position für den klassischen ESP32 DevKit ist nicht gesondert geprüft.
3. Die Tiefe der USB-Buchse (1,1 mm hinter der Mulde) ist aus Parametern abgeleitet, nicht gemessen.
4. Die Schnappverbindungen Walze ↔ Rückdeckel und die 15°-Rastung der Walze sind ungetestet.
5. Der PN532-Höhenparameter `pn_gap` gilt nur etwa von 14 bis 17 mm. Darunter (unter ≈ 14) kollidiert die Platine mit dem Deckel.
6. Die Bauteilmaße stammen aus Datenblättern und sind nicht mit echten Teilen abgeglichen. Die eigenen Teile nachmessen.
7. PETG-Menge und Litzenquerschnitt sind noch offen.

---

## 1. Materialliste

### 1.1 Elektronik

| Teil | Anzahl | Hinweis |
|---|---|---|
| ESP32 DevKit (55 × 28 mm) **oder** ESP32-S3 DevKitC-1 (63 × 28 mm) | 1 | Eines von beiden. Das Gehäuse nimmt beide auf. |
| Wägezelle 5 kg, Balken 80 × 12,7 × 12,7 mm | 1 | Lochabstand der Balken ist verschieden (Langloch deckt 12–20 mm ab). |
| HX711-Modul (34 × 21 mm) | 1 | Wägezellenverstärker. |
| PN532 NFC V3 (43 × 41 mm) | 1 | DIP-Schalter auf I2C stellen. |
| OLED 0,96″ SSD1306, 128 × 64, I2C | 1 | Platine ca. 27,5 × 28 mm, Glas 26,7 × 19,3 mm. |
| TTP223 Touch-Sensor | 1 (optional) | Für Tara per Berührung. Am 3V-Pin des ESP betreiben. |
| Piezo-Plättchen Ø 20 oder Ø 27 mm, passiv | 1 (optional) | Ø 20 hochkant in der Wandtasche, Ø 27 flach in der Bodenmulde. |
| Stützkondensator 100 nF, keramisch | 1 | **Empfehlung.** Direkt am HX711 zwischen VCC und GND. |
| Stützkondensator 10 µF, keramisch oder Elko, ≥ 10 V | 1 | **Empfehlung.** Parallel zu den 100 nF. |
| USB-Kabel passend zum Board | 1 | Micro-USB oder USB-C, je nach Board. Wird von außen in der Steckermulde gesteckt. |

Begründung zu den Kondensatoren: Sie stabilisieren die Versorgung gegen Störungen durch die WLAN-Sendeimpulse des ESP32 und das HF-Feld des PN532; viele Module haben nur eine teilweise Entkopplung.

### 1.2 Mechanik und Verbindungsmittel

| Pos | Teil | Norm | Größe | Anzahl | Ort |
|---|---|---|---|---|---|
| 1 | Zylinderschraube | ISO 4762 | M4 × 16 | 2 | Festes Zellenende (hinten), von unten durch den Boden, Kopf versenkt (Senkung Ø7,6 × 4,5) |
| 2 | Linsenkopfschraube | ISO 7380 | M5 × 16 | 2 | Teller → freies Zellenende (vorn), von oben, Kopf in Senkung Ø10,1 |
| 3 | Senkschraube | ISO 10642 | M3 × 6 | 4 | Deckel → Gehäuse-Dome (35°/140°/270°/325°) |
| 4 | Linsenkopfschraube | ISO 7380 | M3 × 6 | 2 | Konsole → Flansch vorn am Gehäuse (X ±30, Z 14) |
| 5 | Linsenkopfschraube | ISO 7380 | M3 × 6 | 2 | Klemmschiene → Dome im Walzenkörper (OLED) |
| 6 | Einschmelzmutter | – | M3 × 4 (für Loch Ø4,0, Tiefe 5) | 6 | 4 × Gehäuse-Dome für den Deckel, 2 × Konsolenflansch (waagerecht) |
| 7 | Einschmelzmutter kurz | – | M3 × 3 (für Loch Ø4,0, Tiefe 4) | 2 | Dome im Walzenkörper |

Keine Muttern, keine Distanzhülsen aus Metall. Kein Metall näher als 10 mm an der PN532-Platine.

Die Länge der M4-/M5-Schrauben hängt von der Gewindetiefe der Wägezelle ab: vor dem Kauf an der Zelle prüfen (Zellenhöhe 12,7; 16 mm ist der CAD-Wert).

### 1.3 Verbrauchsmaterial

| Teil | Anzahl | Hinweis |
|---|---|---|
| PETG-Filament | Menge noch offen | Für Gehäuse, Deckel, Teller, Konsole, Walze. |
| TPU 95A | wenig | Für die 4 Füße (Empfehlung). |
| Zweite Farbe PETG | optional | NFC-Symbol und Schriftzug „FilaMan“. |
| Kupferband, selbstklebend | 1 Stück | Innen auf die Schirmwand, mit GND verbunden. |
| Silikonlitze, dünn | ca. 1 m | 4 Adern durch die hohle Achse der Walze (OLED + Tara). Querschnitt noch offen. |
| Sonstige Litze | nach Bedarf | Für die Kanäle, Längen siehe 3.3. |
| Lötzinn, Schrumpfschlauch, Kabelbinder | nach Bedarf | |
| Kalibriergewicht 500 g | 1 | Für die Kalibrierung (Weboberfläche fordert 500 g). |

---

## 2. Druckanleitung

### 2.1 Allgemeine Einstellungen

- Düse 0,4 mm. Extrusionsbreite ca. 0,45 mm.
- Gehäuse, Teller, Konsole, Walze: PETG. Füße: TPU (95A empfohlen).
- Keine Stützen. Größte Brücke 17 mm (Konsole).
- Schichthöhe 0,2 mm (Empfehlung).
- Wände: Die CAD-Wände sind Vielfache von 0,45 mm. Gehäusewand und Boden 2,25 mm (5 Linien), die meisten anderen 1,35–1,8 mm. Mindestens 5 Wände einstellen (Empfehlung), damit die Wände massiv drucken.
- Infill 20–25 % Gyroid (Empfehlung).
- Bauraum: jedes Teil passt in 220 × 220 × 250 mm in Druckorientierung.
- Gleitpassungen haben 0,3 mm Spiel (PETG).

### 2.2 Mehrfarbdruck am Teller

- Der Teller wird mit der Oberseite nach unten gedruckt.
- NFC-Symbol und Schriftzug „FilaMan“ sind als eigene Körper modelliert (Inlays).
- Mehrfarbig: `teller_mehrfarbig.3mf` laden (oder die drei `teller_*_modellkoord.stl` gemeinsam), um die X-Achse 180° drehen und den Inlays die zweite Farbe zuweisen.
- Einfarbig: `teller.stl` drucken.
- Das NFC-Symbol liegt genau über dem PN532 (X 0, Y −52). Der Schriftzug liegt gegenüber (hinten).

### 2.3 Teile

Alle Dateien liegen in `stl/`. Schichthöhe, Wände und Infill sind Empfehlungen (siehe 2.1).

| Datei (`stl/`) | Teil | Material | Anzahl | Druckorientierung | Größe in Druckorientierung (B × T × H) |
|---|---|---|---|---|---|
| `gehaeuse_unterteil.stl` | Gehäuse-Unterteil | PETG | 1 | Boden unten | 180 × 186 × 28 |
| `deckel.stl` | Deckel | PETG | 1 | Oberseite unten | 180 × 180 × 5 |
| `teller.stl` | Teller | PETG | 1 | Oberseite unten | 200 × 200 × 12,3 |
| `teller_mehrfarbig.3mf` + `teller_*_modellkoord.stl` | Teller mit NFC-Symbol und Schriftzug als eigene Körper | PETG, 2 Farben | 1 | im Slicer gemeinsam laden, dann um X 180° drehen | 200 × 200 × 12,3 |
| `konsole.stl` | Konsole | PETG | 1 | Oberseite unten | 90 × 38 × 26 |
| `konsolenboden.stl` | Konsolenboden | PETG | 1 | flach, Finger nach oben | 87 × 34 × 23 |
| `walze_koerper.stl` | Walzenkörper | PETG | 1 | Anzeigefläche unten | ≈ 52 × 31 × 13 |
| `walze_rueckdeckel.stl` | Walzen-Rückdeckel | PETG | 1 | flache Unterseite unten | 46 × 30 × 6,3 |
| `walze_klemmschiene.stl` | Klemmschiene OLED | PETG | 1 | Rückseite unten | 42 × 16,5 × 3,7 |
| `esp_steckklotz_63.stl` | Steckklotz ESP32 | PETG | 1 | auf der Seite (Profil unten) | ≈ 7,5 × 11,4 × 18 |
| `pn532_huelse_x4.stl` | PN532-Hülse | PETG | 4 | stehend | Ø6 × 16,4 |
| `pn532_kappe_x4.stl` | PN532-Klemmkappe | PETG | 4 | Oberseite unten | Ø6 × 4 |
| `fuss_tpu_x4.stl` | Fuß | TPU | 4 | flach, Zapfen oben | Ø14 × 8 |

Die Träger am Teller sind Teil des Tellers. Die Kabelclips sind Rippen, die am Gehäuse angeformt sind.

---

## 3. Bauanleitung

Werkzeug: Lötkolben (feine Spitze zum Löten, passende Einsetzspitze für die Einschmelzmuttern), Seitenschneider, Abisolierzange, Innensechskant 2 mm (M3) und 3 mm (M4, M5).

Wichtig: Kein Metall (Schrauben, Hülsen) innerhalb 10 mm um die PN532-Platine.

### 3.1 Schritte

1. **Einschmelzmuttern setzen.** Mit dem Lötkolben gerade und bündig eindrücken: 4 × in die Dome des Gehäuses (für den Deckel), 2 × waagerecht in den Konsolenflansch vorn am Gehäuse, 2 × kurze (M3 × 3) in die Dome der Walze. Insgesamt 6 × M3 × 4 (Loch Ø4,0, Tiefe 5) und 2 × M3 × 3 (Loch Ø4,0, Tiefe 4).
2. **Wägezelle montieren.** Festes Ende hinten, Kabelaustritt nach hinten. Festes Ende: 2 × M4 × 16 (ISO 4762) von unten durch den Boden, Köpfe in den Senkungen Ø7,6 × 4,5. Ein Loch und ein Langloch je Ende (deckt Lochabstand 12–20 mm ab). Das freie Ende liegt genau unter der Tellermitte. Unter dem freien Ende bleibt 1,0 mm Luft zum Anschlag. Die Schraubenlänge an der Zelle prüfen (offener Punkt 1). Das freie Ende wird erst in Schritt 10 mit dem Teller verschraubt.
3. **Zellenkabel kürzen und löten.** Zellenkabel auf unter 5 cm Weg kürzen (Weg im CAD ca. 31 mm). Die vier Adern im Kamm (Beschriftung eingeprägt) zum HX711 führen und anlöten (Farben siehe 3.2).
4. **HX711 einschieben.** In die zwei Nutleisten rechts neben dem festen Zellenende schieben, bis der Schnapphaken einrastet. Stützkondensatoren (100 nF + 10 µF, Empfehlung) direkt am Modul zwischen VCC und GND anlöten. Kupferband innen auf die Schirmwand kleben und mit einem Draht an GND des HX711 anschließen (Draht anlöten, oder leitfähiges Klebeband plus Draht).
5. **Leitungen in die Kanäle drücken.** Jede Leitung hat einen eigenen Kanal mit eingeprägter Soll-Länge. Haltenasen gibt es nur an einem Teil der Kanäle, die Leitung des Piezo Ø 20 hat keinen eigenen Kanal: dort mit einem Tropfen Heißkleber sichern (Empfehlung). Keine Kreuzungen, nichts am PN532 vorbei. Längen siehe 3.3.
6. **PN532 aufsetzen.** Zuerst die gedruckten Hülsen (`pn532_huelse_x4`) auf die vier Zapfen stecken. Dann die Platine durch die Ecklöcher aufsetzen. Zuletzt die gedruckten Klemmkappen (4 mm hoch) aufdrücken. Abstand Platinenoberseite zu Telleroberseite 15 mm (Parameter `pn_gap`, gültig nur ca. 14–17 mm, offener Punkt 5). DIP-Schalter vorher auf I2C stellen. Kein Metall näher als 10 mm.
7. **ESP32 einsetzen.** Vorn links, um −65° gedreht (nicht 45°). Das USB-Ende liegt an der linken Wand (etwa X −73). Die USB-Mulde ist eine rechteckige Aussparung im Gehäuseumriss, nach oben offen. Den 63-mm-Steckklotz (`esp_steckklotz_63.stl`) einsetzen; die 55-mm-Position ist nicht gesondert geprüft (offener Punkt 2). Antenne zeigt nach vorn zur Mitte, frei von Metall. Mindestens 10 mm Luft zum PN532. Das Kabel muss von außen an- und abzustecken gehen. Die Buchse liegt etwa 1,1 mm hinter der Mulde (aus Parametern, offener Punkt 3). Die Kabelclips sind Rippen außen an der linken Wand und führen das Kabel bei Bedarf nach hinten.
8. **Display in die Walze.** OLED in die Tasche legen (0,5 mm Luft ringsum, Glas ohne Druck). Klemmschiene von hinten auflegen und mit 2 × M3 × 6 (ISO 7380) in die kurzen Einschmelzmuttern der Walzen-Dome schrauben. Die Dome sind seitlich neben der hohlen Achse versetzt, damit die Achse frei bleibt. Die Mini-Löcher des Displays bleiben unbenutzt. Vier Silikonadern durch die hohle Achse führen. Rückdeckel aufrasten. Walze mit den Achsstummeln von oben in die Konsolenwangen rasten. Neigung 15° bis 75°, Rastung alle 15° über die Federzunge (ungetestet, offener Punkt 4). Die Konsole (90 × 38 mm) mit 2 × M3 × 6 (ISO 7380) in die waagerechten Einschmelzmuttern am Flansch (X ±30, Z 14) schrauben. Kabel durch das Kabelfenster. Der Konsolenboden rastet ein. Der Tara-Markierungsring ist eingraviert, nicht erhaben.
9. **Tara-Sensor und Piezo.** TTP223 in die Tasche 16 × 12 mm unter 1,0 mm Wand legen, der Federfinger vom Konsolenboden drückt ihn an. Piezo einsetzen: Ø 20 hochkant in die Wandtasche (Schlitze oben in der Wand, über dem USB-Kabel) oder Ø 27 flach in die Bodenmulde. Beide am Rand geklemmt, Mitte frei.
10. **Deckel, Teller, Füße.** Deckel mit 4 × M3 × 6 Senkschrauben (ISO 10642) verschrauben. Die Dome sitzen bei 35°/140°/270°/325°. Teller auf das freie Zellenende setzen und mit 2 × M5 × 16 (ISO 7380) von oben verschrauben, Köpfe in den Senkungen Ø10,1. Spalt Teller zu Deckel 3,0 mm prüfen. Die 4 TPU-Füße (Ø14 × 8) mit dem Zapfen in die Ø5-Löcher stecken.
11. **Flashen, kalibrieren, testen.** Siehe 3.4.

### 3.2 Verdrahtung

Pin-Tabelle (aus `README.de.md`):

| Komponente | ESP32 Pin | ESP32-S3 Pin |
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

- Die I2C-Pins sind die Arduino-Standardwerte des jeweiligen Chips.
- **ESP32-S3: GPIO19/GPIO20 nicht für den HX711 verwenden.** Das sind die USB-Datenleitungen (D-/D+). Der HX711 wird dort nur unzuverlässig erkannt.
- **DIP-Schalter am PN532 auf I2C stellen.**
- **TTP223 am 3V-Pin des ESP betreiben.**
- Piezo: zwischen einen freien GPIO und GND, kein Widerstand nötig. Der GPIO wird in der Weboberfläche unter Setup > Buzzer gewählt. Standardmäßig aus.

Wägezelle am HX711 (bei den meisten Modulen):

| Zellenader | HX711 |
|---|---|
| rot | E+ |
| schwarz | E- |
| weiß | A- |
| grün | A+ |

### 3.3 Kabellängen (im CAD festgelegt, Länge im Boden eingeprägt)

| Leitung | Weg | Länge |
|---|---|---|
| Zelle → HX711, 4 Adern | Kamm vom Kabelaustritt | < 5 cm (Weg ≈ 31 mm) |
| HX711 → ESP32, 4 Adern | rechte Wand nach vorn, dann quer unter dem freien Zellenende bis zum ESP32 | 20 cm |
| PN532 → ESP32, 6 Adern | zwischen beiden Platinen | 6 cm |
| OLED + Tara → ESP32 | durch das Kabelfenster in die Konsole, dann durch die hohle Achse | 9 cm im Gehäuse, gesamt < 12 cm |
| Piezo → ESP32, 2 Adern | kurz an der linken Wand | 5 cm |

### 3.4 Flashen, Kalibrieren, Test

1. ESP32 per USB verbinden und die FilaMan-Firmware flashen (siehe `README.de.md`, Abschnitt Installation).
2. Im Web-Interface WLAN einrichten. Dann unter „Waage“ auf „Waage kalibrieren“: Waage leer lassen, Nullpunkt abwarten, auf Aufforderung das 500-g-Gewicht auflegen, danach wieder abnehmen.
3. Prüfen, dass Display, Tara-Berührung und Piezo (falls verbaut, unter Setup > Buzzer aktiviert) reagieren.
4. **Test „NFC nur bei stabilem Gewicht“:** Unter Setup (deutsche Oberfläche: „Einstellungen“) die Option „NFC nur lesen, wenn das Gewicht stabil ist“ aktivieren (standardmäßig aus, gilt ohne Neustart). Der Leser schaltet sein Funkfeld dann ab und sucht nur in kurzen Fenstern bei ruhigem Gewicht. Eine Spule mit Tag auflegen: Der Tag muss innerhalb von etwa 10 s erkannt werden, und das Gewicht darf danach nicht mehr um mehrere Gramm schwanken. Zum Vergleich die Option kurz ausschalten: Schwankt das Gewicht dann deutlich, stört das NFC-Feld die Messung.
5. Bei unruhigem Gewicht: Verkabelung des HX711 (kurze Zellenadern, Kondensatoren, Kupferband an GND) prüfen.
