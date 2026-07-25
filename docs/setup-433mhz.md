# Hydra RF 424 Cap Setup Guide
## 433 MHz CC1101 + nRF24 for M5Stack Cardputer ADV

> **Region:** Asia · Europe · Middle East  
> **Sub-GHz Frequency:** 433.00 MHz  
> **Model:** Hydra RF 424 Cap

![Hydra RF 424 Cap kit — PCB with CC1101 (433 MHz) and nRF24 (2.4G), 433 MHz antenna, 2.4G antenna, Cap shells, mounting screws](../images/hydra-rf-424-cap-kit.jpg)

For full hardware specifications and a model comparison, see the [main README](../README.md).

> 📺 **Video walkthrough:** [Ultimate Cardputer ADV Module: PINGEQUA Hydra RF Auto-Switching Setup Guide (Bruce Pins)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) — same procedure as below; just select **433.00 MHz** in Step 6.

---

## Who Is This For?

The **Hydra RF 424 Cap** is the correct variant if you are located in:

- China, Japan, South Korea, Taiwan, Southeast Asia
- Most of Europe (433 MHz is a secondary ISM band alongside 868 MHz)
- Middle East, India, most of Africa

The 433 MHz band is one of the most widely used unlicensed ISM frequencies globally, covering a broad range of consumer wireless devices.

---

## Common 433 MHz Devices in Your Region

| Device Type | Examples |
|---|---|
| Remote controls | Ceiling fans, lighting, power sockets |
| Automotive | Car key fobs, TPMS (tire pressure sensors), parking sensors |
| Security systems | Door/window sensors, PIR motion detectors, alarm remotes |
| Environmental sensors | Wireless weather stations, temperature/humidity transmitters |
| Home automation | 433 MHz relay modules, smart plugs, RF switches |
| Industrial IoT | SCADA sensors, asset trackers |

---

## brucepins.conf — Pin Configuration

```ini
# CC1101 — Sub-GHz (433 MHz)
CC1101_CS  = 13
CC1101_GDO = 5

# NRF24L01 — 2.4GHz
NRF24_CS   = 6
NRF24_CE   = 4
```

Access WebUI: **Files → WebUI** on your Cardputer ADV, then connect to the broadcasted Wi-Fi hotspot.

> Edit `brucepins.conf` in **both SD card and LittleFS**. Save and reboot.

---

## Frequency Selection in Bruce Firmware

```
RF → Config → RF Module → CC1101
RF → Frequency → 433.00 MHz
```

> For fine-tuned scanning, Bruce also allows manual frequency entry. Common 433 MHz sub-frequencies include 433.42 MHz and 434.77 MHz used by some European device manufacturers.

---

## Setup Steps (Quick Reference)

1. Install module on Cardputer ADV 18-Pin header, attach antennas
2. Flash latest [Bruce firmware](https://github.com/pr3y/Bruce)
3. Enter `brucepins.conf` values via WebUI (both SD + LittleFS)
4. Reboot device
5. Navigate to RF → Config → RF Module → CC1101
6. Set frequency to **433.00 MHz**

Full step-by-step instructions: [README.md Setup Guide](../README.md#setup-guide)

---

## Legal Notice

This module is intended for authorized research, education, and lawful testing only. It does not carry any regional radio certification. Before transmitting on any frequency, verify that your use is permitted under the radio regulations in your country. The user is solely responsible for regulatory compliance. Passive reception (listening only) carries different requirements than active transmission — check your local rules before operating.

---

## Troubleshooting

See [README.md Troubleshooting](../README.md#troubleshooting) for the complete table.

**433 MHz specific:** If you cannot detect signals from a known device, try scanning nearby frequencies (433.42, 434.00, 434.77 MHz) — not all 433 MHz devices use exactly 433.00 MHz.

---

## Buy

**Official store:** [Hydra RF 424 Cap — PINGEQUA Store](https://www.pingequa.com/products/m5stack-cardputer-adv-2-in-1-rf-module?utm_source=github&utm_medium=docs_setup&utm_campaign=hydra-rf)

**Amazon / AliExpress:** search **`pingequa cardputer`** on your regional Amazon or on AliExpress.
