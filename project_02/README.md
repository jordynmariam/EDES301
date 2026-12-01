# Project 2: Reaction Tug-of-War PCB

EDES 301, Fall 2026. Jordyn Mariam.

A PCB version of my Project 1, a two-player reaction game on the PocketBeagle. After a random "GO" cue, the first player to press their button pulls a light on a WS2812B LED-strip "rope" one step toward their side. The 7-segment display shows each round's reaction time.

The PocketBeagle plugs into two 2x18 sockets on the back of the board. Everything else is on the front.

## Folder layout

| Path | Contents |
|---|---|
| `docs/` | Mechanical block diagram (`EDES301_project_02_Mariam.pptx`), top and bottom layer screenshots |
| `hardware/` | KiCad project (`tug_of_war.kicad_pro`), symbols (`Tug_of_War.kicad_sym`), footprints (`Tug_of_War.pretty`), schematic (`tug_of_war.kicad_sch`), layout (`tug_of_war.kicad_pcb`) |
| `hardware/MFG/` | Gerbers and drill files |
| `tug_of_war.pdf` | Printed schematics |
| `BOM.csv` | Bill of materials |

## Board

- Size: 4.0" x 3.5", two layers, four 0.125" mounting holes, three fiducials
- PocketBeagle mounts on the back; everything else is on the front
- Bottom layer has a GND copper pour
- Design rules: 10 mil trace / 10 mil space (signal), 15 mil / 15 mil (power and ground), 12 mil drill / 24 mil vias

## Library components I created

All parts are in the project library `Tug_of_War` (symbols in `Tug_of_War.kicad_sym`, footprints in `Tug_of_War.pretty`).

- `Adafruit_7Seg_Backpack`: symbol and footprint for the Adafruit 0.56" 4-digit 7-segment display with HT16K33 I2C backpack (development board)
- `PocketBeagle`: symbol with all 72 header pins; footprint uses the EDES301 class library geometry

Footprints for the PocketBeagle, display backpack, pot (PO90S), buzzer (CEM-1203), 12 mm button and fiducial use the geometry from the EDES301 class library (`combo_lock.pretty`), with pads renumbered to match my symbols. The 12 mm button is wired on diagonal pins so it works regardless of which pin pairs are connected inside the switch.

## Connections

| Net | PocketBeagle pin | Goes to |
|---|---|---|
| P1_BTN | P2_02 (GPIO59) | J1 pin 1, R1 (1k pull-up to 3.3V). J1 pin 2 to GND |
| P2_BTN | P2_04 (GPIO58) | J2 pin 1, R2 (1k pull-up to 3.3V). J2 pin 2 to GND |
| START_BTN | P2_06 (GPIO57) | SW1 pin 1, R3 (1k pull-up to 3.3V). SW1 diagonal pin to GND |
| POT_WIPER | P1_19 (AIN0) | RV1 wiper |
| VREF_1V8 | P1_18 | RV1 top |
| AGND | P1_17 | RV1 bottom |
| I2C1_SCL | P2_09 | DS1 SCL (C) |
| I2C1_SDA | P2_11 | DS1 SDA (D) |
| LED_DATA_3V3 | P1_12 (SPI0 MOSI) | U1 input (A) |
| LED_DATA_5V | n/a | U1 output (Y) through R4 (330 ohm) to J3 pin 2 (DIN) |
| BUZZER | P2_01 (PWM1A) | LS1 +. LS1 - to GND |
| +5V | P1_24, P2_13 (VOUT 5V) | U1 VCC, C2, C1, J3 pin 1 |
| +3V3 | P1_14, P2_23 | DS1 VCC, R1, R2, R3 |
| GND | P1_16, P1_22, P2_15, P2_21 | DS1 GND, U1 GND and OE, C1, C2, J3 pin 3, J1, J2, SW1, LS1 |

## Notes

- U1 (74AHCT1G125) shifts the 3.3V SPI data up to 5V for the LED strip. Its output-enable pin is tied to GND so it is always on.
- R4 (330 ohm) in series with the data line and C1 (1000 uF) across the strip's 5V supply protect the first LED.
- The arcade buttons and the LED strip are off-board and wire into screw terminals J1, J2, and J3.
- Power comes in through the PocketBeagle's micro-USB connector from a 5V / 2A wall adapter. LED brightness is capped in software to keep the 5V rail under about 400 mA.
- The I2C pull-ups are on the display backpack, so there are none on this board.

## Software

The game code is in the `project_01/` folder of this repository.
