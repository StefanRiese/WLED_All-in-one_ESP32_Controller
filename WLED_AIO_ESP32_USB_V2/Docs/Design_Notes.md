# Design notes – V4

## Requirements (2026-12-14)
1. ESP32
2. ~~2 digital outputs~~ → 1 digital output for WS2812B LEDs (changed 2026-12-14, see 17)
3. Power over USB-C
4. USB-C power goes directly to the LED power output
5. Mostly basic components from JLCPCB
6. JLCPCB manufactures the board and assembles most of the components
7. Screw terminals for the LEDs, not soldered by JLCPCB
8. ~~At least 2 mounting holes~~ replaced by requirement 13
9. No additional components (no IR, microphone, button input, addon header, fuse or
   back-feed diode) (2026-12-14)
10. USB-C on the left side, screw terminals on the right side (2026-12-14)
11. Only one screw terminal: 3 pins 5V, GND, DATA (was 4 pins with DATA1, DATA2) (2026-12-14)
12. BOOT as a jumper, no RESET button (2026-12-14)
13. No mounting holes: the PCB is clamped with a 2 mm board (2026-12-14)
14. The clamp covers 2 mm along the top and bottom edge; compact layout (2026-12-14)
15. Antenna over a cut-out, flush with the top edge; +5V trunk on the bottom layer (2026-12-14)
16. USB-C shell 1 mm over the left board edge; BOOT jumper vertical; no C/R silkscreen labels (2026-12-14)
17. Only one LED output; the SN74LVC4245A is replaced by a single buffer SN74AHCT1G125 → board 50 × 29.5 mm (2026-12-14)
18. USB-C vertically centred on the left edge; no labels for U2, J1, U3, U4 (2026-12-14)
19. Screw terminal vertically centred on the right edge (2026-12-14)
20. Antenna copper keep-out over the full board width (2026-12-14)
21. R1, R2, C3 moved above the USB-C → board 48.1 × 29.5 mm (2026-12-14)
22. AMS1117 1.5 mm right and 0.4 mm down; lower screw terminal KF301 (5.0 mm pitch, about 10 mm instead of 13.8 mm high) → board 45.4 × 29.5 mm (2026-12-14)
23. Four alignment notches in the clamped edges instead of holes: semicircles 3.5 mm wide / 1.75 mm deep in the top and bottom edge, centred 3 mm from the left and right edge, for pins in the clamp strips (2026-12-14)

## Draft plan

### Block diagram
```
USB-C ──VBUS──┬────────────────────────────────► terminal pin 1 (5V)
 (CC 5.1k)    ├─ bulk caps 2× 47µF + 100nF
              └─ AMS1117-3.3 ──3V3──► ESP32-S3-WROOM-1
USB D+/D- ──SRV05-4──► ESP32-S3 native USB (flash + serial)
IO16 ──► SN74AHCT1G125 (5V) ──330Ω──► terminal pin 3 (DATA)
GND ──────────────────────────────────────────► terminal pin 2
BOOT jumper (JP1: IO0 to GND, 2-pin header), no reset button (EN RC power-on reset)
```

### Components (JLC library type checked 2026-12-14)
| Function | Part | LCSC | JLC type | Note |
|---|---|---|---|---|
| MCU | ESP32-S3-WROOM-1 (N8/N16R8) | C2913202 (N16R8) | extended | native USB, no USB-UART chip needed; no ESP32 module is basic |
| USB-C receptacle (USB 2.0, 16 pin) | TYPE-C 16PIN 2MD(073) | C2765186 | extended | no USB-C connector is basic |
| CC pull-downs | 5.1k 0603 | C23186 | basic | |
| 3.3V regulator | AMS1117-3.3 | C6186 | basic | ~0.6 W at 350 mA peak, needs copper area |
| Level shifter | SN74AHCT1G125DBVR (SOT-23-5) | C7484 | extended | single buffer at 5V, TTL input (V_IH 2.0 V) accepts 3.3 V, push-pull ±8 mA |
| USB ESD | SRV05-4 | C7420376 | preferred extended | |
| BOOT jumper JP1 | 2-pin header 2.54 mm + jumper cap | – | not assembled | THT, hand-soldered like the terminal; only for recovery |
| Bulk capacitance | 47 µF 10 V 1206 MLCC | C96123 | basic | electrolytics are extended; see open questions |
| Series resistors, R/C | 0603 | various | basic | |
| LED terminal | 3-pin 5.0 mm screw terminal KF301-5.0-3P ×1 (5V, GND, DATA), about 10 mm high (generic blue KF301, e.g. Cixi Kefa C474882) | – | not assembled | THT, hand-soldered, excluded from BOM/CPL; footprint and 3D model from LCSC in `Project_Libraries/` |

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
| 2026-12-14 | Folder | `V4/` → renamed to `WLED_AIO_ESP32_USB_V2/`, KiCad 9 | new design; common folder naming |
| 2026-12-14 | MCU | ESP32-S3-WROOM-1 | native USB (flash/serial over the USB-C), 4 RMT channels |
| 2026-12-14 | Level shifter | ~~SN74LVC4245APWR (C7859)~~ → SN74AHCT1G125DBVR (C7484) | one output only: single buffer, SOT-23-5, saves 8 mm board width |
| 2026-12-14 | Mounting holes | ~~4× M3 in the corners~~ none | requirement 13: PCB is clamped with a 2 mm board |
| 2026-12-14 | RESET | no button | board is powered only from USB-C: replugging resets it; EN keeps 10k + 1µF |
| 2026-12-14 | Extras | none: no IR, mic, button input, addon header, fuse, back-feed diode | requirement 9 |
| 2026-12-14 | BOOT | 2-pin jumper instead of a button | ESP32-S3 native USB flashes without BOOT; the jumper is only for recovery (close it while plugging in USB-C) |
| 2026-12-14 | Placement | USB-C left edge, screw terminal right edge, ESP32-S3 antenna at the top edge | requirement 10 |
| 2026-12-14 | Pins | LED data IO16 → DATA; USB D-/D+ on IO19/IO20 (native USB) | free GPIO, no strapping pin |
| 2026-12-14 | Output | 330 Ω series resistor; one 3-pin terminal: 1 = 5V, 2 = GND, 3 = DATA | requirements 11, 17 |
| 2026-12-14 | USB-C | HRO TYPE-C-31-M-12 (C165948) | proven on the earlier USB-C variant of the original board; no USB-C connector is basic |

## Schematic status (2026-12-14)
- `KiCad/WLED_AIO_ESP32_USB_V2.kicad_sch` (KiCad 9), PDF: `KiCad/WLED_AIO_ESP32_USB_V2.pdf`
- ERC: 0 errors, 0 warnings
- U3 74AHCT1G125 from the KiCad library: ~OE tied to GND (always enabled), VCC = 5V

## PCB layout status (2026-12-14)
- `KiCad/WLED_AIO_ESP32_USB_V2.kicad_pcb` (KiCad 9), 2 layers, 45.4 × 29.5 mm (compact layout), no mounting holes, four alignment notches in the clamped edges; 2 mm clamping strips along the top and bottom edge without parts or tracks (GND pour only)
- USB-C on the left edge, 3-pin terminal on the right edge (wire entry outwards), ESP32-S3 antenna
  over a 22 × 6 mm cut-out (2 mm corner radius), antenna end flush with the top edge; copper keep-out over the full board width from the top edge down to the cut-out depth (both layers). The antenna end lies inside the top clamp strip: the clamp needs a recess there
- USB-C vertically centred on the left edge, AMS1117 below it; R1/R2 (CC) and C3 in a row above the USB-C; screw terminal vertically centred on the right edge (pin 2 = GND on the centre line)
- +5V: USB-C VBUS pads → vias next to the connector → B.Cu riser → 2.5 mm B.Cu track under the module → terminal pin 1; GND pour on both layers (the B.Cu pour is split by the +5V track)
- Rules: track ≥ 0.25 mm (signals), clearance ≥ 0.15 mm (routed with 0.2 mm), vias 0.6 / 0.3 mm
- DRC: 0 errors, 0 unconnected, schematic parity OK. Remaining warnings:
  - silkscreen of J1 / J2 / U1 crosses the board edge (connector overhang, antenna outline)
  - U1 differs from the library: thermal-via drills of the exposed pad changed from 0.2 to 0.3 mm
    (JLCPCB 2-layer minimum)
- 3D model from LCSC (not in the KiCad library): HRO TYPE-C-31-M-12
- Renders: `Images/` (with parts, and bare board top/bottom)
- Column between the module and the terminal: buffer U3, R5, C9, pull-up R4 and BOOT header JP1 (IO0 / GND); no RESET button
- Bulk caps C1/C2 below the terminal
- Alignment notches: four semicircles R 1.75 mm in the board outline (top and bottom edge), centres at x = 3.0 mm and x = 42.4 mm, 39.4 mm apart; they stay inside the 2 mm clamp strips, router keep-out around them
- 3D model / footprint of the KF301 terminal from LCSC (easyeda2kicad), project library `WLED_AIO_ESP32_USB_V2` (`fp-lib-table`)
- Silkscreen: no reference labels for capacitors, resistors, J1, U2, U3, U4 and JP1 (still on F.Fab)

## Production files (JLCPCB)
- `KiCad/jlcpcb/production_files/`: `GERBER-WLED_AIO_ESP32_USB_V2.zip` (Gerbers, Excellon drill, drill maps),
  `BOM-WLED_AIO_ESP32_USB_V2.csv`, `CPL-WLED_AIO_ESP32_USB_V2.csv`
- 19 parts assembled by JLCPCB (top side only); J2 (screw terminal) and JP1 (BOOT header) are hand-soldered and not in BOM/CPL
- CPL rotations include the usual KiCad → JLCPCB corrections (SOT-223 / SOT-23-x +180°, ESP32 module +270°):
  check the placement preview at JLCPCB before ordering, especially U1, U2, U3, U4 and J1
- Board: 2 layers, 1.6 mm, min. drill 0.3 mm, min. track 0.25 mm; the edge outline contains the antenna cut-out

## Open questions
- Case (board is 45.4 × 29.5 mm, clamped on the top and bottom edge; recess over the antenna end).
