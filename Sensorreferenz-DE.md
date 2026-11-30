# Sensorreferenz

[Wiki-Startseite](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [English](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensor-Reference-EN)

Beide Profile lesen erkannte EdgeTX-Sensoren. [ArduPilot + ELRS MAVLink](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-und-Telemetrie-DE) nutzt zusätzlich ausgewähltes ArduPilot-Passthrough. [Betaflight + ELRS-CRSF](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-DE) liest es nicht. Welche Werte ankommen, hängt von FC, Empfänger, Firmware und Einstellungen ab.

| Standardquelle | Einheit oder Inhalt | Verwendung in APMon |
| --- | --- | --- |
| `RxBt` / `Curr` | V / A | Akkuspannung und Strom in Übersicht und HUD. Prüfen, ob `RxBt` vom Flugakku statt vom BEC oder Empfänger stammt. Betaflight kann Packspannung oder Zellmittel melden. [Spannungsart in APMon wählen](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-DE#3-werte-richtig-einordnen). |
| `Bat%` / `Capa` | % / verbrauchte mAh | Vom FC gemeldeter Akkustand und Verbrauch. APMon schätzt den Akkustand nicht aus der Spannung. |
| `RQly` | % | RC-Linkqualität. Sie bestätigt keine funktionierende FC-Telemetrie. |
| `FM` | Modustext | Angezeigter Flugmodus. Betaflight-Kürzel werden im Betaflight-Profil umgeschrieben. Weder Modustext noch Schalterstellung bestätigen Armed-Status. |
| `Roll` / `Ptch` / `Yaw` | CRSF-Radiant, Anzeige in Grad | Fluglage. Roll und Nick bestimmen das HUD. Die Standardzuordnung für Betaflight-`Ptch` nutzt `betaflightScale = -1`. Gier ist nicht der GPS-Kurs. |
| `Alt` / `GAlt` / `VSpd` | m / m / m/s | Höhen- und Steiganzeige. `GAlt` ist der Anzeigeersatz, wenn `Alt` fehlt. Höhenbezug separat prüfen. Für die ArduPilot-Armed-Bilanz muss eine bestätigte Höhe über Home ausdrücklich zugeordnet sein. |
| `GPS` / `Sats` | Koordinaten / Anzahl | Position und Satellitenzahl. Als aktuelle Position erscheinen Koordinaten nur mit geprüftem Fix. Bei Betaflight kann die frische Satellitenzahl unabhängig vom Fix erscheinen. |
| `GSpd` / `Hdg` | km/h / Grad | Geschwindigkeit und GPS-Kurs über Grund. Sie messen weder die Ausrichtung des Modells noch bestätigen sie allein einen Fix. |

**ArduPilot-Passthrough** liefert den bestätigten FC-Status (`0x5001`), GPS-Fixtyp (`0x5002`) und FC-Text. Der Status fließt in die Armed-Bilanz und die Markierungen ein. Der angezeigte EKF-Quellensatz stammt aus der letzten passenden FC-Meldung, nicht aus einer dauerhaften Messung. Siehe [ArduPilot-MAVLink-Anleitung](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-und-Telemetrie-DE).

## Quellen zuordnen und prüfen

1. Sensor zuerst in EdgeTX suchen und prüfen. Den genauen Namen und die Einheit feststellen.
2. `/SCRIPTS/APMON/config.lua` sichern. Aliasnamen in der Suchreihenfolge unter `names` eintragen. `scale` nur bei bekannter Quelleneinheit zur Umrechnung nutzen. Die Zuordnung gilt für alle Modelle auf der SD-Karte. Die Profilwahl speichert APMon dagegen pro Modell.
3. **Telemetrie-Diagnose → Einrichtungscheck** oder **Sensoren** öffnen. **Nicht gefunden** bedeutet, dass EdgeTX keinen zugeordneten Namen gefunden hat. **Ungültig** heißt, dass der Wert die Prüfung nicht bestanden hat. **Veraltet** heißt, dass EdgeTX ihn nicht mehr als aktuell meldet. **Unbekannt** heißt, dass die API die Aktualität nicht bestätigt. **Nicht verfügbar** kann bei profilfremden Funktionen normal sein.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-sensors-07-12-en-v1.1.0-2026-11-26-214057.png" width="480" alt="Englische Sensorliste auf der GX15 mit Namen, Werten und Gültigkeit">

Siehe [Standardkonfiguration](https://github.com/christianbaun/APMon-EdgeTX/blob/main/SD/SCRIPTS/APMON/config.lua) und [Fehlersuche nach Symptomen](https://github.com/christianbaun/APMon-EdgeTX/wiki/Fehlersuche-DE).
