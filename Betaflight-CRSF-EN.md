# Betaflight + ExpressLRS over CRSF

[Wiki home](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [Deutsch](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-DE)

APMon reads Betaflight's CRSF sensors from EdgeTX. The tested path uses a UART-connected ELRS receiver and **Normal** link mode, not MAVLink. Basic battery, flight mode and attitude readings were bench-tested on the RadioMaster GX12 and GX15 with APMon 1.1.0.

## 1. Configure the flight controller and receiver

1. Back up the FC settings and remove the propellers. Use a Betaflight build with **CRSF** support. If the Firmware Flasher was set to MAVLink only, CRSF may not be present in the installed build.
2. For an external UART receiver, enable **Serial RX** on the UART marked by the actual wiring in **Ports**. In **Receiver**, select **Serial (via UART) → CRSF**, enable **Telemetry**, and save. Do not select a separate **Telemetry Output** on that UART for normal CRSF. See the [ExpressLRS FC setup guide](https://www.expresslrs.org/quick-start/receivers/configuring-fc/).
3. Set **Link Mode → Normal** in the ExpressLRS tool. Verify the receiver UART is set to **CRSF** and **Telem Ratio** is not **Off**. `1:2` in the screenshot is a test setting, not an APMon requirement.

<img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-elrs-normal-en-2026-11-26-210630.png" width="384" alt="ExpressLRS on GX12 showing Normal link mode and telemetry ratio 1:2">

## 2. Discover sensors and select the profile

On the intended EdgeTX model, open **Model → Telemetry → Discover new sensors**. With FC and receiver powered, look for `FM`, `RxBt`, `Roll` and `Ptch`. Tilt the model on the bench and verify that the attitude readings move. If just `RQly` and other radio-link values appear, start with the [telemetry troubleshooting guide](https://github.com/christianbaun/APMon-EdgeTX/wiki/Troubleshooting-EN).

| EdgeTX: battery sources on GX12 | EdgeTX: attitude and flight mode on GX12 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-telemetry-battery-en-2026-11-26-210647.png" width="384" alt="EdgeTX with RxBt, Curr, Capa and battery percentage"> | <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-gx12-telemetry-attitude-en-2026-11-26-210651.png" width="384" alt="EdgeTX with Ptch, Roll, Yaw and flight mode"> |

[Install APMon](https://github.com/christianbaun/APMon-EdgeTX/wiki/Quick-Start-EN), then select **APMon → Flight Controller → Betaflight**. Examples: [profile selection on GX15](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-fc-profile-betaflight-en-v1.1.0-2026-11-26-214113.png) and [on GX12](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-sw-gx12-fc-profile-betaflight-en-v1.1.0-2026-11-26-210728.png).

## 3. Interpret the readings

**Battery voltage:** Check `get report_cell_voltage` in the Betaflight Configurator CLI, then open **APMon → Menu → Battery**, below **Flight Controller**. In 1.4.1, choose **Pack voltage from FC** for `OFF` or **Cell average from FC** for `ON`. SW shows shorter **FC:** labels. With a reported cell average, APMon shows **No calculation needed**. With pack voltage, an optional cell count gives a calculated preview, not a cell measurement. **Save** applies the choice to the active EdgeTX model. 3S previews: [GX12 SW (1.4.1)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-battery-setup-betaflight-3s-preview-en-v1.4.1-2026-11-30-122536.png) · [TX15 COLOR (1.4.1)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-tx15-battery-setup-betaflight-3s-preview-en-v1.4.1-2026-11-30-122846.png).

If **Cell average from FC** is selected and the source reports more than **5 V**, APMon suggests checking the source and `report_cell_voltage`. It neither changes the reading nor switches the selected type. This is a plausibility check, not a battery warning.

- **Battery and link:** voltage, current, reported percentage, consumed mAh and link quality when the FC and ELRS provide them. LQ alone does not prove FC telemetry.
- **Flight data and HUD:** `STAB` and `ANGL` appear as **ANGLE**, `HOR` as **HORIZON**, `WAIT` as **GPS WAIT** and `!FS!` as **FAILSAFE**. Standard Betaflight `Ptch` uses `betaflightScale = -1` in the default config. Merge that setting if you restore a custom config that uses standard `Ptch`. Verify the horizon moves in the expected direction. **HOLD** indicates an attitude that is no longer live.
- **GPS and height:** see the [sensor reference](https://github.com/christianbaun/APMon-EdgeTX/wiki/Sensor-Reference-EN). GPS speed and satellite count can be available without a verified fix. APMon needs a separately mapped, verified fix source to present coordinates as a live position. Neither `GPS WAIT` nor `GAlt` establishes a fix or height above Home.
- **ArduPilot-only features:** APMon does not derive armed state from `FM`, a switch or an RC channel. Confirmed armed state, FC messages, EKF history and the armed summary are unavailable. The setup check and a confirmed local sensor-status report still work.

COLOR examples: [TX15 dashboard in APMon 1.3.1](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-color-tx15-overview-betaflight-gps-wait-en-v1.3.1-2026-11-27-160602.png), [GX15 HUD](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-hud-level-en-v1.1.0-2026-11-26-214039.png) and [GX15 diagnostics](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-diagnostics-en-v1.1.0-2026-11-26-214052.png). The diagnostics show **14/16 valid sources** in that setup, not a required minimum.

On the GX12 with APMon 1.3.0, the [setup check shows **Basic readings available**](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-setup-check-next-step-betaflight-en-v1.3.0-2026-11-27-150120.png). The tip about a verified fix applies only if you want live GPS in APMon.
The [GX12 telemetry diagnostics](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-diagnostics-betaflight-en-v1.3.0-2026-11-27-151030.png) group FC status and text under **Only with ArduPilot**. This is a profile limit, not a telemetry fault. The [GX12 flight page in 1.3.1 (German)](https://raw.githubusercontent.com/wiki/christianbaun/APMon-EdgeTX/images/apmon-sw-gx12-flight-betaflight-no-gps-fix-de-v1.3.1-2026-11-27-160154.png) labels speed as `GPS km/h`. Without a verified fix, it shows `--` for both speed and `GAlt`, while the sensor list still shows the reported values.
