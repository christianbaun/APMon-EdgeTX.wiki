# Sensor reference

[Wiki home](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [Deutsch](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensorreferenz-DE)

Both profiles read discovered EdgeTX sensors. [ArduPilot + ELRS MAVLink](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-and-Telemetry-EN) also reads selected ArduPilot passthrough. [Betaflight + ELRS CRSF](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-EN) does not. Values depend on the FC, receiver, firmware and telemetry configuration.

| Default source | Unit or content | APMon use |
| --- | --- | --- |
| `RxBt` / `Curr` | V / A | Battery voltage and current on the dashboard and HUD. Check that `RxBt` is the intended battery source, not BEC or receiver voltage. Betaflight can report pack voltage or mean cell voltage. [Choose the type in APMon](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-EN#3-interpret-the-readings). |
| `Bat%` / `Capa` | % / consumed mAh | Percentage reported by the FC and charge used. APMon does not estimate percentage from voltage. |
| `RQly` | % | RC link quality. It does not indicate that FC telemetry works. |
| `FM` | mode text | Displayed flight mode. Betaflight abbreviations are translated in its profile. Neither the mode nor a switch position confirms armed state. |
| `Roll` / `Ptch` / `Yaw` | CRSF radians, displayed in degrees | Flight attitude. Roll and pitch drive the HUD. The default Betaflight `Ptch` mapping applies `betaflightScale = -1`. Yaw is not GPS course. |
| `Alt` / `GAlt` / `VSpd` | m / m / m/s | Display altitude and climb. `GAlt` is the display fallback if `Alt` is missing. Verify the altitude reference independently. The ArduPilot armed summary uses only a separately mapped height-above-Home source. |
| `GPS` / `Sats` | latitude and longitude / count | Coordinates and satellite count. Coordinates are shown as live only with a verified fix. Betaflight can show a fresh satellite count independently of fix confirmation. |
| `GSpd` / `Hdg` | km/h / degrees | Ground speed and GPS course over ground. They do not measure aircraft heading or confirm a fix by themselves. |

**ArduPilot passthrough** carries confirmed FC status (`0x5001`), GPS fix type (`0x5002`) and FC text. Confirmed status is used for the armed summary and markers. The displayed EKF source is the last matching FC message, not a continuous measurement. For the supported ArduPilot MAVLink setup, see the [setup guide](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-and-Telemetry-EN).

## Map or diagnose a source

1. Discover and verify the sensor in EdgeTX before editing APMon. Look up its exact label and expected unit.
2. Back up `/SCRIPTS/APMON/config.lua`. Enter aliases under `names` in lookup order. Use `scale` for conversion only if you know the source unit. Configuration is shared across models on the SD card. The choice of flight controller profile is stored per model.
3. Open **Telemetry diagnostics → Setup check** or **Sensors**. **Not found** means no configured name was discovered. **Invalid** means the value did not pass validation. **Stale** means EdgeTX no longer considers it current. **Unknown** means the API did not confirm currentness. **Unavailable** may be expected for a feature outside the active profile.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-sensors-07-12-en-v1.1.0-2026-11-26-214057.png" width="480" alt="GX15 sensor list showing names, values and validity">

See the [default configuration](https://github.com/christianbaun/APMon-EdgeTX/blob/main/SD/SCRIPTS/APMON/config.lua) and [troubleshooting by symptom](https://github.com/christianbaun/APMon-EdgeTX/wiki/Troubleshooting-EN).
