# PINGEQUA Hydra RF 424 / 824 / 924 — Cardputer ADV Dual-Radio Module

> **Plug-and-play Sub-GHz (TI CC1101 · 433 / 868 / 915 MHz) + 2.4 GHz (Nordic nRF24L01+) expansion module for M5Stack Cardputer ADV (14-Pin EXT). Flash Bruce `1.17-dev · PINGEQUA Preview` once for zero-config auto-detection, 1-tap frequency tuning, automatic 3-band antenna switching, and no-reboot hot-plug.**

[![1-Click Web Flasher](https://img.shields.io/badge/Web%20Flasher-flash.pingequa.com-ff5a1f)](https://flash.pingequa.com/devices/cardputer-bruce)
[![Wiki Guide](https://img.shields.io/badge/Official%20Wiki-wiki.pingequa.com%2Fhydra--rf-0ea5e9)](https://wiki.pingequa.com/hydra-rf)
[![Bruce Firmware](https://img.shields.io/badge/Firmware-BruceDevices%2Ffirmware-blue)](https://github.com/BruceDevices/firmware)
[![Platform](https://img.shields.io/badge/Host-Cardputer%20ADV%2014--Pin%20EXT-brightgreen)](https://wiki.pingequa.com/hydra-rf)
[![AGPL-3.0 Source](https://img.shields.io/badge/Preview%20Source-AGPL--3.0-purple)](https://github.com/pingequalab/firmware/tree/bruce-preview-20261222)

![PINGEQUA Hydra RF installed on M5Stack Cardputer ADV with Sub-GHz and 2.4 GHz antennas](images/installed-on-cardputer.jpg)

> [!WARNING]
> **Read Before Plugging In:**
> - **Cardputer ADV ONLY** — plugs into the top **14-Pin EXT** header (not compatible with the original non-ADV Cardputer v1.0 / v1.1).
> - **No LoRa** — Hydra RF carries **TI CC1101** (Sub-GHz ASK/OOK/FSK/MSK) + **Nordic nRF24L01+** (2.4 GHz). It is not a LoRa module.
> - **Power OFF & Check Orientation** — always switch Cardputer ADV power **OFF** before plugging or unplugging. Facing the screen and keyboard, keep the **Sub-GHz SMA on the LEFT (screen side)** and the **2.4 GHz SMA on the RIGHT (STAMP S3A side)** with the back QR facing rear. Tighten both antennas before powering on.

---

## 3-Step Zero-Config Quick Start (`1.17-dev · PINGEQUA Preview`)

Need mobile-friendly docs or browser diagnostics? Open the [Official Hydra RF Wiki](https://wiki.pingequa.com/hydra-rf) (`go.pingequa.com/hydra-rf`).

### Step 1 — Flash `1.17-dev · PINGEQUA Preview` in Your Browser (~1 min)

1. Open **[flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce)** on a desktop computer (**Chrome, Edge, or Firefox 151+**).
2. Switch the Cardputer ADV side power switch **OFF** and connect a **USB-C data cable**.
3. Flash the preselected **`1.17-dev · PINGEQUA Preview`** build.
   - *Reversible anytime:* unmodified **`1.17 · Official Stable`** remains one click away in the same version picker.

### Step 2 — Power OFF, Seat Flush & Tighten Both Antennas

1. Keep Cardputer ADV powered **OFF**.
2. Align the **14-Pin EXT** header straight: **Sub-GHz SMA on the LEFT (screen side)**, **2.4 GHz SMA on the RIGHT (STAMP S3A side)**, back QR facing rear.
3. Press straight down until flush, screw on both included antennas snugly, then switch power **ON**.

### Step 3 — Open `RF` or `NRF24` Directly (Zero Manual Pin Config)

- Opening **`RF`** or **`NRF24`** automatically detects Hydra RF in **`<20 ms`** (zero boot delay), locks your regional band (**`433.92` / `868.35` / `915.00 MHz`**) with fast narrowband scanning, and places **`Freq:`** at index 0 of the RF menu for 1-tap switching.
- Swapping between Hydra RF, official M5Stack Caps (CC1101 / LoRa-1262), or **Scout Cap v1.0** requires no manual config edit and no extra reboot after powering back on (reseating or hot-plug refresh also needs no reboot).
- Still showing not found? Reseat the 14-pin header and microSD card, or run the [Hydra RF Browser Diagnostic](https://flash.pingequa.com/troubleshooting/hydra-rf-not-found).

---

## Why We Recommend `1.17-dev · PINGEQUA Preview`

Both **PINGEQUA Preview** and **Official Stable** are free **GNU AGPL-3.0** builds of [Bruce Firmware](https://github.com/BruceDevices/firmware). Preview delivers the complete plug-and-play experience while our upstream [PR #3237](https://github.com/BruceDevices/firmware/pull/3237) is in review:

| Experience | `1.17-dev · PINGEQUA Preview` (Recommended) | `1.17 · Official Stable` (Stock Upstream) |
|---|---|---|
| **Initial Setup** | **Zero config** — open `RF` or `NRF24` and use immediately | Manual — edit `/brucePins.conf` via WebUI on **both SD & LittleFS** |
| **Frequency Switching** | **1-tap `Freq:`** at index 0 of `RF` menu + Fine Step (`±0.05 MHz`) & narrowband lock | Nested menus (`RF -> Config -> RF Frequency`) |
| **3-Band Antenna Switch** | **Automatic** `G15 + GDO2` switching (`<360 / 360–600 / >600 MHz`) | Not yet included before PR #3237 merges |
| **Swap Caps / Reseat** | **No-reboot hot-plug refresh** (coexists with M5 Caps & Scout Cap v1.0) | Manual config change & reboot required |
| **Onboard IR (`G1/G44`)** | Preserved untouched; auto-heals legacy `irRx=3 -> 1` | Manual recovery if stale `irRx=3` exists |
| **Open-Source & Reversible** | 100% open-source AGPL-3.0 · switch back to Official Stable in 1 flash | Unmodified upstream Bruce release |

---

## Regional Variants & Per-Band Guides

All three variants share the same 14-pin EXT pinout and onboard 3-path RF switch, while tuning the RF front-end matching network and included antenna to your primary ISM band:

| Model | Tuned Sub-GHz Band | Primary Regions | 2.4 GHz Radio | Regional Guide | Official Store |
|---|---|---|---|---|---|
| **Hydra RF 424** | **433.92 MHz** | Asia, EU, Middle East, Global ISM | nRF24L01+ | [433 MHz Guide](docs/setup-433mhz.md) | [Hydra RF 424](https://www.pingequa.com/products/cardputer-adv-hydra-rf-424?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-424&utm_content=cardputer-adv-hydra-rf-readme) |
| **Hydra RF 824** | **868.35 MHz** | EU, UK, Scandinavia, Switzerland | nRF24L01+ | [868 MHz Guide](docs/setup-868mhz.md) | [Hydra RF 824](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-824&utm_content=cardputer-adv-hydra-rf-readme) |
| **Hydra RF 924** | **915.00 MHz** | USA, Canada, Australia, Latin America | nRF24L01+ | [915 MHz Guide](docs/setup-915mhz.md) | [Hydra RF 924](https://www.pingequa.com/products/cardputer-adv-hydra-rf-924?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-924&utm_content=cardputer-adv-hydra-rf-readme) |

| Hydra RF 424 (433 MHz) Kit | Hydra RF 924 (915 MHz) Kit |
|---|---|
| ![Hydra RF 424 kit contents — PCB, 433 MHz antenna, 2.4 GHz antenna, enclosure, screws](images/hydra-rf-424-cap-kit.jpg) | ![Hydra RF 924 kit contents — PCB front and back, 915 MHz antenna, 2.4 GHz antenna, enclosure, screws](images/hydra-rf-924-pro-kit.jpg) |

*M5Stack Cardputer ADV host device is not included.*

---

## Alternative Firmware: Evil-M5Project v2.0.0 (MIT)

Prefer **[Evil-M5Project v2.0.0](https://github.com/7h30th3r0n3/Evil-M5Project)** (`Evil-Cardputer`)?

1. Flash **Evil-Cardputer v2.0.0** at [flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce) (choose **Evil-M5Project** in Firmware Type and keep **Erase entire flash first** enabled when switching firmware families).
2. **2.4 GHz nRF24** works out of the box (`CSN = G6`, `CE = G4`).
3. For **Sub-GHz CC1101** on stock v2.0.0, create `/evil/evilpins.conf` on your FAT32 microSD card with the single line below and reboot once (key name is `"io0"`, not `"gdo0"`; onboard IR `G1/G44` remains untouched):
   ```json
   {"CC1101_Pins":{"cs":13,"io0":5,"rfsw":15}}
   ```
4. **Dual-Device 5 GHz Wireless Rig**: keep Hydra RF in the 14-pin slot for Sub-GHz & 2.4 GHz while powering a standalone **Scout Cap v1.0** or **Scout Lite** over USB-C as an ESP-NOW 5 GHz slave node.

> **M5Stack CardputerZero:** the Hydra also works on the Linux-based CardputerZero with Bruce for CardputerZero, after a one-line boot overlay. See the community notes in [docs/setup-cardputerzero.md](docs/setup-cardputerzero.md).

---

<details>
<summary><strong>Using 1.17 · Official Stable Bruce? Manual <code>/brucePins.conf</code> Setup (5 Steps + Legacy Video)</strong></summary>

<br>

Unmodified **`1.17 · Official Stable`** does not yet include automatic Hydra RF detection or built-in `PINGEQUA Hydra RF` presets (pending [PR #3237](https://github.com/BruceDevices/firmware/pull/3237)). Follow these 5 steps if you prefer stock upstream Bruce:

1. On Cardputer ADV, open **`Files -> WebUI`**, connect your phone or computer to the Wi-Fi hotspot shown on screen, and open the displayed IP in a browser (Username: `admin`, Password: `bruce`).
2. Open **`/brucePins.conf`** (case-sensitive) in **both SD card and LittleFS** — editing only one storage location can cause boot-path mismatches.
3. Enter the Hydra RF GPIO assignments:
   ```ini
   # CC1101 Sub-GHz
   CC1101_CS  = 13
   CC1101_GDO = 5

   # nRF24L01+ 2.4 GHz
   NRF24_CS   = 6
   NRF24_CE   = 4
   ```
4. Click **Save** on **both** SD card and LittleFS, then **reboot** Cardputer ADV.
5. Activate both radios inside Bruce menus:
   - **Sub-GHz**: `RF -> Config -> RF Module -> CC1101`, then set `RF -> Config -> RF Frequency` to **`433.92 MHz`** (Hydra 424), **`868.35 MHz`** (Hydra 824), or **`915.00 MHz`** (Hydra 924).
   - **2.4 GHz**: open any `NRF24` tool and select **`SPI Mode`** in its settings.

> **Note:** Stock `1.17` manual setup enables basic CC1101/nRF24 operation but does not include automatic `G15 + GDO2` 3-band antenna switching, index-0 `Freq:` quick tuning, or no-reboot hot-plug. Flash **`1.17-dev · PINGEQUA Preview`** at [flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce) for the full zero-config experience.

#### Legacy Video Walkthrough (Manual `/brucePins.conf` on Official Stable)

[![Legacy Video: PINGEQUA Hydra RF Manual /brucePins.conf Setup on Official Stable Bruce](https://img.youtube.com/vi/e45JZ9Y7GBI/maxresdefault.jpg)](https://www.youtube.com/watch?v=e45JZ9Y7GBI)

> **Legacy Reference Only:** [PINGEQUA Hydra RF Setup Video (YouTube)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) demonstrates the older manual `/brucePins.conf` WebUI workflow for unmodified Official Stable Bruce. For zero-config plug-and-play setup, follow the **3-Step Preview Quick Start** at the top of this page instead.

</details>

---

## Quick Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| **`CC1101 not found` / `NRF24 not found`** | Flashed Official Stable without saving `/brucePins.conf` in both locations, or loose 14-pin / microSD contact | Flash `1.17-dev · PINGEQUA Preview` (or verify `/brucePins.conf` on both SD & LittleFS). Power OFF, check orientation (Sub-GHz left, 2.4 GHz right), reseat 14-pin EXT & microSD, or run the [Browser Diagnostic](https://flash.pingequa.com/troubleshooting/hydra-rf-not-found). |
| **Does not fit Cardputer / `LoRa` menu shows nothing** | Non-ADV Cardputer or wrong radio menu | Hydra RF fits **Cardputer ADV (14-Pin EXT)** only and carries **CC1101 + nRF24** (no LoRa). |
| **Onboard IR stopped working after upgrading Bruce** | Legacy config left stale `irRx=3` | Flash `1.17-dev · PINGEQUA Preview` — it automatically heals stale `irRx=3` back to host default `irRx=1` (`IR_RX=G1 / IR_TX=G44`). |
| **Swapping with official M5 Caps or Scout Cap v1.0** | Physical swap done with power on, or old stock config | Always switch power **OFF** for physical swaps. On `PINGEQUA Preview`, opening `RF`, `NRF24`, or `LoRa` auto-detects the attached module and releases previous pins with no reboot. |
| **Detected, but weak or no RF reception** | Loose or mismatched SMA antenna | Power OFF and verify both SMA antennas are fully tightened to the correct ports (Sub-GHz left, 2.4 GHz right). |

---

<details>
<summary><strong>Engineering Reference — 14-Pin EXT GPIO Truth Table, Hot-Plug Internals & AGPL-3.0 SHA-256</strong></summary>

<br>

### Cardputer ADV 14-Pin EXT GPIO Pinout Truth Table

| Header Pin | Signal | ESP32-S3 GPIO | Direction | Engineering Notes |
|---|---|---|---|---|
| **EXT Shared SPI** | Shared SPI (`SCK / MISO / MOSI`) | `G40 / G39 / G14` | Shared SPI | Shared with onboard microSD (`SD_CS = G12`); CC1101 writes `IOCFG1 = 0x2E` after init so MISO returns to Hi-Z when idle. |
| **EXT Pin 12** | `CC1101_CS` | `G13` | Output | Active-LOW Sub-GHz chip select; detached from GPS UART matrix when Hydra RF is active. |
| **EXT Pin 13** | `CC1101_GDO0` | `G5` | Input / IRQ | Sub-GHz data / interrupt line; strictly kept `INPUT` on Hydra RF to prevent bus contention. |
| **EXT Pin 14 + Internal** | RF 3-Band Switch (`SW + GDO2`) | `G15 + CC1101 GDO2` | Output | Automatic 3-band antenna path control (`<360 MHz` / `360–600 MHz` / `>600 MHz`) via `G15` and CC1101 `IOCFG2`. |
| **EXT Pin 5** | `NRF24_CSN` | `G6` | Output | Active-LOW 2.4 GHz chip select; cleanly released when switching away from Hydra RF. |
| **EXT Pin 3** | `NRF24_CE` | `G4` | Output -> Hi-Z | `C-01` safety contract drives `G4 LOW` and returns `G4` to `INPUT` on nRF24 exit, hot-plug swap, or preset deselect. |
| **Host Onboard IR** | `IR_RX / IR_TX` | `G1 / G44` | Host Default | Hydra RF does **not** populate an external IR receiver on `G3`; host default IR stays untouched. |

### No-Reboot Hot-Plug & `/brucePins.conf` Migration Internals (`1.17-dev · PINGEQUA Preview`)

- **4-State Cap-Bus Auto-Detection (`2.42 ms` measured full detect, zero boot probing)**: seamlessly distinguishes PINGEQUA Hydra RF, Official M5Stack Cap CC1101 + NFC, Official M5Stack Cap LoRa-1262 + GPS (detaching `GPIO4` DIO1 ISR on exit), and Unplugged / UART Cap (`Scout Cap v1.0`, `QUIET_HIZ`, `rst = -1`).
- **Non-Destructive `/brucePins.conf` Migration**:
  1. **Live DIY wiring preserved (`SKIPPED_CUSTOM_DIY`)** — custom non-preset CC1101 pins that respond on the bus are never overwritten.
  2. **Stale configs auto-adopt** — dead pins auto-adopt a physically attached PINGEQUA or M5 Cap (restoring DIY pins on an empty slot).
  3. **Legacy IR auto-heal** — stale `irRx=3` entries repair automatically to `irRx=1`.

### AGPL-3.0 Source Attribution & Verified Binary SHA-256 (`bruce-preview-20261222`)

`1.17-dev · PINGEQUA Preview` is a free, open-source modified version of **[Bruce Firmware](https://github.com/BruceDevices/firmware)** (licensed under **GNU AGPL-3.0**), originally created by **BruceDevices** (`Pr3y`, `bmorcelli` & contributors).

- **Release Tag & Date**: [`bruce-preview-20261222`](https://github.com/pingequalab/firmware/tree/bruce-preview-20261222) (`2026-12-22`)
- **Modified Source Commit**: `ae272b578569539fe6e27a61f0a75e373719e124`
- **Upstream Base Commit**: `9bdfd4bbfaf7269f250ff339aea1523654df74c1` (`BruceDevices/firmware` `dev`)
- **Upstream Pull Request**: [BruceDevices/firmware#3237](https://github.com/BruceDevices/firmware/pull/3237)
- **Verified Cardputer / ADV Merged Binary (`0x0`)**:
  - File: `Bruce-m5stack-cardputer.bin` (`4,598,256` bytes)
  - SHA-256: `b3cc79a27f697f30c7c13f57ffe16907e2bfc5b9b1426a7f19d655c55e324ddb`
- **Upstream Return Commitment**: unmodified `1.17 · Official Stable` remains one click away on `flash.pingequa.com`. Once PR #3237 merges into an official Bruce release, this preview channel returns directly to the unmodified upstream binary.

</details>

---

## Legal Notice

This hardware is designed for educational purposes, authorized wireless protocol research, and lawful testing only. It does not carry FCC, CE, ETSI, IC, or ACMA radio certification. RF transmission is subject to local radio regulations — verify permitted frequencies and transmit rules in your jurisdiction before transmitting. The user is solely responsible for regulatory compliance.

---

## Where to Buy & Related Resources

- **Official Wiki (QR Landing Page)**: [wiki.pingequa.com/hydra-rf](https://wiki.pingequa.com/hydra-rf) (`go.pingequa.com/hydra-rf`)
- **1-Click Web Flasher**: [flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce)
- **Browser RF Diagnostic**: [flash.pingequa.com/troubleshooting/hydra-rf-not-found](https://flash.pingequa.com/troubleshooting/hydra-rf-not-found)
- **PINGEQUA Official Store**:
  - [Hydra RF 424 (433 MHz)](https://www.pingequa.com/products/cardputer-adv-hydra-rf-424?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-424&utm_content=cardputer-adv-hydra-rf-readme)
  - [Hydra RF 824 (868 MHz)](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-824&utm_content=cardputer-adv-hydra-rf-readme)
  - [Hydra RF 924 (915 MHz)](https://www.pingequa.com/products/cardputer-adv-hydra-rf-924?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-924&utm_content=cardputer-adv-hydra-rf-readme)
  - [All Cardputer Modules](https://www.pingequa.com/collections/for-cardputer?utm_source=github&utm_medium=referral&utm_campaign=hydra-rf&utm_content=cardputer-adv-hydra-rf-readme)
- **Amazon / AliExpress**: search **`pingequa cardputer`** and verify the variant matches your regional ISM band (433 / 868 / 915 MHz).
- **Upstream Bruce Firmware**: [github.com/BruceDevices/firmware](https://github.com/BruceDevices/firmware)
- **PINGEQUA YouTube Channel**: [youtube.com/@PINGEQUA](https://www.youtube.com/@PINGEQUA)
