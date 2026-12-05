# PINGEQUA Hydra RF — CC1101 + nRF24 Dual-Band RF Module for M5Stack Cardputer ADV

> **Sub-GHz (433 / 868 / 915 MHz) + 2.4GHz wireless expansion module for M5Stack Cardputer ADV · Bruce firmware compatible · Hardware auto-switching · No soldering required**

[![Bruce Firmware](https://img.shields.io/badge/Firmware-Bruce-blue)](https://github.com/pr3y/Bruce)
[![Platform](https://img.shields.io/badge/Platform-M5Stack%20Cardputer%20ADV-brightgreen)](https://shop.m5stack.com)
[![CC1101](https://img.shields.io/badge/Sub--GHz-CC1101-red)](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=cardputer-adv-hydra-rf-readme)
[![nRF24](https://img.shields.io/badge/2.4GHz-nRF24L01-blue)](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=cardputer-adv-hydra-rf-readme)
[![License](https://img.shields.io/badge/Docs-Community-lightgrey)](LICENSE)

![PINGEQUA Hydra RF installed on M5Stack Cardputer ADV with Sub-GHz and 2.4GHz antennas](images/installed-on-cardputer.jpg)

---

## What Is the Hydra RF?

The **PINGEQUA Hydra RF** is a plug-and-play dual-band RF expansion module for the **M5Stack Cardputer ADV**. It integrates a **Texas Instruments CC1101** Sub-GHz transceiver and a **Nordic nRF24L01** 2.4GHz transceiver on a single PCB, connected via the Cardputer ADV's native 18-Pin SPI/GPIO header.

Unlike modules that require manual frequency switching or separate wiring, the Hydra RF uses **hardware mutual-exclusion logic** — the firmware controls which chip is active at any time, automatically. No jumpers, no physical toggles.

It is the only dual-band RF expansion purpose-built for the Cardputer ADV platform and is natively supported by **[Bruce firmware](https://github.com/pr3y/Bruce)**.

---

## Supported Frequency Bands & Regional Variants

Three hardware variants cover every major Sub-GHz ISM band. Choose the model for your region:

| Model | Sub-GHz Band | Primary Regions | 2.4GHz | Form Factor |
|---|---|---|---|---|
| **[Hydra RF 424 Cap](https://www.pingequa.com/products/cardputer-adv-hydra-rf-424?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-424&utm_content=cardputer-adv-hydra-rf-readme)** | 433 MHz | China, Japan, Southeast Asia, EU | nRF24L01 | Cap |
| **[Hydra RF 824 Pro](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-824&utm_content=cardputer-adv-hydra-rf-readme)** | 868 MHz | EU, UK, Germany, France, Netherlands | nRF24L01 | Pro DevBoard |
| **[Hydra RF 924 Pro](https://www.pingequa.com/products/cardputer-adv-hydra-rf-924?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-924&utm_content=cardputer-adv-hydra-rf-readme)** | 915 MHz | USA, Canada, Australia, Brazil | nRF24L01 | Pro DevBoard |

**433 MHz** covers the widest range of consumer ISM devices in Asia and Europe (remotes, sensors, automotive key fobs, garage doors).  
**868 MHz** is the dominant Sub-GHz ISM band in the EU/UK, used in Z-Wave, LoRa, and European smart metering.  
**915 MHz** is the standard Sub-GHz ISM band in North America and Australia, common in LoRa, RPMA, and US smart home protocols.

> ⚠️ The Cardputer ADV host device is **not included**. Verify which Sub-GHz frequencies are permitted for use in your country before purchase.

---

## Hardware Specifications

| Parameter | Value |
|---|---|
| Host Platform | M5Stack Cardputer ADV (exclusive) |
| Sub-GHz Chip | Texas Instruments CC1101 — up to **+10 dBm** TX power |
| 2.4GHz Chip | Nordic nRF24L01+ with PA + LNA — up to **+20 dBm** TX power |
| Interface | 18-Pin SPI/GPIO (native Cardputer ADV header) |
| Voltage Regulator | ME6211 Low-Noise LDO |
| Power Stability | 100µF Tantalum Capacitor Array |
| Band Switching | Hardware mutual-exclusion (automatic) |
| Firmware | Bruce (native `brucepins.conf` support) |
| Antennas Included | 2× High-Gain (1× Sub-GHz, 1× 2.4GHz) |
| Soldering Required | None |

---

## Key Features

### Automatic Dual-Band Switching
The Hydra RF PCB implements a **hardware mutual-exclusion circuit** between the CC1101 and nRF24L01. When Bruce firmware activates one chip, the other is electronically isolated. There is no manual band-select switch and no software overhead for the transition.

### Transient-Stabilized Power Rail
RF transmit bursts create instantaneous current spikes that can destabilize poorly designed modules. The Hydra RF addresses this with an **ME6211 LDO** and a **100µF tantalum capacitor array**, maintaining a clean voltage rail throughout sustained scanning, sniffing, and replay operations.

### Precision-Tuned Antenna Circuitry
Each frequency band has an independently optimized RF front end. Combined with the included high-gain antennas, this delivers measurably better range and sensitivity compared to generic breakout boards — important for real-world field use.

### Zero-Modification Integration
The module uses only the standard 18-Pin expansion header of the Cardputer ADV. No soldering, no modification to the host device, no loss of warranty.

### Bruce Firmware Native Support
Bruce firmware's `brucepins.conf` system is the intended configuration method. The module activates fully once the correct GPIO pins are set in the config file via WebUI — no custom code required.

---

## Setup Guide

### Watch the Setup Video

[![PINGEQUA Hydra RF — Auto-Switching Setup Guide on YouTube (Bruce Pins)](https://img.youtube.com/vi/e45JZ9Y7GBI/maxresdefault.jpg)](https://www.youtube.com/watch?v=e45JZ9Y7GBI)

> **[Ultimate Cardputer ADV Module: PINGEQUA Hydra RF Auto-Switching Setup Guide (Bruce Pins)](https://www.youtube.com/watch?v=e45JZ9Y7GBI)** — official walkthrough on the [PINGEQUA YouTube channel](https://www.youtube.com/@PINGEQUA). Covers physical install, `brucepins.conf` editing via WebUI, and CC1101 / nRF24 activation. The procedure is identical for all three regional variants (424 Cap / 824 Pro / 924 Pro) — only the final frequency differs.

---

### Requirements

- M5Stack Cardputer ADV
- A desktop with **Chrome or Edge** + a **USB-C data cable** (for the one-click web flasher; Safari / Firefox are not supported)
- This module + included antennas
- *(Manual fallback only)* PC or smartphone for WebUI access

> **Firmware note:** The current upstream stable, **Bruce 1.16** (released 2026-07-24), works with this module and is what the one-click flasher below preselects — keep the default. Historically **v1.15 could reboot the Cardputer unexpectedly** (e.g. during RF Scan) — a firmware bug, not a hardware fault. If a particular build misbehaves on your unit, flashing an older release is a valid thing to try: every build is a complete image, so you can move between releases with a single flash. Older releases: [github.com/pr3y/Bruce/releases](https://github.com/pr3y/Bruce/releases).

---

### Step 1 — Physical Installation

1. Power off the Cardputer ADV
2. Align the Hydra RF module with the 18-Pin expansion header on the Cardputer ADV
3. Press firmly and evenly until fully seated — all 18 pins must make contact
4. Screw on the Sub-GHz antenna to the CC1101 SMA port
5. Screw on the 2.4GHz antenna to the nRF24 SMA port

---

### Step 2 — One-Click Flash & Auto-Config (recommended)

Our web flasher installs Bruce **and then automatically writes _and verifies_ the Hydra `brucepins.conf` for you** — no manual pin editing.

1. **Remove the SD card first** — an old config on the card can interfere — and format it before reuse.
2. In **Chrome or Edge** on a desktop, open the one-click flasher:

   ```
   https://flash.pingequa.com/devices/cardputer-bruce
   ```

3. Connect the Cardputer ADV over USB-C, click **Connect**, choose the serial port in the popup, then click **Flash**.
   - Keep the preselected version — the page always offers the current upstream stable (**1.16** as of 2026-07-24). The Cardputer ADV (ESP32-S3) enters flash mode automatically — no buttons to hold.
4. **Auto-config:** after flashing, the page waits for the device to reboot, then writes and verifies the pin config automatically. You're done when the log shows:

   ```
   Module config applied and verified
   ```

5. Reinsert the SD card. The module is ready — skip to **Step 4**.

> **If auto-config didn't complete:** wait until the device reaches the Bruce main screen, then click **Apply module config** on the flasher page to retry. If the reinserted SD card holds an old `brucepins.conf`, the device may report a config error — delete it or format the card. As a last resort, use the manual fallback in Step 3.

---

### Step 3 — Manual `brucepins.conf` via WebUI (last-resort fallback)

Rarely needed — only if the one-click auto-config and the **Apply module config** retry both fail. All three Hydra RF models use the same GPIO pin assignment — identical regardless of which frequency variant you own.

**Access the WebUI:**

1. On the Cardputer ADV, navigate to **Files → WebUI**
2. The device will broadcast a Wi-Fi access point — connect your PC or phone to it
3. Open the IP address shown on the Cardputer ADV screen in a browser
   - Username: `admin`
   - Password: `bruce`
4. Open the file **`brucepins.conf`**

**Enter these values:**

```ini
# CC1101 — Sub-GHz transceiver
CC1101_CS  = 13
CC1101_GDO = 5

# NRF24L01 — 2.4GHz transceiver
NRF24_CS   = 6
NRF24_CE   = 4
```

5. Click **Save**
6. **Restart the device** (mandatory — changes only apply after reboot)

> ⚠️ **Critical:** You must update `brucepins.conf` in **both SD card and LittleFS**. If only one is updated, the module may fail to initialize on some boot paths. Edit both locations.

---

### Step 4 — Activate CC1101 and Set Frequency

> **This is the only step that differs between the three models.**

In Bruce firmware:

```
RF → Config → RF Module → CC1101
RF → Frequency → [select your frequency]
```

| Your Model | Select This Frequency |
|---|---|
| Hydra RF 424 Cap | **433.00 MHz** |
| Hydra RF 824 Pro | **868.35 MHz** |
| Hydra RF 924 Pro | **915.00 MHz** |

Once set, you can use all Sub-GHz features: signal sniffing, raw capture, replay, frequency scanning.

---

### Step 5 — Activate nRF24L01 (2.4GHz)

In Bruce firmware:

```
Main Menu → [any NRF24 tool, e.g. NRF Spectrum, NRF Scanner]
Tool Settings → SPI Mode
```

The 2.4GHz band is independent from Sub-GHz at both hardware and software levels. You can switch between bands at any time through the firmware menu.

---

## GPIO Quick Reference

```
┌──────────────────────────────────────────┐
│        brucepins.conf — Hydra RF         │
├──────────────────────────┬───────────────┤
│ CC1101  CS  (Chip Select)│  GPIO 13      │
│ CC1101  GDO0 (Interrupt) │  GPIO 5       │
├──────────────────────────┼───────────────┤
│ NRF24   CS  (Chip Select)│  GPIO 6       │
│ NRF24   CE  (Enable)     │  GPIO 4       │
└──────────────────────────┴───────────────┘
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Module not detected after flashing | Auto-config didn't apply, or an old `brucepins.conf` remains | After the device boots, click **Apply module config** on the flasher page; delete/format the SD card if it holds an old `brucepins.conf`; last resort, apply the manual config (Step 3) in **both** SD card and LittleFS |
| Cardputer reboots unexpectedly (e.g. on RF Scan) | Known on Bruce **v1.15** — a firmware bug, not a hardware fault | Re-flash via the [one-click flasher](https://flash.pingequa.com/devices/cardputer-bruce), which preselects the current stable. If it persists on the current build, try an older release from [github.com/pr3y/Bruce/releases](https://github.com/pr3y/Bruce/releases) |
| No serial port in the flasher | Charge-only cable or browser unsupported | Use a USB-C **data** cable; flash from **Chrome / Edge** desktop (Safari / Firefox can't) |
| Module not detected at boot | `brucepins.conf` not updated in both storage locations | Edit config in **both** SD card and LittleFS |
| Module detected but no signal | Antenna not attached or loose | Fully tighten both SMA antennas |
| WebUI not accessible | Device not in WebUI mode | Navigate to Files → WebUI; reconnect to the broadcasted Wi-Fi |
| Frequency option grayed out | RF Module not set to CC1101 | Go to RF → Config → RF Module → select CC1101 first |
| Device crashes during TX | Power instability on host | Ensure Cardputer ADV battery is adequately charged |
| Changes not persisting after reboot | Edited wrong storage location | Confirm edits saved to both SD and LittleFS |

---

## Use Cases

**Sub-GHz RF Research (CC1101)**
- Capture and analyze signals from ISM-band devices: key fobs, garage door remotes, door/window sensors, weather stations, smart meters
- Raw signal recording and replay for protocol analysis
- Frequency sweep scanning across the Sub-GHz ISM spectrum
- LoRa and Z-Wave adjacent-frequency monitoring

**2.4GHz Research (nRF24L01)**
- 2.4GHz spectrum visualization and interference analysis
- nRF24 protocol sniffing and channel hopping
- BLE-adjacent band monitoring

**Platform Use Cases**
- IoT and wireless protocol education and STEM coursework
- Portable wardriving and field spectrum surveys
- Hardware security research in authorized lab environments
- RF-based CTF (Capture the Flag) challenges

---

## Compatibility

| Component | Requirement |
|---|---|
| Host Device | M5Stack Cardputer ADV **only** |
| Firmware | Bruce — current upstream stable (1.16 as of 2026-07-24); older releases are a valid fallback if a build misbehaves |
| Interface | 18-Pin SPI/GPIO expansion header |
| Power Source | Via host device (Cardputer ADV internal battery) |

> This module is **not compatible** with the original M5Stack Cardputer (non-ADV version), M5StickC, M5StickC Plus, or any other M5Stack device without the 18-Pin expansion header.

> **M5Stack CardputerZero:** the Hydra also works on the Linux-based CardputerZero with Bruce for CardputerZero, after a one-line boot overlay. See the community notes in [docs/setup-cardputerzero.md](docs/setup-cardputerzero.md).

---

## Package Contents

| Item | Quantity |
|---|---|
| Hydra RF Module (your chosen variant) | 1× |
| High-Gain Sub-GHz Antenna | 1× |
| High-Gain 2.4GHz Antenna | 1× |

M5Stack Cardputer ADV host device — **not included**.

| 424 Cap (433 MHz) kit | 924 Pro (868 / 915 MHz) kit |
|---|---|
| ![Hydra RF 424 Cap kit contents — PCB, 433 MHz antenna, 2.4GHz antenna, Cap shells, screws](images/hydra-rf-424-cap-kit.jpg) | ![Hydra RF 924 Pro kit contents — PCB front and back, 915 MHz antenna, 2.4GHz antenna, Pro shells, screws](images/hydra-rf-924-pro-kit.jpg) |

---

## Legal Notice

This hardware is designed for authorized wireless protocol research, security education, and lawful testing only. It does not carry FCC, CE, ETSI, or any other regional radio certification. RF transmission is subject to local regulations — before transmitting on any frequency, verify that your use is permitted in your country. The user is solely responsible for regulatory compliance. Unauthorized interception or interference with wireless communications is illegal in most jurisdictions.

---

## Warranty & Returns

- 14-day return window for unused, unopened items
- Limited warranty covering manufacturing defects
- Not covered: damage from incorrect flashing, overvoltage, physical modification, or misuse

---

## Where to Buy

**PINGEQUA Official Store** (recommended — direct from manufacturer, fastest firmware/spec updates)

- [Hydra RF 424 Cap — 433 MHz](https://www.pingequa.com/products/cardputer-adv-hydra-rf-424?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-424&utm_content=cardputer-adv-hydra-rf-readme)
- [Hydra RF 824 Pro — 868 MHz](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-824&utm_content=cardputer-adv-hydra-rf-readme)
- [Hydra RF 924 Pro — 915 MHz](https://www.pingequa.com/products/cardputer-adv-hydra-rf-924?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-924&utm_content=cardputer-adv-hydra-rf-readme)

**Amazon** — search **`pingequa cardputer`** to find the Hydra RF series on your regional Amazon site (.com / .co.uk / .de / .co.jp etc.).

**AliExpress** — search **`pingequa cardputer`** to find the Hydra RF series in the official PINGEQUA store.

> Tip: regardless of channel, verify the listing ships the variant for **your region's ISM band** (433 / 868 / 915 MHz) before ordering.

---

## Related Resources

| Resource | URL |
|---|---|
| PINGEQUA Official Store | [pingequa.com](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=cardputer-adv-hydra-rf-readme) |
| PINGEQUA Wiki | [pingequa.com/pages/wiki](https://www.pingequa.com/pages/wiki?utm_source=github&utm_medium=referral&utm_campaign=hydra-rf&utm_content=cardputer-adv-hydra-rf-readme) |
| Official Setup Documentation | [Setup Guide](https://www.pingequa.com/pages/support-m5stack-cardputer-adv-hydra-rf-924-devboard?utm_source=github&utm_medium=referral&utm_campaign=hydra-rf&utm_content=cardputer-adv-hydra-rf-readme) |
| Bruce Firmware (GitHub) | https://github.com/pr3y/Bruce |
| PINGEQUA YouTube Channel | https://www.youtube.com/@PINGEQUA |

---

*Community-maintained documentation. For official product support, visit [pingequa.com](https://www.pingequa.com/?utm_source=github&utm_medium=referral&utm_campaign=brand&utm_content=cardputer-adv-hydra-rf-readme).*
