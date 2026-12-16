# iPad-Wandhalter

Ein schwebender Wandhalter fürs iPad. Er hält das iPad magnetisch, lädt es über den Smart Connector und meldet Home Assistant, ob ein iPad eingehängt ist. Hängt man das iPad ein, öffnet sich von selbst das Home-Assistant-Dashboard. Abgenommen bleibt es ein ganz normales iPad.

**Stand:** Prototyp der Variante 12.9-2018, gebaut nach dem iPad Pro 12,9" (5. Generation, M1).

Dieses Projekt ist nicht mit Apple verbunden. „iPad“ wird nur beschreibend verwendet.

## So funktioniert es

1. **Einhängen:** Die iPad-eigenen Magnete ziehen vier Stahlplättchen in der Platte an. Die Pins des Lade-Pucks liegen auf dem Smart Connector, das iPad lädt.
2. **Erkennen:** Ein Hall-Sensor hinter der Platte spürt einen iPad-Magneten. Ein ESP32-C3 meldet per ESPHome an Home Assistant: „Dock belegt“.
3. **Öffnen:** Der iPad-Kurzbefehl „Ladegerät verbunden“ fragt Home Assistant, ob das Dock belegt ist, und öffnet dann die Home-Assistant-App.

## Welche Variante passt zu meinem iPad?

Der Halter funktioniert nur mit iPads, deren Smart Connector auf der **Rückseite** sitzt. Die gibt es in vier Bauformen. Jede Bauform braucht eine eigene Platte und einen eigenen Lade-Puck, weil Magnete und Smart Connector anders liegen. Benannt sind die Varianten nach Displaygröße und dem Jahr, in dem die Bauform erschien.

| Variante | Passende Modelle | Maßzeichnung von Apple | Stand |
|---|---|---|---|
| **11-2018** | iPad Pro 11" (1.–4. Generation), iPad Air 10,9" (4. und 5. Generation), iPad Air 11" (M2, M3, M4) | [iPad Air 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-11-inch-m4.pdf) (gilt laut Apple auch für M2 und M3); für das iPad Pro 11" die Zeichnung der jeweiligen Generation | **Entwurf**, gebaut nach dem iPad Pro 11" (4. Gen.), noch nicht gedruckt |
| **12.9-2018** | iPad Pro 12,9" (3.–6. Generation), iPad Air 13" (M2, M3) | iPad Pro 12.9-inch (5th generation), [iPad Air 13-inch (M3)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-13-inch-m3.pdf) | **Prototyp** |
| **11-2024** | iPad Pro 11" (M4, M5) | [iPad Pro 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-11-inch-m4.pdf) | offen |
| **13-2024** | iPad Pro 13" (M4, M5) | [iPad Pro 13-inch (M5)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-13-inch-m5.pdf) (gilt laut Apple auch für M4) | offen |

Alle Zeichnungen stehen unter [developer.apple.com/accessories](https://developer.apple.com/accessories/) bei den „Dimensional Drawings“. Sie sind vertraulich: nur verlinken, nie ins Repo legen.

**Nicht unterstützt:** das normale iPad (ohne Pro, Air oder mini) und ältere Modelle wie das iPad Pro 9,7" oder 10,5". Dort sitzt der Smart Connector an der Gehäusekante statt auf der Rückseite.

**Lade-Puck kaufen:** Beim Puck immer die Variante zur Bauform wählen, zum Beispiel „iPad Pro 12.9 (3rd–6th Gen) & iPad Air 13 (M2/M3)“ für 12.9-2018. Angebote, die angeblich zu allen Größen passen, ohne dass man eine Variante auswählt, passen meist nicht.

**Dateinamen:** Alle Dateien einer Variante liegen in `cad/` und tragen ihren Namen, zum Beispiel `cad/wandhalter-12.9-2018.SLDPRT`, `.STEP` und `.STL`.

## Inhalt

```
cad/
  wandhalter-12.9-2018.SLDPRT     Platte für iPad Pro 12,9" (SolidWorks 2025)
  wandhalter-12.9-2018.STL        dieselbe Platte für den 3D-Druck
  wandhalter-11-2018.SLDPRT       Platte für iPad Pro 11" / iPad Air 11" (Entwurf)
  wandhalter-11-2018.STL          dieselbe Platte für den 3D-Druck
  third-party/esp32-c3-supermini/ 3D-Modell des ESP32-C3 SuperMini (fremdes Modell, siehe unten)
esphome/
  ipad-dock.yaml                  ESPHome-Grundgerüst für den Hall-Sensor
homeassistant/
  ipad-zurueckholen.yaml          Automation: Home Assistant wieder nach vorn holen (iPadOS 27)
```

## CAD

**Koordinaten der Platte:**

- Nullpunkt ist die Mitte des mittleren Smart-Connector-Pins.
- X und Y gelten mit Blick von vorne, also vom Raum auf die Kontaktseite: X nach rechts, Y nach oben.
- Z = 0 ist die Rückseite zur Wand mit der 8-mm-Fase, Z = 10 ist die Kontaktseite fürs iPad.

**Maße aus Apples Zeichnung:** Apple veröffentlicht für jedes iPad eine Maßzeichnung mit Magnetstellen, Smart Connector und Kamera, die [Accessory Design Guidelines](https://developer.apple.com/accessories/). Diese Zeichnungen sind vertraulich und liegen deshalb nicht im Repo. Wer ein anderes iPad-Modell beitragen will, lädt sie selbst herunter.

**So entstehen die Maße einer Variante** (aus Apples „Magnet Detail“, Koordinaten wie oben):

- **Grundplatte:** Gehäuseumriss minus 5 mm rundum, unten eine Lasche bis zur Gehäusekante.
- **Stahltaschen BV1–BV4** für Flachstahl 20 × 1,5 mm:
  - Jede Tasche ist auf die Magnetmitten ihrer Gruppe zentriert.
  - Quer ist sie 20,5 mm breit, längs reicht sie 2,75 mm über die äußeren Magnetmitten hinaus.
  - Tiefe: 9,5 mm von hinten, 0,5 mm Restwand.
  - Wo die Fase oder die Kamera-Aussparung im Weg ist, wird die Tasche gekürzt oder verschoben.
  - BV1 liegt im Puck-Ausschnitt und ist nur als Hilfsgeometrie gezeichnet.
- **Hall-Sensor-Tasche:** 5 × 4 mm, mittig zwischen den Einzelmagneten BV1-11 und BV1-12. Tiefe 9,2 mm von hinten, 0,8 mm Restwand.
- **Kamera-Aussparung:** Kamerabuckel (3,95 bis 34,31 mm von Seiten- und Oberkante) plus 1 mm Luft. 3 mm tief von vorne, zur Ecke offen.
- **Dosenöffnung, ESP-Tasche, Schlitze:** hängen an der Plattenmitte und wandern mit.

| Maß (mm) | 12.9-2018 | 11-2018 |
|---|---|---|
| Gehäuse B × H | 214,9 × 280,66 | 178,5 × 247,6 |
| Pin-Mitte über Gehäuseunterkante | 12 | 10,02 |
| BV2 | X 38 … 91, Y 3,4 … 23,9 | X 38 … 64,77, Y 4 … 24,5 |
| BV3 | X 25,25 … 70,75, Y 234 … 254,5 | X 25,17 … 52,5, Y 203,24 … 223,74 |
| BV4 | X −33,8 … −14,6, Y 232,6 … 253,1 | X −32,88 … −13,53, Y 202,61 … 223,11 |
| Hall-Sensor (Mitte) | X −77,98, Y 11,64 | X −61,48, Y 11,18 |
| Kamera-Aussparung ab | X 72,19, Y 233,35 | X 53,94, Y 202,27 |
| Dosenmitte | Y 128,33 | Y 113,78 |

## Teile pro Halter

| Teil | Zweck |
|---|---|
| Lade-Puck für den Smart Connector (z. B. HWX 28 W oder Kuxiu M30) | lädt das iPad |
| 4 × Flachstahl 20 × 1,5 mm | werden von den iPad-Magneten angezogen |
| ESP32-C3 SuperMini | meldet per WLAN an Home Assistant |
| Hall-Sensor (DRV5055 linear oder DRV5032FB omnipolar) | erkennt das iPad |
| USB-Unterputzeinsatz mit USB-C PD (ab 30 W) und USB-A | Strom für Puck und ESP32 |
| Elektronikdose 60 mm, tief | nimmt Netzteil und Elektronik auf |
| Filament PETG oder ASA, kein PLA | PLA wird durch die Ladewärme weich |

## Arbeiten mit dem Repo

In SolidWorks die Datei der Variante in `cad/` direkt öffnen und speichern, dann:

```
git add -A
git commit -m "Was sich geändert hat"
git push
```

## Offen

- Puck-Maße: Der Durchbruch ist ein Platzhalter.
- 11-2018:
  - Puck-Platzhalter und Laschenbreite sind vom 12,9" übernommen und müssen an den 11"-Puck angepasst werden.
  - BV2 deckt die drei Magnete A1–A3 (X 70,5 … 78,9) nicht ab.
  - Die Unterkante von BV2 sitzt wegen der Fase bei Y 4 und nicht mittig auf den Magneten.
- Den Sensor-Typ festlegen und `esphome/ipad-dock.yaml` darauf anpassen (linear braucht einen ADC-Pin).
- Lizenz: Vorschlag CERN-OHL-S für die Hardware, MIT für den Code.
- ESP32-C3-Modell in `cad/third-party/`: Quelle und Lizenz nachtragen.
