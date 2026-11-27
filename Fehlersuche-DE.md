# Fehlersuche nach Symptomen

[Wiki-Startseite](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [English](https://github.com/christianbaun/APMon-EdgeTX/wiki/Troubleshooting-EN)

Unter **APMon → Telemetrie-Diagnose → Einrichtungscheck** beginnen. Ab APMon 1.2.0 zeigt **1/9** das aktive Profil, den ersten relevanten Befund und den **nächsten Schritt**. Die acht Detailseiten nennen konfigurierte Namen, akzeptierte Quellen sowie fehlende, ungültige oder veraltete Werte. Ein Befund grenzt die Prüfung ein. Er benennt keinen Verdrahtungsfehler als sichere Ursache und ist keine Flugfreigabe.

| Was du siehst | Was du als Nächstes prüfst |
| --- | --- |
| Keine aktuellen Werte | Aktives EdgeTX-Modell, Stromversorgung von FC und Empfänger und den Funklink prüfen. Am Boden mit abgenommenen Propellern **Modell → Telemetrie → Neue Sensoren suchen** starten. |
| Nur LQ, RSSI oder andere Funkwerte | Der Empfänger sendet Funkwerte unabhängig vom FC. Prüfen, ob EdgeTX `FM`, `RxBt`, `Roll` oder `Ptch` findet. Fehlen diese Werte, die Verbindung vom FC zum Empfänger und die Einstellungen für [ArduPilot MAVLink](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-und-Telemetrie-DE) oder [Betaflight CRSF](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-DE) prüfen. |
| EdgeTX zeigt einen aktuellen Wert, APMon aber `--` | **Sensoren** und die passende Detailseite im Einrichtungscheck öffnen. Exakten EdgeTX-Sensornamen, Einheit und Aktualität prüfen. Aliasnamen in `/SCRIPTS/APMON/config.lua` vergleichen. Ein erkannter Name bedeutet noch keinen akzeptierten Wert. |
| Einzelne Quelle fehlt, andere Werte sind gültig | Nur die betroffene Quelle prüfen. In der [TX15-Diagnose (Englisch)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-tx15-diagnostics-en-v1.2.0-2026-11-27-123958.png) fehlt `Alt`, obwohl der ArduPilot-FC-Status gültig ist. **15/16** beschreibt diesen Aufbau und ist keine Mindestanforderung. |
| HUD zeigt keine Lage oder HOLD | `Roll` und `Ptch` einzeln prüfen. Das Modell nur am Boden mit abgenommenen Propellern bewegen. Ein GPS-Fix ist dafür nicht nötig. **HOLD** hält die letzte vollständige Lage fest, auch wenn Spannung und Linkqualität sich weiter aktualisieren. |
| GPS-Sensor gültig, aber keine Position | Koordinaten und Satellitenzahl bestätigen keinen Fix. Bei ArduPilot GPS-Status am FC und Passthrough prüfen. Bei Betaflight liefern die normalen CRSF-Sensoren möglicherweise keine geprüfte Fixquelle. Ohne separate bestätigte Quelle die Position nicht als live behandeln. |
| FC-Status in ArduPilot fehlt oder ist veraltet | Profil **ArduPilot**, ELRS MAVLink und ArduPilot-Passthrough prüfen. Nach einem Neustart ohne Bodenstation erneut testen. Andere Leser der CRSF-Rohdaten wie Yaapu oder das ELRS-Konfigurationstool für den Test schließen. |
| FC-Status, FC-Text oder Armed-Bilanz in Betaflight nicht verfügbar | Das ist erwartetes Verhalten. Das Profil liest Standardsensoren und leitet Armed-Status oder FC-Meldungen nicht aus Modustext oder Schalterstellungen ab. |

Zwei Beispiele mit **APMon 1.2.0**: die GX15 mit Farbdisplay und die GX12 mit Schwarzweißdisplay. Im Betaflight-Beispiel fehlen akzeptierte FC-Sensorwerte. Im ArduPilot-Beispiel sind die Basiswerte vorhanden. Das ist keine Flugfreigabe. Beide Aufnahmen zeigen die englische Oberfläche.

| GX15 Betaflight: EdgeTX-Sensorliste prüfen | GX12 ArduPilot: Basiswerte vorhanden |
| --- | --- |
| ![Betaflight-Einrichtungscheck ohne FC-Sensorwerte und mit Hinweis auf die EdgeTX-Sensorliste](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-gx15-setup-check-next-step-betaflight-en-v1.2.0-2026-11-27-120319.png) | <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-setup-check-next-step-ardupilot-en-v1.2.0-2026-11-27-121736.png" width="384" alt="ArduPilot-Einrichtungscheck auf der GX12 mit vorhandenen Basiswerten und Hinweis auf die Detailseiten"> |

Die EdgeTX-Seite **Telemetrie** grenzt den Fehler ein: Fehlt dort ein aktueller FC-Wert, helfen andere APMon-Aliasse nicht. Wenn EdgeTX ihn zeigt, in der [Sensorreferenz](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensorreferenz-DE) nachschauen, wie APMon ihn interpretiert.

Für Rückmeldungen helfen Sendermodell, EdgeTX-/APMon-Versionen, ELRS-TX-/RX-Versionen, FC-Firmware, Link-Modus und die gefundenen Sensornamen. Einen lokalen Diagnosebericht nur nach Bestätigung exportieren. Er enthält keine numerischen Sensorwerte oder GPS-Koordinaten aus Sensoren. Bei ArduPilot FC-Klartext nur ausdrücklich aufnehmen und auf Standortdaten prüfen. Keine Bilder mit sichtbaren Koordinaten anhängen.
