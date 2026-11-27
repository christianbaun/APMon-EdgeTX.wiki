# Troubleshooting by symptom

[Wiki home](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [Deutsch](https://github.com/christianbaun/APMon-EdgeTX/wiki/Fehlersuche-DE)

Start at **APMon → Telemetry diagnostics → Setup check**. In APMon 1.2.0 and later, **1/9** shows the active profile, the first relevant finding and a **Next step**. The eight detail pages identify configured names, accepted sources and missing, invalid or stale values. A finding narrows down what to check. It neither diagnoses wiring nor confirms flight readiness.

| What you see | What to check next |
| --- | --- |
| No current readings | Check the active EdgeTX model, FC and receiver power, and the radio link. Run **Model → Telemetry → Discover new sensors** with the model on the bench and the propellers removed. |
| Only LQ, RSSI or other link readings | The receiver sends link data independently of the FC. Check whether EdgeTX finds `FM`, `RxBt`, `Roll` or `Ptch`. If none appear, check the FC-to-receiver connection and the settings for [ArduPilot MAVLink](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-and-Telemetry-EN) or [Betaflight CRSF](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-EN). |
| EdgeTX has a live value, but APMon displays `--` | Open **Sensors** and the relevant detailed setup check. Confirm the exact EdgeTX sensor name, unit and freshness. Check aliases in `/SCRIPTS/APMON/config.lua`. Discovering a source name does not guarantee an accepted value. |
| One source is missing, but other readings are valid | Check the affected source. In the [TX15 diagnostics](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-tx15-diagnostics-en-v1.2.0-2026-11-27-123958.png), `Alt` is not found even though the ArduPilot FC status is valid. **15/16** describes this setup and is not a required minimum. |
| HUD has no attitude or shows HOLD | Check `Roll` and `Ptch` individually. Move the model only on the bench with propellers removed. A GPS fix is not required. **HOLD** means the last complete attitude is frozen, even if voltage and link quality still update. |
| GPS sensor is valid but no position is shown | Coordinates and satellite count do not confirm a fix. With ArduPilot, check the FC's GPS status and passthrough. With Betaflight, the ordinary CRSF sensors may not provide a verified fix source. Without a separately verified source, leave the position unconfirmed. |
| FC status is missing or stale in ArduPilot | Check APMon's **ArduPilot** profile, ELRS MAVLink and ArduPilot passthrough. Test again after reboot without a ground station connected. Close other raw CRSF readers such as Yaapu or the ELRS configuration tool while testing. |
| FC status, FC text or armed summary is unavailable in Betaflight | This is expected. The profile reads standard sensors and does not derive armed state or FC messages from mode text or switches. |

Two examples from **APMon 1.2.0**: the GX15 in COLOR and the GX12 in SW. The Betaflight example has no accepted FC sensor readings yet. The ArduPilot example has basic readings, which is not a flight-readiness check.

| GX15 Betaflight: check the EdgeTX sensor list | GX12 ArduPilot: basic readings available |
| --- | --- |
| ![Betaflight setup check with no FC sensor readings and a hint to check the EdgeTX sensor list](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-gx15-setup-check-next-step-betaflight-en-v1.2.0-2026-11-27-120319.png) | <img src="https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-setup-check-next-step-ardupilot-en-v1.2.0-2026-11-27-121736.png" width="384" alt="GX12 ArduPilot setup check with basic readings available and a hint to check details as needed"> |

The radio's **Telemetry** page is the dividing line: if a current FC value is missing there, changing APMon aliases will not recover it. If the value is present there, use the [sensor reference](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensor-Reference-EN) to check how APMon interprets it.

For support, include the sender model, EdgeTX/APMon versions, ELRS TX/RX versions, FC firmware, link mode and the names of the sensors that appear. Use a local diagnostic report only after confirming the export. It omits numeric sensor readings and GPS coordinates from sensors. With ArduPilot, include FC text only if you explicitly choose it and review it for location data. Do not attach screenshots with unmasked coordinates.
