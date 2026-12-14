# Design notes – V4

## Requirements (2026-12-14)
1. ESP32
2. 2 digital outputs for WS2812B LEDs
3. Power over USB-C
4. USB-C power goes directly to the LED power output
5. Mostly basic components from JLCPCB
6. JLCPCB manufactures the board and assembles most of the components
7. Screw terminals for the LEDs, not soldered by JLCPCB
8. At least 2 mounting holes
9. No additional components (no IR, microphone, button input, addon header, fuse or
   back-feed diode) (2026-12-14)
10. USB-C on the left side, screw terminals on the right side (2026-12-14)
11. Only one screw terminal with 4 pins: 5V, GND, DATA1, DATA2 (2026-12-14)

## Draft plan

### Block diagram
```
USB-C ──VBUS──┬────────────────────────────────► terminal pin 1 (5V)
 (CC 5.1k)    ├─ bulk caps 2× 47µF + 100nF
              └─ AMS1117-3.3 ──3V3──► ESP32-S3-WROOM-1
USB D+/D- ──SRV05-4──► ESP32-S3 native USB (flash + serial)
IO16 ──► SN74LVC4245A ──330Ω──► terminal pin 3 (DATA1)
IO17 ──► SN74LVC4245A ──330Ω──► terminal pin 4 (DATA2)
GND ──────────────────────────────────────────► terminal pin 2
BOOT + RESET buttons
```

### Components (JLC library type checked 2026-12-14)
| Function | Part | LCSC | JLC type | Note |
|---|---|---|---|---|
| MCU | ESP32-S3-WROOM-1 (N8/N16R8) | C2913202 (N16R8) | extended | native USB, no USB-UART chip needed; no ESP32 module is basic |
| USB-C receptacle (USB 2.0, 16 pin) | TYPE-C 16PIN 2MD(073) | C2765186 | extended | no USB-C connector is basic |
| CC pull-downs | 5.1k 0603 | C23186 | basic | |
| 3.3V regulator | AMS1117-3.3 | C6186 | basic | ~0.6 W at 350 mA peak, needs copper area |
| Level shifter | SN74LVC4245APWR | C7859 | preferred extended | dual supply, push-pull ±24 mA, 2 of 8 channels used |
| USB ESD | SRV05-4 | C7420376 | preferred extended | |
| Buttons BOOT/RESET | TS-1187A-B-A-B | C318884 | basic | |
| Bulk capacitance | 47 µF 10 V 1206 MLCC | C96123 | basic | electrolytics are extended; see open questions |
| Series resistors, R/C | 0603 | various | basic | |
| LED terminal | 4-pin 5.08 mm screw terminal ×1 (5V, GND, DATA1, DATA2) | – | not assembled | THT, hand-soldered, excluded from BOM/CPL |
| Mounting holes | M3, 3.2 mm | – | – | 2 or 4 |

Unavoidable extended parts: ESP32 module and USB-C connector. Level shifter and USB ESD
are "preferred extended" (no extended-part setup fee at JLC).

All-basic alternative for the level shifter: per channel a 2N7002 (C8545) inverter with
pull-up to 5V, followed by a 74HC14 (C5605) inverter → push-pull 5V output; more parts.

### Power
- Without USB Power Delivery a USB-C source gives max. 5V / 3A → LED current limited to
  about 2.5 A (set in WLED), the rest for the ESP32.
- VBUS goes straight to the LED terminal over wide copper (no diode, no switch).
- USB allows only 10 µF on VBUS; larger bulk capacitance causes inrush. Plan: about
  100 µF ceramic on board; a 1000 µF capacitor at the LED strip is recommended.

## Decisions
| Date | Topic | Decision | Reason |
|---|---|---|---|
| 2026-12-14 | Folder | `V4/`, KiCad 9 | new design |
| 2026-12-14 | MCU | ESP32-S3-WROOM-1 | native USB (flash/serial over the USB-C), 4 RMT channels |
| 2026-12-14 | Level shifter | SN74LVC4245APWR (C7859) | push-pull ±24 mA, both lines in one chip, preferred extended |
| 2026-12-14 | Mounting holes | 4× M3 in the corners | |
| 2026-12-14 | Extras | none: no IR, mic, button input, addon header, fuse, back-feed diode | requirement 9 |
| 2026-12-14 | Placement | USB-C left edge, screw terminal right edge, ESP32-S3 antenna at the top edge | requirement 10 |
| 2026-12-14 | Pins | LED data IO16 → DATA1, IO17 → DATA2; USB D-/D+ on IO19/IO20 (native USB) | free GPIOs, no strapping pins |
| 2026-12-14 | Outputs | 330 Ω series resistor per output; one 4-pin terminal: 1 = 5V, 2 = GND, 3 = DATA1, 4 = DATA2 | requirement 11 |
| 2026-12-14 | USB-C | HRO TYPE-C-31-M-12 (C165948) | proven on the V3 USB-C board; no USB-C connector is basic |

## Schematic status (2026-12-14)
- `KiCad/WLED_AIO_Controller_V4.kicad_sch` (KiCad 9), PDF: `KiCad/WLED_AIO_Controller_V4.pdf`
- ERC: 0 errors, 6 warnings (U3 unused B3–B8 inputs tied to GND, flagged as bidirectional-to-GND; intended)
- Custom symbol SN74LVC4245APW in `Project_Libraries/Project_Symbols/WLED_V4.kicad_sym`
- Unused U3 A3–A8 outputs left open; DIR and ~OE tied to GND (B → A, always enabled)

## PCB layout status (2026-12-14)
- `KiCad/WLED_AIO_Controller_V4.kicad_pcb` (KiCad 9), 2 layers, 66 × 42 mm, 4× M3 holes 3.5 mm from the corners
- USB-C on the left edge, 4-pin terminal on the right edge (wire entry outwards), ESP32-S3 antenna
  at the top edge with a copper keep-out (both layers, 48 × 6.75 mm)
- +5V: USB-C VBUS → 2.5 mm track along the bottom → terminal pin 1; GND pour on both layers
- Rules: track ≥ 0.25 mm (signals), clearance ≥ 0.15 mm (routed with 0.2 mm), vias 0.6 / 0.3 mm
- DRC: 0 errors, 0 unconnected, schematic parity OK. Remaining warnings:
  - silkscreen of J1 / J2 / U1 crosses the board edge (connector overhang, antenna outline)
  - U1 differs from the library: thermal-via drills of the exposed pad changed from 0.2 to 0.3 mm
    (JLCPCB 2-layer minimum)
- 3D models from LCSC (not in the KiCad library): TS-1187A button, HRO TYPE-C-31-M-12
- Renders: `Images/`

## Open questions
- Case (board is 66 × 42 mm).
