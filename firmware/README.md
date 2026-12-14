# STORK° firmware

Compiled firmware for STORK° is published in this folder.

## Updating

Open **Settings → Firmware** in the STORK° dashboard. It reads `latest.json` from this folder once each time STORK° starts. If a newer version is listed, the dashboard shows it with a short list of changes and installs it with one tap. Your browser downloads the file and sends it to STORK°, so the rotor itself does not need internet access. Updates are refused while the rotor is moving or Gpredict is in control.

You can also download a `.bin` file here and install it under **Settings → Firmware → Install from file**.

If an update ever fails, the firmware can always be flashed over USB with the Arduino IDE (board: *ESP32 Dev Module*).

## latest.json

```json
{
  "version": "1.0.18",
  "date": "2026-12-14",
  "file": "STORK-1.0.18.bin",
  "size": 1048576,
  "md5": "32 hex characters",
  "notes": ["One line per change"]
}
```

- `file` is a plain file name in this folder, ending in `.bin`.
- `size` is the exact size in bytes. The dashboard rejects a download of a different size.
- `md5` is the MD5 checksum of the file. STORK° checks it before switching to the new firmware. Leave it empty only if you can't compute it.

## License

The firmware is free to use under the [STORK° Firmware License](../LICENSE). It includes open-source components listed in [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).
