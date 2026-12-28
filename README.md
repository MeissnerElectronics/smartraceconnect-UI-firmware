# SmartRace Display firmware updater

Web page that installs the Meissner SmartRace display firmware over USB from Chrome or Edge
(ESP Web Tools). Users only need the link: https://meissnerelectronics.github.io/smartraceconnect-UI-firmware/

The update writes the program only (bootloader 0x1000, partitions 0x8000, boot_app0 0xE000,
app 0x10000). The settings area (NVS, 0x9000) is not touched unless the user ticks
"Erase device", so Wi-Fi, server, calibration, flip and speed/brake survive an update.

## Boards

| Board | Install page | USB manifest | Signed update file | Files |
|---|---|---|---|---|
| ESP32 DevKit on the carrier PCB (`pcb`), development only | `carrier-pcb.html` | `manifest.json` | `update.json` | `firmware/vX.Y/` |
| Hosyond / LCDWIKI E32R40T (`e32r40t`), current product | `index.html` | `manifest-e32r40t.json` | `update-e32r40t.json` | `firmware/vX.Y-e32r40t/` |
| Hosyond / LCDWIKI ES3C43P 4.3" 800x480 ESP32-S3 (`es3c43p`), own sketch `UserDisplay_V3_800/` | `display-43.html` | `manifest-es3c43p.json` | `update-es3c43p.json` | `firmware/vX.Y-es3c43p/` |

The first two are built from the same sketch; the 4.3" display has its own sketch and its own `make_release.py`
(bootloader at 0x0, 16 MB flash, two 6 MB program slots). Release the first two with `make_release.py --board pcb` or `--board e32r40t`.
A display refuses an update signed for the other board.

## Posting a new version

The sketch lives outside this repo (`UserDisplay_V2_OTA/` on the build PC, with `PROJECT NOTES.md` and
`OTA UPDATE README.md`). A release is made with its `tools/make_release.py`:

1. Raise `FW_VERSION` and `FW_BUILD` in the sketch. Arduino IDE: board "ESP32 Dev Module", partition scheme
   **Custom** (`partitions.csv` from the sketch folder), Flash Size **4MB**, then **Sketch → Export Compiled Binary**.
2. `python tools/make_release.py --version vX.Y --build N --bin-dir <export folder> --repo <this clone> --key <private key> --notes "history line"`
   It checks the export, copies the four parts to `firmware/vX.Y/`, writes and signs `update.json`, and updates
   `manifest.json` and `index.html`. `--ota-only` leaves the USB installer page on the old version;
   `--usb-only` moves it later.
3. Commit and push. GitHub Pages updates within a minute or two.

Keep the old `firmware/vX.Y/` folders: pointing `manifest.json` back at one rolls USB installs back.
Do not rename this repo or the account, and keep Pages on: the displays have this address built in.

## Over-the-air updates (v2.3 and newer)

The setup menu on the display has **Firmware update**. It reads `update.json` and `update.json.sig` from this
site, checks the ECDSA signature against the public key built into the firmware, refuses a build number that
is not higher than the running one, and verifies the SHA-256 of `firmware.bin` before installing. A new image
that does not start is rolled back automatically. A release is made with `tools/make_release.py` from the
sketch folder, which also writes `update.json`/`update.json.sig`. The signing key stays out of this repo.
