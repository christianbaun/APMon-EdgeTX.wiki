# APMon — Installation and telemetry setup / Installation und Telemetrie-Einrichtung

[English](#english) · [Deutsch](#deutsch)

## English

This guide covers **APMon 1.0.0, ArduPilot and ExpressLRS in MAVLink mode**. The reference setup is **EdgeTX 2.12.5 and ExpressLRS 4.1.0**. APMon runs on the radio, reads telemetry and does not change model or flight-controller settings. It is not a flight-readiness check.

### 1. Set up ArduPilot and ExpressLRS

Work on the bench with the propellers removed. Back up your FC parameters before changing them.

1. **Identify the FC port.** Find the ArduPilot `SERIALx` instance for the physical UART connected to the ELRS receiver. Check the FC board's pinout. For a normal full-duplex UART, connect receiver TX to FC RX, receiver RX to FC TX, and use a common ground and the specified receiver supply.
2. **Configure that port for MAVLink 2.** The [ExpressLRS ArduPilot setup guide](https://www.expresslrs.org/software/mavlink/#flight-controller-setup) specifies `SERIALx_PROTOCOL = 2` and `SERIALx_BAUD = 460` (460800 baud). It also recommends `RSSI_TYPE = 5` for RC-protocol RSSI on the FC. That setting is not the source of APMon's `RQly` display.
3. **Set the stream rates for the correct MAVLink channel.** Depending on ArduPilot version, look for `SRn_*` or `MAVn_*` parameters. The stream index `n` is not necessarily the `x` in `SERIALx`. For example, if you have verified that `SERIAL6` maps to stream `SR2` on your FC, change `SR2_*`, not `SR6_*`. The ExpressLRS baseline is **1 Hz** for the stream groups, with **`ADSB`, `PARAMS` and `RAW_CTRL` at `0`**. See the stream table below for the groups most useful to APMon. Save and reboot the FC.
4. **Enable ELRS MAVLink mode.** Confirm transmitter and receiver are bound. With the receiver powered off, open the **ExpressLRS** Lua tool and set **Link Mode → MAVLink**, then power the receiver back on. With ELRS 4.x the receiver's serial protocol follows the link mode automatically. The `1:2` telemetry ratio is normal in MAVLink mode. Use the [ExpressLRS MAVLink guide](https://www.expresslrs.org/software/mavlink/#configuring-elrs-tx-rx-for-mavlink) to check hardware and firmware compatibility.
5. **Test after a cold start without a ground station.** A ground station can request message intervals that disappear after reboot. APMon does not request these messages itself. Check that the expected data also arrive when the ground station is not connected.

| ArduPilot stream group | Useful messages and checks |
| --- | --- |
| `EXTRA1` | `ATTITUDE` for roll, pitch and yaw. This is a good first test because no GPS fix or arming is needed. |
| `EXT_STAT` | `GPS_RAW_INT` for GPS position, speed, course, satellite count and fix type. |
| `POSITION` | `GLOBAL_POSITION_INT` for relative height and vertical speed in the standard ELRS converter. It supplies the relative-height value used when ELRS generates the GPS sensor frame. |
| `EXTRA3` | `BATTERY_STATUS` for the battery readings. Verify the FC battery monitor shows plausible values. In the standard ELRS 4.1.0 converter, only `BATTERY_STATUS` with battery ID `0` is converted to the CRSF battery frame. |

The stream groups can contain additional messages. The table lists the ones that matter for these APMon readings. `HEARTBEAT` and `STATUSTEXT` are separate from the above examples: seeing a flight mode or a warning alone does not prove the streamed attitude, battery or GPS messages are present.

### 2. Discover sensors and install APMon on the radio

1. In EdgeTX, open **the intended model → Telemetry → Discover new sensors** while the FC and receiver are powered and linked. Wait for the sensors to appear, then stop discovery. Look for live `RQly`, `FM`, `Roll`, `Ptch` and battery data before opening APMon. Move the aircraft slightly on the bench to see whether `Roll` and `Ptch` update.
2. Download [APMon-SW.zip or APMon-COLOR.zip](https://github.com/christianbaun/APMon-EdgeTX/releases/latest) from GitHub. Use SW for supported monochrome radios and COLOR for supported color radios. Back up a customized `/SCRIPTS/APMON/config.lua` before updating. Extract the complete ZIP **directly into the SD-card root**, not into an extra package folder. Remove stale `.luac` files for the APMon modules you updated, safely eject the card and restart the radio.
3. **SW:** In the intended model, open **Model → Display**, set a telemetry screen to **Script → APMon**, then open that telemetry screen. **COLOR:** In **Screen settings → Setup widgets**, add APMon to a zone at least **440 × 252 px**. Open the widget in full screen to use its menu and HUD. With the EdgeTX **App mode** layout on 2.12.5, holding **ENTER** opens the widget in full screen.
4. **Optional SYS → Tools:** The ZIPs on [`main`](https://github.com/christianbaun/APMon-EdgeTX/tree/main) include `/SCRIPTS/TOOLS/APMon.lua`. The original v1.0.0 release downloads do not. With a package that includes it, open **SYS → Tools → APMon** with the intended model active. Use it for bench tests only. EdgeTX suspends other Lua scripts, including Lua mixers, while the tool is open. Use the model's telemetry screen or widget for background monitoring.
5. Open **APMon menu → Telemetry diagnostics → Setup check**. On SW press **ENTER** to open the menu. On COLOR select **Menu** or press **ENTER** from the interactive view. The check shows configured names, detected or accepted sources, and a next step when a reading is missing, invalid or stale.

### 3. Which data APMon uses

ExpressLRS converts selected MAVLink messages into **EdgeTX sensors** and **ArduPilot passthrough** packets. APMon reads those two sources, not the full MAVLink stream. A ground station connected through the ELRS Backpack is a separate consumer.

| Default EdgeTX sensor | Upstream source or unit | Where APMon uses it |
| --- | --- | --- |
| `RxBt`, `Curr`, `Bat%`, `Capa` | `BATTERY_STATUS` → V, A, %, mAh | Dashboard and battery readouts. Voltage and current on HUD. The armed summary uses minimum voltage, peak current and the change in consumed mAh. Verify that `RxBt` is flight-pack voltage and not the receiver/BEC supply. |
| `FM` | `HEARTBEAT` → flight-mode text | Dashboard. The mode text is not the APMon source of confirmed armed state. |
| `RQly` | ELRS RC link quality, % | Dashboard, HUD, diagnostics and minimum link quality in the armed summary. It is not a measure of FC telemetry completeness. |
| `Roll`, `Ptch`, `Yaw` | `ATTITUDE` → CRSF radians, converted by APMon to degrees | Flight data. Roll and pitch drive the HUD. Yaw describes aircraft heading, not GPS course. |
| `GPS`, `Sats`, `GSpd`, `Hdg` | `GPS_RAW_INT` → coordinates, count, km/h, course in degrees | GPS details and related dashboard/HUD readings. Coordinates and satellite count alone do not confirm a fix. `Hdg` is GPS course over ground. |
| `Alt`, `GAlt`, `VSpd` | Altitude in m, climb in m/s. Under standard ELRS 4.1.0 MAVLink, `GAlt` normally uses `GLOBAL_POSITION_INT.relative_alt` | Flight altitude and climb. APMon uses `Alt` first and falls back to `GAlt` for display. Relative altitude in the armed summary is opt-in and must use an independently verified source. |

| Passthrough data | Where APMon uses it |
| --- | --- |
| FC status (`0x5001`) | Confirmed armed/disarmed state, armed markers, armed summary and FC status diagnostics. |
| GPS status (`0x5002`) | Confirmed fix type on the dashboard, HUD, GPS details and setup check. |
| FC text (from MAVLink `STATUSTEXT`) | Message history and latest warning. The last `Using EKF Source Set 1/2/3` message is shown with its age. It does not prove the current EKF source. |

**Adjust mappings only after EdgeTX has live sensors.** Edit `/SCRIPTS/APMON/config.lua` on the SD card. The configuration applies to all models using that card. Copy the sensor name exactly from EdgeTX, check the unit, and compare values with the FC. `names` tries aliases in order. For example, if you renamed the verified flight pack sensor to `FlightBat`:

```lua
voltage = { names = { 'FlightBat', 'RxBt' }, unit = 'V', decimals = 2, min = 0.1 },
```

Keep the fallback only if `RxBt` also represents the flight pack. If a custom attitude source already reports degrees, use `scale = 1` instead of `180 / math.pi` in the affected entries. Restart the radio and check the mapping again. Set `relativeAltitudeSensor = 'GAlt'` only if you have verified that this specific sensor reports height above Home. Some builds put GPS altitude above sea level there instead. Neither altitude is ground clearance. Do not map switch or RC channel positions as confirmed telemetry.

### 4. Troubleshoot missing data

| Symptom | What to check next |
| --- | --- |
| Only link metrics and `FM` are found in EdgeTX | `FM` can come from `HEARTBEAT` alone. Recheck the physical UART, the MAVLink stream-to-port mapping and the saved rates after reboot. Sensor aliases cannot recover messages EdgeTX never receives. |
| No `Roll` or `Ptch` despite repeating discovery | If you have an ELRS Backpack link, look for `ATTITUDE` in the ground station's MAVLink Inspector **over ELRS**. A direct FC USB connection uses a different path. If `ATTITUDE` is present over ELRS but missing from EdgeTX, investigate ELRS-to-EdgeTX conversion or delivery. If values appear only with the ground station connected, recheck the persistent stream settings. |
| EdgeTX shows a live sensor but APMon shows `--` | Use the setup check first, then verify the exact label, unit and validity of that sensor in the mapping. |
| Standard sensors work but confirmed FC status, fix type or FC messages are missing | Verify ELRS 4.1.0 MAVLink passthrough and close tools or scripts that also consume the CRSF Lua queue, such as the ELRS configuration tool or Yaapu. For GPS, check the FC reports a fix before expecting one on the radio. |

For feedback, include radio model, EdgeTX version, ELRS TX/RX versions, ArduPilot version, FC UART and the names of the sensors EdgeTX discovered. Do not include GPS coordinates. A local APMon diagnostic report can also help. FC message text is optional and may contain location data.

## Deutsch

Diese Anleitung gilt für **APMon 1.0.0 mit ArduPilot und ExpressLRS im MAVLink-Modus**. Referenz sind **EdgeTX 2.12.5 und ExpressLRS 4.1.0**. APMon liest Telemetrie direkt auf dem Sender und ändert keine Modell- oder FC-Einstellungen. Es ist keine Flugfreigabe.

### 1. ArduPilot und ExpressLRS einrichten

Am Boden mit abgenommenen Propellern arbeiten. Vor Änderungen die FC-Parameter sichern.

1. **FC-Anschluss identifizieren.** In der Pinbelegung des Flight Controllers nachsehen, welcher `SERIALx`-Port zum UART des ELRS-Empfängers gehört. Bei einem normalen Vollduplex-UART Empfänger-TX mit FC-RX und Empfänger-RX mit FC-TX verbinden. Gemeinsame Masse und die für den Empfänger vorgeschriebene Versorgung verwenden.
2. **Den Port auf MAVLink 2 stellen.** Die [ExpressLRS-Anleitung für ArduPilot](https://www.expresslrs.org/software/mavlink/#flight-controller-setup) nennt `SERIALx_PROTOCOL = 2` und `SERIALx_BAUD = 460` (460800 Baud). `RSSI_TYPE = 5` ist die Empfehlung für RC-Protokoll-RSSI am FC, aber nicht die Quelle für `RQly` in APMon.
3. **Die Senderaten für den richtigen MAVLink-Kanal setzen.** Je nach ArduPilot-Version heißen die Parameter `SRn_*` oder `MAVn_*`. Der Stream-Index `n` muss nicht dem `x` in `SERIALx` entsprechen. Beispiel: Wenn `SERIAL6` bei deinem FC nachweislich dem Stream `SR2` zugeordnet ist, `SR2_*` ändern, nicht `SR6_*`. ExpressLRS empfiehlt **1 Hz** für die Streamgruppen, außer **`ADSB`, `PARAMS` und `RAW_CTRL` mit `0`**. Die für APMon wichtigen Gruppen stehen unten. Parameter speichern und den FC neu starten.
4. **ELRS-MAVLink-Modus aktivieren.** Prüfen, ob Sender und Empfänger gebunden sind. Bei ausgeschaltetem Empfänger im **ExpressLRS**-Lua-Tool **Link Mode → MAVLink** wählen und den Empfänger wieder einschalten. Bei ELRS 4.x folgt das serielle Empfängerprotokoll automatisch dem Link-Modus. Die Telemetriequote `1:2` ist in diesem Modus normal. Zur Hardware- und Firmware-Kompatibilität siehe [ExpressLRS-MAVLink-Anleitung](https://www.expresslrs.org/software/mavlink/#configuring-elrs-tx-rx-for-mavlink).
5. **Nach einem Neustart ohne Bodenstation testen.** Eine Bodenstation kann Nachrichtenintervalle anfordern, die nach einem Neustart nicht mehr gelten. APMon fordert selbst keine Nachrichtenraten an. Die erwarteten Daten sollten auch ohne verbundene Bodenstation ankommen.

| ArduPilot-Streamgruppe | Relevante Nachrichten und Prüfungen |
| --- | --- |
| `EXTRA1` | `ATTITUDE` für Roll, Nick und Gier. Gut als erster Test, weil weder GPS-Fix noch Armen nötig sind. |
| `EXT_STAT` | `GPS_RAW_INT` für Position, GPS-Tempo, GPS-Kurs, Satellitenzahl und Fixtyp. |
| `POSITION` | `GLOBAL_POSITION_INT` für relative Höhe und Vertikalgeschwindigkeit im Standardkonverter. Daraus übernimmt ELRS die relative Höhe beim Erzeugen des GPS-Sensorpakets. |
| `EXTRA3` | `BATTERY_STATUS` für Akkudaten. Am FC prüfen, ob der Akkumonitor plausible Werte liefert. Der Standardkonverter in ELRS 4.1.0 setzt nur `BATTERY_STATUS` mit Akku-ID `0` in ein CRSF-Akkupaket um. |

Die Gruppen können weitere Nachrichten enthalten. Die Tabelle nennt die für diese APMon-Werte relevanten Nachrichten. `HEARTBEAT` und `STATUSTEXT` sind davon zu unterscheiden: Sichtbarer Flugmodus oder FC-Text allein bestätigen nicht, dass auch Fluglage, Akku und GPS übertragen werden.

### 2. Sensoren suchen und APMon auf dem Sender installieren

1. In EdgeTX das **gewünschte Modell → Telemetrie → Neue Sensoren suchen** öffnen, während FC und Empfänger mit Strom versorgt und verbunden sind. Nach der Erkennung die Suche beenden. Zuerst nach aktuellen Daten für `RQly`, `FM`, `Roll`, `Ptch` und Akku suchen. Das Modell am Boden leicht neigen und prüfen, ob sich `Roll` und `Ptch` ändern.
2. [APMon-SW.zip oder APMon-COLOR.zip](https://github.com/christianbaun/APMon-EdgeTX/releases/latest) von GitHub laden. SW ist für unterstützte Schwarzweißsender, COLOR für unterstützte Farbsender. Eine angepasste `/SCRIPTS/APMON/config.lua` vor dem Update sichern. Das vollständige ZIP **direkt ins Stammverzeichnis der SD-Karte** entpacken, ohne zusätzlichen Paketordner. Alte `.luac`-Dateien der aktualisierten APMon-Module entfernen, die Karte auswerfen und den Sender neu starten.
3. **SW:** Unter **Modell → Anzeige/Display** einen Telemetriebildschirm auf **Script → APMon** setzen und diesen öffnen. **COLOR:** Unter **Bildschirmeinstellungen → Widgets einrichten** APMon einer Zone mit mindestens **440 × 252 px** zuweisen. Das Widget für Menü und HUD im Vollbild öffnen. Im EdgeTX-Layout **App mode** reicht unter 2.12.5 ein langer Druck auf **ENTER**.
4. **Optional SYS → Tools:** Die ZIPs auf [`main`](https://github.com/christianbaun/APMon-EdgeTX/tree/main) enthalten `/SCRIPTS/TOOLS/APMon.lua`. In den ursprünglichen v1.0.0-Release-Downloads fehlt die Datei. Mit einem Paket, das sie enthält, bei aktivem Modell **SYS → Tools → APMon** öffnen. Nur für Bodentests nutzen. EdgeTX setzt dabei andere Lua-Skripte einschließlich Lua-Mischerskripten aus. Für Hintergrundüberwachung die Telemetrieseite des Modells bzw. das Widget verwenden.
5. **APMon-Menü → Telemetrie-Diagnose → Einrichtungscheck** öffnen. Auf SW das Menü mit **ENTER** öffnen, auf COLOR in der interaktiven Ansicht über **Menü** oder **ENTER**. Der Check zeigt konfigurierte Namen, erkannte oder akzeptierte Quellen und Hinweise bei fehlenden, ungültigen oder veralteten Werten.

### 3. Welche Daten APMon nutzt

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

### 4. Fehlende Daten eingrenzen

| Symptom | Nächster Schritt |
| --- | --- |
| EdgeTX findet nur Funkwerte und `FM` | `FM` kann allein aus `HEARTBEAT` kommen. Tatsächlichen UART, Zuordnung zwischen Port und MAVLink-Stream und gespeicherte Raten nach dem Neustart prüfen. APMon-Aliasse ersetzen keine fehlenden Daten in EdgeTX. |
| Kein `Roll` oder `Ptch` trotz erneuter Sensorsuche | Falls verfügbar, im MAVLink Inspector der Bodenstation **über den ELRS-Backpack** nach `ATTITUDE` schauen. USB direkt am FC ist ein anderer Datenpfad. Kommt `ATTITUDE` über ELRS an, aber nicht als Sensor in EdgeTX, die ELRS-Konvertierung bzw. Übertragung an EdgeTX prüfen. Erscheinen die Werte nur mit Bodenstation, die dauerhaft gespeicherten Senderaten überprüfen. |
| EdgeTX zeigt einen aktuellen Sensor, APMon aber `--` | Einrichtungscheck öffnen und anschließend Namen, Einheit und Gültigkeit der Quelle in der Zuordnung prüfen. |
| Normale Sensoren funktionieren, aber bestätigter Armed-Status, Fixtyp oder FC-Meldungen fehlen | ELRS 4.1.0 im MAVLink-Modus und Passthrough prüfen. Andere Verbraucher der CRSF-Lua-Warteschlange beenden, etwa das ELRS-Konfigurationstool oder Yaapu. Für GPS zuerst prüfen, ob der FC einen Fix meldet. |

Für Rückmeldungen helfen Sendermodell, EdgeTX-Version, ELRS-TX-/RX-Versionen, ArduPilot-Version, FC-UART und die von EdgeTX gefundenen Sensornamen. GPS-Koordinaten bitte nicht mitschicken. Ein lokaler APMon-Diagnosebericht kann ebenfalls helfen. FC-Klartext ist dort optional und kann Standortdaten enthalten.

---

[APMon repository / Repository](https://github.com/christianbaun/APMon-EdgeTX) · [Default sensor mapping / Standard-Sensorzuordnung](https://github.com/christianbaun/APMon-EdgeTX/blob/v1.0.0/SD/SCRIPTS/APMON/config.lua) · [ExpressLRS MAVLink guide / MAVLink-Anleitung](https://www.expresslrs.org/software/mavlink/)
