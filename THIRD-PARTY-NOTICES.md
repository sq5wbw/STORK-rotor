# Third-party notices

The STORK° firmware is built with the open-source components below. Each one keeps its own license, and the STORK° Firmware License does not limit the rights it gives you.

| Component | Used for | License |
|---|---|---|
| [Arduino core for the ESP32](https://github.com/espressif/arduino-esp32), including the WiFi, ESPmDNS, DNSServer, Preferences and Update libraries | Hardware support, Wi-Fi, settings storage, firmware updates | GNU LGPL 2.1 |
| [ESP-IDF](https://github.com/espressif/esp-idf), with the components it includes (for example FreeRTOS and lwIP) | Low-level system software underneath the Arduino core | Apache 2.0, with the licenses of the included components |
| [ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer) (ESP32Async) | Web dashboard and WebSocket | GNU LGPL 3.0 |
| [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) (ESP32Async) | Network connections for the web server | GNU LGPL 3.0 |
| [FastAccelStepper](https://github.com/gin66/FastAccelStepper) | Stepper motor control | MIT |

The full license texts are available at the links above.

## LGPL components: replacing them with your own versions

Under the GNU LGPL you may use a modified version of the LGPL components in the STORK° firmware. On request, you can get the material needed to rebuild a given firmware version with your own versions of these components: the compiled object files of the STORK° code, the exact library versions used and build instructions. To ask for it, open an issue in this repository and include the firmware version (shown in the dashboard under Settings).
