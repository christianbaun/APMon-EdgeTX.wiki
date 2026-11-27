# Quick start on the radio

[Wiki home](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [Deutsch](https://github.com/christianbaun/APMon-EdgeTX/wiki/Schnellstart-DE)

## Install and open APMon

1. Download the [latest published release](https://github.com/christianbaun/APMon-EdgeTX/releases/latest). Pick **APMon-SW.zip** for a supported 128 × 64 monochrome radio or **APMon-COLOR.zip** for a supported color radio. APMon targets EdgeTX 2.x with the Lua LCD API.
2. Use USB storage mode or an SD-card reader. Back up any customized `config.lua`, then extract the entire ZIP directly into the SD-card root. Merge directories without adding a containing ZIP folder. When updating, remove old `.luac` files belonging to updated APMon scripts, eject the card safely and restart the radio.
3. Open the desired model:
   - **SW:** **Model → Display → Screen → Script → APMon**, then open the telemetry view.
   - **COLOR:** **Screen settings → Setup widgets**. Add APMon to a zone at least 440 × 252 px. Open the widget full screen for interaction. On EdgeTX 2.12.5, holding **ENTER** on a screen using **App mode** opens the widget in full screen.
   - **SYS → Tools:** select **APMon** if the package includes `/SCRIPTS/TOOLS/APMon.lua`. This is a separate session for bench use. EdgeTX suspends other Lua scripts, including Lua mixers, while the tool is running. For background monitoring use the model's display or widget.

| SYS → Tools on the RadioMaster Zorro | Flight controller selection on the GX15 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-zorro-tools-en-2026-11-25-112609.png" width="384" alt="EdgeTX Tools list with APMon selected"> | ![Betaflight selected in the APMon flight controller menu on the GX15](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-fc-profile-betaflight-en-v1.1.0-2026-11-26-214113.png) |

## Choose the telemetry path

- [**ArduPilot + ELRS MAVLink**](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-and-Telemetry-EN): use the **ArduPilot** profile, the default. Configure the FC serial port and MAVLink stream rates. The complete profile also uses selected ArduPilot passthrough.
- [**Betaflight + ELRS CRSF**](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-EN): configure CRSF telemetry on the FC and select **Normal** in ExpressLRS. Choose the **Betaflight** profile. Confirmed armed state, FC messages, the armed summary and EKF history are not available in this profile.

In APMon 1.1.0 or later, open **APMon → Flight Controller** to select the profile. The asterisk marks the active choice. The choice belongs to the active EdgeTX model and does not change the link mode or write FC parameters.

## Check a first reading

With the propellers removed and the FC and receiver powered, open **Model → Telemetry → Discover new sensors**. Check that `RxBt` shows the expected battery voltage and `Roll` and `Ptch` change when the model is tilted. Neither check needs a GPS fix or arming. Open **APMon → Telemetry diagnostics → Setup check**. In APMon 1.2.0 and later, **1/9** shows the active profile, a finding and the suggested **Next step**. In earlier versions start with the detailed checks or **Sensors**.

If EdgeTX only sees link readings or APMon shows `--`, go to [Troubleshooting by symptom](https://github.com/christianbaun/APMon-EdgeTX/wiki/Troubleshooting-EN).
