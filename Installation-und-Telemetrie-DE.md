# APMon — Installation und Telemetrie-Einrichtung

[English](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-and-Telemetry-EN)

Diese Anleitung gilt für **APMon 1.0.0 mit ArduPilot und ExpressLRS im MAVLink-Modus**. Referenz sind **EdgeTX 2.12.5 und ExpressLRS 4.1.0**. APMon liest Telemetrie direkt auf dem Sender und ändert keine Modell- oder FC-Einstellungen. Es ist keine Flugfreigabe.

## 1. ArduPilot und ExpressLRS einrichten

Am Boden mit abgenommenen Propellern arbeiten. Vor Änderungen die FC-Parameter sichern.

1. **FC-Anschluss identifizieren.** In der Pinbelegung des Flight Controllers nachsehen, welcher `SERIALx`-Port zum UART des ELRS-Empfängers gehört. Bei einem normalen Vollduplex-UART Empfänger-TX mit FC-RX und Empfänger-RX mit FC-TX verbinden. Gemeinsame Masse und die für den Empfänger vorgeschriebene Versorgung verwenden.
2. **Den Port auf MAVLink 2 stellen.** Die [ExpressLRS-Anleitung für ArduPilot](https://www.expresslrs.org/software/mavlink/#flight-controller-setup) nennt `SERIALx_PROTOCOL = 2` und `SERIALx_BAUD = 460` (460800 Baud). `RSSI_TYPE = 5` ist die Empfehlung für RC-Protokoll-RSSI am FC, aber nicht die Quelle für `RQly` in APMon.
3. **Die Senderaten für den richtigen MAVLink-Kanal setzen.** Je nach ArduPilot-Version heißen die Parameter `SRn_*` oder `MAVn_*`. Der Stream-Index `n` muss nicht dem `x` in `SERIALx` entsprechen. Beispiel: Wenn `SERIAL6` bei deinem FC nachweislich dem Stream `SR2` zugeordnet ist, `SR2_*` ändern, nicht `SR6_*`. ExpressLRS empfiehlt **1 Hz** für die Streamgruppen, außer **`ADSB`, `PARAMS` und `RAW_CTRL` mit `0`**. Die für APMon wichtigen Gruppen stehen unten. Parameter speichern und den FC neu starten.
4. **ELRS-MAVLink-Modus aktivieren.** Prüfen, ob Sender und Empfänger gebunden sind. Bei ausgeschaltetem Empfänger im **ExpressLRS**-Lua-Tool **Link Mode → MAVLink** wählen und den Empfänger wieder einschalten. Bei ELRS 4.x folgt das serielle Empfängerprotokoll automatisch dem Link-Modus. Die Telemetriequote `1:2` ist in diesem Modus normal. Zur Hardware- und Firmware-Kompatibilität siehe [ExpressLRS-MAVLink-Anleitung](https://www.expresslrs.org/software/mavlink/#configuring-elrs-tx-rx-for-mavlink).
5. **Nach einem Neustart ohne Bodenstation testen.** Eine Bodenstation kann Nachrichtenintervalle anfordern, die nach einem Neustart nicht mehr gelten. APMon fordert selbst keine Nachrichtenraten an. Die erwarteten Daten sollten auch ohne verbundene Bodenstation ankommen.

**Senderbeispiel: ELRS-Lua-Tool auf einer RadioMaster Zorro.** Im englischen Menü stehen **Link Mode: MAVLink** und **Telem Ratio: 1:2**. Die übrigen Einstellungen im Bild sind keine Vorgaben für APMon.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/zorro-elrs-mavlink.png" width="384" alt="Englisches ExpressLRS-Lua-Tool auf der Zorro mit Link Mode MAVLink und Telemetriequote 1:2">

| ArduPilot-Streamgruppe | Relevante Nachrichten und Prüfungen |
| --- | --- |
| `EXTRA1` | `ATTITUDE` für Roll, Nick und Gier. Gut als erster Test, weil weder GPS-Fix noch Armen nötig sind. |
| `EXT_STAT` | `GPS_RAW_INT` für Position, GPS-Tempo, GPS-Kurs, Satellitenzahl und Fixtyp. |
| `POSITION` | `GLOBAL_POSITION_INT` für relative Höhe und Vertikalgeschwindigkeit im Standardkonverter. Daraus übernimmt ELRS die relative Höhe beim Erzeugen des GPS-Sensorpakets. |
| `EXTRA3` | `BATTERY_STATUS` für Akkudaten. Am FC prüfen, ob der Akkumonitor plausible Werte liefert. Der Standardkonverter in ELRS 4.1.0 setzt nur `BATTERY_STATUS` mit Akku-ID `0` in ein CRSF-Akkupaket um. |

Die Gruppen können weitere Nachrichten enthalten. Die Tabelle nennt die für diese APMon-Werte relevanten Nachrichten. `HEARTBEAT` und `STATUSTEXT` sind davon zu unterscheiden: Sichtbarer Flugmodus oder FC-Text allein bestätigen nicht, dass auch Fluglage, Akku und GPS übertragen werden.

## 2. Sensoren suchen und APMon auf dem Sender installieren

1. In EdgeTX das **gewünschte Modell → Telemetrie → Neue Sensoren suchen** öffnen, während FC und Empfänger mit Strom versorgt und verbunden sind. Nach der Erkennung die Suche beenden. Zuerst nach aktuellen Daten für `RQly`, `FM`, `Roll`, `Ptch` und Akku suchen. Das Modell am Boden leicht neigen und prüfen, ob sich `Roll` und `Ptch` ändern.
2. [APMon-SW.zip oder APMon-COLOR.zip](https://github.com/christianbaun/APMon-EdgeTX/releases/latest) von GitHub laden. SW ist für unterstützte Schwarzweißsender, COLOR für unterstützte Farbsender. Eine angepasste `/SCRIPTS/APMON/config.lua` vor dem Update sichern. Das vollständige ZIP **direkt ins Stammverzeichnis der SD-Karte** entpacken, ohne zusätzlichen Paketordner. Alte `.luac`-Dateien der aktualisierten APMon-Module entfernen, die Karte auswerfen und den Sender neu starten.
3. **SW:** Unter **Modell → Anzeige/Display** einen Telemetriebildschirm auf **Script → APMon** setzen und diesen öffnen. **COLOR:** Unter **Bildschirmeinstellungen → Widgets einrichten** APMon einer Zone mit mindestens **440 × 252 px** zuweisen. Das Widget für Menü und HUD im Vollbild öffnen. Im EdgeTX-Layout **App mode** reicht unter 2.12.5 ein langer Druck auf **ENTER**.
4. **Optional SYS → Tools:** Die ZIPs auf [`main`](https://github.com/christianbaun/APMon-EdgeTX/tree/main) enthalten `/SCRIPTS/TOOLS/APMon.lua`. In den ursprünglichen v1.0.0-Release-Downloads fehlt die Datei. Mit einem Paket, das sie enthält, bei aktivem Modell **SYS → Tools → APMon** öffnen. Nur für Bodentests nutzen. EdgeTX setzt dabei andere Lua-Skripte einschließlich Lua-Mischerskripten aus. Für Hintergrundüberwachung die Telemetrieseite des Modells bzw. das Widget verwenden.
5. **APMon-Menü → Telemetrie-Diagnose → Einrichtungscheck** öffnen. Auf SW das Menü mit **ENTER** öffnen, auf COLOR in der interaktiven Ansicht über **Menü** oder **ENTER**. Der Check zeigt konfigurierte Namen, erkannte oder akzeptierte Quellen und Hinweise bei fehlenden, ungültigen oder veralteten Werten.

**Erfolgreiche Sensorsuche auf der RadioMaster Zorro.** Die englische EdgeTX-Liste zeigt jetzt `Ptch` und `Roll` in Radiant und Akkudaten als `RxBt`, `Curr`, `Capa` und `Bat%`. Danach die Suche mit **Stop** beenden. In dieser Aufnahme steht `Sats` noch auf `0`, daher ist noch kein GPS-Fix zu erwarten.

| Lagesensoren | Akkusensoren |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-telemetry-attitude-en-2026-11-25-203549.png" width="384" alt="Englische EdgeTX-Telemetrie der Zorro mit Ptch und Roll in Radiant"> | <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-telemetry-discovery-en-2026-11-25-203559.png" width="384" alt="Englische EdgeTX-Sensorsuche auf der Zorro mit RxBt, Curr, Capa und Akkuprozent"> |

[Optionaler Einstieg über SYS → Tools auf der RadioMaster Zorro](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-tools-en-2026-11-25-112609.png).

**Beispiele aus dem Einrichtungscheck (APMon v0.9.0).** Beide Sender erhalten den GPS-Status von ELRS, aber nur die GX12 zeigt einen 3D-Fix. Die GX15 meldet **Kein Fix** und empfiehlt zu warten. Seitennummern und Layout können in v1.0.0 abweichen.

| GX12 (SW): 3D-Fix | GX15 (COLOR): wartet auf einen Fix |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-sw-gx12-setup-check-de-v0.9.0-2026-11-23-091818.png" width="384" alt="Einrichtungscheck auf der GX12 mit 3D-Fix von ELRS MAVLink"> | ![Einrichtungscheck auf der GX15 ohne Fix mit Hinweis zum Warten](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-color-gx15-setup-check-de-v0.9.0-2026-11-23-091228.png) |

**Einrichtungscheck auf der RadioMaster Zorro (APMon v1.0.0).** Hier zeigt APMon `RxBt` sowohl als konfigurierten Namen als auch als akzeptierte Quelle für die Akkuspannung.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-zorro-setup-check-voltage-de-v1.0.0-2026-11-25-204255.png" width="384" alt="Einrichtungscheck auf der Zorro mit RxBt als konfigurierter und akzeptierter Quelle">

## 3. Welche Daten APMon nutzt

ExpressLRS wandelt ausgewählte MAVLink-Nachrichten in **EdgeTX-Sensoren** und **ArduPilot-Passthrough-Pakete** um. APMon liest diese beiden Quellen, nicht den vollständigen MAVLink-Datenstrom. Eine Bodenstation über den ELRS-Backpack nutzt einen getrennten Datenpfad.

| EdgeTX-Standardname | Ursprungsdaten oder Einheit | Verwendung in APMon |
| --- | --- | --- |
| `RxBt`, `Curr`, `Bat%`, `Capa` | `BATTERY_STATUS` → V, A, %, mAh | Übersicht und Akkuanzeigen. Spannung und Strom im HUD. Die Armed-Bilanz nutzt niedrigste Spannung, Spitzenstrom und die Differenz der verbrauchten mAh. Prüfen, ob `RxBt` wirklich den Flugakku abbildet und nicht die Empfänger- oder BEC-Spannung. |
| `FM` | `HEARTBEAT` → Flugmodustext | Übersicht. Der Modustext ist in APMon keine Quelle für bestätigten Armed-Status. |
| `RQly` | ELRS-RC-Linkqualität, % | Übersicht, HUD, Diagnose und niedrigste Linkqualität in der Armed-Bilanz. Kein Nachweis für vollständige FC-Telemetrie. |
| `Roll`, `Ptch`, `Yaw` | `ATTITUDE` → CRSF-Radiant, von APMon in Grad umgerechnet | Flugwerte. Roll und Nick steuern das HUD. Gier beschreibt die Fahrzeugausrichtung, nicht den GPS-Kurs. |
| `GPS`, `Sats`, `GSpd`, `Hdg` | `GPS_RAW_INT` → Koordinaten, Anzahl, km/h, Kurs in Grad | GPS-Details und zugehörige Anzeigen in Übersicht und HUD. Koordinaten oder Satellitenzahl allein bestätigen keinen Fix. `Hdg` ist der GPS-Kurs über Grund. |
| `Alt`, `GAlt`, `VSpd` | Höhe in m, Steigen in m/s. Im Standard-MAVLink-Build von ELRS 4.1.0 nutzt `GAlt` normalerweise `GLOBAL_POSITION_INT.relative_alt` | Höhen- und Steiganzeige. APMon zeigt zuerst `Alt`, ersatzweise `GAlt`. Die relative Höhe in der Armed-Bilanz erfordert eine ausdrückliche Zuordnung zu einer geprüften Quelle. |

| Passthrough-Daten | Verwendung in APMon |
| --- | --- |
| FC-Status (`0x5001`) | Bestätigter Armed-/Disarmed-Status, Armed-Markierungen, Armed-Bilanz und FC-Status in der Diagnose. |
| GPS-Status (`0x5002`) | Bestätigter Fixtyp in Übersicht, HUD, GPS-Details und Einrichtungscheck. |
| FC-Text (aus MAVLink `STATUSTEXT`) | Meldungsverlauf und letzte Warnung. Die letzte Meldung `Using EKF Source Set 1/2/3` wird mit ihrem Alter angezeigt und bestätigt nicht die aktuell aktive Quelle. |

**Zuordnung erst anpassen, wenn EdgeTX aktuelle Sensorwerte zeigt.** Auf der SD-Karte `/SCRIPTS/APMON/config.lua` bearbeiten. Die Konfiguration gilt für alle Modelle auf dieser Karte. Namen exakt aus EdgeTX übernehmen, die Einheit prüfen und Werte mit dem FC vergleichen. `names` prüft Aliasnamen in der angegebenen Reihenfolge. Beispiel für einen geprüften Flugakku-Sensor, den du in `Flugakku` umbenannt hast:

```lua
voltage = { names = { 'Flugakku', 'RxBt' }, unit = 'V', decimals = 2, min = 0.1 },
```

`RxBt` nur als Ersatz behalten, wenn es ebenfalls die Flugakkuspannung liefert. Wenn eine eigene Winkelquelle bereits Grad liefert, im betreffenden Eintrag `scale = 1` statt `180 / math.pi` verwenden. Sender neu starten und die Zuordnung erneut prüfen. `relativeAltitudeSensor = 'GAlt'` erst setzen, wenn dieser Sensor nachweislich Höhe relativ zum Home-Punkt liefert. Manche Builds liefern dort stattdessen GPS-Höhe über dem Meeresspiegel. Keine dieser Höhen ist Bodenabstand. Schalterstellungen und RC-Kanäle nicht als bestätigte Telemetriedaten zuordnen.

**Prüfen, was APMon akzeptiert:** **Telemetrie-Diagnose → Sensoren** öffnen. Im Beispiel auf der TX16S MK3 (APMon v0.9.0) zeigt APMon die tatsächlichen Sensornamen und markiert `Roll`, `Ptch` und weitere Quellen als **Gültig**. Das ist die APMon-Ansicht, nicht die EdgeTX-Sensorsuche.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-color-tx16s-mk3-sensors-de-v0.9.0-2026-11-23-092338.png" width="580" alt="APMon-Sensorliste auf der TX16S MK3 mit gültigen Quellen für Roll, Ptch und weitere Werte">

## 4. Fehlende Daten eingrenzen

| Symptom | Nächster Schritt |
| --- | --- |
| EdgeTX findet nur Funkwerte und `FM` | `FM` kann allein aus `HEARTBEAT` kommen. Tatsächlichen UART, Zuordnung zwischen Port und MAVLink-Stream und gespeicherte Raten nach dem Neustart prüfen. APMon-Aliasse ersetzen keine fehlenden Daten in EdgeTX. |
| Kein `Roll` oder `Ptch` trotz erneuter Sensorsuche | Falls verfügbar, im MAVLink Inspector der Bodenstation **über den ELRS-Backpack** nach `ATTITUDE` schauen. USB direkt am FC ist ein anderer Datenpfad. Kommt `ATTITUDE` über ELRS an, aber nicht als Sensor in EdgeTX, die ELRS-Konvertierung bzw. Übertragung an EdgeTX prüfen. Erscheinen die Werte nur mit Bodenstation, die dauerhaft gespeicherten Senderaten überprüfen. |
| EdgeTX zeigt einen aktuellen Sensor, APMon aber `--` | Einrichtungscheck öffnen und anschließend Namen, Einheit und Gültigkeit der Quelle in der Zuordnung prüfen. |
| Normale Sensoren funktionieren, aber bestätigter Armed-Status, Fixtyp oder FC-Meldungen fehlen | ELRS 4.1.0 im MAVLink-Modus und Passthrough prüfen. Andere Verbraucher der CRSF-Lua-Warteschlange beenden, etwa das ELRS-Konfigurationstool oder Yaapu. Für GPS zuerst prüfen, ob der FC einen Fix meldet. |

**Beispiel einer unvollständigen Sensorsuche:** Auf dieser Zorro zeigt **Stop** im englischen EdgeTX-Menü, dass die Suche läuft. EdgeTX hat aber nur Funkwerte und `FM` gefunden. Zuerst den MAVLink-Stream am FC prüfen, nicht die APMon-Aliasse ändern.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/zorro-edgetx-partial-discovery.png" width="384" alt="EdgeTX-Telemetrie auf der Zorro mit laufender Suche und nur Funkwerten und Flugmodus">

Für Rückmeldungen helfen Sendermodell, EdgeTX-Version, ELRS-TX-/RX-Versionen, ArduPilot-Version, FC-UART und die von EdgeTX gefundenen Sensornamen. GPS-Koordinaten bitte nicht mitschicken. Ein lokaler APMon-Diagnosebericht kann ebenfalls helfen. FC-Klartext ist dort optional und kann Standortdaten enthalten.

---

[APMon-Repository](https://github.com/christianbaun/APMon-EdgeTX) · [Standard-Sensorzuordnung](https://github.com/christianbaun/APMon-EdgeTX/blob/v1.0.0/SD/SCRIPTS/APMON/config.lua) · [ExpressLRS-MAVLink-Anleitung](https://www.expresslrs.org/software/mavlink/)
