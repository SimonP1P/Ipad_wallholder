# iPad-Wandhalter

Ein schwebender Wandhalter fürs iPad. Er hält das iPad magnetisch, lädt es über den Smart Connector und meldet Home Assistant, ob ein iPad eingehängt ist. Hängt man das iPad ein, öffnet sich von selbst das Home-Assistant-Dashboard. Abgenommen bleibt es ein ganz normales iPad.

**Stand:** Prototyp. Erstes Modell ist das iPad Pro 12,9" (5. Generation, M1).

Dieses Projekt ist nicht mit Apple verbunden. „iPad“ wird nur beschreibend verwendet.

## So funktioniert es

1. **Einhängen:** Die iPad-eigenen Magnete ziehen vier Stahlplättchen in der Platte an. Die Pins des Lade-Pucks liegen auf dem Smart Connector, das iPad lädt.
2. **Erkennen:** Ein Hall-Sensor hinter der Platte spürt einen iPad-Magneten. Ein ESP32-C3 meldet per ESPHome an Home Assistant: „Dock belegt“.
3. **Öffnen:** Der iPad-Kurzbefehl „Ladegerät verbunden“ fragt Home Assistant, ob das Dock belegt ist, und öffnet dann die Home-Assistant-App.

## Welche Variante passt zu meinem iPad?

Der Halter funktioniert nur mit iPads, deren Smart Connector auf der **Rückseite** sitzt. Die gibt es in vier Bauformen. Jede Bauform braucht eine eigene Platte und einen eigenen Lade-Puck, weil Magnete und Smart Connector anders liegen. Benannt sind die Varianten nach Displaygröße und dem Jahr, in dem die Bauform erschien.

| Variante | Passende Modelle | Maßzeichnung von Apple | Stand |
|---|---|---|---|
| **11-2018** | iPad Pro 11" (1.–4. Generation), iPad Air 10,9" (4. und 5. Generation), iPad Air 11" (M2, M3, M4) | [iPad Air 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-11-inch-m4.pdf) (gilt laut Apple auch für M2 und M3); für das iPad Pro 11" die Zeichnung der jeweiligen Generation | offen |
| **12.9-2018** | iPad Pro 12,9" (3.–6. Generation), iPad Air 13" (M2, M3) | iPad Pro 12.9-inch (5th generation), [iPad Air 13-inch (M3)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-13-inch-m3.pdf) | **Prototyp** |
| **11-2024** | iPad Pro 11" (M4, M5) | [iPad Pro 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-11-inch-m4.pdf) | offen |
| **13-2024** | iPad Pro 13" (M4, M5) | [iPad Pro 13-inch (M5)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-13-inch-m5.pdf) (gilt laut Apple auch für M4) | offen |

Alle Zeichnungen stehen unter [developer.apple.com/accessories](https://developer.apple.com/accessories/) bei den „Dimensional Drawings“. Sie sind vertraulich: nur verlinken, nie ins Repo legen.

**Nicht unterstützt:** das normale iPad (ohne Pro, Air oder mini) und ältere Modelle wie das iPad Pro 9,7" oder 10,5". Dort sitzt der Smart Connector an der Gehäusekante statt auf der Rückseite.

**Lade-Puck kaufen:** Beim Puck immer die Variante zur Bauform wählen, zum Beispiel „iPad Pro 12.9 (3rd–6th Gen) & iPad Air 13 (M2/M3)“ für 12.9-2018. Angebote, die angeblich zu allen Größen passen, ohne dass man eine Variante auswählt, passen meist nicht.

**Dateinamen:** Jede Variante bekommt einen eigenen Ordner und denselben Namen in den Dateien, zum Beispiel `cad/12.9-2018/wandhalter-12.9-2018.SLDPRT`, `.STEP` und `.STL`. Die jetzige `cad/Wandhalterung.SLDPRT` ist die Variante 12.9-2018.

## Inhalt

```
cad/
  wandhalter-12.9-2018.SLDPRT     Platte für iPad Pro 12,9" (SolidWorks 2025)
  wandhalter-12.9-2018.STL        dieselbe Platte für den 3D-Druck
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

**Taschen und Aussparungen (iPad Pro 12,9", 5. Gen.):**

| Feature | Lage | Tiefe |
|---|---|---|
| Stahltaschen BV1–BV4 für Flachstahl 20 × 1,5 mm | an den vier Magnetgruppen des iPads | von hinten, 0,8 mm Restwand vorne |
| Hall-Sensor-Tasche, 5 × 4 mm | Mitte X −77,98, Y 11,64 | von hinten, 0,8 mm Restwand vorne |
| Puck-Platzhalter 40 × 18 mm | Mitte (0 \| 0) | durch die ganze Platte; an den echten Puck anpassen |
| Kamera-Aussparung | rechts oben, 1 mm Luft um den Kamerabuckel | 3 mm von vorne |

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

Jedes iPad-Modell bekommt eine eigene Datei nach dem Muster `wandhalter-<Zoll>-<Jahr>`, z. B. `wandhalter-12.9-2018.SLDPRT`. In SolidWorks die Datei in `cad/` direkt öffnen und speichern, dann:

```
git add -A
git commit -m "Was sich geändert hat"
git push
```

## Offen

- Puck-Maße: Der Durchbruch ist ein Platzhalter.
- Die Tasche BV1 ist zum Puck-Durchbruch hin offen.
- Den Sensor-Typ festlegen und `esphome/ipad-dock.yaml` darauf anpassen (linear braucht einen ADC-Pin).
- Lizenz: Vorschlag CERN-OHL-S für die Hardware, MIT für den Code.
- ESP32-C3-Modell in `cad/third-party/`: Quelle und Lizenz nachtragen.
