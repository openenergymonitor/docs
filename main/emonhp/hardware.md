# Hardware

Since February 2025, the emonHP datalogger has been a Raspberry Pi 4 fitted with the **emonHP mini interface board**, in the emonHP-branded aluminium enclosure. The board is open hardware: its KiCad design files, Gerbers and assembly files are on GitHub at [openenergymonitor/emonhp_v1](https://github.com/openenergymonitor/emonhp_v1).

```{image} img/emonhp-mini-board.jpg
:width: 500px
```

*The emonHP mini interface board v1.1 on its Raspberry Pi 4, with the OLED display fitted.*

## What's on the board

- **Display and push button**: a small OLED display (the "LCD" in these guides) and one button, for status pages and setup such as enabling the WiFi access point. A small microcontroller on the board shows a splash screen on the display while the Raspberry Pi boots.
- **DHW status input**: a 3-pin terminal for the DHW status sensor.
- **Two one-wire temperature inputs**: 3-pin terminals for DS18B20 temperature sensors, such as the optional hot water cylinder sensor.
- **433 MHz RFM69 radio** with an SMA antenna connector, for wireless sensors such as an emonTH room temperature sensor.
- **USB-C power input** for the 5 V power supply, which powers the Raspberry Pi through the board.

The heat meter and electricity meters don't connect to the board. Their M-Bus and RS485 readers plug into the Raspberry Pi's USB ports.

## Raspberry Pi GPIO

The board uses the same Raspberry Pi pins as the emonPi2, so the emonHP software uses the emonPi2 settings: see the {doc}`technical guide <technical>`.

| Signal | Pi pin | Pi GPIO |
|---|---|---|
| Display (I²C SDA) | 3 | GPIO2 |
| Display (I²C SCL) | 5 | GPIO3 |
| Push button | 7 | GPIO4 |
| One-wire temperature sensors | 11 | GPIO17 |
| DHW status input | 15 | GPIO22 |
| RFM69 select | 16 | GPIO23 |
| RFM69 MOSI | 19 | GPIO10 |
| RFM69 MISO | 21 | GPIO9 |
| RFM69 interrupt | 22 | GPIO25 |
| RFM69 SCK | 23 | GPIO11 |
| RFM69 reset | 24 | GPIO8 |
| 5 V from the USB-C input | 2, 4 | |
| 3.3 V from the Pi | 1 | |

## Earlier kits

The emonHP datalogger hardware has changed over the life of the kit:

| Kits supplied | Datalogger |
|---|---|
| 2022 to July 2024 | emonBase, in a black enclosure |
| July 2024 to February 2025 | {doc}`emonPi2 </emonpi2/overview>` |
| February 2025 onwards | emonHP mini interface board, described above |

The emonPi2 has the same Raspberry Pi pinout as the mini interface board and runs the same emonHP software and emonHub configuration, so these guides apply to both. The emonPi2's own CT and voltage inputs are not used by the emonHP.
