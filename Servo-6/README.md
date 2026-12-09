# Servo-6 Decoder Board #
DCC servo decoder board for up to six servos, with RS-Bus feedback. The board can for example be used for a double crossover (Hosenträger).

- Version: V2.3 (December 2025)
- Design tool: EasyEDA (Standard)
- Board: 90 x 62.5 mm, 4 layers
- Firmware: [AVR-Servo](https://github.com/aikopras/AVR-Servo) (select SERVO_6_BOARD in hardware.h)

Before building this board, please read the [errata](ERRATA.md).

![Servo-6 Board](docs/ServoPrint-6.jpeg "Servo-6 Board")

### Hardware ###
- Processor: AVR32DA48, programmed via the UPDI connector.
- DCC input: optocoupler 6N137. The DCC acknowledgement (ACK) for programming on the programming track uses an LTV-217 optocoupler.
- RS-Bus: feedback via a CNY17-3 optocoupler, RS-Bus input via an EL357N optocoupler.
- Power: the input is rectified by four SS34 Schottky diodes. A TPS54331 step-down converter supplies 5 V for the servos. The processor has its own L78M05 regulator.
- Input voltage: 7 to 28 V DC, or AC; after rectification the voltage must be within this range. The upper limit is set by the TPS54331 (28 V), the lower limit by the L78M05 (output voltage + 2 V). With a 15 V AC transformer the rectified voltage is approximately 19 V.
- Servo outputs: per servo a SN74LVC1G125 buffer for the servo pulse, and a LPW5209 load switch that switches the servo power. The current limit of each load switch is set by its ISET resistor (R112, R122, R132, R142, R152, R162). Each output has a 47 uF capacitor.
- LEDs:
  - LED-DCC (yellow): a valid DCC signal is seen / a command for this decoder is received.
  - LED-RS (yellow): a valid RS-Bus signal is seen / a feedback message is sent.
  - LED-SERVO (yellow): a servo is moving.
  - LED-DEC (red): address programming is needed.
- PROGRAM button, for setting the decoder address.
- Serial1 Monitor connector, for debug output.

### Connectors ###
| Connector | Function |
|---|---|
| J / K (left and right) | DCC |
| POWER (left and right) | Power input |
| R / S (left and right) | RS-Bus |
| Servo 1 .. 6 | Servo (-, +, pulse) |
| UPDI | Programming the processor (UPDI, GND) |
| Serial1 Monitor | Debug output |

### Files ###
| Folder | File | Contents |
|---|---|---|
| [source](source) | EasyEda-Schematics.json | EasyEDA schematic source |
| | EasyEda-PCB.json | EasyEDA PCB source |
| [fabrication](fabrication) | Gerber-Servo-6.zip | Gerber and drill files |
| | BOM.csv | Bill of materials, with LCSC part numbers |
| | PickAndPlace.csv | Component positions for assembly |
| [docs](docs) | Schematic.pdf | Schematic |
| | Servo-6-ibom.html | Interactive BOM (download and open in a browser) |
| | PCB-3D.png | 3D view of the PCB |
| | ServoPrint-6.jpeg | Photo of the assembled board |

### Ordering ###
The files in [fabrication](fabrication) can be uploaded directly to JLCPCB: Gerber-Servo-6.zip for the PCB, BOM.csv and PickAndPlace.csv for assembly. The BOM contains the LCSC part numbers.

The following parts are not in the BOM and have to be soldered by hand: the 470 uF capacitor C1, the connectors and the PROGRAM button (S1). Use a 470 uF capacitor rated for at least 35 V.

### Known issues ###
See the [errata](ERRATA.md).

### External links ###
- Firmware: https://github.com/aikopras/AVR-Servo
- Power supply and servo current measurements: https://github.com/aikopras/AVR-Servo/blob/main/extras/PowerSupply.md
- AVR64DA28 / AVR32DA48 Datasheet: https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/AVR64DA28-32-48-64-DataSheet-DS40002233.pdf

### License ###
Copyright Aiko Pras. This design is licensed under the [CERN Open Hardware Licence Version 2 - Permissive](../LICENSE) (CERN-OHL-P-2.0).
