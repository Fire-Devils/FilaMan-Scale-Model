# FilaMan-Waage v2: Materialliste, Druck- und Bauanleitung

Stand 2026-12-13 (CAD-Stand). Englische Fassung: `BUILD_GUIDE.md`.

## Offene Punkte

Die CAD-Werte (`stueckliste_cad.md`, `cad_bericht.md`) sind eingearbeitet. Noch offen:

1. Die Länge der M4-Schrauben hängt von der Gewindetiefe der Wägezelle ab, und manche Zellen haben an einem Ende M5 statt M4. Vor dem Kauf an der Zelle prüfen (16 mm ist der CAD-Wert).
2. Nur die 63-mm-Position (Klemmbügel `esp_klemmbuegel63`) ist modelliert und geprüft. Die 55-mm-Position für den klassischen ESP32 DevKit ist nicht gesondert geprüft.
3. Die Tiefe der USB-Buchse (1,1 mm hinter der Mulde) ist aus Parametern abgeleitet, nicht gemessen.
4. Die Rasthaken Walze ↔ Rückdeckel sind neu ausgelegt (der PLA-Testdruck der alten Zungen ist gebrochen; neu: Haken in Schichtebene, Dehnung ca. 0,5–0,6 %, nur 2 Haken, Haltekraft rechnerisch nur wenige N) und noch nicht gedruckt getestet; am Druck prüfen, ob die Haltekraft reicht (sonst `hk_ov` erhöhen oder zusätzlich kleben). Ebenso ungetestet: die 15°-Rastung der Walze (neue 45°-Rastfeder der Konsole, ohne Support druckbar, Dehnung 1,2 % im Betrieb und 1,9 % beim Einsetzen; am Druck prüfen, ob die Haltekraft reicht und die Zunge beim Einsetzen nicht bricht; im Zweifel PETG für die Konsole) und das Einschieben des Tara-Sensors in die Führungsnuten am Schieber (Schritt 9; Luft nach oben ist gewollt).
5. Der PN532-Höhenparameter `pn_gap` gilt nur etwa von 14 bis 17 mm. Darunter (unter ≈ 14) kollidiert die Platine mit dem Deckel.
6. Die Bauteilmaße stammen aus Datenblättern und sind nicht mit echten Teilen abgeglichen. Die eigenen Teile nachmessen.
7. PETG-Menge und Litzenquerschnitt sind noch offen.
8. Der Summerhalter (drei Federsegmente, Rastlippe, Bodenschlitze) ist nur gerechnet, nicht gedruckt. Sitzt der Summer lose, im Modell `bz_d` verkleinern. Die Größe der Schallöffnung des echten Summers ist ungeprüft. Der Wandhalter für einen Piezo Ø 20 bleibt als Alternative im Gehäuse.

---

## 1. Materialliste

### 1.1 Elektronik

| Teil | Anzahl | Hinweis |
|---|---|---|
| ESP32 DevKit (55 × 28 mm) **oder** ESP32-S3 DevKitC-1 (63 × 28 mm) | 1 | Eines von beiden. Das Gehäuse nimmt beide auf. |
| Wägezelle 5 kg, Balken 80 × 12,7 × 12,7 mm | 1 | Lochabstand der Balken ist verschieden (Langloch deckt 10–17 mm ab). |
| HX711-Modul (34 × 21 mm) | 1 | Wägezellenverstärker. |
| PN532 NFC V3 (43 × 41 mm) | 1 | DIP-Schalter auf I2C stellen. |
| OLED 0,96″ SSD1306, 128 × 64, I2C | 1 | Platine ca. 27,5 × 28 mm, Glas 26,7 × 19,3 mm. |
| TTP223 Touch-Sensor | 1 (optional) | Für Tara per Berührung. Am 3V-Pin des ESP betreiben. |
| Passiver Summer, zylindrisch, Ø 12 × 9,5 mm (Beinchen im Abstand 7,6) | 1 (optional) | Kopfüber im Halter am Boden (X −33 / Y 16), gehalten von drei federnden Segmenten, Schallöffnung nach unten durch drei Bodenschlitze. |
| USB-Kabel passend zum Board | 1 | Micro-USB oder USB-C, je nach Board. Wird von außen in der Steckermulde gesteckt. |

### 1.2 Mechanik und Verbindungsmittel

| Pos | Teil | Norm | Größe | Anzahl | Ort |
|---|---|---|---|---|---|
| 1 | Zylinderschraube | ISO 4762 | M4 × 16 | 2 | Festes Zellenende (hinten), von unten durch den Sockel. Senkung Ø 8,6 × 4,5; 8,5 mm Sockel über dem Kopf, ≈ 7 mm in der Zelle |
| 2 | Scheibe | DIN 433 | M4 (Ø 8) | 2 | Unter den Köpfen von Pos 1 (PETG kriecht sonst unter dem Kopf) |
| 3 | Linsenkopfschraube | ISO 7380 | M4 × 20 | 2 | Teller → freies Zellenende (vorn), von oben, Kopf Ø 7,6 × 2,2 in der Senkung. Vor dem Kauf am Gewinde der eigenen Zelle prüfen (viele 5-kg-Zellen haben an einem Ende M5, dann `d_free` 5, `head_free` 9,5, `headh_free` 2,75 zurückstellen) |
| 4 | Senkschraube | ISO 10642 | M3 × 8 | 4 | Deckel → Gehäuse-Dome (35°/140°/270°/325°). Am 270°-Dom A2 (nicht magnetisch), er liegt 11 mm vor der PN532-Platine |
| 5 | Linsenkopfschraube | ISO 7380 | M3 × 8 | 2 | Konsole: von innen durch die Gehäusewand (X ±30, Z 14), 3,0 mm Wand, 5 mm im Einsatz der Konsole |
| 6 | Linsenkopfschraube | ISO 7380 | M3 × 8 | 1 | ESP32-Klemmbügel → Dom neben der Wanne (3 mm Bügel, 5 mm im Einsatz) |
| 7 | Linsenkopfschraube | ISO 7380 | M3 × 6 | 2 | Klemmschiene → Dome im Walzenkörper (OLED) |
| 8 | Einschmelzmutter | – | M3 × 4, Steckdurchmesser 3,94 (Loch Ø 4,24 mit 0,4-mm-Fase, Tiefe 7) | 7 | 4 × Gehäuse-Dome für den Deckel, 2 × Konsole (waagerecht in den Pfosten der Wangen), 1 × ESP-Dom |
| 9 | Einschmelzmutter kurz | – | M3 × 3, Steckdurchmesser 3,94 (Loch Ø 4,24 mit 0,4-mm-Fase, Tiefe 4) | 2 | Dome im Walzenkörper |
| 10 | Kabelbinder | – | 2,5 breit | 2 | Bügel im Boden für PN532- und Summer-Leitung (Öffnung 4 × 2) |

Keine Muttern, keine Distanzhülsen aus Metall. Kein Metall näher als 10 mm an der PN532-Platine.

Die Länge der M4-Schrauben hängt von der Gewindetiefe der Wägezelle ab: vor dem Kauf an der Zelle prüfen (Zellenhöhe 12,7; 16 mm ist der CAD-Wert).

### 1.3 Verbrauchsmaterial

| Teil | Anzahl | Hinweis |
|---|---|---|
| PETG-Filament | Menge noch offen | Für Gehäuse, Deckel, Teller, Konsole, Walze. |
| TPU 95A | wenig | Für die 4 Füße (Empfehlung). |
| Zweite Farbe PETG | optional | NFC-Symbol und Schriftzug „FilaMan“. |
| Kupferband, selbstklebend | 1 Stück | Optional, nur bei schwankendem Gewicht: innen auf die Trennwand, mit GND verbunden. |
| Silikonlitze, dünn | ca. 1 m | 5 Adern durch die hohle Achse der Walze (OLED + Tara, 3V3 und GND gemeinsam). Querschnitt noch offen. |
| Sonstige Litze | nach Bedarf | Für die Kanäle, Längen siehe 3.3. |
| Lötzinn, Schrumpfschlauch, Kabelbinder | nach Bedarf | |
| Kalibriergewicht 500 g | 1 | Für die Kalibrierung (Weboberfläche fordert 500 g). |

---

## 2. Druckanleitung

### 2.1 Allgemeine Einstellungen

- Düse 0,4 mm. Extrusionsbreite ca. 0,45 mm.
- Gehäuse, Teller, Konsole, Walze: PETG oder PLA. Füße: TPU (95A empfohlen).
- Konsole mit dem Boden unten drucken, Support nur unter der hinteren Ecke des Kabelschlitzes (im Orca-Projekt als Stütz-Erzwinger eingestellt) (die Rastfeder in der +X-Wange ist eine 45°-Zunge, alle Überhänge höchstens 45°). PLA ist für die Rastfeder ausgelegt (Dehnung 1,2 % im Betrieb, 1,9 % beim Einsetzen der Walze); PETG ist trotzdem die sicherere Wahl, wenn die Walze oft ein- und ausgebaut wird. Walzenkörper und Tara-Schieber nach Möglichkeit ebenfalls in PETG. Die neuen Rückdeckel-Haken (Dehnung ca. 0,5–0,6 %) sind auch für PLA ausgelegt.
- Keine Stützen außer an der Schlitzecke der Konsole und der überstehenden Ecke des Tara-Schiebers. Größte Brücke 17 mm (Konsole).
- Schichthöhe 0,2 mm (Empfehlung).
- Wände: Die CAD-Wände sind Vielfache von 0,45 mm. Gehäusewand und Boden 2,25 mm (5 Linien), die meisten anderen 1,35–1,8 mm. Mindestens 5 Wände einstellen (Empfehlung), damit die Wände massiv drucken.
- Infill 20–25 % Gyroid (Empfehlung).
- Bauraum: jedes Teil passt in 220 × 220 × 250 mm in Druckorientierung.
- Gleitpassungen haben 0,3 mm Spiel (PETG).

### 2.2 Mehrfarbdruck am Teller

- Der Teller wird mit der Oberseite nach unten gedruckt.
- NFC-Symbol und Schriftzug „FilaMan“ sind als eigene Körper modelliert (Inlays).
- `teller.3mf` enthält Teller, NFC-Symbol und Schriftzug als ein Objekt mit drei Teilen.
- Mehrfarbig: den Teilen `Teller_NFC` und `Teller_Schrift` die zweite Farbe zuweisen (Teller mit der Oberseite nach unten).
- Einfarbig: allen drei Teilen dieselbe Farbe geben.
- Das NFC-Symbol liegt genau über dem PN532 (X 0, Y −52). Der Schriftzug liegt gegenüber (hinten).

### 2.3 Teile

Alle Dateien liegen in `export/` (3MF). `filaman_waage_druck.3mf` ist das fertige OrcaSlicer-Projekt (Profil Snapmaker U1, 0,4 mm) mit 4 Platten: 1 Kleinteile und Konsole, 2 Gehäuse, 3 Teller zweifarbig (Filament 2 Teller, Filament 1 NFC-Logo und Schrift), 4 Deckel und Walzenteile. Gehäuse, Deckel, Konsole, Walzenkörper und Rückdeckel drucken mit Filament 2, der Rest mit Filament 1. Der Tara-Schieber hat Support (nur auf dem Bett) aktiviert. Die Füße (TPU) und die Variante „M3 direkt“ sind nicht im Projekt. Die Dateien `pn_huelsen_oben*`/`pn_huelsen_unten*` sind nur Modellansicht-Stapel und werden nicht gedruckt, gedruckt wird der PN532-Hülsensatz (`pn_satz_*`). Schichthöhe, Wände und Infill sind Empfehlungen (siehe 2.1).

Zwei Varianten für die M3-Gewinde: Standard sind Einschmelzmuttern (`gehaeuse.3mf`, `konsole.3mf`, `walze_koerper.3mf`, Loch Ø 4,24). Wer ohne Einschmelzmuttern bauen will, druckt stattdessen `gehaeuse_m3direkt.3mf`, `konsole_m3direkt.3mf` und `walze_koerper_m3direkt.3mf` (Kernloch Ø 2,8 im Modell, gedruckt ca. 2,5 mm; die M3-Schrauben schneiden ihr Gewinde direkt ins Plastik, nicht zu fest anziehen). Alle anderen Teile sind in beiden Varianten gleich. Im Modell steuert das der Parameter `ins_d`.

| Datei (`export/`) | Teil | Material | Anzahl | Druckorientierung | Größe in Druckorientierung (B × T × H) |
|---|---|---|---|---|---|
| `gehaeuse.3mf` | Gehäuse-Unterteil | PETG oder PLA | 1 | Boden unten | 180 × 180 × 28 |
| `deckel.3mf` | Deckel | PETG oder PLA | 1 | Oberseite unten | 180 × 180 × 6,8 |
| `teller.3mf` | Teller mit NFC-Symbol und Schriftzug (ein Objekt, 3 Teile; für Zweifarbdruck den Inlays die 2. Farbe geben) | PETG oder PLA | 1 | Oberseite unten | 200 × 200 × 12,3 |
| `teller_unterleger_2mm.3mf` | Teller-Unterleger 2 mm (liegt auf dem freien Zellenende, unter dem 3-mm-Unterleger) | PETG oder PLA | 1 | flach | 16,1 × 29 × 2 |
| `teller_unterleger_3mm.3mf` | Teller-Unterleger 3 mm (zwischen 2-mm-Unterleger und Teller) | PETG oder PLA | 1 | flach | 16,1 × 29 × 3 |
| `konsole.3mf` | Konsole (fester Boden, Rastfeder ohne Support) | PETG oder PLA | 1 | Boden unten, Support nur unter der hinteren Ecke des Kabelschlitzes | 90 × 35 × 28 |
| `kabelkappe.3mf` | Kabelkappe, schließt den Kabelschlitz über dem linken Walzenlager | PETG oder PLA | 1 | auf der ebenen Stirnseite liegend (wie im Export), ohne Support, mit 3 mm Brim | ca. 9,5 × 11,7 × 15,5 |
| `tara_schieber.3mf` | Tara-Schieber mit Führungsnuten und Quetschrippen (der TTP223 wird eingeschoben) | PETG oder PLA | 1 | stehend in Einbaulage (wie er im Gehäuse steckt, wie im Export), Support nur für die überstehende Ecke aktivieren (bewährt im Testdruck) | ca. 15,1 × 31,6 × 15,1 |
| `esp_klemmbuegel63.3mf` | Klemmbügel für das ESP32-S3 (25,4 breit), statt `esp_klemmbuegel` | PETG oder PLA | 0 oder 1 | auf der Seite (Balkenseite unten) | ≈ 41,6 × 16 × 7 |
| `esp_klemmbuegel.3mf` | Klemmbügel ESP32 38 Pin (28 breit) | PETG oder PLA | 1 | auf der Seite (Profil liegt auf dem Bett) | 41,6 × 5 × 8 |
| `esp_einleger55.3mf` | Einlegestück, nur für die 55-mm-Platine | PETG oder PLA | 0 oder 1 | auf der Seite (Profil liegt auf dem Bett) | 19,6 × 15,5 × 7,8 |
| `walze_koerper.3mf` | Walzenkörper | PETG oder PLA | 1 | Anzeigefläche unten | ≈ 52 × 31 × 13 |
| `walze_rueckdeckel.3mf` | Walzen-Rückdeckel | PETG oder PLA | 1 | flache Unterseite unten | 46 × 30 × 6,3 |
| `walze_klemmschiene.3mf` | Klemmschiene OLED | PETG oder PLA | 1 | Rückseite unten | 42 × 16,5 × 3,7 |
| `pn_satz_scheibe_0p5.3mf` | PN532-Scheibe 0,5 hoch (Bohrung Ø 4,2, sitzt immer unten) | PETG oder PLA | 4 | flach | Ø 7 × 0,5 |
| `pn_satz_huelse_1.3mf` | PN532-Hülse 1 hoch (Bohrung Ø 3,2) | PETG oder PLA | 4 | flach | Ø 7 × 1 |
| `pn_satz_huelse_2.3mf` | PN532-Hülse 2 hoch (Bohrung Ø 3,2) | PETG oder PLA | 8 | flach | Ø 7 × 2 |
| `pn_satz_kappe_1p8.3mf` | PN532-Kappe 1,8 hoch (Bohrung Ø 3,2, sitzt immer oben) | PETG oder PLA | 4 | flach | Ø 7 × 1,8 |
| `fuss1.3mf` … `fuss4.3mf` | Fuß (vier Dateien, je eine) | TPU (95A empfohlen) | 4 | flach, Zapfen oben | Ø 14 × 8 |

Die Träger am Teller sind Teil des Tellers. Der Kabelclip (einer, außen links bei 125°) ist am Gehäuse angeformt.

---

## 3. Bauanleitung

Werkzeug: Lötkolben (feine Spitze zum Löten, passende Einsetzspitze für die Einschmelzmuttern), Seitenschneider, Abisolierzange, Innensechskant 2 mm (M3) und 3 mm (M4).

Wichtig: Kein Metall (Schrauben, Hülsen) innerhalb 10 mm um die PN532-Platine.

### 3.1 Schritte

1. **Einschmelzmuttern setzen.** Mit dem Lötkolben gerade und bündig eindrücken: 4 × in die Dome des Gehäuses (für den Deckel), 2 × waagerecht in die Pfosten der Konsolenwangen, 1 × in den ESP-Dom neben der Wanne, 2 × kurze (M3 × 3) in die Dome der Walze. Insgesamt 7 × M3 × 4 (Loch Ø 4,24, Tiefe 7) und 2 × M3 × 3 (Loch Ø 4,24, Tiefe 4). Das Loch ist im Modell um `hole_comp` (0,3 mm) größer als der Steckdurchmesser 3,94, damit es gedruckt etwa 3,94 misst: Die Hülse lässt sich ohne Schmelzen aufstecken, und kein Material quillt hoch. Die Fase nimmt den Rest auf. Ohne Einschmelzmuttern: die `*_m3direkt.3mf`-Dateien drucken (siehe 2.3), die M3-Schrauben gehen dann direkt ins Plastik.
2. **Wägezelle montieren.** Festes Ende hinten, Kabelaustritt nach hinten. Festes Ende: 2 × M4 × 16 (ISO 4762) von unten durch den Sockel, je eine M4-Scheibe (DIN 433) unter dem Kopf, Köpfe in den Senkungen Ø 8,6 × 4,5. Ein Loch und ein Langloch je Ende (deckt Lochabstand 10–17 mm ab). Das freie Ende liegt genau unter der Tellermitte. Unter dem freien Ende bleibt 1,0 mm Luft zum Anschlag. Die Schraubenlänge an der Zelle prüfen (offener Punkt 1). Das freie Ende wird erst in Schritt 10 mit dem Teller verschraubt.
3. **Zellenkabel kürzen und löten.** Zellenkabel auf unter 5 cm Weg kürzen (Weg im CAD ≈ 25 mm). Die vier Adern im Kamm zum HX711 führen und anlöten (Farben siehe 3.2).
4. **HX711 einschieben.** In die zwei Nutleisten rechts neben dem festen Zellenende schieben, bis der Schnapphaken einrastet. Optionale Schirmung, nur bei schwankendem Gewicht nötig: Kupferband innen auf die Trennwand kleben und mit einem Draht an GND des HX711 anschließen (Draht anlöten, oder leitfähiges Klebeband plus Draht).
5. **Leitungen in die Kanäle drücken.** Die langen Strecken laufen in Kanälen, die kurzen Strecken (PN532- und Summer-Leitung) über je einen Kabelbinder-Bügel im Boden (Kabelbinder 2,5 breit). Die Soll-Längen stehen in 3.3, im Boden ist nichts mehr eingeprägt. Keine Kreuzungen, nichts am PN532 vorbei. Längen siehe 3.3.
6. **PN532 aufsetzen.** Zuerst die gedruckten Hülsen (Scheibe 0,5, Hülsen 1 und 2: `pn_satz_*`) auf die vier Zapfen stecken. Welche Teile je nach `pn_gap` unter und über die Platine kommen, steht in `stueckliste_cad.md` (Abschnitt PN532-Hülsensatz). Die Bohrungen sind Stiftmaß + 0,4 mm (Parameter `pn_spiel`): obere Hülsen und Kappe Ø 3,2 (Stift Ø 2,8), untere Hülsen und Scheibe Ø 4,2 (Bund Ø 3,8). Lassen sie sich nicht aufstecken, `pn_spiel` auf 0,5–0,6 setzen. Dann die Platine durch die Ecklöcher aufsetzen. Zuletzt die gedruckten Kappen (`pn_satz_kappe_1p8`, 1,8 hoch) aufdrücken. Abstand Platinenoberseite zu Telleroberseite 20 mm (Parameter `pn_gap`; der Teller liegt seit dem 15.12.2026 5 mm höher, Platine und Hülsen sind unverändert, offener Punkt 5). DIP-Schalter vorher auf I2C stellen. Kein Metall näher als 10 mm.
7. **ESP32 einsetzen.** Vorn links, um −65° gedreht (nicht 45°). Das USB-Ende liegt an der linken Wand (etwa X −73). Die USB-Mulde ist eine rechteckige Aussparung im Gehäuseumriss, nach oben offen. Den passenden Klemmbügel (`esp_klemmbuegel` für den ESP32 mit 38 Pin, bei der 55-mm-Platine zusammen mit `esp_einleger55`; `esp_klemmbuegel63` für das ESP32-S3) einsetzen und mit 1 × M3 × 8 (ISO 7380) in den ESP-Dom schrauben; die 55-mm-Position ist nicht gesondert geprüft (offener Punkt 2). Antenne zeigt nach vorn zur Mitte, frei von Metall. Mindestens 10 mm Luft zum PN532. Das Kabel muss von außen an- und abzustecken gehen. Die Buchse liegt etwa 1,1 mm hinter der Mulde (aus Parametern, offener Punkt 3). Der Kabelclip (einer, außen links bei 125°, am Gehäuse angeformt) führt das Kabel bei Bedarf nach hinten.
8. **Display in die Walze.** OLED in die Tasche legen (0,5 mm Luft ringsum, Glas ohne Druck). Klemmschiene von hinten auflegen und mit 2 × M3 × 6 (ISO 7380) in die kurzen Einschmelzmuttern der Walzen-Dome schrauben. Die Dome sind seitlich neben der hohlen Achse versetzt, damit die Achse frei bleibt. Die Mini-Löcher des Displays bleiben unbenutzt. fünf Silikonadern (OLED + Tara) durch die hohle Achse führen. Rückdeckel aufrasten. **Reihenfolge:** Zuerst den Tara-Schieber mit TTP223 von hinten in die Konsole schieben (Schritt 9). Dann die Walze mit angelöteten Kabeln von oben einsetzen: Das Kabelbündel (bis ca. Ø 5,5 mm, ohne Stecker) sinkt durch den Schlitz im Dach der linken Wange, hinter die Platine und unten durch das Kabelfenster nach hinten. Die Achsstummel in die Konsolenwangen rasten. Zuletzt die `kabelkappe` vorn schräg einhaken und hinten herunterdrücken, bis sie einrastet; zum Lösen an der Seite zur Walze anheben (Kappe noch nicht gedruckt getestet). Neigung 15° bis 75°, Rastung alle 15° über die Federzunge (0,8 mm dick, ca. 10 mm lang), deren Rastnoppe in Kerben im Achsstummel greift (Überdeckung 0,76 mm; überarbeitet, noch nicht gedruckt getestet, offener Punkt 4). Die Lagerluft der Walze beträgt radial 0,125 mm (Lager Ø 9,25 statt 9,6). Klemmt die Walze nach dem Druck, im Modell den Parameter `lag_luft` auf 0,15–0,2 erhöhen. Die Zunge im Slicer mit ausreichend Wänden/Lückenfüllung drucken. Die Konsole (90 × 35 mm) mit 2 × M3 × 8 (ISO 7380) von innen durch die Gehäusewand (X ±30, Z 14, 3,0 mm Wand) in die waagerechten Einschmelzmuttern der Konsolenpfosten schrauben (5 mm im Einsatz). Kabel durch das Kabelfenster. Die Konsole hat einen festen Boden. Der Tara-Markierungsring ist eingraviert, nicht erhaben.
9. **Tara-Sensor und Summer.** TTP223 (Platine 11,1 × 14,5 mm, ca. 2,5 mm hoch mit Bauteilen, 3 Lötlöcher an einer kurzen Kante) von hinten in die seitlichen Führungsnuten am `Tara_Schieber` einschieben (Lötkante zuerst, Bauteilseite nach unten; Nut 1,25 mm für 1,0 mm Platine, 2 Quetschrippen (0,12 mm) halten ihn per Reibung, Einführtrichter am offenen Ende). Das Kabel geht am oberen Ende heraus und fällt hinter der Platine frei nach unten zum Kabelfenster (der Schieber ist dort offen). Der Sensor muss die Wand unter dem Ring nicht berühren: Zwischen Platine und Wand bleiben ca. 1,1 mm Luft, das ist gewollt. Schieber und Sensor zusammen von hinten durch das Schieberfenster der Konsole schieben, solange die Konsole noch nicht ans Gehäuse geschraubt ist. Es gibt keine Federzunge mehr (überarbeitet, noch nicht gedruckt getestet, offener Punkt 4). Summer einsetzen: Ø 12 × 9,5 kopfüber in den Halter am Boden (X −33 / Y 16) drücken, Schallseite nach unten auf dem Ringabsatz. Drei federnde Segmente mit Klemmrippen und eine Rastlippe halten ihn, die Beinchen zeigen nach oben, die zwei Adern gehen nach oben weg (Leitung über einen Kabelbinder-Bügel). Die Schallöffnung blickt durch die drei Bodenschlitze nach unten.
10. **Deckel, Teller, Füße.** Deckel mit 4 × M3 × 8 Senkschrauben (ISO 10642) verschrauben. Die Dome sitzen bei 35°/140°/270°/325° (am 270°-Dom A2, nicht magnetisch). Teller auf das freie Zellenende setzen und mit 2 × M4 × 20 (ISO 7380) von oben verschrauben, Köpfe (Ø 7,6 × 2,2) in den Senkungen. Gewinde der Zelle vorher prüfen (offener Punkt 1). Spalt Teller zu Deckel prüfen: 8 mm am Rand, unter der Tellermitte (Speichen) 4 mm. Die 4 TPU-Füße (Ø14 × 8) mit dem Zapfen in die Ø5-Löcher stecken.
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
- **Versorgung:** HX711 und PN532 an 5 V (beim ESP32 DevKit „VIN“, beim ESP32-S3 DevKitC-1 der „5V“-Pin), OLED und TTP223 an 3V3.
- **ESP32-S3-Nachbauten: 5V-Pin vor dem Anschließen messen.** Bei manchen Boards ist der Pin („5V“ oder „5Vin“) ab Werk nur ein Eingang und führt am USB-Kabel nur etwa 2 V statt rund 5 V. Dann bei abgezogenem USB-Kabel die Lötpads „IN-OUT“ auf dem Board mit Lötzinn verbinden und erneut messen. Danach nie USB und eine externe 5-V-Versorgung gleichzeitig anschließen.
- **TTP223 am 3V-Pin des ESP betreiben.**
- Summer (passiv): zwischen einen freien GPIO und GND. Der GPIO wird in der Weboberfläche unter Setup > Buzzer gewählt. Standardmäßig aus.

Wägezelle am HX711 (bei den meisten Modulen):

| Zellenader | HX711 |
|---|---|
| rot | E+ |
| schwarz | E- |
| weiß | A- |
| grün | A+ |

### 3.3 Kabellängen (aus dem CAD gerechnet, nicht am Druck geprüft; keine Prägung im Boden)

| Leitung | Weg | Länge |
|---|---|---|
| Zelle → HX711, 4 Adern | Kamm vom Kabelaustritt | < 5 cm (Weg ≈ 25 mm) |
| HX711 → ESP32, 4 Adern | Kanal rechts 76 mm, Querkanal 100 mm, in die Wanne ≈ 30 mm | 23 cm |
| PN532 → ESP32, 6 Adern | über einen Kabelbinder-Bügel, ≈ 55 mm | 8 cm |
| OLED + Tara → ESP32, 5 Adern | Wange → Kabelfenster → Kanal 30 mm → Wannenende; im Gehäuse ≈ 60 mm | 14 cm ab Display, 9 cm ab Tara-Feld |
| Summer → ESP32, 2 Adern | über einen Kabelbinder-Bügel ≈ 45 mm (nicht neu gemessen) | 6 cm |

### 3.4 Flashen, Kalibrieren, Test

1. ESP32 per USB verbinden und die FilaMan-Firmware flashen (siehe `README.de.md`, Abschnitt Installation).
2. Im Web-Interface WLAN einrichten. Dann unter „Waage“ auf „Waage kalibrieren“: Waage leer lassen, Nullpunkt abwarten, auf Aufforderung das 500-g-Gewicht auflegen, danach wieder abnehmen.
3. Prüfen, dass Display, Tara-Berührung und Summer (falls verbaut, unter Setup > Buzzer aktiviert) reagieren.
4. **Test „NFC nur bei stabilem Gewicht“:** Unter Setup (deutsche Oberfläche: „Einstellungen“) die Option „NFC nur lesen, wenn das Gewicht stabil ist“ aktivieren (standardmäßig aus, gilt ohne Neustart). Der Leser schaltet sein Funkfeld dann ab und sucht nur in kurzen Fenstern bei ruhigem Gewicht. Eine Spule mit Tag auflegen: Der Tag muss innerhalb von etwa 10 s erkannt werden, und das Gewicht darf danach nicht mehr um mehrere Gramm schwanken. Zum Vergleich die Option kurz ausschalten: Schwankt das Gewicht dann deutlich, stört das NFC-Feld die Messung.
5. Bei unruhigem Gewicht: Verkabelung des HX711 (kurze Zellenadern) prüfen. Hilft das nicht, die Kammer mit Kupferband an GND abschirmen (Schritt 4).
