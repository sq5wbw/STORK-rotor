# STORK° firmware

Compiled firmware for STORK° will be published in this folder.

**Planned:** when you open Settings, the STORK° dashboard will read `latest.json` from this folder. If a newer version is listed, the dashboard shows it with a short list of changes and installs it with one tap. Your browser downloads the file and sends it to STORK°, so the rotor itself does not need internet access.

Until then, download the `.bin` file of a release and install it in the dashboard under **Settings → Firmware → Update firmware…**

If an update ever fails, the firmware can always be flashed over USB with the Arduino IDE (board: *ESP32 Dev Module*).

The firmware is free to use under the [STORK° Firmware License](../LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
