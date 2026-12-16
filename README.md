# iPad-Wandhalter

Ein schwebender Wandhalter fürs iPad. Er hält das iPad magnetisch, lädt es über den Smart Connector und meldet Home Assistant, ob ein iPad eingehängt ist. Hängt man das iPad ein, öffnet sich von selbst das Home-Assistant-Dashboard. Abgenommen bleibt es ein ganz normales iPad.

**Stand:** Prototyp der Variante 12.9-2018, gebaut nach dem iPad Pro 12,9" (5. Generation, M1).

Dieses Projekt ist nicht mit Apple verbunden. „iPad“ wird nur beschreibend verwendet.

**Inhalt**

- [So funktioniert es](#so-funktioniert-es)
- [Welche Variante passt zu meinem iPad?](#welche-variante-passt-zu-meinem-ipad)
- Bauanleitung
  1. [Teile kaufen](#1-teile-kaufen)
  2. [Platte drucken und bestücken](#2-platte-drucken-und-bestücken)
  3. [Verkabeln](#3-verkabeln)
  4. [ESP einrichten](#4-esp-einrichten)
  5. [Home Assistant einrichten](#5-home-assistant-einrichten)
  6. [Kurzbefehl auf dem iPad](#6-kurzbefehl-auf-dem-ipad)
  7. [Montieren und testen](#7-montieren-und-testen)
- [Fehlersuche](#fehlersuche)
- [Dateien im Repo](#dateien-im-repo)
- [CAD](#cad)
- [Offen](#offen)

## So funktioniert es

1. **Einhängen:** Die iPad-eigenen Magnete ziehen Stahlplättchen in der Platte an. Die Pins des Lade-Pucks liegen auf dem Smart Connector, das iPad lädt.
2. **Erkennen:** Ein Hall-Sensor hinter der Platte spürt einen iPad-Magneten. Ein ESP32-C3 meldet per ESPHome an Home Assistant: „iPad im Dock“.
3. **Öffnen:** Sobald das iPad Strom bekommt, startet ein Kurzbefehl. Er fragt Home Assistant, ob das iPad im Dock hängt, und öffnet dann das Dashboard. Am normalen Ladekabel passiert nichts.
4. **Zurückholen (ab iPadOS 27):** Ist die Home-Assistant-App 5 Minuten im Hintergrund, während das iPad im Dock hängt, schickt Home Assistant eine Mitteilung. Der Kurzbefehl holt das Dashboard damit wieder nach vorn.

## Welche Variante passt zu meinem iPad?

Der Halter funktioniert nur mit iPads, deren Smart Connector auf der **Rückseite** sitzt. Die gibt es in vier Bauformen. Jede Bauform braucht eine eigene Platte und einen eigenen Lade-Puck, weil Magnete und Smart Connector anders liegen. Benannt sind die Varianten nach Displaygröße und dem Jahr, in dem die Bauform erschien.

| Variante | Passende Modelle | Maßzeichnung von Apple | Stand |
|---|---|---|---|
| **11-2018** | iPad Pro 11" (1.–4. Generation), iPad Air 10,9" (4. und 5. Generation), iPad Air 11" (M2, M3, M4) | [iPad Air 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-11-inch-m4.pdf) (gilt laut Apple auch für M2 und M3), [iPad Pro 11-inch (4th generation)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-11-inch-4th-generation.pdf) | **Entwurf**, gebaut nach dem iPad Pro 11" (4. Gen.), noch nicht gedruckt |
| **12.9-2018** | iPad Pro 12,9" (3.–6. Generation), iPad Air 13" (M2, M3) | iPad Pro 12.9-inch (5th generation), [iPad Air 13-inch (M3)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-air-13-inch-m3.pdf) | **Prototyp** |
| **11-2024** | iPad Pro 11" (M4, M5) | [iPad Pro 11-inch (M4)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-11-inch-m4.pdf) | offen |
| **13-2024** | iPad Pro 13" (M4, M5) | [iPad Pro 13-inch (M5)](https://developer.apple.com/download/files/accessories/dimensional-drawings/ipad-pro-13-inch-m5.pdf) (gilt laut Apple auch für M4) | offen |

Alle Zeichnungen stehen unter [developer.apple.com/accessories](https://developer.apple.com/accessories/) bei den „Dimensional Drawings“. Sie sind vertraulich: nur verlinken, nie ins Repo legen.

**Nicht unterstützt:** das normale iPad (ohne Pro, Air oder mini) und ältere Modelle wie das iPad Pro 9,7" oder 10,5". Dort sitzt der Smart Connector an der Gehäusekante statt auf der Rückseite.

---

# Bauanleitung

Die Anleitung beschreibt die Variante 12.9-2018. Für die anderen Varianten gilt dasselbe, nur Platte und Puck sind andere.

## 1. Teile kaufen

### Gekauft für den Prototyp

Bestellt im Dezember 2026 bei AliExpress. Angebote verschwinden dort oft, deshalb stehen Titel, Variante und Shop dabei. Damit findet man notfalls ein gleichwertiges Teil.

| Teil | Wofür | Shop | Preis | Link |
|---|---|---|---|---|
| Lade-Puck „18W Fast Charging Smart Connector Charger Aluminum Alloy Magnetic Wireless Charger Module With Protect Case“, Variante **12.9 inch Module** | lädt das iPad über den Smart Connector (max. 18 W); Maße 71 × 38,3 × 9 mm | TEC Electronic Store | 19,36 $ | [AliExpress](https://de.aliexpress.com/item/1005010339093779.html) |
| ESP32-C3 SuperMini, Variante „ESP32 C3 Supermini“ | meldet per WLAN an Home Assistant | HZWDONE Store | 3,01 $ | [AliExpress](https://de.aliexpress.com/item/1005007479144456.html) |
| USB-C-Wandnetzteil für die Unterputzdose „AC-zu-USBC-Adapter, bündiges Wandnetzteil für USB-C-Tablets“ (Modell ZQ-P3020C, USB-C PD 5–20 V, max. 30 W), Variante **EU Type** | Strom für den Lade-Puck | zhangqing Official Store | 19,19 $ | [AliExpress](https://de.aliexpress.com/item/1005006781123774.html) |
| Hall-Sensor SS49E / 49E, linear, TO-92, 10 Stück | erkennt das iPad an dessen Magneten | Global IC Distributor Store | 1,93 $ | [AliExpress](https://de.aliexpress.com/item/1005006061649001.html) |
| AC-DC-Netzteilmodul 230 V auf 3,3 V, Variante **3.3V** | Strom für den ESP32-C3 | SeeSensor Store | 2,32 $ | [AliExpress](https://de.aliexpress.com/item/1005006641268978.html) |

**Puck für andere Varianten:** Immer die Variante zur Bauform wählen, zum Beispiel „iPad Pro 12.9 (3rd–6th Gen) & iPad Air 13 (M2/M3)“ für 12.9-2018. Angebote, die angeblich zu allen Größen passen, ohne dass man eine Variante auswählt, passen meist nicht.

### Außerdem pro Halter

| Teil | Wofür |
|---|---|
| Flachstahl 20 × 1,5 mm, kein Edelstahl, ca. 12 cm | 3 Stücke für die Stahltaschen (Längen siehe Schritt 2) |
| 2-K-Epoxidkleber | Stahl einkleben |
| 3 Dupont-Kabel Buchse/Buchse, ca. 20 cm | Hall-Sensor an den ESP32 stecken |
| 2 Verbindungsklemmen Wago 221-413 (oder 2 Dupont-Y-Kabel) | 3,3 V und GND vom Modul, vom ESP und vom Sensor zusammenführen, ohne Löten |
| 2-adriges Kabel, ca. 0,25 mm² | 3,3 V vom Modul in der Dose zum ESP in der Platte |
| Tiefe Elektronikdose 60 mm | nimmt beide Netzteile auf |
| Filament PETG oder ASA, kein PLA | PLA wird durch die Ladewärme weich |
| 4 Dübel und Schrauben | Halter an der Wand |

## 2. Platte drucken und bestücken

1. **Drucken:** `cad/wandhalter-12.9-2018.STL` in PETG oder ASA. Ausrichtung und Einstellungen trägt der erste Testdruck nach.
2. **Stahl zuschneiden:** Jedes Stück etwa 0,5 mm kürzer als seine Tasche. Ränder entgraten.

   | Tasche | Länge Stahl (12.9-2018) |
   |---|---|
   | BV2 (unten rechts) | ca. 52 mm |
   | BV3 (oben rechts) | ca. 45 mm |
   | BV4 (oben links) | ca. 19 mm |

   BV1 unten links liegt im Ausschnitt für den Puck. Dort hält der magnetische Puck selbst.
3. **Erst testen:** Ein Stück lose in seine Tasche legen und das iPad anhalten. Hält es gut, alle drei mit Epoxid einkleben. Der Stahl liegt ganz vorn in der Tasche, an der 0,5-mm-Restwand.
4. **Hall-Sensor einsetzen:** Von hinten in die kleine Tasche (5 × 4 mm), **beschriftete Seite nach vorn zum iPad**. Die Beinchen zeigen nach hinten.
5. **Puck einsetzen:** In den Ausschnitt unten in der Mitte, Pins nach vorn.

## 3. Verkabeln

![Schaltplan: Netzteile in der Unterputzdose, ESP32-C3 und Hall-Sensor](docs/schaltplan.png)

| Von | Nach | Kabel |
|---|---|---|
| Hall-Sensor Pin 1 (VCC) | ESP **3V3** | Dupont, rot |
| Hall-Sensor Pin 2 (GND) | ESP **GND** | Dupont, schwarz |
| Hall-Sensor Pin 3 (OUT) | ESP **GPIO4** | Dupont, gelb |
| AC-DC-Modul **+3,3 V** | ESP **3V3** | 2-adriges Kabel |
| AC-DC-Modul **−** | ESP **GND** | 2-adriges Kabel |
| USB-C-Wandnetzteil | Lade-Puck | USB-C-Kabel |

- **Pins am Sensor zählen:** von links, mit Blick auf die beschriftete Seite.
- **Doppelt belegte Pins:** Der ESP hat nur einen 3V3- und einen GND-Pin. An beide müssen Modul und Sensor. Dafür je eine Wago-Klemme: ein Kabel vom ESP, eins vom Modul, eins vom Sensor.
- **Nie gleichzeitig USB und Modul:** Zum Aufspielen per USB-C das 3,3-V-Kabel vom ESP abziehen.
- **230 V:** Beide Netzteile sitzen in der Unterputzdose, nicht in der Platte. Den Netzanschluss macht eine Elektrofachkraft. Aus der Dose kommen nur das USB-C-Kabel und das 3,3-V-Kabel.

## 4. ESP einrichten

Auf den ESP kommt [ESPHome](https://esphome.io) mit der Konfiguration aus [`esphome/ipad-dock.yaml`](esphome/ipad-dock.yaml). Sie liest den Sensor, merkt sich den Messwert ohne iPad und meldet „iPad im Dock“, sobald der Wert genug abweicht.

1. **ESPHome installieren:** In Home Assistant unter *Einstellungen → Apps → App installieren* die App „ESPHome Device Builder“ installieren, starten und „In Seitenleiste anzeigen“ einschalten.
2. **Secrets eintragen:** Im Device Builder oben rechts *Secrets* öffnen und die Einträge aus [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) mit eigenen Werten ergänzen. Den `api_key` erzeugt zum Beispiel `openssl rand -base64 32`.
3. **Gerät anlegen:** Neues Gerät mit dem Namen `ipad-dock-kueche` anlegen, Board ESP32-C3. Dann *Bearbeiten*, den ganzen Inhalt durch `esphome/ipad-dock.yaml` ersetzen und speichern.
4. **Erstes Aufspielen per USB:**
   - ESP per USB-C an den Rechner stecken. Das 3,3-V-Modul ist dabei abgezogen.
   - *Installieren* wählen. Läuft Home Assistant ohne HTTPS, *Manuell herunterladen* nehmen und die Datei auf [web.esphome.io](https://web.esphome.io) in Chrome oder Edge aufspielen (*Verbinden → Installieren*).
   - Wird der ESP nicht erkannt: BOOT gedrückt halten, RESET kurz drücken, BOOT loslassen.
5. **Später:** Jede Änderung geht drahtlos über *Installieren → Drahtlos*.

Ohne WLAN macht der ESP nach einer Minute ein eigenes Netz „iPad-Dock Fallback“ auf. Darüber lässt sich das WLAN neu eintragen.

## 5. Home Assistant einrichten

### Gerät hinzufügen

Unter *Einstellungen → Geräte & Dienste* erscheint „ipad-dock-kueche“ als entdeckt. *Konfigurieren* drücken und, falls gefragt, den `api_key` eingeben. Danach gibt es diese Entitäten:

| Entität | Was sie ist |
|---|---|
| `binary_sensor.ipad_dock_kueche_ipad_im_dock` | **an**, wenn das iPad hängt |
| `sensor.ipad_dock_kueche_hall_sensor_spannung` | Rohwert des Sensors |
| `sensor.ipad_dock_kueche_hall_sensor_abweichung` | Abstand zum Grundwert |
| `number.ipad_dock_kueche_schwelle` | ab dieser Abweichung gilt das iPad als eingehängt |
| `button.ipad_dock_kueche_grundwert_speichern_ohne_ipad` | merkt sich den Messwert ohne iPad |

### Sensor einstellen

1. **Ohne iPad** „Grundwert speichern (ohne iPad)“ drücken.
2. iPad einhängen und „Hall-Sensor Abweichung“ ablesen, zum Beispiel 0,30 V.
3. „Schwelle“ auf etwa die Hälfte davon setzen, also 0,15 V.

Beide Werte bleiben nach einem Neustart erhalten. Bleibt die Abweichung mit iPad fast bei null, sitzt der Sensor verdreht oder nicht unter einem iPad-Magneten.

### Companion-App auf dem iPad

1. Die App [Home Assistant](https://apps.apple.com/app/id1099568401) installieren, anmelden und Mitteilungen erlauben.
2. In der App einen klaren Gerätenamen vergeben, zum Beispiel „iPad Küche“. Daraus wird der Mitteilungsdienst `notify.mobile_app_ipad_kueche`. Den genauen Namen zeigen *Entwicklerwerkzeuge → Aktionen*, Suche nach „mobile_app“.

### Automation „Home Assistant zurückholen“ (ab iPadOS 27)

Holt das Dashboard wieder nach vorn, wenn jemand am iPad eine andere App geöffnet und es dann im Dock vergessen hat.

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSimonP1P%2FIpad_wallholder%2Fblob%2Fmain%2Fhomeassistant%2Fblueprints%2Fautomation%2Fipad-zurueckholen.yaml)

1. Mit dem Knopf oben den Blueprint importieren. Ohne den Knopf: *Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren* und den Link zu [`homeassistant/blueprints/automation/ipad-zurueckholen.yaml`](homeassistant/blueprints/automation/ipad-zurueckholen.yaml) einfügen.
2. *Automation erstellen* und ausfüllen:
   - **Dock-Sensor:** `binary_sensor.ipad_dock_kueche_ipad_im_dock`
   - **Mitteilungsdienst:** `notify.mobile_app_ipad_kueche`
   - **iPad-Kennung:** leer lassen, wenn nur dieses iPad die App nutzt. Sonst den Wert `sourceDeviceID` aus dem Ereignis `ios.entered_background` eintragen (*Entwicklerwerkzeuge → Ereignisse*).
   - **Wartezeit:** 5 Minuten
   - **Text der Mitteilung:** `ha-home`

So läuft die Automation ab:

1. Geht die App in den Hintergrund, wartet die Automation die eingestellte Zeit.
2. Wird die App vorher wieder geöffnet, bricht das Warten ab.
3. Hängt das iPad danach noch im Dock, schickt Home Assistant die Mitteilung `ha-home`.
4. Auf diese Mitteilung reagiert der Kurzbefehl aus Schritt 6.

## 6. Kurzbefehl auf dem iPad

Ein Kurzbefehl öffnet das Dashboard. Zwei Automationen in der Kurzbefehle-App starten ihn.

### Kurzbefehl „iPad-Dock öffnen“

In der Kurzbefehle-App einen neuen Kurzbefehl mit diesen Aktionen anlegen:

1. **Warten:** 2 Sekunden. So lange braucht der ESP, bis er „iPad im Dock“ meldet.
2. **Home Assistant → Vorlage rendern** (englisch „Render template“), Vorlage:
   ```
   {{ is_state('binary_sensor.ipad_dock_kueche_ipad_im_dock', 'on') }}
   ```
3. **Wenn** *Gerenderte Vorlage* **ist** `True`:
   - **URL öffnen:** `homeassistant://navigate/lovelace/0`

Statt `lovelace/0` den Pfad des eigenen Dashboards nehmen. Man findet ihn im Browser: Was hinter `:8123` steht, kommt hinter `navigate`. Sind in der App mehrere Server eingerichtet, `?server=default` anhängen.

### Automation 1: beim Einhängen

*Automation → Neue Automation → Ladegerät → Ist verbunden*, dann:

- **Sofort ausführen** wählen und „Bei Ausführung benachrichtigen“ ausschalten.
- Aktion: **Kurzbefehl ausführen** → „iPad-Dock öffnen“.

Am normalen Ladekabel läuft der Kurzbefehl auch, öffnet aber nichts, weil das iPad nicht im Dock hängt.

### Automation 2: zurückholen (ab iPadOS 27)

*Automation → Neue Automation → Mitteilung erhalten*, App **Home Assistant**, Text enthält `ha-home`, dann:

- **Sofort ausführen** wählen.
- Aktion: **Kurzbefehl ausführen** → „iPad-Dock öffnen“.

### Kurzbefehl importieren

Der fertige Kurzbefehl kommt als iCloud-Link hierher, sobald er auf dem Prototyp läuft. Apple lässt Kurzbefehle nur über solche Links importieren, nicht als Datei aus dem Repo. Die beiden Automationen lassen sich nicht teilen und müssen auf jedem iPad selbst angelegt werden.

<!-- Link-Erstellung: Kurzbefehl öffnen → Details → Importfragen für die Vorlage und die URL einrichten → Teilen → iCloud-Link kopieren -->

## 7. Montieren und testen

1. Die Elektrofachkraft setzt beide Netzteile in die Unterputzdose und schließt sie an.
2. USB-C-Kabel und 3,3-V-Kabel durch die Dosenöffnung der Platte führen und anschließen (Schritt 3).
3. Den ESP in seine Tasche hinten in der Platte legen.
4. Die Platte mit 4 Dübeln an die Wand schrauben. Sie hängt an den Dübeln, nicht an der Dose.
5. Testen:
   - iPad einhängen: Es lädt.
   - In Home Assistant springt „iPad im Dock“ auf **an**.
   - Das Dashboard geht auf.
   - iPad abnehmen: „iPad im Dock“ geht nach 2 Sekunden auf **aus**.

## Fehlersuche

| Problem | Lösung |
|---|---|
| „iPad im Dock“ flackert oder reagiert nicht | Grundwert ohne iPad neu speichern, Schwelle anpassen (Schritt 5) |
| ESP verliert das WLAN | Die SuperMini-Antenne ist schwach. `output_power: 8.5dB` ist schon gesetzt, sonst den ESP näher an den Rand der Platte legen |
| Kurzbefehl fragt jedes Mal nach | In der Automation „Sofort ausführen“ wählen |
| Dashboard öffnet sich nicht | „Vorlage rendern“ einzeln testen: Kommt `True`? Wenn nicht, Entitätsname prüfen und ob der ESP online ist |
| iPad lädt nicht | Puck-Variante prüfen und ob die Pins sauber auf dem Smart Connector liegen |
| ESP wird am Rechner nicht erkannt | BOOT halten, RESET drücken, BOOT loslassen; anderes USB-C-Kabel probieren (manche laden nur) |

---

## Dateien im Repo

```
cad/
  wandhalter-12.9-2018.SLDPRT     Platte für iPad Pro 12,9" (SolidWorks 2025)
  wandhalter-12.9-2018.STL        dieselbe Platte für den 3D-Druck
  wandhalter-11-2018.SLDPRT       Platte für iPad Pro 11" / iPad Air 11" (Entwurf)
  wandhalter-11-2018.STL          dieselbe Platte für den 3D-Druck
  third-party/esp32-c3-supermini/ 3D-Modell des ESP32-C3 SuperMini (fremdes Modell)
docs/
  schaltplan.png                  Verkabelung
esphome/
  ipad-dock.yaml                  ESPHome-Konfiguration für ESP32-C3 + SS49E
  secrets.example.yaml            Vorlage für die Secrets
homeassistant/blueprints/automation/
  ipad-zurueckholen.yaml          Blueprint: Dashboard wieder nach vorn holen (iPadOS 27)
```

## CAD

**Dateinamen:** Alle Dateien einer Variante liegen in `cad/` und tragen ihren Namen, zum Beispiel `cad/wandhalter-12.9-2018.SLDPRT`, `.STEP` und `.STL`.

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

**Arbeiten mit dem Repo:** In SolidWorks die Datei der Variante in `cad/` direkt öffnen und speichern, dann:

```
git add -A
git commit -m "Was sich geändert hat"
git push
```

## Offen

- Puck: Maße stehen fest (71 × 38,3 × 9 mm), die Lage der Pins im Puck fehlt noch. Der Durchbruch ist bis dahin ein Platzhalter.
- 11-2018:
  - Puck-Platzhalter und Laschenbreite sind vom 12,9" übernommen und müssen an den 11"-Puck angepasst werden.
  - BV2 deckt die drei Magnete A1–A3 (X 70,5 … 78,9) nicht ab.
  - Die Unterkante von BV2 sitzt wegen der Fase bei Y 4 und nicht mittig auf den Magneten.
- Druckausrichtung und -einstellungen nach dem ersten Testdruck eintragen.
- Kurzbefehl am Prototyp testen und als iCloud-Link eintragen.
- Blueprint in Home Assistant testen.
- Lizenz: Vorschlag CERN-OHL-S für die Hardware, MIT für den Code.
- ESP32-C3-Modell in `cad/third-party/`: Quelle und Lizenz nachtragen.
