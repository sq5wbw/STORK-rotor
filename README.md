# STORK° rotor

**A field-portable AZ/EL antenna rotator for amateur satellite work.**
Built around an ESP32, two stepper motors and a light Yagi such as the Arrow II, controlled from Gpredict over Wi-Fi and from a clean web dashboard in any browser.

> 🚧 **Work in progress.** STORK° is being built and tested on real satellite passes. The firmware already tracks LEO satellites reliably; hardware files, the enclosure and documentation are still to come. Expect changes.

---

## What STORK° does today

- **Gpredict over Wi-Fi.** STORK° speaks the Hamlib `rotctld` protocol directly on port 4533. No Hamlib, no extra program, no USB cable on the computer.
- **Smooth satellite tracking.** STORK° predicts the satellite's motion between Gpredict's updates, so the antenna moves smoothly instead of in jumps. Measured on real passes: average pointing error well under 0.1° at low elevation and about 0.5° next to the zenith.
- **Cable protection.** The antenna never turns further than a set limit from north. STORK° picks the right side of the cable at the start of a pass, so it does not have to unwind in the middle of one.
- **Web dashboard.** Azimuth and elevation dials with a path preview, Point to, Nudge, Park and Stop, plus light and dark themes. It works on a phone, tablet or computer.
- **Works anywhere.** STORK° joins your home network or a phone hotspot. With neither in range it starts its own network `STORK-XXXX`, and the dashboard opens by itself.
- **Safety.** Bad or missing data is ignored instead of acted on, a limit guard stops the motors outside the allowed range, and control comes back to the dashboard if Gpredict stops answering.
- **Diagnostics.** A pass log you can download as CSV for analysis, plus Wi-Fi and link statistics.
- **Firmware updates from the browser.** No cable needed, and settings are kept. A USB cable is only needed for emergency flashing.

## Hardware (current prototype)

| Part | Used in the prototype |
|---|---|
| Controller | ESP32 DevKit V1 (30-pin) |
| Motor drivers | 2 × Pololu A4988 Black Edition, 1/16 microstepping |
| Motors | 2 × StepperOnline 17HS19-1684S-PG27 (NEMA 17 with a 26.85:1 planetary gearbox) |
| Antenna | Arrow II (2 m / 70 cm) |

Schematics, wiring and the 3D-printed enclosure will be published here when they are ready.

## Roadmap

- [ ] **Firmware updates from GitHub.** The dashboard will check this repository for a new version when you open Settings, and install it with one tap. The browser does the download, so STORK° itself never needs internet access.
- [ ] **Downloadable firmware** in the [`firmware/`](firmware/) folder, with a short changelog for each version.
- [ ] **Smoother dials on every computer.** STORK° will send its own time stamp and motor speed, so the hands never step back.
- [ ] **Smarter long moves.** When two routes to a new satellite are about the same length, STORK° will take the one that stays further from the cable limit.
- [ ] **Diagnostics inside the pass log,** so one CSV file holds everything.
- [ ] **3D-printed enclosure** with physical elevation stops, a 0° mark on the elevation bracket, an opening for the BOOT button, a window for the status LED and ventilation for the drivers.
- [ ] **Documentation:** build guide, wiring, first setup, Gpredict setup.

## Quick start (for testers)

1. Flash the firmware to the ESP32. The first time, use a USB cable and the Arduino IDE (board: *ESP32 Dev Module*).
2. Before you switch it on, point the antenna north and level the tripod, then set the elevation bracket to its 0° mark.
3. Connect to the Wi-Fi network `STORK-XXXX` and open `http://192.168.4.1`. Then add your home network under Settings.
4. In Gpredict, add a rotator with STORK°'s address and port `4533`. The dashboard's **Connect STORK°** guide shows every value.

Tip: on your home network, open the dashboard by its IP address and reserve that address in your router. `stork.local` also works, but some Windows computers resolve it slowly.

## License

- **Firmware:** free to use on STORK° rotors and to share unmodified. The source code is not published. See [LICENSE](LICENSE).
- **Open-source components** inside the firmware and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- **Mechanical design, build guide and PCB files** will be available separately.

---

*Built by SQ5WBW. 73!*
