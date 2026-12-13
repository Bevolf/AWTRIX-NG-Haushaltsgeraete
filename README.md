# AWTRIX NG – Haushaltsgeräte

![Vorschau](preview.png)

Home-Assistant-Blueprint, das die Leistung deiner Haushaltsgeräte auf einer Ulanzi TC002 mit AWTRIX NG anzeigt. Ein- und ausgeschaltet wird die App über einen Toggle-Helper.

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FBevolf%2FAWTRIX-NG-Haushaltsgeraete%2Fblob%2Fmain%2Fhaushaltsgeraete.yaml)

## Funktionen

- Bis zu 5 Leistungssensoren in der unteren Zeile (z. B. `120 W | 0 W | 2000 W`)
- Frei belegbare obere Zeile (Sensor, Text oder Template)
- Großes Icon links, dazu in jeder Zeile ein kleines Icon links und rechts
- Schwellwertfarben; unten zählt die Summe aller Sensoren in Watt
- Schriftarten, Farben, Hintergrund, Farbverlauf und Effekte einstellbar

## Voraussetzungen

- Home Assistant 2025.2.0 oder neuer mit MQTT
- Ulanzi TC002 mit AWTRIX NG und aktivierter Home-Assistant-Discovery
- Ein Toggle-Helper (`input_boolean`)
- Leistungssensoren, z. B. von smarten Steckdosen

## Installation

1. Blueprint über den Button oben importieren.
2. Unter *Einstellungen → Geräte & Dienste → Helfer* einen Schalter anlegen.
3. Aus dem Blueprint eine Automation erstellen: Uhr, App-Name, Toggle-Helper, Icons und Sensoren wählen.
4. Den Toggle-Helper einschalten.

## Gut zu wissen

- Die untere Zeile wird nur im Modus *Two lines* angezeigt.
- Mit großem Icon und beiden kleinen Icons bleiben unten 17 Pixel für den Text, er läuft dann durch.
- Ein nicht verfügbarer Sensor wird als `-` angezeigt.
- Das Vorschaubild ist eine Illustration, kein Foto der Uhr.

## Credits

Abgeleitet aus einer Blueprint-Vorlage von [Blueforcer](https://github.com/blueforcer/flows_blueprints).
