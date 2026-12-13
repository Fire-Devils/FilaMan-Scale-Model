# Stückliste CAD – FilaMan-Waage v2

Stand: 13.12.2026, Runde 7 (Summer Ø 12 statt Piezo Ø 27, Körper im Browser gruppiert). Davor Runde 6: echte Bauteilmaße.

**Achtung STLs:** Der Ordner `stl/` enthält noch den Stand Runde 2/3. Er passt nicht mehr zum Modell und darf nicht gedruckt werden. Neue STLs gibt es erst nach Manuels Freigabe.

## Schrauben, Einsätze, Scheiben

| Pos | Teil | Norm | Größe | Anzahl | Ort |
|---|---|---|---|---|---|
| 1 | Zylinderschraube | ISO 4762 | M4 × 16 | 2 | Festes Zellenende (hinten), von unten durch den Sockel. Senkung Ø 8,6 × 4,5; 8,5 mm Sockel über dem Kopf, ≈ 7 mm in der Zelle |
| 2 | Scheibe | DIN 433 | M4 (Ø 8) | 2 | unter den Köpfen von Pos 1 (PETG kriecht sonst unter dem Kopf) |
| 3 | Linsenkopfschraube | ISO 7380 | **M4 × 16** (Runde 5, vorher M5) | 2 | Teller → freies Zellenende, von oben, Kopf Ø 7,6 × 2,2 in der Senkung. Revamped nutzt an allen vier Zellenlöchern M4. **Vor dem Kauf am Gewinde der eigenen Zelle prüfen** (viele 5-kg-Zellen haben an einem Ende M5; dann `d_free` 5, `head_free` 9,5, `headh_free` 2,75 zurückstellen) |
| 4 | Senkschraube | ISO 10642 | M3 × 8 | 4 | Deckel → Dome (35°/140°/270°/325°). Am 270°-Dom A2 (nicht magnetisch), er liegt 11 mm vor der PN532-Platine |
| 5 | Linsenkopfschraube | ISO 7380 | M3 × 8 | 2 | Konsole: von **innen** durch die Gehäusewand (X ±30, Z 14), 3,0 mm Wand, 5 mm im Einsatz der Konsole |
| 6 | Linsenkopfschraube | ISO 7380 | M3 × 8 | 1 | ESP32-Klemmbügel → Dom neben der Wanne (3 mm Bügel, 5 mm im Einsatz) |
| 7 | Linsenkopfschraube | ISO 7380 | M3 × 6 | 2 | Klemmschiene → Dome im Walzenkörper (unverändert) |
| 8 | Einschmelzmutter | – | M3 × 4, Loch Ø 4,0, Tiefe 7 | 7 | 4 × Deckel-Dome, 2 × Konsole (waagerecht in den Pfosten der Wangen), 1 × ESP-Dom |
| 9 | Einschmelzmutter kurz | – | M3 × 3, Loch Ø 4,0, Tiefe 4 | 2 | Dome im Walzenkörper (unverändert) |
| 10 | Kabelbinder | – | 2,5 breit | 2 | Bügel im Boden für PN532- und Piezo-Leitung (Öffnung 4 × 2) |

Entfallen gegenüber Runde 3: Steckklötze, Konsolenboden, M3 × 6 am Konsolenflansch. Am PN532 gibt es weiter kein Metall: die Platine wird nur von gedruckten Zapfen, Hülsen und Kappen gehalten.

Schraubenlängen M4/M5 hängen von der Gewindetiefe der Wägezelle ab: vor dem Kauf an der Zelle prüfen (Zellenhöhe 12,7).

## Gedruckte Teile

| Körper im Modell | Teil | Material | Anzahl | Druckorientierung | Größe in Druckorientierung (B × T × H) |
|---|---|---|---|---|---|
| `Gehaeuse` | Gehäuse-Unterteil (neu) | PETG | 1 | Boden unten | 180 × 180 × 28 |
| `Deckel` | Deckel (ohne PN532-Niederhalter, liegt 0,2 über den vier Kappen; Runde 6: Tasche 1,0 tief über der PN532-Stiftleiste) | PETG | 1 | Oberseite unten | 180 × 180 × 6,8 |
| `Teller` (+ `Teller_NFC`, `Teller_Schrift`) | Teller mit 16 Speichen und Durchbrüchen (neu in Runde 4), optional zweifarbig | PETG | 1 | Oberseite unten | 200 × 200 × 12,3 |
| `Konsole` | Konsole (neu, Boden fest) | PETG | 1 | Boden unten | 90 × 35 × 28 |
| `Tara_Schieber` | Schieber mit Federzunge, hält den TTP223 | PETG | 1 | auf der Seite (Profil liegt auf dem Bett) | 31,6 × 10,4 × 8,4 |
| `ESP_Klemmbuegel63` | Klemmbügel für das ESP32-S3 (25,4 breit): Füße mit Wangen neben den Platinenkanten, zentriert die Platine. **Statt** `ESP_Klemmbuegel` | PETG | 0 oder 1 | auf der Seite (Profil liegt auf dem Bett, Balkenseite unten) | ≈ 41,6 × 16 × 7 |
| `ESP_Klemmbuegel` | Klemmbügel ESP32 38 Pin (28 breit), Runde 6: Balken 2,4 dick | PETG | 1 | auf der Seite (Profil liegt auf dem Bett) | 41,6 × 5 × 8 |
| `ESP_Einleger55` | Einlegestück, nur für die 55-mm-Platine | PETG | 0 oder 1 | auf der Seite (Profil liegt auf dem Bett) | 19,6 × 15,5 × 7,8 |
| `Walze_Koerper` | Walzenkörper (unverändert) | PETG | 1 | Anzeigefläche unten | ≈ 52 × 31 × 13 |
| `Walze_Rueckdeckel` | Walzen-Rückdeckel (unverändert) | PETG | 1 | flache Unterseite unten | 46 × 30 × 6,3 |
| `Walze_Klemmschiene` | Klemmschiene OLED (unverändert) | PETG | 1 | Rückseite unten | 42 × 16,5 × 3,7 |
| `PN_Satz_Scheibe_0p5` | PN532-Scheibe 0,5 hoch, Ø 7, Bohrung 3,9 (sitzt immer unten, über dem Bund des Zapfens) | PETG | 4 | flach | Ø 7 × 0,5 |
| `PN_Satz_Huelse_1` | PN532-Hülse 1 hoch, Ø 7, Bohrung 3,2 | PETG | 4 | flach | Ø 7 × 1 |
| `PN_Satz_Huelse_2` | PN532-Hülse 2 hoch, Ø 7, Bohrung 3,2 | PETG | 8 | flach | Ø 7 × 2 |
| `PN_Satz_Kappe_1p8` | PN532-Kappe 1,8 hoch, Ø 7, Bohrung 2,7 (Presssitz auf Zapfen Ø 2,8, sitzt immer oben) | PETG | 4 | flach | Ø 7 × 1,8 |
| `Fuss1` … `Fuss4` | Fuß | TPU | 4 | flach, Zapfen oben | Ø 14 × 8 |

Alle Teile passen in 220 × 220 × 250. Gehäuse und Konsole sind zwei getrennte Druckteile (zusammen wären es 180 × 215). Reserve zum Bettrand: Teller 10 mm je Seite, Gehäuse 20 mm.

Teller: Volumen 74,5 cm³ statt 84,7 cm³ (−12,1 %; das geschlossene NFC-Feld ist für das Revamped-Logo größer geworden), bei 1,27 g/cm³ rund 95 g statt 108 g. Gehäuse und Konsole haben unten eine Fase 2 × 45°, der Deckel oben (Bettseite) 0,8. Die drei Kleinteile haben keine Elefantenfuß-Fase.

Gedruckter Kabelclip: einer, außen links bei 125°, angeformt am Gehäuse.

## Kabellängen (aus dem CAD, keine Prägung mehr im Boden)

| Leitung | Weg im Modell | Länge zum Ablängen |
|---|---|---|
| Zelle → HX711 (4 Adern, Kamm) | ≈ 25 mm | < 5 cm |
| HX711 → ESP32 (4 Adern) | Kanal rechts 76 mm, Querkanal 100 mm, in die Wanne ≈ 30 mm | 23 cm |
| PN532 → ESP32 (6 Adern) | über einen Kabelbinder-Bügel, ≈ 55 mm | 8 cm |
| OLED + Tara → ESP32 (7 Adern) | Wange → Kabelfenster → Kanal 30 mm → Wannenende; im Gehäuse ≈ 60 mm | 14 cm ab Display, 9 cm ab Tara-Feld |
| Piezo → ESP32 (2 Adern) | Ø 20: über den Schlitz der Wannenwand ≈ 30 mm; Summer Ø 12 (Runde 7, am Ort des alten Ø 27): über einen Bügel ≈ 45 mm, nicht neu gemessen | 6 cm |

Die Längen sind aus den Kanalmaßen gerechnet, nicht am Druck geprüft.

## PN532-Hülsensatz: welche Teile wohin (je Zapfen, alle vier gleich)

Runde 6 (PN532 v5): zwei Zapfen stecken in den zwei Platinenlöchern, zwei stehen außen an den freien Ecken. An den Eckzapfen greifen die Hülsen 1,8 über die Platinenecke. Es bleiben vier Sätze, die Stückzahlen oben ändern sich nicht.

Abstand = Platinenoberseite ↔ Telleroberseite (`pn_gap`). Es werden immer alle fünf Teile je Zapfen verbaut, nur die Reihenfolge ändert sich. Summe unter + über der Platine ist immer 7,3 mm.

| Abstand | unter der Platine | über der Platine |
|---|---|---|
| 17 | Scheibe 0,5 | 1 + 2 + 2 + Kappe |
| 16 | Scheibe 0,5 + 1 | 2 + 2 + Kappe |
| **15 (Standard)** | Scheibe 0,5 + 2 | 1 + 2 + Kappe |
| 14 | Scheibe 0,5 + 1 + 2 | 2 + Kappe |
| 13 | Scheibe 0,5 + 2 + 2 | 1 + Kappe |
| 12 | Scheibe 0,5 + 1 + 2 + 2 | Kappe |

Die Körper `PN_Huelsen_unten1…4` und `PN_Huelsen_oben1…4` im Modell zeigen nur den Stapel in der eingestellten Höhe (folgen `pn_gap`); gedruckt werden die vier `PN_Satz_*`-Teile, die neben dem Gehäuse bei X 110 liegen.

## Summer (Runde 7)

| Teil | Größe | Anzahl | Ort |
|---|---|---|---|
| Aktiver Summer, zylindrisch | Ø 12,0 × 9,5, zwei Beinchen im Abstand 7,6 | 1 | stehend im Halter am Boden bei X −33 / Y 16, Beinchen nach unten, zwei Adern angelötet und durch den Schlitz nach vorn geführt |

Der flache Piezo Ø 27 entfällt, sein Halter und die Bodenschlitze sind weg. Der Wandhalter für einen Piezo Ø 20 ist noch im Gehäuse; ob er bleibt, ist offen.
