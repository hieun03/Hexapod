# Hexapod Controller Board (Rev A)

A custom 4-layer controller board for an 18-servo hexapod spider robot. It replaces the
original Arduino Mega + XL4016 buck + nRF24 electronics with an STM32 + ESP32 design that
has proper power distribution, current sensing and hardware safety interlocks.

The board is designed to fit the **[Hexapod Spider Robot with Servo & Arduino](https://makerworld.com/en/models/1973965-hexapod-spider-robot-with-servo-arduino)**
3D-printed chassis on MakerWorld (18 × MG996R servos, ≈2.5 kg). The chassis model belongs to its author
and is used here for personal, non-commercial purposes; only the electronics are my own work.

> **Status (2026-12-13): Rev A hardware design closed.** Schematic and PCB are complete,
> passed ERC/DRC and a full design review, and were ordered from JLCPCB (5 PCBs, 2–3 assembled).
> Next: board bring-up (EVT), firmware and walking tests on the chassis.

| 3D Render (Top) | 2D PCB Layout |
| :---: | :---: |
| ![Hexapod Controller Rev A 3D render](docs/renders/rev_a_pcb_3d.png) | ![Hexapod Controller Rev A 2D PCB layout](docs/renders/rev_a_pcb_2d.png) |

## Key features

| | |
|---|---|
| **Compute** | STM32F401RCT6 for real-time gait, 18 hardware-timer PWM channels (1 µs resolution) and safety; ESP32-WROOM-32E for Bluetooth Classic (PS4 DualShock 4 via Bluepad32), linked to the STM32 over UART at 1 Mbaud |
| **Servo power** | 2S LiFePO4 (6.0–7.2 V) direct to the servo bus; XT30 input, 20 A mini-blade fuse, dual P-FET soft-start main switch, 1 mΩ shunt; 6 leg groups with local 470 µF + 10 µF + 100 nF decoupling |
| **Sensing** | INA226 high-side pack voltage/current monitor; LSM6DS3TR-C 6-axis IMU on SPI for tilt and fall detection |
| **Logic power** | TPS62933 3.3 V synchronous buck (500 kHz) behind a ferrite filter; 2 × LP2985 5 V LDOs (servo buffers, peripheral ports) |
| **Servo signals** | 3 × 74AHCT541 5 V buffers with a two-input output-enable interlock (MCU + SERVO ARM switch), 330 Ω series resistors and 12 V TVS arrays on every line; default-off at power-up |
| **Expansion** | 2 × HY2.0-4P ports (I2C and UART), level-shifted with TXS0102, selectable 3.3 V / 5 V, USBLC6 ESD protection |
| **Debug** | SWD header (STM32), UART header (ESP32), reset/boot buttons for both MCUs, status LEDs and buzzer |
| **PCB** | 100 × 100 mm, 4 layers (signal / solid GND / power / signal), 1.6 mm, ENIG; JLCPCB Standard PCBA (165 parts placed) |

## Repository layout

```
Hexapod/
├── README.md
├── docs/
│   ├── design/          Design documentation (export of the Notion NPI doc, Rev 1.0: .md + .pdf)
│   ├── datasheets/      Datasheets of the key parts and the Nucleo reference board
│   └── renders/         Rev A 3D and 2D PCB renders
└── PCB/
    ├── Hexapod_Board/   Altium Designer project (open Hexapod_Board.PrjPcb)
    ├── RevA_outputs/    Rev A release package, as ordered
    │   ├── REVIEW.md          Pre-order design review (findings and decisions)
    │   ├── 01_schematic/      Schematic PDF (14 sheets)
    │   ├── 02_bom/            Altium BOM export
    │   ├── 03_netlist/        Protel netlist
    │   ├── 04_reports/        ERC/DRC reports, design rules, layer stack
    │   ├── 05_fabrication/    Gerbers + drill (zip), JLCPCB BOM + CPL, full assembly BOM,
    │   │                      hand-solder list, FABRICATION_NOTES.md (order settings, bring-up)
    │   └── 07_jlcpcb/         JLCPCB cost reduction: Basic-part swaps, STM32F401 compatibility
    └── sim/             PSpice simulations (input filters)
```

## Documentation

- **Design doc:** [`docs/design/Hexapod_Controller_NPI_Design_Doc_Rev1.0.md`](docs/design/Hexapod_Controller_NPI_Design_Doc_Rev1.0.md)
  (also as PDF). It covers requirements, architecture decisions, power budget, circuit topology, pin maps,
  safety interlock, firmware architecture, validation test plan, risk register and the
  **Rev A as-built changes (section 0)**.
- **Design review:** [`PCB/RevA_outputs/REVIEW.md`](PCB/RevA_outputs/REVIEW.md)
- **Fabrication and bring-up:** [`PCB/RevA_outputs/05_fabrication/FABRICATION_NOTES.md`](PCB/RevA_outputs/05_fabrication/FABRICATION_NOTES.md)

## Known Rev A limitations

- INA226 hardware over-current cut is not fitted (R9 DNP); over-current is handled in firmware only.
- Only the 18 leg servo channels are populated; the 6 auxiliary channels are DNP.
- HY2.0 ports use pin 1 = +5 V, pin 2 = GND (not the M5Stack/Grove order). Check cables first.

See section 0.4 of the design doc for the full list carried to Rev B.

## Roadmap

- [x] Requirements, architecture and component selection
- [x] Schematic (14 sheets) and 4-layer PCB layout
- [x] Design review, JLCPCB cost optimisation, fabrication order (Rev A)
- [ ] Board bring-up and EVT tests
- [ ] STM32 firmware (FreeRTOS gait, PWM, safety) and ESP32 firmware (Bluepad32 gamepad link)
- [ ] Integration into the chassis and walking tests
- [ ] Rev B with the fixes listed above

## Credits

- Mechanical design: [Hexapod Spider Robot with Servo & Arduino](https://makerworld.com/en/models/1973965-hexapod-spider-robot-with-servo-arduino) on MakerWorld.
- Gamepad stack: [Bluepad32](https://github.com/ricardoquesada/bluepad32).
