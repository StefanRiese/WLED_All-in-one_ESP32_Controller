# WLED AIO ESP32 USB V2 (ESP32-S3, USB-C)

New board, not built and tested yet. Powered over USB-C; layout and components differ
from the original boards ([barrel jack](../README.md) and [USB-C](../WLED_AIO_ESP32_USB/README.md)).
The silkscreen on the back reads "WLED AIO ESP32 USB", Rev V2.0.

## Board
- ESP32-S3-WROOM-1 N16R8, antenna over a cut-out at the top edge
- 45.4 × 29.5 mm, 2 layers; clamped along the top and bottom edge (2 mm strips without parts or tracks)
- four semicircular alignment notches (3.5 mm wide, 1.75 mm deep) in the clamped edges, 3 mm from the side edges
- USB-C 5V (max. 3 A, no USB PD) goes directly to the LED terminal over a 2.5 mm track on the bottom layer
- 1 WS2812B output: GPIO16 → SN74AHCT1G125 (3.3V → 5V) → 330 Ω
- LED terminal: KF301 3-pin screw terminal, 5.0 mm pitch, about 10 mm high (5V, GND, DATA); hand-soldered
- flashing over the USB-C (native USB); BOOT jumper for recovery, no reset button

## Requirements
- ESP32
- 1 digital output for WS2812B LEDs (GPIO16, level shifted to 5V)
- Power over USB-C, passed directly to the LED power output
- Mostly basic components from JLCPCB; JLCPCB manufactures the board and assembles
  most of the components
- Screw terminals for the LEDs, not soldered by JLCPCB: one 3-pin KF301 terminal
  (5V, GND, DATA)
- ~~At least 2 mounting holes~~ no mounting holes: the PCB is clamped with a 2 mm board; four 3.5 mm alignment notches in the clamped edges
- No additional components
- USB-C on the left side, screw terminals on the right side

Plan, part choices and open questions: [Docs/Design_Notes.md](./Docs/Design_Notes.md)

Schematic: [KiCad/WLED_AIO_ESP32_USB_V2.pdf](./KiCad/WLED_AIO_ESP32_USB_V2.pdf)

3D model: [KiCad/WLED_AIO_ESP32_USB_V2.step](./KiCad/WLED_AIO_ESP32_USB_V2.step)

![board render](./Images/WLED_AIO_ESP32_USB_V2.png)

Renders: [top](./Images/WLED_AIO_ESP32_USB_V2_top.png) · [bottom](./Images/WLED_AIO_ESP32_USB_V2_bottom.png) · bare board: [top](./Images/WLED_AIO_ESP32_USB_V2_top_bare.png) · [bottom](./Images/WLED_AIO_ESP32_USB_V2_bottom_bare.png)

## Folder structure
- `KiCad/` – KiCad project (schematic, PCB)
  - `Project_Libraries/Project_Symbols/` – project-specific symbols (not used)
  - `Project_Libraries/Project_Footprints/` – project-specific footprints (KF301 terminal, library `WLED_AIO_ESP32_USB_V2` in `fp-lib-table`)
  - `Project_Libraries/Project_3DModels/` – project-specific 3D models
  - `jlcpcb/production_files/` – Gerbers, BOM and CPL for JLCPCB
- `Images/` – renders and photos
- `Docs/` – notes, design decisions
  - `Datasheets/` – datasheets of the used parts
