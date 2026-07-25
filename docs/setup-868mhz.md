# Hydra RF 824 Pro Setup Guide
## 868 MHz CC1101 + nRF24 for M5Stack Cardputer ADV

> **Region:** European Union · United Kingdom · Scandinavia  
> **Sub-GHz Frequency:** 868.35 MHz  
> **Model:** Hydra RF 824 Pro

![Hydra RF Pro DevBoard kit — PCB with CC1101 and nRF24, Sub-GHz antenna, 2.4G antenna, Pro shells, mounting screws (824 Pro shares this form factor)](../images/hydra-rf-924-pro-kit.jpg)

For full hardware specifications and a model comparison, see the [main README](../README.md).

> 📺 **Video walkthrough:** [Ultimate Cardputer ADV Module: PINGEQUA Hydra RF Auto-Switching Setup Guide (Bruce Pins)](https://www.youtube.com/watch?v=e45JZ9Y7GBI) — same procedure as below; just select **868.35 MHz** in Step 6.

---

## Who Is This For?

The **Hydra RF 824 Pro** is the correct variant if you are located in:

- European Union (Germany, France, Netherlands, Spain, Italy, Poland, etc.)
- United Kingdom
- Scandinavia (Sweden, Norway, Denmark, Finland)
- Switzerland, Austria, Belgium

---

## Common 868 MHz Devices in Your Region

| Device Type | Protocol / Standard | Examples |
|---|---|---|
| Smart home | Z-Wave EU | Fibaro, Aeotec, Homey devices |
| LPWAN / IoT | LoRaWAN EU868 | TTN nodes, Dragino sensors, smart city infrastructure |
| Smart metering | EU utility standard | Electricity, gas, and water smart meters |
| Alarm systems | EU SRD band | Door/window contacts, PIR sensors, sirens |
| Building automation | KNX RF, EnOcean | Energy harvesting wireless switches, HVAC sensors |
| Automotive | EU TPMS | Tire pressure monitoring systems |

---

## brucepins.conf — Pin Configuration

```ini
# CC1101 — Sub-GHz (868 MHz)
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
RF → Frequency → 868.35 MHz
```

---

## Setup Steps (Quick Reference)

1. Install module on Cardputer ADV 18-Pin header, attach antennas
2. Flash latest [Bruce firmware](https://github.com/pr3y/Bruce)
3. Enter `brucepins.conf` values via WebUI (both SD + LittleFS)
4. Reboot device
5. Navigate to RF → Config → RF Module → CC1101
6. Set frequency to **868.35 MHz**

Full step-by-step instructions: [README.md Setup Guide](../README.md#setup-guide)

---

## Legal Notice

This module is intended for authorized research, education, and lawful testing only. It does not carry CE, ETSI, or any other regional certification. Before transmitting on any frequency, verify that your use is permitted under the radio regulations in your country. The user is solely responsible for regulatory compliance.

---

## Troubleshooting

See [README.md Troubleshooting](../README.md#troubleshooting) for the complete table.

**868 MHz specific:** If scanning for Z-Wave devices, try 868.42 MHz specifically. For LoRaWAN nodes, scan 868.10, 868.30, and 868.50 MHz in sequence.

---

## Buy

**Official store:** [Hydra RF 824 Pro — PINGEQUA Store](https://www.pingequa.com/products/cardputer-adv-hydra-rf-824-pro-devboard-868mhz-cc1101-2-4g-nrf24-auto-switching-optimized-power-antenna-circuitry-for-enhanced-stability-signal-strength-bruce-firmware-ready?utm_source=github&utm_medium=docs_setup&utm_campaign=hydra-rf)

**Amazon / AliExpress:** search **`pingequa cardputer`** on your regional Amazon or on AliExpress.
