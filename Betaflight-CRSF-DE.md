# Betaflight + ExpressLRS über CRSF

[Wiki-Startseite](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [English](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-EN)

APMon liest Betaflights CRSF-Sensoren aus EdgeTX. Der getestete Aufbau nutzt einen per UART angeschlossenen ELRS-Empfänger und den Link-Modus **Normal**, nicht MAVLink. Akkuwerte, Flugmodus und Lage wurden mit APMon 1.1.0 auf RadioMaster GX12 und GX15 am Boden geprüft.

## 1. Flight Controller und Empfänger einrichten

1. FC-Einstellungen sichern und Propeller abnehmen. Einen Betaflight-Build mit **CRSF** verwenden. Wenn im Firmware-Flasher nur MAVLink ausgewählt war, kann CRSF im installierten Build fehlen.
2. Beim externen UART-Empfänger unter **Ports** für den tatsächlich angeschlossenen UART **Serial RX** aktivieren. Unter **Receiver** **Serial (via UART) → CRSF** auswählen, **Telemetry** aktivieren und speichern. Auf diesem UART keinen separaten **Telemetry Output** für normales CRSF einstellen. Siehe [ExpressLRS-Anleitung zur FC-Einrichtung](https://www.expresslrs.org/quick-start/receivers/configuring-fc/).
3. Im ExpressLRS-Tool **Link Mode → Normal** wählen. Prüfen, ob der Empfänger-UART auf **CRSF** steht und **Telem Ratio** nicht **Off** ist. `1:2` im Bild war die Testeinstellung, keine APMon-Vorgabe.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-elrs-normal-en-2026-11-26-210630.png" width="384" alt="Englisches ExpressLRS-Menü auf der GX12 mit Link-Modus Normal und Telemetriequote 1:2">

## 2. Sensoren suchen und Profil wählen

Im gewünschten EdgeTX-Modell **Modell → Telemetrie → Neue Sensoren suchen** öffnen. Bei eingeschaltetem FC und Empfänger nach `FM`, `RxBt`, `Roll` und `Ptch` schauen. Das Modell am Boden neigen und prüfen, ob die Lagewerte reagieren. Wenn nur `RQly` und weitere Funkwerte erscheinen, mit der [Telemetrie-Fehlersuche](https://github.com/christianbaun/APMon-EdgeTX/wiki/Fehlersuche-DE) beginnen.

| EdgeTX auf der GX12: Akkuquellen | EdgeTX auf der GX12: Lage und Flugmodus |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-telemetry-battery-en-2026-11-26-210647.png" width="384" alt="Englisches EdgeTX-Menü mit RxBt, Curr, Capa und Akkustand"> | <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-telemetry-attitude-en-2026-11-26-210651.png" width="384" alt="Englisches EdgeTX-Menü mit Ptch, Roll, Yaw und Flugmodus"> |

[APMon installieren](https://github.com/christianbaun/APMon-EdgeTX/wiki/Schnellstart-DE) und **APMon → Flugcontroller → Betaflight** wählen. Alternativ kann **Firmware erkennen** das Profil nach eindeutiger Erkennung speichern. Beispiele: [Firmware-Erkennung auf der TX15](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-color-tx15-fc-profile-betaflight-detected-de-v1.5.0-2026-12-01-143334.png) und [manuelle Profilwahl auf der GX12](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-sw-gx12-fc-profile-betaflight-en-v1.1.0-2026-11-26-210728.png).

## 3. Werte richtig einordnen

**Akkuspannung:** Im Betaflight-Configurator mit `get report_cell_voltage` nachsehen. Dann **APMon → Menü → Akku** unterhalb von **Flugcontroller** öffnen. In 1.4.1 für `OFF` **Packspannung vom FC** wählen, für `ON` **Zellmittel vom FC**. Auf SW stehen kürzere **FC:**-Bezeichnungen. Beim gemeldeten Zellmittel zeigt APMon **Keine Berechnung nötig**. Bei Packspannung ergibt die optionale Zellenzahl eine Rechenvorschau, keine Zellmessung. **Speichern** übernimmt die Auswahl für das aktive EdgeTX-Modell. 3S-Vorschaubeispiele: [GX12 SW (1.4.1)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-battery-setup-betaflight-3s-preview-de-v1.4.1-2026-11-30-122549.png) · [TX15 COLOR (1.4.1)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-tx15-battery-setup-betaflight-3s-preview-de-v1.4.1-2026-11-30-122859.png).

Wenn **Zellmittel vom FC** gewählt ist und die Quelle mehr als **5 V** meldet, empfiehlt APMon, die Quelle und `report_cell_voltage` zu prüfen. Messwert und Auswahl bleiben unverändert. Das ist ein Plausibilitätshinweis, keine Akkuwarnung.

- **Akku und RC-Link:** Spannung, Strom, gemeldeter Akkustand, Verbrauch und Linkqualität erscheinen, sofern FC und ELRS die Werte liefern. LQ allein bestätigt keine FC-Telemetrie.
- **Flugwerte und HUD:** `STAB` und `ANGL` erscheinen als **ANGLE**, `HOR` als **HORIZON**, `WAIT` als **GPS WAIT** und `!FS!` als **FAILSAFE**. Für Standard-Betaflight-`Ptch` steht in der APMon-Konfiguration `betaflightScale = -1`. Beim Übernehmen einer eigenen Konfiguration diese Einstellung für Standard-`Ptch` übernehmen. Am Boden prüfen, ob der Horizont in die erwartete Richtung reagiert. **HOLD** markiert eine nicht mehr aktuelle Fluglage.
- **GPS und Höhe:** Siehe [Sensorreferenz](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensorreferenz-DE). GPS-Tempo und Satellitenzahl können ohne bestätigten Fix vorliegen. Die Sensorliste zeigt gemeldete Koordinaten als Quellenwerte und kennzeichnet die GPS-Quelle ohne separate Fixinformation als **Fix unbestätigt**. Weder `GPS WAIT` noch `GAlt` bestätigen einen Fix oder Höhe über Home.
- **ArduPilot-spezifische Funktionen:** APMon leitet Armed-Status nicht aus `FM`, einem Schalter oder RC-Kanal ab. Bestätigter Armed-Status, FC-Meldungen, EKF-Verlauf und Armed-Bilanz sind nicht verfügbar. Einrichtungscheck und bestätigter lokaler Bericht zum Sensorstatus bleiben nutzbar.

COLOR-Beispiele: [TX15-Übersicht mit APMon 1.5.0](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-color-tx15-overview-betaflight-gps-wait-cell-average-de-v1.5.0-2026-12-01-125545.png), [TX16S-MK3-HUD mit 1.5.2](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-color-tx16s-mk3-hud-betaflight-cell-average-de-v1.5.2-2026-12-01-175812.png) und [TX15-Diagnose mit fehlender optionaler Quelle `Alt`](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-color-tx15-diagnostics-betaflight-optional-alt-missing-de-v1.5.1-2026-12-01-145904.png). Die dort sichtbaren **14/16 gültigen Quellen** gelten für diesen Aufbau, nicht als Mindestwert.

Auf der GX12 mit APMon 1.3.0 zeigt der [Einrichtungscheck **Basiswerte vorhanden**](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-setup-check-next-step-betaflight-de-v1.3.0-2026-11-27-150209.png). Der Hinweis zur Fixprüfung betrifft nur die Live-GPS-Anzeige in APMon.
Die [Telemetrie-Diagnose auf der GX12](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-diagnostics-betaflight-de-v1.3.0-2026-11-27-151100.png) fasst FC-Status und -Text unter **Nur mit ArduPilot** zusammen. Das ist eine Profilgrenze, kein Telemetriefehler. Die [GX12-Flugwerte in 1.3.1](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-flight-betaflight-no-gps-fix-de-v1.3.1-2026-11-27-160154.png) beschriften das Tempo mit `GPS km/h` und zeigen ohne bestätigten Fix für Tempo und `GAlt` jeweils `--`. Die Sensorliste zeigt weiterhin die gemeldeten Werte.

## 4. Armsperren am Boden abfragen

Propeller abnehmen, andere Raw-CRSF-Werkzeuge schließen und **APMon → Menü → Telemetrie-Diagnose → Armsperren → Abfrage starten** wählen. APMon zeigt die vom FC gemeldeten Gründe als Momentaufnahme an. Im TX15-Bodentest über CRSF zeigte APMon 1.5.2 `THROTTLE` und `ANGLE` gleichzeitig an. Bei einer weiteren Abfrage stand **Keine Flugfreigabe** direkt unter **FC meldet keine Armsperre**. Die [unterstützten Versionen](https://github.com/christianbaun/APMon-EdgeTX/blob/main/README.de.md#betaflight-armsperren) stehen im README.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-color-tx15-arming-blocks-betaflight-none-reported-de-v1.5.2-2026-12-01-152338.png" width="384" alt="APMon 1.5.2 auf der TX15: Keine Flugfreigabe steht direkt unter FC meldet keine Armsperre">

Auf der GX12 blättert der Drehgeber zwischen den gemeldeten Gründen. Auch im [SW-Bodentest](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/main/images/screenshots/apmon-sw-gx12-arming-blocks-betaflight-none-reported-de-v1.5.2-2026-12-01-152855.png) stand der Sicherheitshinweis direkt unter dem Ergebnis ohne gemeldete Sperre.
Auf der TX16S MK3 zeigte APMon 1.5.2 ebenfalls `THROTTLE` und `ANGLE` gleichzeitig. Bei einer separaten Abfrage ohne gemeldete Sperre stand der Sicherheitshinweis direkt unter dem Ergebnis.
