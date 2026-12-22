# gps-mgrs-toolkit

XIAO ESP32-C3 GPS platform built on our `MGRS` library (own repo: https://github.com/ColdBore-RD/mgrs-arduino, published in Library Manager): validation sketches, an MQTT diagnostic publisher and an ESP32-S3-Zero TFT dashboard. **Public repo** (MIT).

## Layout
- `firmware\<sketch>\` one folder per sketch (folder name = `.ino` name): GPS_Basic_Test, GPS_KitchenSink (embedded MGRS) and _v2 (uses the library), MGRS_Test, MGRS_Validation, UTM_Test, GPS_WiFi_Bench_Test (phone page over its own AP, C3 and S3), GPS_MQTT_Diagnostic_ESP32C3, GPS_MQTT_Display_ESP32S3, TFT_Touch_Test_ESP32S3_v1.0.
- `docs\pinouts\` XIAO ESP32-C3 pinout.
- `firmware\GPS_MQTT_Display_ESP32S3\ESP32-S3-Zero_ILI9341_XPT2046_Reference.md` is the canonical TFT/touch wiring reference; other repos link here.

## Build / flash
```powershell
arduino-cli compile --fqbn esp32:esp32:XIAO_ESP32C3 firmware\MGRS_Validation
arduino-cli upload -p COMx --fqbn esp32:esp32:XIAO_ESP32C3 firmware\MGRS_Validation
# display sketches (generic S3 board): --fqbn esp32:esp32:esp32s3:CDCOnBoot=cdc
# XIAO_ESP32S3: no CDCOnBoot option; there "cdc" turns USB serial off
```
Libraries: MGRS, TinyGPSPlus, PubSubClient (MQTT sketches), Adafruit GFX + ILI9341 + XPT2046 (display sketches).

## Rules
- Conversion math changes go in mgrs-arduino, not here. After moving to a new `MGRS` version, run `MGRS_Validation`; every reference string must still match.
- The two MQTT sketches need `secrets.h` (gitignored, never read). Broker/topic notes are in `MQTT_Dashboard_Handoff.md` (gitignored, local only).
- This repo is public. Nothing personal, no broker hostnames, no credentials.

## Hardware
GPS TX -> GPIO20/D7, GPS RX -> GPIO21/D6 on the C3; on the XIAO ESP32-S3 use GPS TX -> GPIO44/D7, GPS RX -> GPIO43/D6. 9600 baud NMEA, shared GND. `GPS_WiFi_Bench_Test` picks the pins by build target.
