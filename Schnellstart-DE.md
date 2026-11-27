# Schnellstart am Sender

[Wiki-Startseite](https://github.com/christianbaun/APMon-EdgeTX/wiki) · [English](https://github.com/christianbaun/APMon-EdgeTX/wiki/Quick-Start-EN)

## APMon installieren und öffnen

1. Das [aktuell veröffentlichte Release](https://github.com/christianbaun/APMon-EdgeTX/releases/latest) herunterladen. **APMon-SW.zip** ist für unterstützte Schwarzweißsender mit 128 × 64 Pixeln, **APMon-COLOR.zip** für unterstützte Farbsender. APMon ist für EdgeTX 2.x mit Lua-LCD-API ausgelegt.
2. Den USB-Speichermodus oder einen SD-Kartenleser verwenden. Eine angepasste `config.lua` sichern und dann das ganze ZIP direkt ins Stammverzeichnis der SD-Karte entpacken. Verzeichnisse zusammenführen, keinen zusätzlichen Paketordner anlegen. Bei Updates alte `.luac`-Dateien der aktualisierten APMon-Skripte entfernen, die Karte sicher auswerfen und den Sender neu starten.
3. Das gewünschte Modell öffnen:
   - **SW:** Unter **Modell → Anzeige/Display → Screen → Script → APMon** eine Telemetrieseite belegen und anschließend öffnen.
   - **COLOR:** **Bildschirmeinstellungen → Widgets einrichten** öffnen. APMon einer Zone mit mindestens 440 × 252 Pixeln zuweisen. Für die Bedienung das Widget im Vollbild öffnen. Unter EdgeTX 2.12.5 öffnet ein langer Druck auf **ENTER** das Widget auf einem Bildschirm mit Layout **App mode** im Vollbild.
   - **SYS → Tools:** Wenn das Paket `/SCRIPTS/TOOLS/APMon.lua` enthält, **APMon** in der Liste wählen. Das ist eine separate Sitzung für Bodentests. EdgeTX setzt währenddessen andere Lua-Skripte einschließlich Lua-Mischerskripten aus. Für Hintergrundüberwachung die Telemetrieseite oder das Widget des Modells verwenden.

| SYS → Tools auf der RadioMaster Zorro | Flugcontroller-Auswahl auf der GX15 |
| --- | --- |
| <img src="https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/edgetx-sw-zorro-tools-en-2026-11-25-112609.png" width="384" alt="Englische EdgeTX-Tools-Liste mit ausgewähltem APMon"> | ![Englische Flugcontroller-Auswahl von APMon auf der GX15 mit aktivem Betaflight-Profil](https://raw.githubusercontent.com/christianbaun/APMon-EdgeTX/v1.1.0/images/screenshots/apmon-color-gx15-fc-profile-betaflight-en-v1.1.0-2026-11-26-214113.png) |

## Datenweg wählen

- [**ArduPilot + ELRS MAVLink**](https://github.com/christianbaun/APMon-EdgeTX/wiki/Installation-und-Telemetrie-DE): das Standardprofil **ArduPilot** nutzen. FC-UART und MAVLink-Streams konfigurieren. Vollständige Unterstützung nutzt zusätzlich ausgewähltes ArduPilot-Passthrough.
- [**Betaflight + ELRS-CRSF**](https://github.com/christianbaun/APMon-EdgeTX/wiki/Betaflight-CRSF-DE): CRSF-Telemetrie am FC einrichten, in ExpressLRS **Normal** wählen und in APMon das Profil **Betaflight** einstellen. Bestätigter Armed-Status, FC-Meldungen, Armed-Bilanz und EKF-Verlauf sind hier nicht verfügbar.

Ab APMon 1.1.0 das Profil über **APMon → Flugcontroller** wählen. Ein Sternchen markiert die aktive Auswahl. Sie gilt für das aktuelle EdgeTX-Modell und ändert weder den Link-Modus noch FC-Parameter.

## Erste Werte prüfen

Mit abgenommenen Propellern und eingeschaltetem FC und Empfänger unter **Modell → Telemetrie → Neue Sensoren suchen** prüfen, ob `RxBt` die erwartete Akkuspannung zeigt und sich `Roll` und `Ptch` beim Neigen des Modells ändern. Dafür sind weder GPS-Fix noch Armen nötig. **APMon → Telemetrie-Diagnose → Einrichtungscheck** öffnen. Ab APMon 1.2.0 zeigt **1/9** das Profil, einen Befund und den **nächsten Schritt**. In älteren Versionen die Detailseiten oder **Sensoren** nutzen.

Wenn EdgeTX nur Funkwerte findet oder APMon `--` zeigt, hilft die [Fehlersuche nach Symptomen](https://github.com/christianbaun/APMon-EdgeTX/wiki/Fehlersuche-DE).
