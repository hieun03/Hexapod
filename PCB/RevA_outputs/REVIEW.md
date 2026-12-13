# Hexapod Controller Board Rev A — Design Review

Date: 2026-12-13. Checked against the NPI design doc (Notion, Rev 0.17).

## What was checked

| Source | File | Notes |
|---|---|---|
| Schematic, 14 sheets + 1 PCB page | `01_schematic/Hexapod_Board.pdf` | Exported 16:36 |
| BOM | `02_bom/Hexapod_Board.xlsx` | Exported 16:40. DNP parts are left out |
| Netlist (Protel) | `03_netlist/Hexapod_Board.NET` | 251 parts, 159 nets, no single-pin nets |
| ERC / DRC | `04_reports/` | ERC: 0 errors, 75 warnings (pin-type only). DRC: 1 silkscreen violation |
| Layer stack, drill report | `04_reports/` | |
| Gerbers + drill | `05_fabrication/Hexapod_PCB_Fabrication_Files.zip` | Exported 16:53–16:55 |
| PCB file | `Hexapod_Board/Hexapod_PCB.PcbDoc` | Pads, tracks, vias and pours read straight from the file |
| Layer images | `06_layer_renders/` | Rendered from the Gerbers for this review |

**Not exported yet:** pick-and-place CSV, PCB layer PDFs, design rules (`.RUL`).

---

## Status after the 18:47 update (Basic part swaps)

- Connectivity is unchanged: all 831 PCB pads are on the same nets. Only values and LCSC numbers changed.
- **Fixed:** B4 (C15 22 µF now fitted) and B5 (C40/C41 now 15 pF). All 18 Basic swaps are in the BOM with the correct numbers.
- New values checked: TPS62933 output = 0.8 × (1 + 47k/15k) = 3.31 V; EN on ≈ 4.8 V / off ≈ 4.5 V (100k/33k); soft-start ≈ 3.2 ms (22 nF).
- **Small fix:** the schematic still prints "0.1%" next to R17 (47k) and R19 (33k). The parts are 1%.
- **Still open:** A1–A5, B1–B3, B6–B8. BOM LCSC still empty for U7, U12–U16, J2–J4.
- STM32F401RCT6 is a hardware drop-in: see `07_jlcpcb/STM32F401RCT6_compatibility.md`.

## A. Fix or decide before ordering

| # | Item | Finding | Recommendation |
|---|---|---|---|
| A1 | **HY2.0 ports J29 (I2C) / J30 (UART)** | Pin 1 = +5V_EXT, pin 2 = GND. M5Stack cables are GND-first (black GND, red 5 V, yellow, white). A standard cable puts 5 V on the module's GND pin. | Check against the modules you will plug in. If you use M5Stack cables, swap pins 1 and 2 in the symbol/footprint and the silkscreen. |
| A2 | **F1 fuse holder Keystone 3557-20 (C3205238)** | No longer in JLCPCB/LCSC stock (the last 33 sold out around 2026-12-11). Listed as "30 A, blade, bracket type". | Confirm that it takes a **mini (ATM)** blade, then find a stocked equivalent before ordering. Otherwise plan to hand-solder it. |
| A3 | **BOM gaps for JLCPCB assembly** | No LCSC number for: J2, J3, J4, SW1–SW3 (TS-1088-AR02016 is C720477), U7 ESP32-WROOM-32E-N4 (C701341), U12–U16 SMS12CT1, U20/U21 TXS0102DCUR, TP2. LED, diode and transistor rows have no value. | Fill these in, and leave the TP_0.8MM test pads out of the BOM. Done in the cost step. |
| A4 | **INA226 hardware over-current cut is turned off** | R9 is DNP and R34 (10 k to GND) is fitted, so /OE2 is always low. Requirement R4 (independent cut within 5 ms) and decision D5 are not met. Only the firmware path through PC12 remains. **If you fit R9 later, also remove R34.** With both fitted, /OE2 only reaches 3.3 V × 10k/(10k+0.33k+10k) ≈ 1.6 V, which is below the 2.0 V the 74AHCT541 needs to read high, so the cut would still fail. | Decide whether to keep the hardware cut. If yes: fit R9 = 330 Ω and remove R34 (DNP). |
| A5 | **Altium layer stack is not the stack you will order** | Prepregs are set to 1.065 mm and the core to 1.2 mm, about 3.4 mm in total. Copper is 1 oz outer and 0.5 oz inner. The NPI doc says 2 oz outer. | Set the stack to JLC04161H-7628 (1.6 mm: 0.2104 mm prepreg, 1.065 mm core). 1 oz outer is enough for 12 A (see C6), so the 2 oz surcharge is optional. |

## B. Should fix (works, but with risk or reduced margin)

| # | Item | Finding | Recommendation |
|---|---|---|---|
| B1 | **Main switch turn-off under load** | The Miller phase lasts about 16–20 ms (C1 = 100 nF, R2 = 100 kΩ). Turning off at 20 A is safe (Tj 85–115 °C). At 30 A, 7.3 V, board at 60 °C, if one FET hogs the current: Tj ≈ 142 °C against a 150 °C maximum, so no margin. | Sit the robot down before switching off. A Schottky in series with C1 plus a 1 MΩ bleed resistor makes turn-off about 10× faster without changing inrush (simulate it first). |
| B2 | **Turn-on inrush** | Your own schematic note says about 14 A at 6.4 V and 17 A at 7.3 V into 3.9 mF. Test T1 targets < 10 A, and the pack BMS trip current is still unknown. | Get the BMS over-current trip and delay from PinShop and measure T1. Raising C1 lowers inrush but lengthens turn-off (B1), so the series-diode fix in B1 is what lets you have both. |
| B3 | **+5V_INT has no minimum load** | R22 and D3 are DNP. If a servo's V+ reaches a signal line, current flows through 330 Ω into the buffer clamp diodes and pushes up +5V_INT. An LDO cannot sink current, and the 74AHCT541 absolute maximum is 7 V. | Fit R22 as 1 kΩ to GND (or fit D3 + R22 1–2.2 kΩ as a 5 V power LED). |
| B4 | **TPS62933 output filter** | RT is open, so the frequency is 500 kHz. For 3.3 V at 500 kHz TI recommends 4.7 µH and about 40 µF effective (15 µF minimum). The board has 3.3 µH and 2 × 22 µF 16 V 1206 (≈ 30 µF after DC bias), with C15 DNP. | Fit C15 (22 µF). Alternatively fit R18 = 0 Ω for 1.2 MHz, where 3.3 µH is close to TI's 2.2 µH / 30 µF row. |
| B5 | **HSE crystal load capacitors** | X32258MOB4SI is specified for CL = 12 pF. C40/C41 = 20 pF gives about 13–15 pF effective, which pulls the frequency low. | Use 15 pF (or 18 pF) for C40/C41. |
| B6 | **Aux buffer inputs float** | U11 A1–A6 (ESP32 IO19, IO18, IO5, IO17, IO16, IO4) have no pull-downs (review item S7). They float during ESP32 reset, boot and flashing, and IO5 outputs a PWM signal at boot. The aux headers are DNP now, but the CMOS inputs still float. | Add 10 kΩ pull-downs (a 4×10 k array keeps the part count low). |
| B7 | **STM32 cannot reset the ESP32** | R29 (PB12 → EN) and R30 (PB13 → IO0) are DNP. | Fit at least R29, so the STM32 can recover a hung radio. |
| B8 | **Servo TVS placement** | Distance from each SMS12CT1 to its header pin is 4–9.5 mm (target ≤ 3 mm). SERVO_EXT_22 (U16) is 25 mm away, but its header J27 is DNP. | Move the TVS arrays closer if you re-route. Otherwise accept this. |

## C. Verified OK

1. **Rev 0.17 schematic review items fixed:** S1 (VCAP1 now 4.7 µF to GND only), S2 (SERVO_BUF nets cross sheets through ports), S4 (Q2 gate 100 nF, ≈ 10 ms), S5 (EN and IO0 links exist on PB12/PB13, but DNP), S9 (24 headers, all connected), S10 (annotated), S12, V15 (one SERVO ARM switch, SW4).
2. **ESDALC6V1W5 (U6, U8):** the symbol looks wrong (its "pin 2" is on +3V3 / IO0), but the footprint pad named "GND" sits at the package's real pin 2, the middle of the 3-pin row. On the PCB all protected lines clamp to GND, and U6's fourth channel clamps +3V3, which is harmless. To avoid confusion later, rename the symbol and footprint pins to match ST's numbering.
3. **STM32 pins:** the 18 leg channels use 18 separate timer channels (TIM1 CH1–4, TIM2 CH1–3, TIM3 CH1–4, TIM4 CH1–4, TIM5 CH1, 2, 4). IMU on SPI1 + INT1 on PC4. USART6 crossed correctly to the ESP32 UART0. INA226 bit-bang I2C on PC10/PC11. BOOT0/BOOT1 pull-downs. NRST: 100 nF, button, ESD.
4. **INA226:** IN+ on the FET side, IN− on the bus side, so current reads positive. 10 Ω + 100 nF differential filter. Kelvin traces leave between the shunt pads and run as a pair. Shunt EB25R001P6FGT is rated 6 W at 70 °C; it dissipates 0.14 W at 12 A and 0.9 W at 30 A.
5. **Regulators:** TPS62933 output = 0.8 × (1 + 30.9/10) = 3.27 V. It turns on at about 4.4 V and off at about 3.5 V (the doc's 4.85 V ignores the EN pull-up current). LP2985 pinouts, bypass capacitors and 10 µF ceramic outputs are stable for the current chip. FB1 BLM18PG121SN1D is rated 2 A.
6. **Servo headers:** each plug row is G–V–S at 2.5 mm pitch, matching the silkscreen, with V+ in the middle. Every V+ pin is on +VBAT_SYS and every G pin on GND.
7. **Solder jumpers SB1/SB2:** the centre pad is VCCB. Bridging 1–3 gives 3.3 V and 3–2 gives 5 V; no rail short is possible. Ports are dead until a jumper is bridged, and the silkscreen says "BRIDGE ONE SIDE".
8. **DRC:** clearance 0.15 mm, no shorts, no unrouted nets. Copper keeps 0.3 mm from the board edge on all four layers (JLCPCB minimum 0.2 mm). The edge rule itself is set to 0 mm; set it to 0.3 mm to protect future edits. One silk-to-silk violation (arc vs "R2").
9. **Power path:** J1 → F1 → Q1/Q3 → R10 → bus uses pours 6–10 mm wide repeated on L1, L3 and L4, plus 38 vias around the FETs. That is about 22 mm of 1 oz copper equivalent, roughly 20 A at a 10 °C rise. Each servo-bus bar (L3 + L4) narrows to about 2.6 mm between header pins over a few mm only. Fine for the 12 A walking average.
10. **L2 GND plane** is solid. The ESP32 antenna keep-out (about 21 × 7 mm, to the board edge) is clear on all four layers. The nearest metal standoff (H2) is about 16 mm from the antenna.
11. **Decoupling:** every IC supply pin has a capacitor within 1.7–3.4 mm (STM32 VBAT pin: 4.5 mm). The buck input capacitors are about 3 mm from VIN/GND and the switch-node trace is about 6 mm long; acceptable at 500 kHz.
12. **IMU:** no vias under the LGA. SDx/SCx tied to GND through 100 k. It sits at the right edge next to J3, not at the centre, which is fine for tilt and fall detection; avoid bending the board when plugging into J3.
13. **Drill/Gerber:** metric 4:4, aligned to the outline, no slots. The 0.2 mm holes are inside the ESP32 ground pad.

## D. Minor / for information

- **Indicator LEDs:** all are red XL-1005SURC with 10 kΩ, about 0.15 mA, which is dim. The doc wants green, yellow, red and blue. 1–2.2 kΩ gives about 1 mA.
- **Bluetooth LED on ESP32 IO15:** IO15 is a strapping pin. It works, because the LED and resistor pull it high.
- **INA226 A0/A1** go to GND through 100 kΩ (V8). TI specifies a direct connection.
- **IMU CS** has no pull-up (V10).
- **Low JLCPCB stock:** C5470076 header (485 left, 18 needed), SMBJ8.0A (156), 470 µF EEEFK1C471P (762).
- **Doc out of date** (for the later Notion update):
  - Pin map: /OE1 on PC2, buzzer on PA2, ESP EN/IO0 links on PB12/PB13, PA11 used as a servo channel, BT LED on IO15, I2C on IO25/26, UART on IO27/IO14.
  - Designators: SWD is J3, ESP header is J4, HY2.0 are J29/J30, buzzer FET is Q8, ARM switch is SW4.
  - Parts: TXS0102 instead of BSS138 level shifters; 3 × 22 µF logic hold-up instead of 470 µF; FB1 is 0603.
  - Values: C1 = 100 nF; EN threshold about 4.4 V.
  - Scope: aux groups and their caps DNP (18 servos fitted); expansion header J29 dropped.
