# Hydra RF 924 Pro Setup Guide
## 915 MHz CC1101 + nRF24 for M5Stack Cardputer ADV

> **Region:** United States · Canada · Australia · Brazil · Argentina  
> **Sub-GHz Frequency:** 915.00 MHz  
> **Model:** Hydra RF 924 Pro

![Hydra RF 924 Pro kit — PCB front and back with CC1101 (915 MHz) and nRF24 (2.4G), 915 MHz antenna, 2.4G antenna, Pro shells, mounting screws](../images/hydra-rf-924-pro-kit.jpg)

For full hardware specifications and a model comparison, see the [main README](../README.md).

> 📺 **Video walkthrough:** [Ultimate Cardputer ADV Module: PINGEQUA Hydra RF Auto-Switching Setup Guide (Bruce Pins)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) — same procedure as below; just select **915.00 MHz** in Step 6.

---

## Who Is This For?

The **Hydra RF 924 Pro** is the correct variant if you are located in:

- United States, Canada, Mexico
- Australia, New Zealand
- Brazil, Argentina, Chile, Colombia
- Most of Latin America

---

## Common 915 MHz Devices in Your Region

| Device Type | Protocol / Standard | Examples |
|---|---|---|
| LPWAN / IoT | LoRaWAN US915 | The Things Network, Helium Network nodes |
| Smart home | Z-Wave US | SmartThings, Ring, Leviton Z-Wave devices |
| Smart metering | US/AU utility standard | Electric, gas, water AMI/AMR meters |
| Garage door openers | 315 / 915 MHz | Chamberlain, LiftMaster (newer models) |
| Automotive | US TPMS | Tire pressure monitoring (major US vehicle brands) |
| Agricultural IoT | LoRa / custom | Soil sensors, irrigation controllers |

---

## brucepins.conf — Pin Configuration

```ini
# CC1101 — Sub-GHz (915 MHz)
CC1101_CS  = 13
CC1101_GDO = 5

# NRF24L01 — 2.4GHz
NRF24_CS   = 6
NRF24_CE   = 4
```

> Edit `brucepins.conf` in **both SD card and LittleFS**. Save and reboot.

---

## Frequency Selection in Bruce Firmware

```
RF → Config → RF Module → CC1101
RF → Frequency → 915.00 MHz
```

---

## Setup Steps (Quick Reference)

1. Install module on Cardputer ADV 18-Pin header, attach antennas
2. Flash latest [Bruce firmware](https://github.com/pr3y/Bruce)
3. Enter `brucepins.conf` values via WebUI (both SD + LittleFS)
4. Reboot device
5. Navigate to RF → Config → RF Module → CC1101
6. Set frequency to **915.00 MHz**

Full step-by-step instructions: [README.md Setup Guide](../README.md#setup-guide)

---

## Legal Notice

This module is intended for authorized research, education, and lawful testing only. It does not carry FCC, IC, or ACMA certification. Before transmitting on any frequency, verify that your use is permitted under the radio regulations in your country. The user is solely responsible for regulatory compliance.

---

## Troubleshooting

See [README.md Troubleshooting](../README.md#troubleshooting) for the complete table.

**915 MHz specific:** The US ISM band spans 902–928 MHz. If 915.00 MHz yields no results for a known device, try scanning the wider band. Some legacy US devices operate at 908.42 MHz (Z-Wave US) or 916–920 MHz.

---

## Buy

**Official store:** [Hydra RF 924 Pro — PINGEQUA Store](https://www.pingequa.com/products/m5stack-cardputer-adv-hydra-rf-924-pro?utm_source=github&utm_medium=docs_setup&utm_campaign=hydra-rf)

**Amazon / AliExpress:** search **`pingequa cardputer`** on your regional Amazon or on AliExpress.
