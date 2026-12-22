# ebusd-Konfiguration für Wolf COB-20 (Öl-Brennwert)

[English](README.md) · **Deutsch**

Nur lesend: Die Dateien enthalten keine Schreibbefehle. Stand 21.12.2026, **in Arbeit**, noch kein Winterbetrieb ausgewertet. Nutzung auf eigene Gefahr.

## Anlage

| Komponente | Angabe |
|---|---|
| Kessel | Wolf COB-20, Öl-Brennwert, zweistufig |
| Bedienmodul | Wolf BM |
| Mischermodul | Wolf MM (Mischer 1) |
| Solarmodul | Wolf SM |
| Kollektoren | 5 × Wolf TopSon F3-1 |
| Adapter | eBUS Adapter Shield v5 (ESP32-C3), per WLAN |
| Software | eBUSd-App 26.1.11 in Home Assistant, Werte per MQTT |

## Dateien (`config/`)

| Datei | Inhalt |
|---|---|
| `08..hc.csv` | Kessel: Temperaturen, Pumpe, HG-Parameter, Betriebsstunden und Starts |
| `50..mc.csv` | Solar: Ertrag, Status, Speicherstatus, Solarpumpe, Pumpenstunden |
| `51..mm.csv` | Mischer 1: Soll und Ist (nur mithören) |
| `broadcast.csv` | Rundtelegramme inkl. Brennerstatus und Parallelverschiebung des BM |

## Einrichtung (eBUSd-App)

Die vier CSV-Dateien in den Konfigurationsordner der App legen und unter „Zusätzliche ebusd-Optionen“ eintragen (ein Flag pro Eintrag):

```
--mqttjson
--receivetimeout=100000
--latency=10000
--configpath=/config
```

## Parallelverschiebung (nur mithören)

Das BM sendet die Stellung seines rechten Drehknopfs alle 10 Minuten (PBSB `5023`, Register 65017, Zehntelgrad). `broadcast.csv` hat je Stufe von −4 bis +4 eine Zeile (`bm/Versch_m40` bis `bm/Versch_p40`) mit dem Feld `wert`. Eine Zeile je Wert, weil das Prüfbyte Teil der Kennung ist und eBUSd von zwei kurz aufeinander folgenden Registerwerten nur den zweiten veröffentlicht hat. An dieser Anlage wurde nur +1,5 beobachtet, der Bereich ist eine Annahme. `bm/Registerwert` zeigt die übrigen Register, die das BM sendet.

## Bekannte Lücken

- Rücklauftemperatur fehlt. Auch das BM zeigt 0, und das passende Byte im Brennerstatus blieb bei Flamme leer; vermutlich kein Fühler.
- `BrennerStatus.power` heißt in der CSV „Stellgrad“, ist aber vermutlich das Gebläse.
- HG11, HG12, HG75 und HG9x lieferten nur Platzhalter oder unplausible Werte.
- HG02–HG04 und HG73 sind nicht enthalten.
- Die Bedeutung der Brennerstatus-Zahlen (`state`) ist nicht geklärt.

## Herkunft und Änderungen

Grundlage für `08..hc.csv`, `50..mc.csv` und `broadcast.csv`: die Wolf-Dateien (`de/wolf`) aus [eBUS/ebus.github.io](https://github.com/eBUS/ebus.github.io).

| Datei | Geändert |
|---|---|
| `08..hc.csv` | Schreibzeilen entfernt; Kreis `hc` und Zieladresse `08` gesetzt; bei den Kennungen das erste Byte (Prüfbyte) ergänzt; Abfrageprioritäten gesetzt; Zeilen ohne passende Kennung entfernt; `Hg90Stufe2` ergänzt; `Hg74` entfernt (keine Antwort vom Kessel, Timeouts) |
| `50..mc.csv` | auf reines Mithören bzw. Lesen umgestellt, Kreis `sm`; `Operation` entfernt; `Hg90Solar` ergänzt |
| `broadcast.csv` | `BrennerStatus` (0503) und die BM-Registerzeilen ergänzt |
| `51..mm.csv` | neu |

Die Kennungen für `Hg90Stufe2`, `Hg90Solar`, `SpeicherStatus` und `StatusSolarpumpe` wurden anhand der Metadaten der Wolf-Software ermittelt. Diese Metadaten sind hier nicht enthalten.

## Credits

- [zivillian/ism7mqtt](https://github.com/zivillian/ism7mqtt): Registernummer und Name der Parallelverschiebung
- [john30](https://github.com/john30): [ebusd](https://github.com/john30/ebusd), [ebusd-configuration](https://github.com/john30/ebusd-configuration) und der [eBUS Adapter](https://adapter.ebusd.eu/)
- [eBUS/ebus.github.io](https://github.com/eBUS/ebus.github.io) und alle, die dort zu den Wolf-Dateien beigetragen haben: Grundlage dieser Konfiguration
- [realResi/ebusd-wolf-cgg2](https://github.com/realResi/ebusd-wolf-cgg2): erster Anlauf; im jetzigen Stand ist keine Datei daraus enthalten

## Lizenz

GPL-3.0, wie das Quellprojekt [ebusd-configuration](https://github.com/john30/ebusd-configuration).
