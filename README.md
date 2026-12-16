# DerpyWatt

A small PCB for a Seeed Studio XIAO ESP32-S3 and a LoRa2021F33-2G4 radio module, with headers for a BME280 sensor and an SSD1306 OLED display, a user button, and 5 V power fed through the mounting screws.
It should work with other Xiaos but I have only tested it with the S3

- Version: v0.1
- Licence: CERN-OHL-S

![Top side of the PCB](docs/pcb-top.png)

## What's on the board

| Ref | Part | Notes |
|---|---|---|
| U3 | Seeed Studio XIAO ESP32-S3 | Can be used as the 5V source when connected to USB. |
| U1 | LoRa2021F33-2G4 module | Powered from 5 V, driven over SPI |
| J4 | 1x4 2.54 mm header | BME280 breakout: VIN, GND, SCL, SDA |
| J5 | 1x4 2.54 mm header | SSD1306 OLED: GND, VCC, SCL, SDA |
| J3 | 1x4 2.54 mm header | Spare I2C port: 3V3, SDA, SCL, GND |
| SW1 | 3x4 mm SMD tactile switch | Between D0 and GND |
| C2 | 100 nF, 1206 | Decoupling on the 5 V rail |
| H1 to H4 | M2.5 plated mounting holes | Also the power input, see below |

The board is 52 x 55 mm, two layers, with ground pours on both sides.

## Power

Power comes in through the four mounting holes, which are plated pads on both sides of the board, or through USB on the Xiao:

| Hole | Position | Net |
|---|---|---|
| H1 | Top left | +5 V |
| H2 | Top right | GND |
| H3 | Bottom left | GND |
| H4 | Bottom right | +5 V |

Because the +5 V holes are live, a metal standoff or enclosure touching H1 or H4 will be at 5 V. Use insulating hardware there, or make sure nothing bridges a +5 V hole to a GND hole.

The 3.3 V rail for the sensor, display and spare I2C port comes from the XIAO's own regulator.

## Pin assignments

| XIAO pin | ESP32-S3 GPIO | Used for |
|---|---|---|
| D0 | GPIO1 | Button (SW1), active low |
| D1 | GPIO2 | LoRa IRQ |
| D2 | GPIO3 | LoRa RST |
| D3 | GPIO4 | LoRa BUSY |
| D4 | GPIO5 | LoRa NSS (chip select) |
| D5 | GPIO6 | Not connected |
| D6 | GPIO43 | I2C SDA |
| D7 | GPIO44 | I2C SCL |
| D8 | GPIO7 | LoRa SCK |
| D9 | GPIO8 | LoRa MISO |
| D10 | GPIO9 | LoRa MOSI |

Every pad on the XIAO and LoRa footprints is labelled on the silkscreen with the same names.

### Firmware notes

- **Please note that none of the upstream firmware variants for Meshtastic/Meshcore/Reticulum work for this board, it needs a custom compiled firmware for any project you wanna use it on.**
- **I2C is not on the XIAO's usual pins.** SDA is D6 and SCL is D7, so set them explicitly, for example `Wire.begin(D6, D7)` in Arduino.
- D6 and D7 are also the XIAO's default hardware UART pins, so that UART is not available. Use USB serial instead.
- The button connects D0 to ground. Enable the internal pull-up; a press reads low.
- The BME280 (usually address 0x76 or 0x77) and the SSD1306 (usually 0x3C) share one I2C bus.

## Assembly notes

- **Check your module pin orders before soldering.** BME280 and SSD1306 breakouts are sold with different pin orders. This board expects VIN, GND, SCL, SDA for the BME280 (J4) and GND, VCC, SCL, SDA for the display (J5). A display with VCC and GND swapped would be powered backwards.
- The display plugs into J5 and sits over the LoRa module. The layout assumes a common 0.96 inch module of about 27 x 27 mm; its top edge overlaps the end of the XIAO by about 1.5 mm, so mount it on a socket tall enough to clear the XIAO.
- The BME280 breakout plugs into J4 and extends to the right, over the QR code.
- The button sits close to the edge of the BME280 breakout.

> [!WARNING]
> When used with both a BME280 and a screen you might need to either place the BME below or at a different level. The screen has to be soldered always over the NiceRF. Kapton tape or similar is very advisable.


## Bill of materials

| Ref | Qty | Part | Footprint | LCSC |
|---|---|---|---|---|
| U3 | 1 | Seeed Studio XIAO ESP32-S3 | XIAO castellated / DIP | |
| U1 | 1 | LoRa2021F33-2G4 module | 18-pad SMD module | |
| J3, J4, J5 | 3 | 1x4 pin header or socket, 2.54 mm | Through hole | C52016392 (J4, J5) |
| SW1 | 1 | Tactile switch, 3x4x2 mm, SMD | 2-pad SMD | C49234124 |
| C2 | 1 | 100 nF capacitor | 1206 | |

Not on the board itself, but needed to use the headers:

- BME280 breakout, 4-pin I2C version
- SSD1306 OLED module, 0.96 inch, 4-pin I2C version

The LCSC numbers were picked for their footprints and have not been checked for stock.

## Files

| Path | Contents |
|---|---|
| `hardware/DerpyWatt_v0.1.epro` | EasyEDA Pro project (schematic and PCB) |
| `production/DerpyWatt_v0.1_gerber.zip` | Gerber and drill files |
| `production/DerpyWatt_v0.1_bom.csv` | Bill of materials as exported by EasyEDA |
| `production/DerpyWatt_v0.1_pick_and_place.csv` | Component positions as exported by EasyEDA |
| `docs/pcb-top.png` | Top view of the PCB |
| `docs/schematic.png` | Schematic |

The two CSV files are tab-separated UTF-16, which is what EasyEDA exports and JLCPCB accepts. They will not preview as tables on GitHub.

## Ordering boards

Upload `production/DerpyWatt_v0.1_gerber.zip` to a PCB manufacturer such as JLCPCB. The design is a standard two-layer board: 1.6 mm thickness works, the smallest track is 0.25 mm and the smallest via drill is 0.5 mm.

The board is intended for hand soldering. The pick-and-place file also lists the four mounting holes; remove those rows if you use it for machine assembly.

## Credits

Based on the original XiaoS3-LoRa2021F33-2G4 design by VK2MR.

DerpyWatt v0.1 by [@derpyspike](https://github.com/derpyspike).

## Licence

This hardware is released under the CERN Open Hardware Licence, strongly reciprocal variant (CERN-OHL-S).
