# Hydra RF 824 Setup Guide — 868 MHz (Cardputer ADV)

> **Model:** PINGEQUA Hydra RF 824 · **Default Sub-GHz Frequency:** `868.35 MHz` (TI CC1101) + `2.4 GHz` (nRF24L01+)  
> **Host:** M5Stack Cardputer ADV (**14-Pin EXT** only · not compatible with original Cardputer v1.0 / v1.1 · **no LoRa**)  
> **Regions:** European Union · United Kingdom · Scandinavia · Switzerland

![Hydra RF kit — PCB with CC1101 and nRF24, Sub-GHz antenna, 2.4 GHz antenna, enclosure, mounting screws (Hydra RF 824 shares this form factor)](../images/hydra-rf-924-pro-kit.jpg)

For full hardware pinouts, Preview vs Official Stable comparison, and AGPL-3.0 SHA-256 verification, see the [main README](../README.md) or the [Official Hydra RF Wiki](https://wiki.pingequa.com/hydra-rf).

---

## 3-Step Zero-Config Setup (`1.17-dev · PINGEQUA Preview`)

1. **Flash `1.17-dev · PINGEQUA Preview`**: open **[flash.pingequa.com/devices/cardputer-bruce](https://flash.pingequa.com/devices/cardputer-bruce)** in desktop Chrome, Edge, or Firefox 151+. Switch Cardputer ADV side power **OFF**, connect a USB-C data cable, and flash the preselected **`1.17-dev · PINGEQUA Preview`** build (`bruce-preview-20261222`). You can switch back to unmodified `1.17 · Official Stable` in the same dropdown anytime.
2. **Power OFF, Align Orientation & Tighten Antennas**: keep Cardputer ADV **OFF**. Facing the screen and keyboard, keep the **868 MHz Sub-GHz SMA on the LEFT (screen side)** and the **2.4 GHz SMA on the RIGHT (STAMP S3A side)** with the back QR facing rear. Press the **14-Pin EXT** header flush, tighten both antennas, then power **ON**.
3. **Open `RF` or `NRF24` Directly**: zero `/brucePins.conf` editing required. Bruce auto-detects Hydra RF in `<20 ms`, engages the `>600 MHz` antenna switch path (`G15 + GDO2`) automatically, and places **`Freq:`** at index 0 of the `RF` menu so you can select **`868.35 MHz`** (plus Fine Step `±0.05 MHz` and Custom Input) in 1 tap.

---

<details>
<summary><strong>Using 1.17 · Official Stable Bruce? Manual <code>/brucePins.conf</code> Fallback (5 Steps + Legacy Video)</strong></summary>

<br>

Unmodified `1.17 · Official Stable` does not auto-detect Hydra RF or drive the automatic `G15 + GDO2` 3-band antenna switch yet (pending [BruceDevices/firmware#3237](https://github.com/BruceDevices/firmware/pull/3237)):

1. On Cardputer ADV, open **`Files -> WebUI`**, join the Wi-Fi hotspot, and open the displayed IP (`admin` / `bruce`).
2. Open **`/brucePins.conf`** in **both SD card and LittleFS**.
3. Save these exact pins to **both** storage locations:
   ```ini
   # CC1101 Sub-GHz (868 MHz)
   CC1101_CS  = 13
   CC1101_GDO = 5

   # nRF24L01+ 2.4 GHz
   NRF24_CS   = 6
   NRF24_CE   = 4
   ```
4. **Reboot** Cardputer ADV.
5. Activate both radios:
   - **Sub-GHz**: `RF -> Config -> RF Module -> CC1101`, then `RF -> Config -> RF Frequency -> 868.35 MHz`.
   - **2.4 GHz**: open any `NRF24` tool and select **`SPI Mode`**.

> **Legacy Video Reference:** [PINGEQUA Hydra RF Manual `/brucePins.conf` Setup (YouTube)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) covers the older manual WebUI workflow for Official Stable Bruce. For automatic `G15 + GDO2` 868 MHz antenna routing and zero-config setup, use `1.17-dev · PINGEQUA Preview` above.

</details>

---

## Who Is Hydra RF 824 For?

- European Union (Germany, France, Netherlands, Spain, Italy, Poland, etc.)
- United Kingdom
- Scandinavia (Sweden, Norway, Denmark, Finland)
- Switzerland, Austria, Belgium

### Common 868 MHz Sub-GHz SRD / ISM Devices (Non-LoRa FSK / OOK / ASK)

| Device Type | Standard / Modulation | Examples |
|---|---|---|
| Home security & SRD | EU 868 MHz SRD (OOK / FSK) | Door/window contacts, PIR sensors, alarm remotes |
| Gate & garage remotes | EU 868.30 / 868.35 MHz | Hörmann, Somfy, Marantec, Came (fixed/research) |
| Building automation | KNX RF, EnOcean, Homematic | Wireless wall switches, HVAC & radiator sensors |
| Smart metering | Wireless M-Bus (868 MHz FSK) | EU water, gas, and electricity telemetry sensors |
| Automotive | EU 868 MHz sensors | Regional FSK/ASK key fobs and telemetry |

*Note: TI CC1101 handles ASK/OOK/FSK/MSK Sub-GHz modulation — it is not a LoRa (CSS) transceiver.*

---

## 868 MHz Troubleshooting Tips

- **Not detected or weak 868 MHz signal?** Confirm you flashed `1.17-dev · PINGEQUA Preview` so automatic `G15 + GDO2` 3-band antenna routing is active, reseat the 14-pin EXT header and microSD card with power OFF, or run the [Hydra RF Browser Diagnostic](https://flash.pingequa.com/troubleshooting/hydra-rf-not-found).
- **Scanning nearby EU SRD channels:** use index-0 `Freq:` -> `Fine Step` (`±0.05 MHz`) or `Custom Input` to test `868.30`, `868.35`, `868.42`, and `868.95 MHz`.
- Full troubleshooting table: [main README](../README.md#quick-troubleshooting) · [Hydra RF Wiki](https://wiki.pingequa.com/hydra-rf).

---

## Legal Notice

For educational purposes, authorized wireless protocol research, and lawful testing only. This module does not carry CE, ETSI, or UKCA radio certification; verify permitted frequencies and transmit regulations in your jurisdiction before transmitting.

## Where to Buy

- **Official Store**: [Hydra RF 824 (868 MHz) — PINGEQUA Store](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824?utm_source=github&utm_medium=referral&utm_campaign=cp-hydra-824&utm_content=cardputer-adv-hydra-rf-setup-868mhz)
- **All Cardputer Modules**: [www.pingequa.com/collections/for-cardputer](https://www.pingequa.com/collections/for-cardputer?utm_source=github&utm_medium=referral&utm_campaign=hydra-rf&utm_content=cardputer-adv-hydra-rf-setup-868mhz)
- **Amazon / AliExpress**: search **`pingequa cardputer`**.
