# Other people's work in matrixviz

matrixviz is under the PolyForm Noncommercial License 1.0.0 (LICENSE.md). The released firmware also contains these
libraries, each under its own license, and nothing in LICENSE.md limits what those licenses allow for those parts:

| Library | License | Full text | Source |
|---|---|---|---|
| arduino-esp32 3.2.1 (Espressif) | LGPL 2.1 | [licenses/LGPL-2.1-arduino-esp32.md](licenses/LGPL-2.1-arduino-esp32.md) | https://github.com/espressif/arduino-esp32/tree/3.2.1 |
| ESP-IDF 5.4 libraries, including mbedTLS and esp-dsp (Espressif) | Apache 2.0 | [licenses/Apache-2.0-esp-idf.txt](licenses/Apache-2.0-esp-idf.txt) | https://github.com/espressif/esp-idf, https://github.com/espressif/esp-dsp |
| ESP32-HUB75-MatrixPanel-DMA 3.0.14 | MIT | [licenses/MIT-ESP32-HUB75-MatrixPanel-DMA.txt](licenses/MIT-ESP32-HUB75-MatrixPanel-DMA.txt) | https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA |
| QR Code generator (Project Nayuki), inside Espressif's qrcode component | MIT | [licenses/MIT-QR-Code-generator.txt](licenses/MIT-QR-Code-generator.txt) | https://github.com/nayuki/QR-Code-generator |
| TinyUF2 0.35.0 (Ha Thach, Adafruit): the drag-and-drop installer the web installer puts back | MIT | [licenses/MIT-tinyuf2.txt](licenses/MIT-tinyuf2.txt) | https://github.com/adafruit/tinyuf2 |
| ESP-IDF 5.3.2 2nd stage bootloader with Adafruit's double-reset change (in the web installer) | Apache 2.0 | [licenses/Apache-2.0-esp-idf.txt](licenses/Apache-2.0-esp-idf.txt) | https://github.com/adafruit/tinyuf2 |

**Relinking (LGPL 2.1, section 6):** for any firmware release, the object files of matrixviz's own code and the link
command are available on request (open an issue on this repository), so you can relink the firmware with a modified
arduino-esp32 library.
