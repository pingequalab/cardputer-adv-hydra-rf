# Hydra RF on the M5Stack CardputerZero
## Community setup notes (tested with the Hydra RF 424 Cap)

> **Host:** M5Stack CardputerZero (Raspberry Pi CM0, Linux), not the Cardputer ADV
> **Firmware:** the Linux app [Bruce for CardputerZero](https://github.com/BruceDevices/CardputerZero) (APPLaunch app store package `brucecardputerzero`), not the ESP32 Bruce firmware
> **Tested:** Hydra RF 424 Cap (433 MHz CC1101 + nRF24), CardputerZero on Debian 13, Bruce for CardputerZero 0.2.0 from the app store plus the changes noted below

The CardputerZero's cap header has the same shape as the Cardputer ADV's, so the
Hydra fits and is powered from the HAT 5V rail. The ESP32 steps in the other
guides (`brucepins.conf`, the web flasher) do not apply: the CardputerZero runs
Linux, and Bruce for CardputerZero finds the Hydra on its own.

---

## Pin Mapping on the CardputerZero

| Hydra signal | Header pin | CardputerZero GPIO |
|---|---|---|
| CC1101 CS | 12 | G14 |
| CC1101 GDO0 | 13 | G7 |
| nRF24 CS | 5 | G22 |
| nRF24 CE | 3 | G23 |
| SPI SCK / MOSI / MISO | 7 / 9 / 11 | G11 / G10 / G9 |

Bruce for CardputerZero reports the cap as **Pingequa** under
**RF → Detect / refresh CC1101 CAP**:

```
[cap-detect] Pingequa
  CC1101    : CS=G14 GDO0=G7 SW0=- RST=G26
  nRF24     : CS=G22 CE=G23 IRQ=- RST=G26
```

---

## Step 1: Free GPIO7 for the CC1101 GDO0

The CardputerZero's board overlay (`cardputerzero-v5-overlay`) claims GPIO7 as
SPI0 chip select 1. The Hydra uses that pin for the CC1101 GDO0 line, so the
cap is detected but **Record** and **Scan / Capture** fail with:

```
failed to claim GDO0=G7 for edge capture
```

Add a small overlay that moves chip select 1 to GPIO0, which is not connected
on the CardputerZero (schematic V0.6.1). Over SSH on the CardputerZero:

```bash
cat > cz-spi0-cs1-free-g7.dts <<'EOF'
/dts-v1/;
/plugin/;
/ {
	compatible = "brcm,bcm2835";
	fragment@0 {
		target = <&spi0>;
		__overlay__ {
			num-cs = <2>;
			cs-gpios = <&gpio 8 1>, <&gpio 0 1>;
		};
	};
};
EOF
dtc -@ -I dts -O dtb -o cz-spi0-cs1-free-g7.dtbo cz-spi0-cs1-free-g7.dts
sudo cp cz-spi0-cs1-free-g7.dtbo /boot/firmware/overlays/
sudo cp /boot/firmware/config.txt /boot/firmware/config.txt.bak
echo "dtoverlay=cz-spi0-cs1-free-g7" | sudo tee -a /boot/firmware/config.txt
sudo reboot
```

The new line must come after `dtoverlay=cardputerzero-v5-overlay`. To undo it,
delete the line (or restore `config.txt.bak`) and reboot.

> Remove the overlay before using M5Stack's own CAP CC1101 or CAP LoRa on the
> same CardputerZero: those caps use GPIO7 as their chip select.

---

## Step 2: Sub-GHz (433 MHz)

1. Open **BruceCardputerZero** from the app menu
2. **RF → Detect / refresh CC1101 CAP** and confirm `Pingequa`
3. **RF → Record RAW** (433.92 MHz by default) and press a 433 MHz remote

With the overlay in place, recording a 433 MHz remote works on the CardputerZero.

---

## Step 3: 2.4 GHz (nRF24)

The app store build (0.2.0) detects the nRF24 but has no 2.4 GHz tools yet. A
receive-only scanner has been proposed upstream in
[BruceDevices/CardputerZero](https://github.com/BruceDevices/CardputerZero). It
adds two RF rows:

- **2.4GHz Scanner (nRF24, 30s):** live channel activity from 2400 to 2525 MHz, with Wi-Fi channels 1, 6, and 11 marked
- **2.4GHz Busy Channels (nRF24, 15s):** the busiest channels and Wi-Fi 1/6/11 load

The scanner uses the nRF24's received power detector, so it only counts signals
stronger than about -64 dBm.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `CC1101 absent` | Reseat the cap and run **Detect / refresh CC1101 CAP** again |
| `failed to claim GDO0=G7` | Install the overlay in Step 1 and reboot |
| Display or keyboard missing after reboot | Remove the `dtoverlay=cz-spi0-cs1-free-g7` line (edit the SD card's `config.txt` from another computer if needed) |
| `nRF24 not found` | Reseat the cap; the nRF24 is checked on CS=G22, CE=G23 |
