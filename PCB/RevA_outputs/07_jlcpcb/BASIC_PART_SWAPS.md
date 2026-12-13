# JLCPCB cost reduction — Basic part swaps

Date: 2026-12-13. Stock and prices come from the JLCPCB catalogue snapshot of 2026-12-12; check them again before ordering.
Upload-ready BOM: `../05_fabrication/Hexapod_BOM_JLCPCB.csv` (columns: Comment, Designator, Footprint, LCSC Part #).

**Rule used:** a swap only goes in if the footprint is the same and the rating (voltage, tolerance, power) is equal or better. Three swaps change a value; each is explained in section 2.

## 1. Direct swaps: same package, same or better rating, no circuit change

| Designators | Was | New (Basic) | Note |
|---|---|---|---|
| 19 × 100 nF 0603 (C1, C3, C4 …) | C106221, **Y5V** 50 V | **C14663** X7R 50 V | Also an upgrade: Y5V loses most of its capacitance with voltage and temperature |
| 13 × 10 µF 1206 (C2, C10, C11 …) | C100122 X5R 50 V, $0.28 | **C13585** X5R 50 V, $0.06 | Saves about $2.80 per board |
| 22 × 100 nF 0402 | C105883 X7R 25 V | **C307331** X7R 50 V | |
| 6 × 22 µF 1206 (C9, C13, C14, C44, C84, C85) | C90146 X5R 16 V | **C12891** X5R 25 V | Higher voltage rating, so less capacitance lost at 7 V |
| C18, C23 10 nF 0402 | C60133 | **C15195** X7R 50 V | |
| C33, C39, C43 4.7 µF 0805 | C354262 X7R 25 V | **C1779** X5R 25 V | X5R is rated to 85 °C, fine here (STM32 VCAP needs only 4.7 µF with ESR < 1 Ω) |
| C38, C45 1 µF 0603 | C106858 X7R 25 V | **C15849** X5R 50 V | |
| 15 × 10 kΩ 0402 | C60490 | **C25744** | |
| 12 × 100 kΩ 0402 | C60491 | **C25741** | |
| 26 × 330 Ω 0402 | C105875 | **C25104** | |
| R8, R12 10 Ω 0402 | C5455560 | **C25077** | |
| R27 0 Ω 0402 | C106231 | **C17168** | |
| D8 1N4148W SOD-123 | C83528 | **C81598** | |

## 2. Swaps that change a value (all small, all checked)

| Designators | Was | New (Basic) | Effect |
|---|---|---|---|
| C40, C41 | 20 pF | **15 pF, C1548** C0G | Also fixes review item B5: the crystal is specified for CL = 12 pF |
| C17 (TPS62933 soft-start) | 33 nF (C723886) | **22 nF, C1532** | Soft-start ≈ 3.2 ms instead of 4.8 ms. Harmless on the 3.3 V rail |
| R16 / R19 (TPS62933 EN divider) | 590 k / 196 k 0.1 % | **100 k (C25741) / 33 k (C25779)** | Turns on at ≈ 4.8 V and off at ≈ 4.5 V (now ≈ 4.4 / 3.5 V). Your doc's target was 4.85 V. Both are still below the 5.0 V empty pack and the 6.0 V firmware cutoff |
| R17 / R20 (TPS62933 feedback) | 30.9 k 0.1 % / 10 k | **47 k (C25792) / 15 k (C25756)** | Vout = 0.8 × (1 + 47/15) = **3.31 V** (now 3.27 V). With 1 % parts the worst case is about 3.22–3.39 V, inside every 3.3 V part's range (ESP32 3.0–3.6 V) |

**Saving:** 18 Extended part types become Basic. JLCPCB charges about $3 per Extended type per order, so that is about **$54 per order**, plus about **$2.90 per board** in part cost.

## 3. Missing LCSC numbers, now filled in

| Designators | Part | LCSC | Check before ordering |
|---|---|---|---|
| U7 | ESP32-WROOM-32E-N4 | C701341 | — |
| SW1–SW3 | TS-1088-AR02016 | C720477 (already Basic) | — |
| U20, U21 | TXS0102DCUR | C53434 | — |
| U12–U14, U16 | **TPSMS12CT1G** (5-line, 12 V) | C48543269 | **Check the datasheet pinout:** pin 2 must be the common anode and pins 1, 3–6 the lines. The Semtech SMS12 (C1975642) is 4-line, so pin 5 is not a line and it will NOT drop in |
| J2 | XH 2P right-angle | C7432691 | Check it fits the CONN_JST_XH_1x02 RA footprint |
| J3, J4 | 1×5 / 1×6 2.54 mm headers | — | Hand-solder |
| TP_0.8MM | test pads | — | Not parts; leave them off the BOM |

## 4. Parts with no Basic equivalent (keep)

470 µF electrolytics, SMBJ8.0A (the only Basic SMB TVS is a 6.5 V part, which would conduct at 7.3 V), 0402 LEDs, 8 MHz 3225 crystal, 3.3 µH inductor, AON6407, shunt, all ICs, ESP32, DIP switch, SKRPACE010, and all THT connectors.

## 5. Bigger decisions (your call)

1. **STM32F411RET6 costs $10.72 at JLCPCB, with only 500 in stock.**
   - **STM32F401RCT6 (C74524)** costs **$3.55** and has 6.9 k in stock. It is the same LQFP64 pinout, and every pin you use has the same function (TIM1–5 channels, SPI1, USART6, SWD, HSE).
   - Firmware changes: SYSCLK 84 MHz (set the timer prescaler to 84 for 1 µs ticks), 64 KB RAM and 256 KB flash. Move the calibration record to the last 128 KB sector.
   - Saves about **$7.20 per board**. No PCB change.
2. **Standard assembly is forced.** The ESP32-WROOM-32E and every LGA-14 IMU at JLCPCB (LSM6DS3TR-C, LSM6DSO, QMI8658A) are "standard PCBA only". Either:
   - order Standard assembly: higher setup fee, and JLCPCB asks for edge rails plus 3 fiducials (the board has none; add 3 × 1 mm fiducials now, or let JLCPCB add rails), or
   - order Economic assembly and hand-solder U7 and U17. The ESP32 is easy; the LGA-14 IMU needs hot air and paste.
3. **THT parts** (XT30, headers, HY2.0, XH, buzzer, fuse holder): hand-soldering them avoids about 6 Extended fees (≈ $18) and JLCPCB's per-joint THT charge.
4. **SW5/SW6 SKRPACE010 → TS-1088 (Basic):** saves one more Extended fee, but it needs a footprint change and gives up the better button feel you chose in decision D17.
5. **F1 fuse holder (C3205238)**: low stock at JLCPCB (3 left at ordering). Added to the JLCPCB BOM; hand-solder one if it was not supplied.
