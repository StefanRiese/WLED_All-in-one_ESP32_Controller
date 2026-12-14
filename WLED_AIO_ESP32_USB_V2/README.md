# WLED All-in-one ESP32 Controller V4 (USB-C)

New board, work in progress. Powered over USB-C; layout and components may differ
from the [V3 boards](../README.md) (barrel jack and [USB-C](../WLED_AIO_ESP32_USB/README.md)).

## Requirements
- ESP32
- 1 digital output for WS2812B LEDs (GPIO16, level shifted to 5V)
- Power over USB-C, passed directly to the LED power output
- Mostly basic components from JLCPCB; JLCPCB manufactures the board and assembles
  most of the components
- Screw terminals for the LEDs, not soldered by JLCPCB: one 3-pin terminal
  (5V, GND, DATA)
- ~~At least 2 mounting holes~~ no mounting holes: the PCB is clamped with a 2 mm board; four 3.5 mm alignment notches in the clamped edges
- No additional components
- USB-C on the left side, screw terminals on the right side

Plan, part choices and open questions: [Docs/Design_Notes.md](./Docs/Design_Notes.md)

Schematic: [KiCad/WLED_AIO_Controller_V4.pdf](./KiCad/WLED_AIO_Controller_V4.pdf)

3D model: [KiCad/WLED_AIO_Controller_V4.step](./KiCad/WLED_AIO_Controller_V4.step)

![V4 render](./Images/WLED_AIO_Controller_V4.png)

Renders: [top](./Images/WLED_AIO_Controller_V4_top.png) · [bottom](./Images/WLED_AIO_Controller_V4_bottom.png) · bare board: [top](./Images/WLED_AIO_Controller_V4_top_bare.png) · [bottom](./Images/WLED_AIO_Controller_V4_bottom_bare.png)

## Folder structure
- `KiCad/` – KiCad project (schematic, PCB)
  - `Project_Libraries/Project_Symbols/` – project-specific symbols
  - `Project_Libraries/Project_Footprints/` – project-specific footprints
  - `Project_Libraries/Project_3DModels/` – project-specific 3D models
  - `jlcpcb/production_files/` – Gerbers, BOM and CPL for JLCPCB
- `Images/` – renders and photos
- `Docs/` – notes, design decisions
  - `Datasheets/` – datasheets of the used parts
