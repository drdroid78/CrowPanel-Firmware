# Third-party notices

MIT applies to the original CrowPanel code, not to separate third-party components. The release incorporates independently licensed dependencies; their source is available from the following upstream versions and the pinned build workflow.

- Arduino ESP32 3.3.8: https://github.com/espressif/arduino-esp32/tree/3.3.8 (see upstream license and notices).
- LVGL 9.1.0: https://github.com/lvgl/lvgl/tree/v9.1.0 (MIT).
- LovyanGFX 1.2.26: https://github.com/lovyan03/LovyanGFX/tree/1.2.26 (see upstream license notices).
- Adafruit NeoPixel 1.15.1: https://github.com/adafruit/Adafruit_NeoPixel/tree/1.15.1 (LGPL-3.0).
- ArduinoJson 6.21.5: https://github.com/bblanchon/ArduinoJson/tree/v6.21.5 (MIT).
- Inter font: SIL Open Font License 1.1. License is included in `firmware/assets/fonts/LICENSE-inter.txt`.
- DejaVu fonts: distributed separately by the DejaVu project; the license text is included as `firmware/assets/fonts/LICENSE-DejaVu.txt`.
- Godwit Light geometry and palette were adapted from TrailCurrentGodwit, https://github.com/trailcurrentoss/TrailCurrentGodwit/tree/1a1a14af14de6de28ecf0049c511535fd9495434; the original MIT notice is retained in `firmware/assets/fonts/LICENSE-TrailCurrent.txt`.

The published project source and build workflow allow the firmware to be rebuilt with modified versions of the libraries. No restriction is imposed on modifying the libraries under their respective licenses.
