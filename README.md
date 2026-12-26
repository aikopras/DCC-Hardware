# DCC Hardware #
Hardware designs (schematics and PCBs) for my DCC decoders. The software for these decoders can be found in separate repositories; each board refers to the matching software.

### Boards ###
| Board | Description | Software |
|---|---|---|
| [Servo-6](Servo-6) | Servo decoder for up to six servos, with RS-Bus feedback | [AVR-Servo](https://github.com/aikopras/AVR-Servo) |
| [DCC-Formsignal](DCC-Formsignal) | Decoder for a semaphore signal (Formsignal), with a micro stepper motor | [DCC-Formsignal](https://github.com/aikopras/DCC-Formsignal) |

### Folder structure ###
Each board has its own folder, with the same structure. If a board has several versions, the folders source, fabrication and docs are in a subfolder per version (for example V1.1).
- README.md: description of the board.
- ERRATA.md: known issues (if any).
- source: the design files (EasyEDA or KiCad).
- fabrication: Gerber and drill files, bill of materials (BOM) and pick and place file.
- docs: schematic (PDF), interactive BOM (if any), 3D view and photo.
- 3D-print: files for 3D printed parts (if any), in a subfolder per version.

### License ###
Copyright Aiko Pras. The designs in this repository are licensed under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, make and sell them; please keep the copyright and licence notices. The files in a 3D-print folder may have a different licence; see the README.md in that folder.

Source location: https://github.com/aikopras/DCC-Hardware
