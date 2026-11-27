# CrowPanel Firmware

Open-source ESP32-S3 firmware by **DrDroid78** for an Elecrow CrowPanel 1.28-inch round display and rotary input. (Android Companion is currently in beta and is not included here.)

## Fast display path

- Retained LVGL UI objects and incremental changes instead of rebuilding the whole screen.
- GC9A01 display transfers using two DMA buffers and completion-aware flushing.
- Immediate rendering of updated UI state with a 16.667 ms minimum frame interval.
- Incremental, anti-aliased Godwit Light volume scale and nine selectable themes.
- BLE HID/media controls, rotary/touch input and USB CDC integration.

## Latest release

The release contains an application-only ESP32-S3 image from the November 22, 2026 hardware checkpoint. It was flashed and its digest verified on the developer's panel. Faster screen transitions were confirmed qualitatively; exact FPS and end-to-end latency were not measured. The release image was produced from the preceding fast build by updating its splash image; this source snapshot reflects those changes, not a claim of byte-for-byte reproducibility.

The image is intended only for the matching ESP32-S3 hardware and existing compatible partition layout (16 MB flash, 8 MB PSRAM, app0 at 0x10000). It is not a complete flash image. Back up your panel before updating. Do not overwrite bootloader, NVS or partition tables with this application image.

## Build and verify

The GitHub Actions workflow pins Arduino ESP32 3.3.8, LovyanGFX 1.2.26, Adafruit NeoPixel 1.15.1, ArduinoJson 6.21.5 and LVGL 9.1.0. It generates fonts, runs core and ramp tests, renders the actual LVGL UI for comparison, builds firmware and checks DMA buffer placement. Run it on `main` or manually from Actions.

The editable Arduino sketch is `firmware/CrowPlayer/CrowPlayer.ino`; rendering and incremental volume geometry are under `firmware/CrowPlayer/src/`.

## License

Original project code and documentation: MIT, copyright 2026 DrDroid78. Third-party components and fonts retain their own licenses; see `THIRD_PARTY_NOTICES.md` and `firmware/assets/fonts/`. Product names identify compatible hardware, not endorsement by manufacturers.
