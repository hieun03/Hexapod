# Hexapod Controller Board Rev A — Fabrication & Assembly Notes

Prepared 2026-12-13 for the JLCPCB order. **Status: ordered 2026-12-13 (5 PCBs, Standard PCBA). These are the files as submitted.** Source: Altium project `Hexapod_Board.PrjPcb` (PCB saved 21:21, Gerbers 21:19, drill 21:23, BOM/netlist 21:03).

---

## 1. Files to upload

| Upload slot | File | Content |
|---|---|---|
| Gerber | `Hexapod_PCB_Fabrication_Files.zip` | `.GTL .G1 .G2 .GBL .GTS .GBS .GTO .GTP .GBP` + outline + `Hexapod_PCB-Plated.TXT` |
| BOM | `Hexapod_BOM_JLCPCB.csv` | Parts JLCPCB places: **165 parts** (164 from the 23:35 quote + F1 fuse holder C3205238, added before ordering). Lines set to qty 0 in the JLCPCB tool: U7, C47/C50/C53/C56/C59/C68, J29/J30, LS1, U18/U19 |
| CPL | `Pick Place for Hexapod_PCB(LITE).csv` | **165 parts, exactly the JLCPCB BOM** (rebuilt from the 21:41 export; Comment column copied from the BOM). The unfiltered 217-part original is kept as `..._ALL_217_parts.csv`; do not upload that one |

Keep for your own records (do not upload): `Hexapod_BOM_Full_Assembly.csv`, which lists every part with an Assembly column (JLCPCB / Hand-solder / Not a part).

**Outline layer:** the zip has the outline on `.GM` (Profile). In JLCPCB's Gerber viewer, confirm the 100 × 100 mm rounded outline is detected. If not, re-export with Mechanical 1 and include `.GM1` instead. **Never include `.GKO`**: it holds the ESP32 antenna keep-out region, not the outline.

**CPL:** the CPL and the BOM list the same 165 designators, so JLCPCB should report no "not in BOM" parts.

---

## 2. PCB order parameters

| Parameter | Value |
|---|---|
| Base material | FR-4 TG155 (default) |
| Layers | 4 |
| Dimensions | 100 × 100 mm, 6 mm corner radius |
| Quantity | 5 |
| Thickness | **1.6 mm** |
| Stackup | **JLC04161H-7628** (L1–L2 prepreg 0.2104 mm, core 1.065 mm). The Altium stack still shows 3.4 mm; ignore it, there is no impedance control on this board |
| Layer order | L1 Top (signal + pours) — L2 GND (`.G1`) — L3 Power / servo bus (`.G2`) — L4 Bottom |
| Outer copper | 1 oz |
| Inner copper | 0.5 oz |
| Min track / space | 0.2 mm / 0.15 mm |
| Min hole | 0.2 mm (12 holes inside the ESP32 ground pad, pad > 0.45 mm); vias 0.3 / 0.6 mm and 0.5 / 1.0 mm |
| Via covering | Tented |
| Surface finish | **ENIG** (LGA-14 IMU, 0.5 mm-pitch LQFP/VSSOP/SOT-583) |
| Solder mask / silkscreen | Green / white |
| Mark on PCB | "Specify a location" or "Remove mark" |
| Plated mounting holes | 4 × 3.2 mm at (5,5) (5,95) (95,5) (95,95), unconnected |
| Edge clearance | Copper ≥ 0.3 mm from the outline on all layers |

---

## 3. PCBA order parameters

| Parameter | Value |
|---|---|
| Assembly type | **Standard PCBA**. Required: the ESP32-WROOM-32E (C701341) and the LSM6DS3TR-C (C967633) are "standard only" |
| Assembly side | **Top only** (the bottom has no components) |
| Quantity | 2–3 of the 5 PCBs |
| Tooling holes / edge rails | **Added by JLCPCB** (the board has no fiducials or rails) |
| Confirm parts placement | **Yes**: check the items in section 6 before approving |
| Through-hole parts JLCPCB solders | **None.** All through-hole parts are hand-soldered |

---

## 4. Parts you supply and solder by hand

| Designator | Qty | Part | Source / note |
|---|---|---|---|
| J1 | 1 | Amass XT30PW-M (male, PCB) | Genuine Amass only (C431092 or a local store). Check gender against the pack plug; **observe polarity: there is no reverse-polarity protection** |
| F1 fuse | 1 + spares | **20 A mini-blade (ATM) fuse** | The holder (Keystone 3557-20, C3205238) is in the JLCPCB BOM; only the fuse is bought separately. If JLCPCB could not supply the holder, hand-solder one |
| J2 | 1 | JST XH 2-pin right-angle | Body rocker switch (KCD1) lead |
| J3 | 1 | 1×5 2.54 mm male header | SWD: 3V3, GND, SWDIO, SWCLK, NRST |
| J4 | 1 | 1×6 2.54 mm male header | ESP32 UART: 3V3, GND, IO0, EN, RXD0, TXD0 |
| J5–J9, J12–J17, J20–J25, J28 | 18 | 1×3 2.54 mm male header, gold, vertical | 6 leg groups × (G row, V+ row, signal row). Fit the header rows straight; each servo plug spans G–V–S |
| SW5, SW6 | 2 | Alps SKRPACE010 tactile | SW5 MODE, SW6 ESP BOOT/PAIR |
| D5, D6, D7 | 3 | Red LED 0402 (XL-1005SURC) | **Cathode = pin 1**. D5 status (PC8), D6 fault (PC9), D7 Bluetooth (ESP IO15). Active-low through 10 kΩ |
| U7 | 1 | ESP32-WROOM-32E-N4 (4 MB) | Antenna toward the board-edge notch. Edge pins with an iron; the centre GND pad (pin 39) with hot air or by feeding solder through the 9 holes from the bottom. **Flatten the paste JLCPCB leaves on the GND pad first** |
| C47, C50, C53, C56, C59, C68 | 6 | 470 µF 16 V 105 °C low-ESR SMD electrolytic, 8 × 10.2 mm (Panasonic EEE-FK1C471P or equivalent) | **+ to VBAT_SYS** (servo bus). Large pours: wide tip, about 350 °C, flux |
| U18, U19 | 2 | USBLC6-2SC6 (SOT-23-6) | ESD for J29/J30. Pin 1 dot to the silkscreen dot |
| J29, J30 | 2 | HY2.0-4P right-angle 2.0 mm | J29 = I2C, J30 = UART. Pin 1 = **+5 V** |
| LS1 | 1 | 5 V **active** electromagnetic buzzer, Ø12 mm, 7.6 mm pitch (TMB12A05) | + to +5V_INT (marked on the buzzer) |
| D3, D4 | 2 | Red LED 0402 (XL-1005SURC) | **Cathode = pin 1** (to GND). D3 = +5V_INT on (R22 10 k), D4 = +5V_EXT on (R24 10 k). About 0.3 mA each: dim but visible |

**Also by hand:**
- **SB1 (J29 I2C port) and SB2 (J30 UART port) solder jumpers:** bridge the centre pad to **one** side only, 3V3 or 5V. The ports do nothing until bridged.
- **TP2** (Keystone 5019 GND test point): optional.

**Suggested hand-solder order:** U18/U19 and LEDs D3–D7 (small SMD, flat board) → U7 ESP32 (hot air for the GND pad) → 470 µF capacitors → SW5/SW6 → J3, J4, J29, J30 → LS1 → servo headers → J2 → J1 XT30 last (heavy copper pour: use a large tip, about 380 °C, and preheat the board).

---

## 5. Not fitted (DNP), leave empty

| Designator | Function |
|---|---|
| R9 | INA226 ALERT → buffer /OE2. Hardware over-current cut **disabled by design**; R34 (10 k pull-down) fitted instead. To enable: fit R9 = 330 Ω **and remove R34** |
| C7 | INA226 ALERT filter cap |
| R18 | TPS62933 RT (open = 500 kHz) |
| C34 | Spare 22 µF on +3V3 |
| R29, R30 | STM32 PB12/PB13 → ESP32 EN/IO0 links |
| D2 | +3V3 power LED (R15 fitted; you can hand-solder D2 with the others if you want a 3.3 V indicator) |
| J10, J11, J18, J19, J26, J27 | Aux servo header rows (ESP32 aux channels) |
| R48, R50, R52, R53, R55, R57 | Aux channel 330 Ω series resistors |
| C62–C67 | Aux group bulk / decoupling capacitors |
| U15 | Aux group TVS array |
| H1–H4 | Mounting holes (no part) |

---

## 6. Check JLCPCB's placement preview for these

| Part | Check |
|---|---|
| U5 STM32F401RCT6 (LQFP64) | Pin 1 dot matches the silkscreen dot |
| U7 ESP32-WROOM-32E | Antenna over the board edge notch (top edge, keep-out area) |
| U17 LSM6DS3TR-C | Pin 1 orientation (LGA, cannot be inspected after reflow) |
| U2 TPS62933 (SOT-583), U1 INA226, U20/U21 TXS0102 | Pin 1 |
| U9–U11 74AHCT541 | Pin 1 |
| Q1, Q3 AON6407 (DFN5×6) | Gate pin 4 toward the gate drive (R1/R2/C1); large drain tab to VBAT_SW |
| D1 SMBJ8.0A | **Cathode band to +VBAT_F**, anode to GND |
| D8 1N4148W | Cathode to +5V_INT |
| C47–C68 470 µF electrolytics | **+ to VBAT_SYS** (servo bus) |
| U12–U14, U16 TPSMS12CT1G | Pin 2 (common anode) to GND |
| U6, U8 ESDALC6V1W5 | The middle pin of the 3-pin side is GND |
| Y1 crystal | Pins 2/4 to GND |

---

## 7. Design values to remember

- **3.3 V buck (U2):** 0.8 × (1 + 47k/15k) = **3.31 V** (range 3.21–3.41 V). EN on ≈ 4.8 V / off ≈ 4.5 V (100k/33k). Soft-start ≈ 3.2 ms. 500 kHz.
- **5 V LDOs (U3 = +5V_INT for buffers and buzzer, U4 = +5V_EXT for the HY2.0 ports):** LP2985-50, 150 mA.
- **Shunt R10:** 1 mΩ, 6 W rated, INA226 address 0x40.
- **MCU: STM32F401RCT6 (C74524)**, replacing the STM32F411RET6. Same LQFP64 pinout and pin functions; the PCB is unchanged. Firmware: 84 MHz SYSCLK (PLL M8/N336/P4), PWM prescaler 84−1, USART6 BRR 0x54 for 1 Mbaud, SPI1 /16, 256 KB flash / 64 KB RAM, calibration record in sector 5 (0x0802 0000). See `07_jlcpcb/STM32F401RCT6_compatibility.md`.
- **HY2.0 ports J29/J30:** pin 1 = **+5 V**, pin 2 = GND. **Not** the M5Stack/Grove order. Check cables before plugging a module in.

---

## 8. First power-up (bench)

1. Before power: measure resistance across J1 (expect > 1 kΩ after the caps charge), and from +3V3 and +5V_INT to GND (no short).
2. Bench supply on J1: **7.0 V, current limit 0.5 A**, rocker (J2) open. Expect about 0 mA (FETs off).
3. Close the rocker: expect inrush into 3.9 mF, then idle current well under 100 mA. Measure TP5 +3V3 (3.31 V), TP6 +5V_INT and TP8 +5V_EXT (5.0 V), TP7 VBAT_LOGIC.
4. SW4 SERVO ARM **open** for all bring-up work (servo outputs disabled).
5. Program the ESP32 first through J4 (hold SW2 STM RST, hold SW6, tap SW3), then the STM32 through J3 (SWD).
6. Connect servos only after the self-test passes, with the main switch **off**. Switch off only when the robot is sitting (turn-off under a 20–30 A load stresses Q1/Q3).

---

## 9. Before you pay — checklist

- [x] CPL exported (verified 21:41 file); upload it
- [x] Gerber viewer checked (outline, 4 copper layers, holes, antenna notch)
- [ ] BOM matched with no "missing LCSC" lines; stock is enough for the quantity (watch C79121 470 µF and C224028 SMBJ8.0A)
- [x] MCU: STM32F401RCT6 (C74524)
- [ ] Placement preview checked (section 6)
- [ ] Hand-solder parts and 20 A fuses ordered separately (section 4)
- [x] D3/D4 hand-soldered (5 V indicators)
- [ ] Accepted as designed: R9 DNP / R34 fitted (no hardware over-current cut), HY2.0 pin 1 = +5 V
