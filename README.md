# 🐸 FROGBOX

**One-file ESP32 web flasher — swamp edition.** The flasher, the firmware, and
the flashing library are all baked into a single HTML file. Open it in Chrome or
Edge and flash a board — no drivers, no Python, no esptool install, no uploads,
no internet.

> Firmware snapshot: **2026-06-21** (ESP32, 4 MB, DIO, 40 MHz).
> Paint is 100% amphibian. Bytes are unchanged.

---

## 🚀 Flash it

**Option A — just open the file.** Download `frogbox-flasher-standalone.html`
(same file as `index.html`), double-click it in Chrome or Edge:

1. It unpacks its three embedded `.bin` files and checksum-verifies them.
2. Plug the board in by USB-C (hold **BOOT** if it plays dead).
3. Click **⚡ FLASH THE FROG**, pick the serial port — done.

**Option B — from a GitHub link.** Turn on Pages
(**Settings → Pages → Deploy from branch → `main` / root**) and open
`https://B0TO1Q.github.io/FROGBOX/` — the self-contained flasher loads straight
from the URL.

Web Serial runs in **desktop Chrome / Edge only**. Opening from disk (`file://`)
is a secure context and should flash fine; if a browser/policy ever blocks serial
on `file://`, drop the file in a folder and run `python3 -m http.server` there.

## 🔧 Command-line fallback (esptool)

The loose `.bin` files are kept in the repo for this route:

```bash
esptool --chip esp32 --port PORT erase-flash

esptool --chip esp32 --port PORT --baud 921600 write-flash -z \
  --flash-mode dio --flash-freq 40m --flash-size 4MB \
  0x1000  bootloader.bin \
  0x8000  partitions.bin \
  0x10000 firmware.bin
```

`PORT` = `COM5`, `/dev/ttyUSB0`, `/dev/ttyACM0`, …

---

## 🐸 The swamp

- **Evolving avatar** — poke the frog; it climbs the ladder:
  `Tadpole → Pollywog → Bullfrog → Toad King → Swamp God → Ribbit Overlord → Absolute Pond`.
- **The Great Ribbit** — a button that fills the screen with frogs. Pure browser
  animation; it does not touch the device or any radio.
- **Diseased-neon-swamp theme** — glowing bog, drifting fog, CRT scanlines.

## 📦 What's in here

```
FROGBOX/
├── index.html                         ← self-contained flasher (served by Pages)
├── frogbox-flasher-standalone.html    ← identical single-file flasher (direct download)
├── bootloader.bin                     → 0x1000   (loose copy, for esptool CLI)
├── partitions.bin                     → 0x8000
├── firmware.bin                       → 0x10000
├── vendor/esptool-js-0.7.1.min.js     ← also embedded in the HTML; kept for reference
├── FLASH.txt                          ← offsets, esptool command, checksums
└── README.md
```

The HTML has **zero runtime dependencies** — the three bins and
[`esptool-js`](https://github.com/espressif/esptool-js) 0.7.1 (Espressif,
Apache-2.0) are base64-embedded. The Google Fonts link is the only external
request and is purely cosmetic.

## ✅ Image checksums (SHA-256)

The flasher verifies these automatically before flashing.

| file | sha256 |
|------|--------|
| bootloader.bin | `3d234a7471f67b013686dabd4dee7c1fa915c9928463616a94bc9297acf1abf8` |
| partitions.bin | `aaae2888c5a6a348004b5b436f47abb25ae32e72d9003902955a998eda723edd` |
| firmware.bin   | `d0ab4a81feb6bf7d0426e77ff3ebf4af1879df1d1f485ee8ac68aea6744520a2` |

## Credits & notes

- Binaries are the last public build from `jbohack/nyanBOX` (commit `5f24d6e`,
  2026-06-21), which builds on `nRFBox`.
- Flashing by `esptool-js` (Espressif, Apache-2.0).
- FROGBOX is an independent repackaging/flasher — not affiliated with the
  upstream project.

**Flash only hardware you own.** This firmware includes radio/RF tooling;
transmitting, jamming, or interfering with devices or networks you don't own is
illegal in most places. How you use the device is on you, and subject to local
law and your rules of engagement.
