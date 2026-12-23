# Hydra RF 424 Setup Guide — 433 MHz (Cardputer ADV)

> **Model:** PINGEQUA Hydra RF 424 · **Default Sub-GHz Frequency:** `433.92 MHz` (TI CC1101) + `2.4 GHz` (nRF24L01+)  
> **Host:** M5Stack Cardputer ADV (**14-Pin EXT** only · not compatible with original Cardputer v1.0 / v1.1 · **no LoRa**)  
> **Regions:** Asia · Europe (secondary ISM) · Middle East · Global 433 MHz ISM

![Hydra RF 424 kit — PCB with CC1101 (433 MHz) and nRF24 (2.4 GHz), 433 MHz antenna, 2.4 GHz antenna, enclosure, mounting screws](../images/hydra-rf-424-cap-kit.jpg)

For full hardware pinouts, Preview vs Official Stable comparison, and AGPL-3.0 SHA-256 verification, see the [main README](../README.md) or the [Official Hydra RF Wiki](https://wiki.pingequa.com/hydra-rf).

---

## 3-Step Zero-Config Setup (`1.17-dev · PINGEQUA Preview`)

1. **Flash `1.17-dev · PINGEQUA Preview`**: open **[flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce)** in desktop Chrome, Edge, or Firefox 151+. Switch Cardputer ADV side power **OFF**, connect a USB-C data cable, and flash the preselected **`1.17-dev · PINGEQUA Preview`** build (`bruce-preview-20261222`). You can switch back to unmodified `1.17 · Official Stable` in the same dropdown anytime.
2. **Power OFF, Align Orientation & Tighten Antennas**: keep Cardputer ADV **OFF**. Facing the screen and keyboard, keep the **433 MHz Sub-GHz SMA on the LEFT (screen side)** and the **2.4 GHz SMA on the RIGHT (STAMP S3A side)** with the back QR facing rear. Press the **14-Pin EXT** header flush, tighten both antennas, then power **ON**.
3. **Open `RF` or `NRF24` Directly**: zero `/brucePins.conf` editing required. Bruce auto-detects Hydra RF in `<20 ms`, locks **`433.92 MHz`** with fast narrowband scanning, and places **`Freq:`** at index 0 of the `RF` menu for 1-tap switching (`315 / 433.92 / 868.35 / 915 MHz`, Fine Step `±0.05 MHz`, Custom Input).

---

<details>
<summary><strong>Using 1.17 · Official Stable Bruce? Manual <code>/brucePins.conf</code> Fallback (5 Steps + Legacy Video)</strong></summary>

<br>

Unmodified `1.17 · Official Stable` does not auto-detect Hydra RF yet (pending [BruceDevices/firmware#3237](https://github.com/BruceDevices/firmware/pull/3237)):

1. On Cardputer ADV, open **`Files -> WebUI`**, join the Wi-Fi hotspot, and open the displayed IP (`admin` / `bruce`).
2. Open **`/brucePins.conf`** in **both SD card and LittleFS**.
3. Save these exact pins to **both** storage locations:
   ```ini
   # CC1101 Sub-GHz (433 MHz)
   CC1101_CS  = 13
   CC1101_GDO = 5

   # nRF24L01+ 2.4 GHz
   NRF24_CS   = 6
   NRF24_CE   = 4
   ```
4. **Reboot** Cardputer ADV.
5. Activate both radios:
   - **Sub-GHz**: `RF -> Config -> RF Module -> CC1101`, then `RF -> Config -> RF Frequency -> 433.92 MHz`.
   - **2.4 GHz**: open any `NRF24` tool and select **`SPI Mode`**.

> **Legacy Video Reference:** [PINGEQUA Hydra RF Manual `/brucePins.conf` Setup (YouTube)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) covers the older manual WebUI workflow for Official Stable Bruce. For zero-config setup, automatic `G15 + GDO2` 3-band switching, and no-reboot hot-plug, use `1.17-dev · PINGEQUA Preview` above.

</details>

---

## Who Is Hydra RF 424 For?

- China, Japan, South Korea, Taiwan, Southeast Asia
- Europe (433.92 MHz ISM band alongside 868 MHz)
- Middle East, India, and global 433 MHz ISM regions

### Common 433 MHz Sub-GHz ISM Devices (ASK / OOK / FSK)

| Device Type | Examples |
|---|---|
| Remote controls | Ceiling fans, lighting, RF power sockets |
| Automotive & sensors | Key fobs, 433 MHz TPMS, parking sensors |
| Home security | Door/window sensors, PIR motion sensors, alarm remotes |
| Weather & environment | Wireless weather stations, temperature/humidity transmitters |
| Home automation | 433 MHz relay modules, RF switches, gate remotes |

---

## 433 MHz Troubleshooting Tips

- **Not detected?** Confirm you flashed `1.17-dev · PINGEQUA Preview` (or saved `/brucePins.conf` in **both** SD card and LittleFS), reseat the 14-pin EXT header and microSD card with power OFF, or run the [Hydra RF Browser Diagnostic](https://flash.pingequa.com/troubleshooting/hydra-rf-not-found).
- **Known 433 MHz device not showing up?** Not every device transmits on exactly `433.92 MHz` — use index-0 `Freq:` -> `Fine Step` (`±0.05 MHz`) or check nearby channels such as `433.42 MHz`, `434.00 MHz`, and `434.77 MHz`.
- Full troubleshooting table: [main README](../README.md#quick-troubleshooting) · [Hydra RF Wiki](https://wiki.pingequa.com/hydra-rf).

---

## Legal Notice

For educational purposes, authorized wireless protocol research, and lawful testing only. This module does not carry regional radio certification; verify permitted frequencies and transmit regulations in your jurisdiction before transmitting.

## Where to Buy

- **Official Store**: [Hydra RF 424 (433 MHz) — PINGEQUA Store](https://www.pingequa.com/products/cardputer-adv-hydra-rf-424?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-424&utm_content=cardputer-adv-hydra-rf-setup-433mhz)
- **All Cardputer Modules**: [www.pingequa.com/collections/for-cardputer](https://www.pingequa.com/collections/for-cardputer?utm_source=github&utm_medium=referral&utm_campaign=hydra-rf&utm_content=cardputer-adv-hydra-rf-setup-433mhz)
- **Amazon / AliExpress**: search **`pingequa cardputer`**.
