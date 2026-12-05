# 🐸 FROGBOX

**One-click ESP32 web flasher — swamp edition.** Firmware + flasher in a single
repo. Point a GitHub Pages link at it and flash a board straight from Chrome or
Edge: no drivers, no Python, no esptool install.

> Firmware snapshot: **2026-06-21** (ESP32, 4 MB, DIO, 40 MHz).
> The flasher is generic — drop in your own `bootloader.bin` / `partitions.bin`
> / `firmware.bin` and it flashes those instead.

The paint is 100% amphibian. The bytes are unchanged.

---

## 🚀 Use it from a GitHub link (recommended)

1. Push this repo to your account (you already did 🐸).
2. **Settings → Pages → Deploy from a branch → `main` / `/root` → Save.**
3. Open the Pages URL, e.g. `https://B0TO1Q.github.io/FROGBOX/`
4. The page auto-loads the three `.bin` files, verifies their checksums, then:
   - Plug the board in by USB-C (hold **BOOT** if it plays dead)
   - Click **⚡ FLASH THE FROG**
   - Pick the serial port — done.

No Pages? Any `https://` host works (e.g. `raw.githack.com/B0TO1Q/FROGBOX/main/index.html`).

## 💻 Local use

Opening `index.html` off disk (`file://`) blocks auto-load, so click **SELECT**
on each row and pick the three `.bin` files from this folder. Or run
`python3 -m http.server` here and open `http://localhost:8000/`.

## 🔧 Command-line fallback (esptool)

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
- **The Great Ribbit** — a button that fills the screen with frogs. It is a
  browser animation and nothing else; it does not touch the device or any radio.
- **Diseased-neon-swamp theme** — glowing bog, drifting fog, CRT scanlines.

## 📦 What's in here

```
FROGBOX/
├── index.html                      ← the flasher
├── bootloader.bin                  → 0x1000
├── partitions.bin                  → 0x8000
├── firmware.bin                    → 0x10000
├── vendor/esptool-js-0.7.1.min.js  ← Espressif flashing lib (bundled, no CDN)
├── FLASH.txt                       ← offsets, esptool command, checksums
└── README.md
```

No runtime dependencies beyond the vendored `esptool-js` (the Google Fonts link
is cosmetic). Flashing uses the Web Serial API → desktop Chrome / Edge only.

## ✅ Image checksums (SHA-256)

| file | sha256 |
|------|--------|
| bootloader.bin | `3d234a7471f67b013686dabd4dee7c1fa915c9928463616a94bc9297acf1abf8` |
| partitions.bin | `aaae2888c5a6a348004b5b436f47abb25ae32e72d9003902955a998eda723edd` |
| firmware.bin   | `d0ab4a81feb6bf7d0426e77ff3ebf4af1879df1d1f485ee8ac68aea6744520a2` |

## Credits & notes

- Binaries are the last public build from `jbohack/nyanBOX` (commit `5f24d6e`,
  2026-06-21), which builds on `nRFBox`. Newer firmware lives only on that
  project's own flasher.
- Flashing by [`esptool-js`](https://github.com/espressif/esptool-js)
  (Espressif, Apache-2.0), vendored in `vendor/`.
- FROGBOX is an independent repackaging/flasher — not affiliated with the
  upstream project.

**Flash only hardware you own.** This firmware includes radio/RF tooling;
transmitting, jamming, or interfering with devices or networks you don't own is
illegal in most places. How you use the device is on you, and subject to local
law and your rules of engagement.
