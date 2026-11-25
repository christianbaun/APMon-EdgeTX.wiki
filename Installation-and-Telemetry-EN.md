# APMon — Installation and telemetry setup

[Deutsch](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-und-Telemetrie-DE)

This guide covers **APMon 1.0.0, ArduPilot and ExpressLRS in MAVLink mode**. The reference setup is **EdgeTX 2.12.5 and ExpressLRS 4.1.0**. APMon runs on the radio, reads telemetry and does not change model or flight-controller settings. It is not a flight-readiness check.

## 1. Set up ArduPilot and ExpressLRS

Work on the bench with the propellers removed. Back up your FC parameters before changing them.

1. **Identify the FC port.** Find the ArduPilot `SERIALx` instance for the physical UART connected to the ELRS receiver. Check the FC board's pinout. For a normal full-duplex UART, connect receiver TX to FC RX, receiver RX to FC TX, and use a common ground and the specified receiver supply.
2. **Configure that port for MAVLink 2.** The [ExpressLRS ArduPilot setup guide](https://www.expresslrs.org/software/mavlink/#flight-controller-setup) specifies `SERIALx_PROTOCOL = 2` and `SERIALx_BAUD = 460` (460800 baud). It also recommends `RSSI_TYPE = 5` for RC-protocol RSSI on the FC. That setting is not the source of APMon's `RQly` display.
3. **Set the stream rates for the correct MAVLink channel.** Depending on ArduPilot version, look for `SRn_*` or `MAVn_*` parameters. The stream index `n` is not necessarily the `x` in `SERIALx`. For example, if you have verified that `SERIAL6` maps to stream `SR2` on your FC, change `SR2_*`, not `SR6_*`. The ExpressLRS baseline is **1 Hz** for the stream groups, with **`ADSB`, `PARAMS` and `RAW_CTRL` at `0`**. See the stream table below for the groups most useful to APMon. Save and reboot the FC.
4. **Enable ELRS MAVLink mode.** Confirm transmitter and receiver are bound. With the receiver powered off, open the **ExpressLRS** Lua tool and set **Link Mode → MAVLink**, then power the receiver back on. With ELRS 4.x the receiver's serial protocol follows the link mode automatically. The `1:2` telemetry ratio is normal in MAVLink mode. Use the [ExpressLRS MAVLink guide](https://www.expresslrs.org/software/mavlink/#configuring-elrs-tx-rx-for-mavlink) to check hardware and firmware compatibility.
5. **Test after a cold start without a ground station.** A ground station can request message intervals that disappear after reboot. APMon does not request these messages itself. Check that the expected data also arrive when the ground station is not connected.

**Radio example: ELRS Lua on a RadioMaster Zorro.** Look for **Link Mode: MAVLink** and **Telem Ratio: 1:2**. The other settings in this example are not requirements for APMon.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/zorro-elrs-mavlink.png" width="384" alt="ExpressLRS Lua on a Zorro showing Link Mode MAVLink and telemetry ratio 1:2">

| ArduPilot stream group | Useful messages and checks |
| --- | --- |
| `EXTRA1` | `ATTITUDE` for roll, pitch and yaw. This is a good first test because no GPS fix or arming is needed. |
| `EXT_STAT` | `GPS_RAW_INT` for GPS position, speed, course, satellite count and fix type. |
| `POSITION` | `GLOBAL_POSITION_INT` for relative height and vertical speed in the standard ELRS converter. It supplies the relative-height value used when ELRS generates the GPS sensor frame. |
| `EXTRA3` | `BATTERY_STATUS` for the battery readings. Verify the FC battery monitor shows plausible values. In the standard ELRS 4.1.0 converter, only `BATTERY_STATUS` with battery ID `0` is converted to the CRSF battery frame. |

The stream groups can contain additional messages. The table lists the ones that matter for these APMon readings. `HEARTBEAT` and `STATUSTEXT` are separate from the above examples: seeing a flight mode or a warning alone does not prove the streamed attitude, battery or GPS messages are present.

## 2. Discover sensors and install APMon on the radio

1. In EdgeTX, open **the intended model → Telemetry → Discover new sensors** while the FC and receiver are powered and linked. Wait for the sensors to appear, then stop discovery. Look for live `RQly`, `FM`, `Roll`, `Ptch` and battery data before opening APMon. Move the aircraft slightly on the bench to see whether `Roll` and `Ptch` update.
2. Download [APMon-SW.zip or APMon-COLOR.zip](https://github.com/christianbaun/APMon-EdgeTX/releases/latest) from GitHub. Use SW for supported monochrome radios and COLOR for supported color radios. Back up a customized `/SCRIPTS/APMON/config.lua` before updating. Extract the complete ZIP **directly into the SD-card root**, not into an extra package folder. Remove stale `.luac` files for the APMon modules you updated, safely eject the card and restart the radio.
3. **SW:** In the intended model, open **Model → Display**, set a telemetry screen to **Script → APMon**, then open that telemetry screen. **COLOR:** In **Screen settings → Setup widgets**, add APMon to a zone at least **440 × 252 px**. Open the widget in full screen to use its menu and HUD. With the EdgeTX **App mode** layout on 2.12.5, holding **ENTER** opens the widget in full screen.
4. **Optional SYS → Tools:** The ZIPs on [`main`](https://github.com/christianbaun/APMon-EdgeTX/tree/main) include `/SCRIPTS/TOOLS/APMon.lua`. The original v1.0.0 release downloads do not. With a package that includes it, open **SYS → Tools → APMon** with the intended model active. Use it for bench tests only. EdgeTX suspends other Lua scripts, including Lua mixers, while the tool is open. Use the model's telemetry screen or widget for background monitoring.
5. Open **APMon menu → Telemetry diagnostics → Setup check**. On SW press **ENTER** to open the menu. On COLOR select **Menu** or press **ENTER** from the interactive view. The check shows configured names, detected or accepted sources, and a next step when a reading is missing, invalid or stale.

**Successful discovery on the RadioMaster Zorro.** The EdgeTX list now shows `Ptch` and `Roll` in radians and battery data as `RxBt`, `Curr`, `Capa` and `Bat%`. Select **Stop** after discovery. In this capture `Sats` is `0`, so a GPS fix is not expected yet.

| Attitude sensors | Battery sensors |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-telemetry-attitude-en-2026-11-25-203549.png" width="384" alt="EdgeTX telemetry on the Zorro showing Ptch and Roll in radians"> | <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-telemetry-discovery-en-2026-11-25-203559.png" width="384" alt="EdgeTX discovery on the Zorro showing RxBt, Curr, Capa and Bat percent"> |

[Optional launch from SYS → Tools on the RadioMaster Zorro](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/edgetx-sw-zorro-tools-en-2026-11-25-112609.png).

**Setup check examples (APMon v0.9.0).** These two radios are receiving GPS status from ELRS, but only the GX12 has a 3D fix. The GX15 reports **No fix** and suggests waiting. The page numbers and layout can differ in v1.0.0.

| GX12 (SW): 3D fix | GX15 (COLOR): waiting for a fix |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-sw-gx12-setup-check-en-v0.9.0-2026-11-23-091740.png" width="384" alt="GX12 setup check showing a 3D fix from ELRS MAVLink"> | ![GX15 setup check showing No fix and advising the user to wait](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-color-gx15-setup-check-en-v0.9.0-2026-11-23-091150.png) |

**Setup check on the RadioMaster Zorro (APMon v1.0.0).** Here APMon shows `RQly` as both the configured name and the accepted live source.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-zorro-setup-check-rc-link-en-v1.0.0-2026-11-25-204226.png" width="384" alt="Zorro setup check showing configured and accepted source RQly">

## 3. Which data APMon uses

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

**Check what APMon accepts:** Open **Telemetry diagnostics → Sensors**. In this example on the TX16S MK3 (APMon v0.9.0), APMon shows the actual sensor names and marks `Roll`, `Ptch` and other sources as **Valid**. This is the APMon view, not EdgeTX's sensor discovery screen.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.0.0/images/screenshots/apmon-color-tx16s-mk3-sensors-en-v0.9.0-2026-11-23-092255.png" width="580" alt="APMon sensor list on the TX16S MK3 with valid Roll, Ptch and other sources">

## 4. Troubleshoot missing data

| Symptom | What to check next |
| --- | --- |
| Only link metrics and `FM` are found in EdgeTX | `FM` can come from `HEARTBEAT` alone. Recheck the physical UART, the MAVLink stream-to-port mapping and the saved rates after reboot. Sensor aliases cannot recover messages EdgeTX never receives. |
| No `Roll` or `Ptch` despite repeating discovery | If you have an ELRS Backpack link, look for `ATTITUDE` in the ground station's MAVLink Inspector **over ELRS**. A direct FC USB connection uses a different path. If `ATTITUDE` is present over ELRS but missing from EdgeTX, investigate ELRS-to-EdgeTX conversion or delivery. If values appear only with the ground station connected, recheck the persistent stream settings. |
| EdgeTX shows a live sensor but APMon shows `--` | Use the setup check first, then verify the exact label, unit and validity of that sensor in the mapping. |
| Standard sensors work but confirmed FC status, fix type or FC messages are missing | Verify ELRS 4.1.0 MAVLink passthrough and close tools or scripts that also consume the CRSF Lua queue, such as the ELRS configuration tool or Yaapu. For GPS, check the FC reports a fix before expecting one on the radio. |

**Example of incomplete sensor discovery:** On this Zorro, **Stop** indicates that discovery is running, but EdgeTX has found only link metrics and `FM`. Check the FC's stream first rather than changing aliases in APMon.

<img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/zorro-edgetx-partial-discovery.png" width="384" alt="EdgeTX telemetry screen on a Zorro with discovery running and only link metrics and flight mode found">

For feedback, include radio model, EdgeTX version, ELRS TX/RX versions, ArduPilot version, FC UART and the names of the sensors EdgeTX discovered. Do not include GPS coordinates. A local APMon diagnostic report can also help. FC message text is optional and may contain location data.

---

[APMon repository](https://github.com/christianbaun/APMon-EdgeTX) · [Default sensor mapping](https://github.com/christianbaun/APMon-EdgeTX/blob/v1.0.0/SD/SCRIPTS/APMON/config.lua) · [ExpressLRS MAVLink guide](https://www.expresslrs.org/software/mavlink/)
