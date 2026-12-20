# SmartRace Display firmware updater

Web page that installs the Meissner SmartRace display firmware over USB from Chrome or Edge
(ESP Web Tools). Users only need the link: https://meissnerelectronics.github.io/smartraceconnect-UI-firmware/

The update writes the program only (bootloader 0x1000, partitions 0x8000, boot_app0 0xE000,
app 0x10000). The settings area (NVS, 0x9000) is not touched unless the user ticks
"Erase device", so Wi-Fi, server, calibration, flip and speed/brake survive an update.

## Posting a new version (e.g. v2.2)

1. In `UserDisplay_V2.ino` set `#define FW_VERSION "v2.2"` and `#define SPLASH_IMAGE 2`.
2. Arduino IDE: board "ESP32 Dev Module", partition scheme **Custom** (uses `partitions.csv` from the sketch folder; two 1.9 MB app slots for over-the-air updates), Flash Size 4MB,
   then **Sketch → Export Compiled Binary**.
3. From `UserDisplay_V2/build/esp32.esp32.esp32/` copy into a new folder `firmware/v2.2/`:

   | build file                              | copy as          |
   |-----------------------------------------|------------------|
   | `UserDisplay_V2.ino.bootloader.bin`     | `bootloader.bin` |
   | `UserDisplay_V2.ino.partitions.bin`     | `partitions.bin` |
   | `boot_app0.bin`                         | `boot_app0.bin`  |
   | `UserDisplay_V2.ino.bin`                | `firmware.bin`   |

4. In `manifest.json` change `"version"` and the four paths to `firmware/v2.2/...`.
5. In `index.html` update the version in the header and the button, and add a row to the
   version history.
6. Commit and push. GitHub Pages updates within a minute or two.

Keep the old `firmware/vX.Y/` folders: pointing `manifest.json` back at one rolls everyone back.

## Over-the-air updates (v2.3 and newer)

The setup menu on the display has **Firmware update**. It reads `update.json` and `update.json.sig` from this
site, checks the ECDSA signature against the public key built into the firmware, refuses a build number that
is not higher than the running one, and verifies the SHA-256 of `firmware.bin` before installing. A new image
that does not start is rolled back automatically. A release is made with `tools/make_release.py` from the
sketch folder, which also writes `update.json`/`update.json.sig`. The signing key stays out of this repo.
