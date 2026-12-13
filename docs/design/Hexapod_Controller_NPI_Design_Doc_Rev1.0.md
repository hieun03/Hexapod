# Hexapod Controller Board — NPI Design Documentation (Rev 1.0)

> Exported from Notion on 2026-12-13. Live version: https://app.notion.com/p/3fada266142a81d4903dcb40a845f1c8
> The BOM database (section 16) is the October 2026 planning BOM; the as-ordered BOM is in `PCB/RevA_outputs/05_fabrication/`.

> 📌 <b>How to use this page.</b> This is the single source of truth for the hexapod controller board through NPI. Locked decisions are in section 2. Anything marked <b>VERIFY</b> must be checked before schematic freeze. Prices and stock are an LCSC / TI snapshot taken on 2026-10-15 — refresh them before every order. <b>Rev 0.2</b> (2026-10-16) records the battery, IMU and gamepad decisions and re-scopes the NPI plan for a hobby build. <b>Rev 0.3</b> (2026-10-16) changes the logic regulators to TPS62933F (3.3 V) and LP2985-50 (5 V). <b>Rev 0.4</b> adds 6 aux servo outputs (24 total), servo signal protection, the HY2.0 peripheral port, RESET / BOOT0 buttons, programming headers, spare-pin and PWM notes. <b>Rev 0.5</b> adds the logic input filter, moves both 5 V LDOs behind it, documents the servo power protection layers, and records the no-ADC / no-microSD decision. <b>Rev 0.6</b> switches to per-leg servo capacitors (8 groups of 3 servos), adds the STM32 expansion header J29, and records why the peripheral port sits on the ESP32. <b>Rev 0.7</b> (unrequested edit, now superseded) tried a Schurter UST 1206 chip fuse. <b>Rev 0.8</b> returns to a 20 A mini-blade fuse, switches the battery connector to XT30 with a 12 A current governor, and records the decision to omit reverse-polarity protection. <b>Rev 0.9</b> adds ESP32 RESET and BOOT / PAIR buttons with chosen switch parts, fixes connector reference clashes (HY2.0 → J30, body switch → J31), and corrects stale values found in a full review. <b>Rev 0.10</b> removes the debug display (owner decision: keep the project simple). <b>Rev 0.11</b> adds the status and fault code table (8.7). <b>Rev 0.12</b> adds a second HY2.0-4P port, J33, as a dedicated UART, and makes J30 a dedicated I2C port. <b>Rev 0.13</b> changes the STM32 SWD connector J27 to an STDC14 header for the ST-LINK V3. <b>Rev 0.14</b> drives the buzzer with an AO3400A (same part as Q3) instead of an NPN. <b>Rev 0.15</b> returns J27 to a 1×5 2.54 mm SWD header and adds the SERVO ARM DIP switch (SW7) on /OE1. <b>Rev 0.16</b> adds ESDALC6V1W5 ESD arrays on the J27 and J28 programming headers and uses them on J29 instead of USBLC6-2SC6. <b>Rev 0.17</b> removes USB-C (owner decision), aligns the doc with the Rev A schematic, and adds the pre-layout schematic review (4.15). <b>Rev 1.0</b> (2026-12-13) closes the design phase: Rev A was ordered from JLCPCB, and section 0 records the board as built (STM32F401RCT6, JLCPCB Basic part swaps, DNP scope, new designators and pin map). The full BOM is the database at the bottom of this page.


---

# 0. Project status — Rev A released to fabrication (design phase closed)

> ✅ <b>Rev A is closed.</b> Schematic and PCB were completed, passed ERC / DRC, and were ordered from JLCPCB on 2026-12-13 (5 PCBs, 2–3 assembled). Boards are in transit to Vietnam. The next phase is <b>EVT bring-up</b> (section 9) and firmware. Where this section conflicts with sections 1–16 below, <b>this section describes the board as built</b>; the older sections keep the design reasoning.

## 0.1 Release summary

| Item | Rev A as ordered |
| --- | --- |
| Board | 100 × 100 mm, 4 layers, 6 mm corner radius, 4 × M3 plated mounting holes |
| Stack-up | JLC04161H-7628, 1.6 mm; L1 signal + pours, L2 solid GND, L3 power / servo bus, L4 bottom; 1 oz outer / 0.5 oz inner |
| Finish | ENIG, green mask, white silk, tented vias; min track / space 0.2 / 0.15 mm, min hole 0.2 mm |
| Assembly | JLCPCB Standard PCBA, top side only; 165 placed parts (BOM and CPL matched 1:1); the rest hand-soldered |
| Verification | ERC 0 errors; DRC clean except one silk-to-silk note; netlist 251 parts / 159 nets, no single-pin nets; full design review (<code>PCB/RevA_outputs/REVIEW.md</code>) |
| Source | GitHub [hieun03/Hexapod](https://github.com/hieun03/Hexapod), tag <code>RevA-fab</code>. Altium project, all fabrication outputs, review notes and an export of this page (<code>docs/design/</code>) |
| Chassis | MakerWorld [Hexapod Spider Robot with Servo & Arduino](https://makerworld.com/en/models/1973965-hexapod-spider-robot-with-servo-arduino) (18× MG996R) |

## 0.2 Changes from this document (as-built deltas)

| Area | Doc (Rev 0.17) | Rev A as built | Why |
| --- | --- | --- | --- |
| MCU | STM32F411RET6 | <b>STM32F401RCT6 (C74524)</b>, same LQFP64 pinout; PCB unchanged | ≈USD 7.2 / board cheaper at JLCPCB and 6.9k vs 500 in stock. Firmware: 84 MHz SYSCLK (PLL M8 / N336 / P4), PWM prescaler 84−1, USART6 BRR 0x54 (1 Mbaud exact), SPI1 /16, 256 KB flash / 64 KB RAM, calibration in sector 5 (0x0802 0000) |
| Passives | Mixed extended parts | 18 extended types swapped to JLCPCB Basic (same footprint, equal or better rating) | ≈USD 54 per order in fees + ≈USD 2.9 / board |
| 3.3 V buck | 30.9 k / 10 k feedback, 590 k / 196 k EN, 33 nF SS, C15 DNP | 47 k / 15 k → <b>3.31 V</b>; EN 100 k / 33 k → on ≈4.8 V / off ≈4.5 V; SS 22 nF ≈3.2 ms; C15 22 µF fitted; RT open = 500 kHz | Basic parts; output filter closer to TI's recommendation |
| Crystal | 20 pF load caps | 15 pF (C0G) | Crystal is CL = 12 pF |
| Level shifters | BSS138 | TXS0102DCUR (U20, U21) | Smaller, auto-direction |
| Logic hold-up | 470 µF | 3 × 22 µF ceramic; FB1 0603 (BLM18PG121SN1D, 2 A) | Space; ceramic only |
| Main switch | C10 330 nF | C1 100 nF (Miller); Q2 gate 100 nF | Review items S4 / B1 |
| Pin map | See 4.5 / 4.6 | /OE1 on PC2, buzzer on PA2, ESP EN / IO0 links on PB12 / PB13 (DNP), PA11 used as a servo channel, BT LED on ESP IO15, HY2.0 I2C on IO25 / IO26, UART on IO27 / IO14 | Routing |
| Designators | J27 SWD, J28 ESP, J30 / J33 HY2.0, Q6 buzzer, SW7 ARM | J3 SWD, J4 ESP UART, J29 (I2C) / J30 (UART) HY2.0, Q8 buzzer, SW4 SERVO ARM | Annotation |
| Scope | 24 servo channels, J29 expansion | <b>18 leg servos fitted</b>; aux groups (J10, J11, J18, J19, J26, J27, their resistors, caps and U15) DNP; STM32 expansion header dropped | Keep Rev A simple |
| Over-current cut | INA226 ALERT → /OE2 (hardware) | <b>R9 DNP, R34 fitted: hardware cut disabled</b>, firmware cut via PC12 only. To enable: fit R9 = 330 Ω and remove R34 | Owner decision for Rev A; revisit in Rev B |
| HY2.0 pin order | — | Pin 1 = +5 V, pin 2 = GND (not the M5Stack GND-first order) | Check cables before plugging modules in |
| LEDs | Mixed colours | All red 0402 (XL-1005SURC) with 10 kΩ (dim, ≈0.15–0.3 mA) | Single part type |

## 0.3 Hand-soldered parts (not placed by JLCPCB)

U7 ESP32-WROOM-32E-N4, 6 × 470 µF servo bulk caps, U18 / U19 USBLC6-2SC6, LS1 buzzer, D3–D7 LEDs, SW5 / SW6 SKRPACE010, J1 XT30PW-M, J2 JST XH, J3 / J4 headers, 18 × 1×3 servo headers, J29 / J30 HY2.0, 20 A mini-blade fuses. Bridge SB1 / SB2 to one side (3V3 or 5V). Full list and order: <code>PCB/RevA_outputs/05_fabrication/FABRICATION_NOTES.md</code>.

## 0.4 Known Rev A limitations (carry to Rev B)

- Hardware over-current cut disabled (R9 DNP). Requirement R4 is not met until R9 is fitted and R34 removed.
- Main-switch turn-off at 30 A has little thermal margin (review B1): switch off only with the robot sitting down. Consider a Schottky + 1 MΩ bleed on the Miller cap.
- Turn-on inrush ≈14–17 A into 3.9 mF (review B2): measure in T1 against the pack BMS trip.
- Aux buffer inputs have no pull-downs (review B6); STM32 cannot reset the ESP32 until R29 is fitted (B7).
- Servo TVS arrays 4–9.5 mm from the headers (target ≤ 3 mm).
- ESDALC6V1W5 symbol pin names do not match ST numbering (footprint is correct).

## 0.5 Next steps

- [ ] Receive boards; visual inspection; hand-solder parts (FABRICATION\_NOTES §4).
- [ ] First power-up on a bench supply at 7.0 V / 0.5 A limit (FABRICATION\_NOTES §8).
- [ ] Port firmware to STM32F401RCT6 (CubeMX target STM32F401RCTx) and flash ESP32 (Bluepad32).
- [ ] EVT tests T1–T5 and T16 (section 10).
- [ ] Mount on the MakerWorld chassis; walking test; log T15.
- [ ] Collect Rev B changes (0.4).

---

# 1. Scope and requirements

This board replaces the original Arduino Mega + XL4016 + nRF24 electronics of the MakerWorld "Hexapod Spider Robot with Servo & Arduino" chassis (18× MG996R servos, ≈2.5 kg, tripod gait). A PS4 DualShock 4 gamepad connects over Bluetooth Classic through an on-board ESP32. An STM32 runs the gait, the servo PWM and all safety functions.

> 🛠️ <b>Project scope:</b> hobby build (non-commercial), held to a best-quality standard. No certification or production-line steps are needed, but every safety feature and validation test still applies.

| ID | Requirement | Target | Verified in |
| --- | --- | --- | --- |
| R1 | Servo outputs | 18 leg channels on STM32 hardware timers + 6 aux channels on ESP32 LEDC (24 total); 50 Hz; 500–2500 µs; 1 µs resolution (legs) | EVT |
| R2 | Servo supply | 6.0–7.2 V at the headers; walking average ≤ 12 A; sustained pack current ≤ 12 A (XT30 and pack limits); peaks ≤ 30 A for 200 ms or less | EVT / DVT |
| R3 | Brownout immunity | No MCU or radio reset when all 18 servos slew at once with the pack at 6.2 V | DVT |
| R4 | Hardware servo kill | Over-current cuts all PWM in 5 ms or less, independent of firmware | EVT |
| R5 | Default-off | Zero servo pulses from power-up or reset until firmware enables outputs | EVT |
| R6 | Gamepad link | PS4 DualShock 4 over BT Classic; failsafe crouch within 250 ms of link loss | DVT |
| R7 | Tip-over protection | Servo outputs off within 100 ms of a fall | DVT |
| R8 | Battery telemetry | Pack voltage, current, charge used; warning and cutoff | EVT |
| R9 | Programming and console (no USB, Rev 0.17) | STM32 through SWD on J27 (flash, debug, RTT console); ESP32 through J28 with a 3.3 V USB-UART adapter; board powered from the pack or a bench supply on J1 | EVT |
| R10 | Environment | Full function at 45 °C inside the body | DVT |
| R11 | ESD | IEC 61000-4-2: ±4 kV contact / ±8 kV air on exposed connectors, including all 24 servo signal lines, both HY2.0 ports and the J27 / J28 / J29 headers | DVT |
| R12 | Mechanical | Fits the original chassis mounting holes; battery bay fits the 65 × 33 × 70 mm pack | EVT |
| R13 | Cost | Board BOM about USD 20 per board at prototype prices | EVT |

---

# 2. Architecture decisions

| ID | Decision | Choice | Why | Rejected |
| --- | --- | --- | --- | --- |
| D1 | Servo power | <b>Option A:</b> 2S LiFePO4 pack wired straight to the servo bus. Selected pack: POTECH LIB-6.4V6Ah-32700 (2S1P 32700, 6 Ah, protected version) | Pack voltage (6.0–7.1 V) sits inside the MG996R 4.8–7.2 V rating. Removes three 10 A bucks (≈USD 11 per board at prototype prices), their heat and their failure modes. | Option B kept as fallback: 3S Li-ion + 3× LM61495 |
| D2 | Compute split | STM32F411RET6 (real-time) + ESP32-WROOM-32E (radio), linked by UART | The STM32 is cheaper than 2× PCA9685 (USD 2.00 vs 2 × 2.62 at qty 1) and isolates the radio, whose supply is guaranteed only to 2031 | Single ESP32 + 2× PCA9685 |
| D3 | Servo PWM | 18 STM32 hardware timer channels for the legs; 6 aux channels from ESP32 LEDC (24 total = every 74AHCT541 channel) | The F411 in LQFP64 offered exactly 18 independent timer pins while USB was in use; with USB removed (Rev 0.17), PA11 (TIM1 CH4) is a spare 19th channel | Software PWM; larger MCU; legs split across two MCUs |
| D4 | IMU | ST LGA-14 2.5 × 3 mm footprint; <b>LSM6DS3TR-C fitted</b>; LSM6DSO or QMI8658A as alternates on the same pads | Cheapest fully documented ST family part; pin-to-pin with LSM6DSO / LSM6DSV16X; broad library support | MPU-6050 (end-of-life, clones); ICM-42688-P (more than needed) |
| D5 | Current sensing | 1× INA226, high-side on the battery; ALERT wired to the buffer /OE2 | Pack V and I, stall detection, firmware-independent over-current cut | Analog amp + comparator; one sensor per rail |
| D6 | Logic power | <b>TPS62933F</b> 3.3 V buck (forced continuous mode) fed from the pack through ferrite FB1 (no diode-OR since USB-C was removed) | 30 V maximum also covers Option B. FCCM keeps ripple low and at a fixed frequency at every load, which protects STM32 ADC accuracy. | LDO for 3.3 V (0.8–2 W of heat); TPS563201 (4.5 V minimum input, pulse-skipping); TPS629210 (17 V maximum, weak availability) |
| D7 | Servo buffers | 3× 74AHCT541 at 5 V from an <b>LP2985-50</b> LDO | 5 V signal margin, sacrificial isolation of the MCU, hardware output-enable. The 74HCT541 is NRND. The LP2985-50 holds 5 V down to ≈5.3 V of pack voltage. | 74HCT541; direct MCU drive; HT7550-1 (dropout only specified at 1 mA); L78L05 (1.7 V dropout, needs ≥ 7 V input) |
| D8 | Reverse polarity | No dedicated protection: keyed XT30 connector + pack BMS (owner decision, Rev 0.8) | Saves parts and space. Requires the protected (BMS) pack. Accepted risk: if the pack lead is soldered backwards, input TVS D1 conducts like a diode and acts as a crowbar until F1 or the BMS opens; the servo bus and INA226 inputs briefly see about −1 to −3 V. With no D2 / D3 in the Rev A schematic, the logic regulators also see this brief reverse voltage. Check pack-lead polarity with a multimeter before the first connection. | LM74700-Q1 ideal-diode circuit; low-side N-MOSFET (e.g. AONS34306C) |
| D9 | Gamepad | Genuine Sony PS4 DualShock 4 (CUH-ZCT2) via Bluepad32 | Popular and affordable. It uses BT Classic, so the original ESP32 is mandatory. Lightbar and rumble give status feedback. | Clone DS4 pads (partial Bluepad32 support); BLE-only pads |
| D10 | IMU interface | Keep SPI1 (hardware, DMA-capable) | No hardware I2C pins are left after 18 PWM + USB, so I2C would be bit-banged on the INA226 bus: ≈5–10% CPU at 200 Hz and timing jitter in the balance loop. The 4 pins it would free cannot become PWM (timer limit). | IMU on the bit-banged I2C bus |
| D11 | Peripheral ports | 2× HY2.0-4P on the ESP32 (owner decision, Rev 0.12): J30 = I2C (I2C0, GPIO21 / GPIO22), J33 = UART (UART1, GPIO32 RX / GPIO33 TX). Each level-shifted with its own 3.3 / 5 V jumper; both powered from one LP2985-50 (100 mA total) | The STM32 has no hardware I2C or UART left; the ESP32 has spare I2C and UART controllers it can route to any pin; dedicated ports let an I2C sensor and a UART device run at the same time; a faulty peripheral stays away from the safety MCU; ready-made ESP32 libraries; the ESP32 can pre-process data. Cost: a few ms of latency and dependence on the ESP32, so peripheral data is optional with timeouts. Details in 4.9. | One port switching between I2C and UART in firmware (Rev 0.4–0.11); two JST-SH connectors (Qwiic + UART); ports on the STM32 (no pins left); STM32F411VET6 100-pin (≈USD 5.4–6.7, ≈100–150 in stock) |
| D12 | Servo signal protection | 330 Ω series + 12 V TVS array at each header; 1 kΩ minimum load on 5V\_BUF; 10 kΩ pull-downs on aux inputs | Survives ESD, a reversed plug, and servo V+ appearing on a signal wire | 100 Ω series resistor only; rail clamp diodes to 5 V / GND at the header (a servo V+ fault would push unlimited current into the 5 V buffer rail, see 4.8) |
| D13 | STM32 expansion header | J29: PB12–PB15, PD2, PC13 + 3.3 V + GND, protected (4.13) | Real-time sensors such as foot contacts go straight to the motion controller — one input per leg | Leaving the spare pins as test pads |
| D14 | Servo bulk capacitors | Per 3-servo group (8 groups): 470 µF 16 V low-ESR SMD electrolytic + 10 µF 25 V X7R + 3× 100 nF (one per header) | Short local current loops next to each leg; ≈3.8 mF total (more than before); all SMD, lower height | 3× 1000 µF THT, one per leg-pair group; 470 µF + 3× 100 nF without the 10 µF (mid-frequency gap) |
| D15 | Main fuse | 20 A mini-blade (ATM) fuse in a PCB holder | Automotive blade fuses ride through servo peaks and still open on real faults; replaceable without soldering; in stock. With the 12 A governor it runs at 60% of rating. The pack BMS and INA226 cut are the resettable layers; this fuse is the last resort and should never blow. Height (≈20 mm with holder) accepted. | SMD time-lag chip fuses: Schurter UST 1206 20 / 25 A and prosemi 1206TD-25AS (out of stock at LCSC, Oct 2026); Littelfuse 0451020.MRL (very fast-acting — servo peaks fatigue it); resettable PTC such as RUEF900 (see 4.12) |
| D16 | Battery connector | XT30 (Amass XT30PW on the board), 15 A continuous / 30 A burst | Saves board space. Made to fit by lowering the firmware governor to 12 A (80% of rating) and keeping the 30 A hardware cut at the burst rating; 16 AWG silicone leads ≤ 15 cm; genuine Amass only; inspect for looseness or discoloration; temperature checked in T6. Fallback: XT60 if T6 or T15 show it running hot or limiting the gait. | XT60 (30 A / 60 A, larger) |
| D17 | Buttons | 5 tactile buttons: SW2 MODE and SW6 ESP BOOT / PAIR use Alps SKRPACE010; SW3 STM RST, SW4 STM BOOT and SW5 ESP RST use Xunpu TS-1088-AR02016 | Each button belongs to the chip it controls; pairing works without STM32 firmware; the ESP32 can be reset and flashed by hand during bring-up. Better-feel Alps parts on the everyday buttons, low-cost Xunpu parts on the development buttons. | Pairing on SW2 through the STM32; no ESP32 buttons (jumper wires on J28) |
| D18 | Debug display | None (owner decision, Rev 0.10). Status comes from the four LEDs, the buzzer, the DS4 lightbar / rumble and the USB console, using the codes in 8.7 | Keeps hardware and firmware simple | 0.96″ SSD1306 I2C OLED on the ESP32 (added in Rev 0.9, removed as too complex for this project) |
| D19 | SWD debug connector | J27 = 1×5 2.54 mm header: 3.3 V (VTref), SWDIO, SWCLK, NRST, GND (owner decision, Rev 0.15) | SWD needs only these signals, and the board has no free pins for SWO or the virtual COM port, so a larger connector adds nothing. Cheapest and simplest. No 5 V pin: the ST-LINK only senses the target voltage, and the board is powered from the pack or a bench supply on J1. | STDC14 header (Samtec FTSH-107-01-L-DV-K, Rev 0.13): plugs straight into the ST-LINK V3 but costs ≈USD 3 with no extra function here; Tag-Connect pads |
| D20 | Buzzer driver | AO3400A N-MOSFET Q6 (same part as Q3) as a low-side switch, 100 kΩ gate pull-down, 1N4148W flyback diode (owner decision, Rev 0.14) | Removes the board's only NPN, so one fewer part type; the logic-level gate turns fully on from the 3.3 V GPIO; the ≈30 mA buzzer load is trivial for it | MMBT3904-type NPN with base resistor |
| D21 | Servo arm switch | 1-position DIP switch SW7 (XKB DSIC01LS-P) in series between STM32 PC0 and the buffers' /OE1, with the 10 kΩ pull-up on the buffer side (owner decision, Rev 0.15) | Physical disarm for bench work: when open, all 24 outputs are off whatever the firmware does (for example when halted at a breakpoint while the timers keep running). The INA226 hardware cut on /OE2 is unchanged. | Routing ALERT only through the STM32 (loses the firmware-independent cut); a switch on the /OE2 net (would short the INA226 ALERT output) |
| D22 | ESD on 3.3 V headers | ESDALC6V1W5 (4-line Transil array to GND, 6.1 V min breakdown, 7.5 pF typ) on J27 (SWDIO, SWCLK, NRST), J28 (TXD0, RXD0, EN, IO0) and J29 (2 parts, 6 of 8 lines). USBLC6-2SC6 stays on J30 / J33 (owner decision, Rev 0.16) | These headers carry 3.3 V signals only, the region where the ESDALC6V1W5 is specified. Clamping to GND only means a probe on an unpowered board cannot feed a rail through the TVS. Four lines per part covers each programming header with one part and J29 with two instead of three. The HY2.0 ports keep the USBLC6 because of their 5 V I/O option. | USBLC6-2SC6 on the 3.3 V headers (steers to a rail, more parts on J29); no ESD on the programming headers |

> ⚠️ <b>Gate G1 (end of P1):</b> Option A with the POTECH pack goes ahead only if (1) a worst-case MG996R survives 1 h at 7.2 V and 45 °C, (2) the 65 × 33 × 70 mm pack fits the battery bay, (3) the pack BMS does not trip on start-up or walking peaks, (4) the logged 1-s average pack current stays at or below 12 A while walking (XT30 and pack limits), and (5) runtime is at least 25 min. Otherwise switch to Option B — the logic section is identical, only the servo power stage changes.

---

# 3. Power budget and battery

## 3.1 Load estimate (VERIFY by measurement in P1)

The robot is not assembled yet, so the full current profile will be logged in P1 with the INA226 breakout on the dev stack (test T15). If one leg is assembled earlier, an optional bench test of that leg (3 servos, ≈0.8 kg static load on the foot) gives an early check of stance current.

| Load | Servo bus (≈6.4 V) | Notes |
| --- | --- | --- |
| Standing, 6 legs loaded | 5–8 A | Battery current is the same (no conversion) |
| Walking, tripod gait | 8–12 A average | Stance servos run near 60% of stall torque |
| Transients (start-up, stumble, jammed leg) | 25–35 A for tens to hundreds of ms | MG996R stall current is 2.5 A at 6 V |
| Logic (STM32, ESP32 BT, IMU, buffers) | ≈0.2 A average, 0.4 A peak from the battery | Through the 3.3 V buck |
| Design ratings | 20 A mini-blade fuse, XT30 (15 A continuous / 30 A burst), 16 AWG; selected pack rated 15 A max discharge | Firmware governor keeps the 1-s average below 12 A (XT30 margin); hardware over-current cut at ≈30 A |

## 3.2 Selected battery — POTECH LIB-6.4V6Ah-32700 ([PinShop.vn](http://PinShop.vn))

| Parameter | Pack (vendor data) | Board requirement | Status / action |
| --- | --- | --- | --- |
| Chemistry / configuration | LiFePO4, 2S1P 32700 cells | LiFePO4 2S | OK |
| Capacity / energy | 6 Ah, ≈38.4 Wh | ≥ 25 min walking | OK (≈28–32 min estimated) |
| Voltage range | ≈5.0 V (empty) to 7.3 V (full) | 6.0–7.2 V at the servos | Charge to 7.1–7.2 V; firmware cutoff 6.0 V |
| Max discharge | 15 A | 12 A walking average; 25–35 A transients (estimate) | <b>Marginal</b> — firmware current governor + staggered start; confirm with T15 |
| Protection (BMS) | Not fitted in the standard version; protected version on request | Required (over-discharge, over-current, short circuit) | <b>Order the protected version</b>; get its trip current and delay |
| Cell balancing | Not stated; red / black leads only | Needed for long pack life | Balancing BMS, or add a JST-XH 3-pin balance lead |
| Size / mass | ≈65 × 33 × 70 mm, ≈0.3 kg | Fits the battery bay | VERIFY in the CAD files |
| Connector / wire | Bare red / black leads | XT30, 16 AWG silicone, ≤ 15 cm | Solder a genuine Amass XT30 that mates J1; check polarity with a multimeter (no reverse-polarity protection) |
| Charger | LiFePO4 2S CC/CV, max 7.3 V; never an 8.4 V Li-ion charger | Terminate at 7.1–7.2 V | Buy a LiFe charger set to 3.55–3.6 V/cell |
| Warranty / origin / price | 12 months; POTECH, Vietnam (made 02/2026); 237,600 VND (≈USD 9) | — | Ask whether the cells are EVE or Lishen and for the cell datasheet (pulse rating) |

> 🔋 <b>Verdict:</b> a good choice for this robot — right chemistry and voltage, 6 Ah in ≈0.3 kg, local warranty and a low price. Two conditions: buy the protected (BMS) version, and keep sustained current within the 12 A governor (XT30) and the 15 A pack rating, verified by T15. If T15 shows walking needs more than 12 A sustained, move to an XT60 and, above 15 A, to a 2S2P pack of the same cells (≈0.6 kg).

## 3.3 Runtime estimate

| Pack | Energy | Cell mass | Walking time |
| --- | --- | --- | --- |
| POTECH 2S1P 32700, 6 Ah (selected) | ≈38.4 Wh | ≈300 g (pack) | ≈28–32 min walking; ≈40–60 min standing |

Assumes ≈60 W walking load, 85% usable energy and no conversion loss.

## 3.4 Option B (fallback) summary

3S Li-ion (3S1P high-drain 21700) feeding 3× LM61495 set to 6.0 V, one per leg-pair rail, with precision-EN under-voltage lockout and FPWM mode. The logic section is unchanged (the TPS62933 accepts 12.6 V). The TVS changes to SMBJ15A. BOM impact: +≈USD 10.9 at prototype prices, +≈USD 6.5 at 1k.

---

# 4. Circuit topology

## 4.1 Power tree

```mermaid
flowchart LR
  BAT["POTECH 2S 32700 6 Ah<br>6.0–7.2 V, protected"] --> J1["J1 XT30"]
  J1 --> F1["F1 fuse 20 A<br>mini-blade"]
  F1 --> D1["D1 TVS SMBJ8.0A"]
  F1 --> Q12["Q1+Q2 P-FET switch<br>soft-start"]
  SW["Body rocker via J31<br>drives Q3 only"] -.-> Q12
  Q12 --> R1["R1 shunt 1 mOhm"]
  R1 --> BUS["VBAT_SW servo bus"]
  INA["U4 INA226<br>V, I, ALERT"] -.- R1
  BUS --> LEGS["6 leg groups, 3 servos each<br>470 uF + 10 uF + 3x 100 nF"]
  BUS --> AUXG["2 aux groups, 3 servos each<br>470 uF + 10 uF + 3x 100 nF"]
  BUS --> FB1["FB1 ferrite BLM31KN121SN1L<br>470 uF on VBAT_LOGIC"]
  FB1 --> U8["U8 TPS62933F<br>3.3 V, FCCM"]
  FB1 --> U9["U9 LP2985-50<br>5 V buffers + buzzer"]
  FB1 --> U14["U14 LP2985-50<br>5 V HY2.0 ports J30 + J33"]
```

## 4.2 Signal topology

```mermaid
flowchart LR
  PAD["PS4 DualShock 4"] -.-> ESP["U2 ESP32-WROOM-32E<br>Bluepad32"]
  ESP ---|"UART 1 Mbaud, CRC frames"| MCU["U1 STM32F411<br>gait, PWM, safety"]
  MCU -->|"18 timer PWM"| BUF["U5-U7 74AHCT541<br>5 V"]
  ESP -->|"AUX1-AUX6 LEDC"| BUF
  BUF -->|"330 Ohm + TVS"| HDR["24 servo headers"]
  IMU["U3 LSM6DS3TR-C"] -->|"SPI1 + INT1"| MCU
  INA["U4 INA226"] -->|"bit-bang I2C"| MCU
  INA -->|"ALERT to /OE2"| BUF
  MCU -->|"BUF_EN_N to /OE1"| BUF
  MCU -->|"EN, IO0"| ESP
  MCU ---|"SPI2 / GPIO"| J29["J29 STM32 expansion"]
  ESP -->|"I2C0, level-shifted"| EXP["J30 HY2.0-4P I2C port"]
  ESP -->|"UART1, level-shifted"| UARTP["J33 HY2.0-4P UART port"]
```

## 4.3 Block design notes

### Power entry and main switch

- <code>J1</code> XT30PW → <code>F1</code> 20 A mini-blade (ATM) fuse in a PCB holder → <code>VBAT_F</code>. The holder is ≈20 mm tall, so place it at a board edge and check chassis clearance. The fuse is replaceable without soldering — keep spares. No reverse-polarity protection (D8). TVS <code>D1</code> SMBJ8.0A from <code>VBAT_F</code> to GND (SMBJ15A for Option B).
- Main switch: <code>Q1</code> + <code>Q2</code> P-FETs in parallel, source on <code>VBAT_F</code>, drain on <code>VBAT_SW</code>. <code>R10</code> 100 kΩ gate–source keeps them off by default.
- The body rocker (reuse the chassis KCD1 through <code>J31</code>) only drives <code>Q3</code>, a logic-level N-FET (e.g. AO3400A), which pulls the P-FET gates low through <code>R11</code> 10 kΩ. That gives Vgs ≈ −6.4 V at a 7 V pack.
- Soft-start: <code>C10</code> ≈330 nF gate–drain capacitor limits the turn-on slew to ≈1.5 V/ms, so the ≈3.8 mF of bulk capacitance (Rev 0.6) charges at ≈5–6 A instead of a spike that could trip the BMS. Raise <code>C10</code> to 470 nF if T1 shows more than 10 A.
- <b>VERIFY in LTspice:</b> inrush stays below 10 A; turn-off under a 10 A load (τ ≈30 ms through <code>R10</code>) stays inside the P-FET safe operating area.
- Order of the high-current path: <code>VBAT_F</code> → FETs → shunt <code>R1</code> → <code>VBAT_SW</code> (servo bus + logic). Everything downstream is switched and measured.

### Current sensing — INA226 (1 unit)

- Location: high-side, between the main switch and the servo-bus split, so it measures total battery current and pack voltage.
- <code>R1</code> 1 mΩ 2512, ≥ 3 W: ±81.9 A full scale, 2.5 mA resolution; dissipates 0.14 W at 12 A and 0.9 W at a 30 A peak.
- Kelvin traces from the <code>R1</code> pads to IN+ / IN−, routed as a pair; optional 10 Ω + 100 nF differential filter. VBUS pin to <code>VBAT_SW</code>. Address 0x40 (A0 = A1 = GND). VS = 3.3 V.
- ALERT: function = shunt over-limit at ≈30 A, latch enabled, polarity inverted (APOL = 1). 10 kΩ pull-up to 3.3 V. Drives <code>/OE2</code> of all three buffers and STM32 <code>PC12</code> (EXTI).
- Conversion: 140 µs shunt + 140 µs bus, averaging 4 → ≈1.1 ms update, so alert-to-cut is ≈2 ms (meets R4).
- Interface: bit-banged I2C on STM32 <code>PC10</code> / <code>PC11</code>, because no hardware I2C pins remain after 18 PWM + USB. Read at 50–100 Hz.
- Only one alert function can be active, so under-voltage is handled in firmware from the bus-voltage reading.
- Pack current governor (firmware): the XT30 (15 A continuous) and the pack (15 A) set the limit, so the safety task keeps the 1-s average below 12 A by slowing the gait, and stops the robot if 20 A persists for 300 ms.

### Servo bus and headers

- <code>VBAT_SW</code> feeds 8 local groups of 3 servos from a central star point: one group per leg (L1–L3, R1–R3) and two aux groups (AUX1–AUX3, AUX4–AUX6). Each group's capacitors sit next to its three headers, so the high-current loop stays short.
- Per group: 1× 470 µF / 16 V / 105 °C low-ESR SMD electrolytic (Panasonic EEE-FK1C471P: 160 mΩ, 600 mA ripple, 8 × 10.2 mm) within 10 mm of the headers, 1× 10 µF 25 V X7R 1206 next to it, and 1× 100 nF X7R directly across each header's V+ / GND pins. The electrolytic covers milliseconds and back-fed energy, the 10 µF covers ≈100 kHz to a few MHz (servo motor and brush noise), and the 100 nF covers above ≈10 MHz and gives ESD a short return. Use 16 V parts: the input TVS can let spikes reach ≈13 V. Total bulk ≈3.8 mF.
- If board area gets tight, the two aux groups may share one 470 µF (7 capacitors, ≈3.3 mF).
- Thermal check (T6): each 470 µF less than 10 °C above ambient after 30 min walking; otherwise switch to a 470 µF polymer part.
- 24 headers (18 legs + AUX1–AUX6), 1×3 2.54 mm gold-plated. Pin order Signal / V+ / GND, with V+ in the middle so a reversed plug never swaps power.
- Signal path: STM32 timer pin or ESP32 LEDC pin → 74AHCT541 → 330 Ω (4-resistor arrays) → header, with a 12 V TVS array from each header pin to GND. Details in 4.8.
- Firmware keeps all timer outputs low until <code>VBAT_SW</code> ≥ 6.0 V, (pack present and above cutoff).

### Logic power

- <code>VBAT_LOGIC</code> = <code>VBAT_SYS</code> through ferrite <code>FB1</code> (Murata BLM31KN121SN1L), with 470 µF + 2× 10 µF + 100 nF; no diode-OR since USB-C was removed (Rev 0.17). See 4.12.
- <code>U8</code> TPS62933F → 3.3 V, 3 A, forced continuous mode (FCCM), for the STM32, ESP32, IMU, INA226 and LEDs. Set the switching frequency with RT (start around 1 MHz) and size the inductor and capacitors with TI WEBENCH; 22 µF + 100 nF at the ESP32 3V3 pin. The plain TPS62933 is a pin-to-pin fallback, but its pulse-skipping light-load mode gives irregular ripple.
- <code>U9</code> LP2985-50 (5 V, 150 mA, 16 V max input, 280 mV dropout at full load) from the filtered logic input <code>VIN_REG</code> (4.12): supplies only the three buffers and the buzzer. IN 1 µF; EN tied to IN; BYPASS 10 nF (optional); OUT ≈2.2 µF ceramic per datasheet. Option B would need a 30 V-rated LDO here. A 1 kΩ minimum-load resistor on <code>5V_BUF</code> absorbs fault current injected from a servo signal line (an LDO cannot sink current). <code>U14</code>, a second LP2985-50, feeds only the two HY2.0 ports J30 and J33 (4.9), so a peripheral fault cannot disturb the buffers.
- TPS62933 settings in Rev A: EN divider 590 kΩ / 196 kΩ enables at ≈4.85 V of pack voltage (VERIFY with the datasheet EN currents); soft-start 33 nF; output divider 30.9 kΩ / 10 kΩ → ≈3.27 V; RT open (0 Ω DNP) — confirm the default frequency and size L / C for it.
- Why a buck for 3.3 V and an LDO for 5 V: an LDO at 3.3 V would burn 0.8–2 W inside a 45–50 °C body. The 5 V load is only ≈30 mA, so its LDO loss is ≈0.04 W and a buck would add cost and noise for no gain.

### STM32F411RET6

- HSE 8 MHz → SYSCLK 96 MHz. USB is gone (Rev 0.17), but the crystal stays: servo pulse accuracy depends on the clock, and HSI's ±1% would be ±15 µs at 1500 µs. All PWM timers clock at 96 MHz; prescaler 96 → 1 µs tick; ARR 19999 → 50 Hz.
- Decoupling: 100 nF per VDD + 4.7 µF bulk; VCAP1: 4.7 µF low-ESR to GND only — never to 3.3 V (see 4.15, S1); VDDA: 1 µF + 100 nF to 3.3 V (no ferrite in Rev A; fine because the ADC is unused).
- ADC: not used (Rev 0.5 decision). In LQFP64 the ADC reference is tied to VDDA (<b>VERIFY</b> in the datasheet), so buck ripple on VDDA becomes measurement error. No critical measurement uses the STM32 ADC (pack V and I come from the INA226). If the ADC is used later: keep the ferrite filter, oversample 16×, correct with VREFINT, and keep VDDA away from the buck switch node.
- Brown-out reset: set BOR level 2 or 3 in the option bytes so the MCU resets cleanly if 3.3 V ever sags.
- BOOT0 10 kΩ to GND + BOOT0 button (<code>SW4</code>) to 3.3 V; BOOT1 (<code>PB2</code>) 10 kΩ to GND; NRST 100 nF + RESET button (<code>SW3</code>) to GND.
- Debug: SWD on a 1×5 2.54 mm header <code>J27</code> (3.3 V VTref, SWDIO, SWCLK, NRST, GND). Details in 4.14.
- TIM1 needs MOE set in BDTR. JTAG must be disabled (SWD only) to use <code>PA15</code>, <code>PB3</code> and <code>PB4</code> as timer pins.

### ESP32 radio

- ESP32-WROOM-32E-N4 at a board edge; antenna keep-out on all layers per the Espressif hardware design guidelines.
- Link: ESP32 UART0 (<code>GPIO1</code> / <code>GPIO3</code>) ↔ STM32 USART6 (<code>PC6</code> / <code>PC7</code>), with 330 Ω series resistors next to the ESP32 (Rev A). The same lines carry the ESP32 ROM bootloader, so a USB-UART adapter on header <code>J28</code> flashes the ESP32 (hold SW3 so the STM32 releases the lines). See 4.10.
- EN: 10 kΩ pull-up + 1 µF + <code>SW5</code> ESP RST to GND; optional STM32 <code>PC1</code> link through 330 Ω (DNP in Rev A). IO0: <code>SW6</code> ESP BOOT / PAIR with 10 kΩ pull-up + 100 nF (read as an input after boot); optional STM32 <code>PC2</code> link through 330 Ω (DNP in Rev A). SW6 must connect on the module side of that resistor (4.15, S5). Both also on header <code>J28</code>.
- Leave the strapping pins <code>GPIO2</code>, <code>GPIO5</code>, <code>GPIO12</code>, <code>GPIO15</code> unconnected.
- Gamepad: genuine PS4 DualShock 4 (BT Classic) through Bluepad32 — this is why the original ESP32 is required. Use the lightbar for status and rumble for warnings. Clone DS4 pads may pair but lose some features; test any clone before relying on it.
- Aux servo PWM: AUX1–AUX6 on <code>GPIO25</code>, <code>GPIO26</code>, <code>GPIO4</code>, <code>GPIO16</code>, <code>GPIO17</code>, <code>GPIO18</code> (LEDC, 50 Hz, 16-bit) through buffer U7, with 10 kΩ pull-downs on the buffer inputs so the lines stay low while the ESP32 boots or resets. Targets come from the STM32 in AUX\_PWM frames; the ESP32 stops aux pulses if the link drops. Aux servos are for accessories (head, gripper) — never legs.
- Peripheral ports: HY2.0-4P <code>J30</code> I2C on <code>GPIO21</code> (SDA) / <code>GPIO22</code> (SCL) and HY2.0-4P <code>J33</code> UART on <code>GPIO32</code> (RX) / <code>GPIO33</code> (TX) (4.9).

### IMU

- Footprint: ST LGA-14, 2.5 × 3.0 mm, 0.5 mm pitch, per the ST land pattern. <b>Fit the LSM6DS3TR-C</b> (<code>WHO_AM_I</code> = 0x6A). LSM6DSO / LSM6DSV16X are pin-to-pin ST alternates; the QMI8658A is a lower-cost fallback. Firmware detects the fitted part from <code>WHO_AM_I</code>.
- SPI1 4-wire to the STM32 (<code>PA4</code> CS, <code>PA5</code> SCK, <code>PA6</code> MISO, <code>PA7</code> MOSI); INT1 → <code>PC4</code>. VDD and VDDIO at 3.3 V, 100 nF each + 1 µF. SPI is kept by decision D10 (I2C would have to be bit-banged).
- Pins 10 and 11 (auxiliary SPI pins on the LSM6DS3TR-C): leave unconnected when the aux interface is unused. CS held low during a transfer selects SPI; SDO/SA0 is MISO. <b>VERIFY</b> against the LSM6DS3TR-C datasheet before layout.
- Place near the board centroid, away from mounting holes, the buck inductor and the FETs. No vias under the package.

### USB-C

- Removed in Rev 0.17 (owner decision). PA11 / PA12 are now spare (PA11 can carry TIM1 CH4 if a 19th hardware PWM channel is ever needed). Programming and console: 4.10.

### UI and expansion

- Buzzer: 5 V active magnetic buzzer on <code>5V_BUF</code>, AO3400A low-side N-MOSFET switch (Q6, same part as Q3; a 100 kΩ gate-to-source pull-down keeps the buzzer silent while the pin floats during reset) driven from <code>PC3</code>, 1N4148W flyback diode.
- LEDs: power (green, on 3.3 V), status (<code>PC8</code>), fault (<code>PC9</code>), Bluetooth (ESP32 <code>GPIO27</code>).
- Buttons: <code>SW2</code> MODE (<code>PC5</code>), <code>SW3</code> STM RST, <code>SW4</code> STM BOOT, <code>SW5</code> ESP RST, <code>SW6</code> ESP BOOT / PAIR. Full list and parts in 4.11.
- SERVO ARM: DIP switch <code>SW7</code> in series between <code>PC0</code> and <code>/OE1</code> (4.4).
- Expansion: two HY2.0-4P ports on the ESP32 — J30 I2C and J33 UART (4.9) — and the STM32 expansion header J29 (4.13).

## 4.4 Safety interlock

The 74AHCT541 outputs are enabled only when both /OE1 and /OE2 are low. All 24 outputs, including the ESP32 aux channels, pass through these buffers, so the interlock covers the aux servos too. /OE1 is driven by STM32 <code>PC0</code> through the SERVO ARM DIP switch <code>SW7</code>, with a 10 kΩ pull-up to 3.3 V on the buffer side: opening SW7 disables all outputs whatever the firmware does. Firmware cannot read SW7, so if servos do not respond and no fault code is shown, check SW7.

| State | /OE1 (STM32 PC0 via SW7, pull-up) | /OE2 (INA226 ALERT, pull-up) | Servo outputs |
| --- | --- | --- | --- |
| Power-up or STM32 reset | High (pin Hi-Z) | High (INA226 not yet configured) | Off |
| Running, enabled | Low | Low (configured, no alert) | On |
| Over-current | Low | High (latched) | Off until firmware clears the latch |
| Firmware hang | Frozen | Still active | IWDG resets the MCU → Off |
| INA226 failed or unpowered | — | High (pull-up) | Off (fail-safe) |
| SERVO ARM (SW7) open | High (pull-up) | Any | Off |

## 4.5 STM32F411RET6 pin map (VERIFY in STM32CubeMX)

| Function | Pin | Peripheral | Note |
| --- | --- | --- | --- |
| L1 coxa / femur / tibia | PA0 / PA1 / PA2 | TIM5 CH1 / CH2 / CH3 | 32-bit timer |
| L2 coxa | PA3 | TIM5 CH4 |  |
| L2 femur / tibia | PA8 / PA9 | TIM1 CH1 / CH2 | Set MOE |
| L3 coxa | PA10 | TIM1 CH3 |  |
| L3 femur / tibia | PA15 / PB3 | TIM2 CH1 / CH2 | JTAG disabled |
| R1 coxa | PB10 | TIM2 CH3 |  |
| R1 femur / tibia | PB4 / PB5 | TIM3 CH1 / CH2 | JTAG disabled (PB4) |
| R2 coxa / femur | PB0 / PB1 | TIM3 CH3 / CH4 |  |
| R2 tibia | PB6 | TIM4 CH1 |  |
| R3 coxa / femur / tibia | PB7 / PB8 / PB9 | TIM4 CH2 / CH3 / CH4 |  |
| IMU CS / SCK / MISO / MOSI | PA4 / PA5 / PA6 / PA7 | SPI1 |  |
| IMU INT1 | PC4 | EXTI4 |  |
| ESP32 link TX / RX | PC6 / PC7 | USART6 | 1 Mbaud runtime; 115200 for ESP32 ROM; 330 Ω series near the ESP32 |
| ESP32 EN / IO0 | PC1 / PC2 | GPIO open-drain |  |
| INA226 SCL / SDA | PC10 / PC11 | GPIO open-drain (bit-bang) | 10 kΩ pull-ups, 100 kHz |
| INA226 ALERT | PC12 | EXTI12 | Also to buffer /OE2 |
| Buffer enable /OE1 | PC0 | GPIO | Through SERVO ARM switch SW7; 10 kΩ pull-up to 3.3 V on the buffer side |
| Buzzer | PC3 | GPIO | AO3400A low-side switch Q6, 100 kΩ gate pull-down |
| Button SW2 MODE | PC5 | EXTI5 | Active low |
| LED status / fault | PC8 / PC9 | GPIO |  |
| Spare (USB removed) | PA11 / PA12 | — | PA11 = TIM1 CH4 option |
| SWDIO / SWCLK | PA13 / PA14 | SWD | 1×5 header J27 (4.14) |
| HSE | PH0 / PH1 | 8 MHz crystal |  |
| J29 expansion | PB12–PB15, PD2, PC13 | SPI2 / GPIO / EXTI | See 4.13; PB12 and PC13 have no free EXTI line |
| Spare | PC14, PC15 | — | Internal test pads |

## 4.6 ESP32-WROOM-32E pin map

| Function | Pin | Peripheral | Note |
| --- | --- | --- | --- |
| Link TX → STM32 RX | GPIO1 (TXD0) | UART0 | Also on header J28 |
| Link RX ← STM32 TX | GPIO3 (RXD0) | UART0 | Also on header J28 |
| Enable | EN | — | STM32 PC1 + RC delay + SW5 ESP RST |
| Boot strap / pairing button | GPIO0 | — | STM32 PC2 + header J28 + SW6; read as an input after boot |
| AUX1–AUX6 servo PWM | GPIO25, 26, 4, 16, 17, 18 | LEDC | Through buffer U7; 10 kΩ pull-downs |
| J30 I2C SDA / SCL | GPIO21 / GPIO22 | I2C0 | Level-shifted (4.9) |
| J33 UART RX / TX | GPIO32 / GPIO33 | UART1 | Level-shifted (4.9) |
| Spare | GPIO13, 14, 19, 23 (I/O); GPIO34, 35, 36, 39 (input-only, ADC1) | — | 8 spare; GPIO14 glitches at boot |
| Bluetooth LED | GPIO27 | GPIO |  |
| Do not connect | GPIO2, 5, 12, 15; GPIO6–11 | — | Strapping pins; internal flash |

## 4.7 Spare pins

<b>STM32F411RET6</b> (50 I/O in LQFP64): 42 used internally; 6 go to the expansion header J29 (<code>PB12</code>–<code>PB15</code>, <code>PD2</code>, <code>PC13</code>, see 4.13); 2 remain as internal spares (<code>PC14</code>, <code>PC15</code>). <code>PC13</code>–<code>PC15</code> are weak: about 3 mA, 2 MHz maximum, and they must not source current. None of these pins is ADC-capable.

<b>Decision (Rev 0.5): no ADC and no microSD.</b> The pin map stays as in 4.5; from Rev 0.6, <code>PB12</code>–<code>PB15</code>, <code>PD2</code> and <code>PC13</code> go to the STM32 expansion header J29. For reference only, this swap would have freed five ADC channels:

| Signal | From | To |
| --- | --- | --- |
| BUF\_EN\_N (/OE1) | PC0 | PB12 |
| Buzzer | PC3 | PB13 |
| ESP32 EN | PC1 | PB14 |
| ESP32 IO0 | PC2 | PB15 |
| Button SW2 | PC5 | PC13 |

MicroSD logging on SPI2 was also considered and rejected; T15 keeps per-second summaries in STM32 RAM and reads them out over SWD (RTT).

<b>ESP32-WROOM-32E:</b> <b>8 spare</b> (<code>GPIO32</code> / <code>GPIO33</code> serve J33 from Rev 0.12) — <code>GPIO13</code>, <code>14</code>, <code>19</code>, <code>23</code> (I/O) and <code>GPIO34</code>, <code>35</code>, <code>36</code>, <code>39</code> (input-only, ADC1). <code>GPIO2</code>, <code>5</code>, <code>12</code>, <code>15</code> are strapping pins, usable only with care.

<b>Buffers:</b> none spare — all 24 channels of the three 74AHCT541s are used.

## 4.8 Servo signal chain and protection

Chain per line: buffer output → 330 Ω series resistor → header signal pin, with a TVS diode from the header pin to GND.

- <b>TVS:</b> SMS12-class unidirectional array — 12 V working voltage, 13.3 V minimum breakdown, 23 V maximum clamp, rated IEC 61000-4-2 ±8 kV contact. The 12 V rating means it never conducts at the 7.3 V full-charge level, even if a damaged servo puts V+ on its signal wire. 6× 4-line (Semtech SMS12) or 5× 5-line (onsemi SMS12CT1G) parts cover 24 lines. Do not use a 5 V TVS here.
- <b>Series resistor 330 Ω</b> (was 100 Ω): limits current into the buffer to ≈5 mA if servo V+ reaches a signal line, and to ≈15 mA if a plug is reversed. Edges stay fast (≈50–100 ns with cable capacitance), and the 5 V level at the servo drops only a few percent.
- <b>1 kΩ minimum load on </b><b><code>5V_BUF</code></b><b>:</b> an LDO cannot sink current, so injected fault current is absorbed here instead of raising the rail.
- <b>10 kΩ pull-downs on the six ESP32-driven buffer inputs:</b> no stray pulses while the ESP32 boots or resets.
- <b>Interlock:</b> /OE1 and /OE2 (4.4) disable all 24 outputs.
- <b>Layout:</b> each TVS within 3 mm of its header pins with a direct via to GND; the series resistor sits between the TVS and the buffer.
- <b>Why not rail clamp diodes at the header</b> (e.g. BAT54S or an SRV05 array to 5 V / GND): if a servo's V+ reaches its signal wire, a rail clamp conducts straight into the 5 V buffer rail with nothing limiting the current, and the LDO cannot absorb it — the rail climbs toward battery voltage and can kill all three buffers. The 12 V TVS stays off in that case and sends ESD straight to ground; the buffer's own clamp diodes behind the 330 Ω resistor do the fine clamping.

## 4.9 HY2.0-4P peripheral ports (J30 I2C, J33 UART)

- <b>J30 — I2C port:</b> HY2.0-4P (2.0 mm, M5Stack / Grove style). Pin order GND, 5 V, SDA, SCL, following M5Stack Port A (black GND, red 5 V, yellow SDA, white SCL). <b>VERIFY</b> against your peripheral cables — the Rev A schematic has pin 1 = 5 V and pin 2 = GND (4.15, V1).
- <b>J30 signals:</b> ESP32 I2C0, <code>GPIO21</code> = SDA, <code>GPIO22</code> = SCL, 100 kHz with the Rev A 10 kΩ pull-ups. Dedicated I2C (owner decision, Rev 0.12).
- <b>J30 level shifting:</b> 2-channel bidirectional MOSFET shifter (dual BSS138-class, <code>Q4</code>): 10 kΩ pull-ups to 3.3 V on the ESP32 side, 10 kΩ pull-ups to <code>VIO_EXT</code> on the connector side (Rev A). Two 3-pad solder bridges (one per line) set <code>VIO_EXT</code> to 3.3 V (default, for M5Stack units) or 5 V (5 V Grove modules). Suits I2C at 100 kHz; lower the pull-ups to 4.7 kΩ for 400 kHz.
- <b>J30 protection:</b> 330 Ω series on the connector side + USBLC6-2SC6 (<code>U15</code>, VBUS pin on <code>5V_EXT</code>).
- <b>J33 — UART port:</b> HY2.0-4P, pin order GND, 5 V, RX, TX (board side), following M5Stack Port C. The ESP32 can swap TX and RX in firmware, so a crossed cable is fixed in software. <b>VERIFY</b> against your device — the Rev A schematic has pin 1 = 5 V and pin 2 = GND (4.15, V1).
- <b>J33 signals:</b> ESP32 UART1, <code>GPIO32</code> = RX, <code>GPIO33</code> = TX. No boot glitches on these pins. Suited to GPS, LiDAR, camera modules or a companion board.
- <b>J33 level shifting and protection:</b> same circuit as J30 — dual BSS138-class shifter <code>Q5</code> with 10 kΩ pull-ups on both sides, two 3-pad solder bridges for 3.3 V or 5 V devices, 330 Ω series and USBLC6-2SC6 <code>U19</code> at the connector. Good for UART up to a few hundred kbaud (<b>VERIFY</b> your baud rate on the bench). No new part types.
- <b>Power:</b> <code>5V_EXT</code> from <code>U14</code> LP2985-50, shared by J30 and J33. Budget 100 mA continuous for both ports together; the LDO's current limit and thermal shutdown protect against a shorted cable. 10 µF at each connector. Devices that need more (Raspberry Pi, camera boards) bring their own supply and connect only GND, TX and RX.

<b>Why the ESP32 and not the STM32:</b>

- The STM32F411 (LQFP64) has no hardware I2C or UART pins left: the 18 PWM channels and USB use them all, and USART6 is the ESP32 link. Its spare pins only offer SPI2 or GPIO.
- The ESP32 can route its spare I2C and UART controllers to any pin (GPIO matrix); STM32 pins have fixed alternate functions.
- Fault isolation: a stuck I2C device, a hot-plugged module or a noisy cable affects the ESP32, not the MCU that keeps the robot standing. The STM32's link-loss failsafe still applies.
- The ESP32's second core is nearly idle, most Grove / M5Stack modules have ESP32 libraries, and the ESP32 can reduce raw data (for example a LiDAR scan) to a small result for the STM32.
- Cost: a few milliseconds of latency (sensor → ESP32 → link → STM32) and dependence on the ESP32. STM32 firmware treats peripheral data as optional, with timeouts.
- Rule: behaviour, navigation and display peripherals → HY2.0 port. Sensors inside the real-time motion or safety loop → STM32 expansion header J29 (4.13).
- Rejected alternative: the 100-pin STM32F411VET6 would free hardware I2C / UART, but LCSC lists it at ≈USD 5.4–6.7 with only ≈100–150 in stock, against ≈USD 2 and ≈11.7k for the 64-pin part, and it needs a new pin map.

## 4.10 Programming and debug

<b>STM32</b>

- <b>SWD (development, always available):</b> 1×5 2.54 mm header <code>J27</code>. An ST-LINK V3MINIE / V3SET connects through a small STDC14-to-2.54 mm breakout or jumper wires; an ST-LINK V2 clone connects with jumper wires (GND, SWDIO, SWCLK, NRST — not its 3.3 V output while the board is powered). Use STM32CubeIDE or STM32CubeProgrammer. Gives breakpoints and live variables, and works even with broken firmware. Open SERVO ARM (SW7) while debugging so a breakpoint cannot leave servos running.
- <b>No USB DFU</b> (USB-C removed in Rev 0.17): SWD is the update path. SW4 BOOT0 + SW3 RESET still enter the ROM bootloader, but its remaining UART interfaces sit on servo pins, so it is not a practical route.

<b>ESP32</b>

- <b>STM32 passthrough:</b> removed with USB-C (Rev 0.17). J28 is now the normal path.
- <b>Direct (first flash, recovery):</b> 1×6 2.54 mm header <code>J28</code> (3.3 V, GND, TXD0, RXD0, EN, IO0 — Rev A) with a 3.3 V USB-UART adapter (CP2102 or CH340). Never connect the adapter's 3.3 V output while the board is powered. ESD: ESDALC6V1W5 (<code>U21</code>) at J28 on TXD0, RXD0, EN and IO0. Hold <code>SW3</code> STM RST so the STM32 pins go high-impedance, then hold <code>SW6</code> ESP BOOT and tap <code>SW5</code> ESP RST to enter the ESP32 bootloader; the 330 Ω link resistors also let the adapter override the STM32.
- <b>Over Wi-Fi (later):</b> OTA update in a dedicated update mode, with Bluetooth off.

## 4.11 Buttons and indicators

| Item | Type | Connected to | Function |
| --- | --- | --- | --- |
| SW1 (body rocker via J31) | Power switch | Main P-FET gate driver | Main power |
| SW2 MODE | Tactile, Alps SKRPACE010 | STM32 PC5 | Robot mode (stand, sit, gait, calibration); hold 3 s → clear latched faults (8.7) |
| SW3 STM RST | Tactile, Xunpu TS-1088-AR02016 | STM32 NRST | Reset STM32 |
| SW4 STM BOOT | Tactile, Xunpu TS-1088-AR02016 | STM32 BOOT0 | Hold + reset → ROM bootloader (SWD is the normal update path) |
| SW5 ESP RST | Tactile, Xunpu TS-1088-AR02016 | ESP32 EN | Reset ESP32 (the robot crouches on link loss) |
| SW6 ESP BOOT / PAIR | Tactile, Alps SKRPACE010 | ESP32 GPIO0 | Hold + reset → ESP32 bootloader; long press (3 s) while running → DS4 pairing |
| SW7 SERVO ARM | 1-position DIP, XKB DSIC01LS-P (Rev A has three, one per buffer — 4.15, V15) | Between STM32 PC0 and buffer /OE1 | Open = all servo outputs off (bench / debug); closed = firmware controls outputs |
| D4 | Green LED | 3.3 V rail | Power |
| D5 | Yellow LED | STM32 PC8 | Status |
| D6 | Red LED | STM32 PC9 | Fault |
| D7 | Blue LED | ESP32 GPIO27 | Bluetooth |
| BZ1 | Active buzzer | STM32 PC3 (AO3400A switch Q6) | Warnings |
| DS4 lightbar / rumble | Remote | Through the ESP32 | Robot state and warnings |

Total on the board: 5 buttons, the SERVO ARM DIP switch and the power switch, 4 LEDs and a buzzer. Blink and beep codes are in 8.7.

## 4.12 Logic input filter and servo power protection

<b>Logic input filter</b> (feeds U8, U9 and U14):

- Rev A: no diode. <code>VBAT_SYS</code> → <code>FB1</code> → <code>VBAT_LOGIC</code>. Without D2 the 470 µF also discharges into the servo bus during a dip, so the logic rides through only while the whole bus stays above ≈4.9 V (TPS62933 EN threshold). Acceptable: servo sags stay well above that; T16 now checks a bus step to 5.0 V.
- 470 µF / 16 V electrolytic + 2× 10 µF + 100 nF on <code>VBAT_LOGIC</code>; the electrolytic's ESR damps the ferrite filter.
- <code>FB1</code> Murata BLM31KN121SN1L (1206, 120 Ω at 100 MHz) from <code>VBAT_SYS</code> to <code>VBAT_LOGIC</code>. Fit a 0 Ω link instead if EVT shows it is not needed.
- Local ceramics: TPS62933F 2× 10 µF 25 V X7R + 100 nF at VIN; each LP2985 1–4.7 µF X7R + 100 nF at IN, all within 2 mm of the pins.
- U9 and U14 take their input from <code>VBAT_LOGIC</code>. With no diode drop, 5 V stays regulated down to ≈5.3 V of pack voltage, and the buffers keep ≥ 4.5 V below that.
- <code>D1</code> SMBJ8.0A clamps bus spikes below the LP2985's 16 V input limit — keep the 8 V part for Option A.

<b>Servo power protection layers:</b>

| Layer | Protects against |
| --- | --- |
| Pack BMS (protected version) | Hard short circuit and over-discharge; acts in microseconds to milliseconds |
| F1 20 A mini-blade main fuse | Sustained overload and wiring faults |
| Main switch soft-start | Inrush into the bulk capacitors |
| D1 SMBJ8.0A TVS | Spikes, and regenerative energy when the pack cannot accept it |
| 470 µF + 10 µF + 3× 100 nF per 3-servo group (8 groups) | Local current peaks; energy from back-driven servos |
| INA226 hardware cut (30 A) + firmware governor (12 A) | Stalls and overloads (cuts PWM) |
| Firmware "current without PWM" check | A servo or cable drawing current with PWM off (for example an internal short): alarm and switch-off prompt |

- The main-switch P-FET body diode returns regenerative energy to the pack even when the switch is off.
- Size each servo group's copper to carry the 20 A fuse current until the fuse or BMS acts.
- Resettable PTC as the main fuse: rejected (D15). The largest common radial part, the Littelfuse RUEF900, holds only 9 A at 20 °C (≈7 A at 50 °C), trips at 18 A, can take up to 20 s to trip at 45 A, is rated for 100 A maximum fault current, has 5–10 mΩ (up to 20 mΩ after a trip), and stands 29 mm tall. It would trip during normal walking, run hotter than the blade fuse, and be taller than the blade fuse it was meant to replace. PTCs stay where they fit: low-current branches such as the J29 3.3 V supply.
- Never plug or unplug servos with the main switch on.
- Per-group fuses: considered and rejected in Rev 0.6 — with 8 groups the holders would take too much space. The BMS, the main fuse and the copper sizing cover shorts.

## 4.13 STM32 expansion header (J29)

For sensors that belong in the real-time motion or safety loop — foot-contact switches, a second IMU, force sensors — wired straight to the STM32. Behaviour-level peripherals use the HY2.0 port instead.

- <b>Connector:</b> 1×8 2.54 mm: 3V3\_EXP, GND, PB12, PB13, PB14, PB15, PD2, PC13.
- <b>Functions:</b> SPI2 (PB12 NSS, PB13 SCK, PB14 MISO, PB15 MOSI), or 6 GPIO inputs — one foot-contact switch per leg.
- <b>Interrupts:</b> PB13, PB14, PB15 and PD2 can use EXTI. PB12 cannot (EXTI12 is taken by the INA226 ALERT on PC12), and PC13 shares EXTI13 with PB13. Polling all six inputs at 1 kHz is simpler and is fine for foot contacts.
- <b>PC13:</b> input only (weak pin).
- <b>Protection:</b> 100 Ω series on each signal (2× 4-resistor arrays), 2× ESDALC6V1W5 at the connector (6 of 8 lines used; replaces 3× USBLC6-2SC6 from Rev 0.16), and 3V3\_EXP through a 200 mA resettable PTC so a shorted cable cannot pull down the logic rail.
- <b>Pull-ups:</b> STM32 internal pull-ups for switches; add 4.7–10 kΩ on the sensor side for long cables.

## 4.14 SWD programming header (J27)

- <b>Part:</b> 1×5 2.54 mm male header (Rev 0.15). The STDC14 header from Rev 0.13 was dropped: its extra signals (SWO, virtual COM port) cannot be used on this board.
- <b>Probe:</b> ST-LINK V3 through an STDC14-to-2.54 mm breakout or jumper wires; ST-LINK V2 clones with jumper wires.
- <b>Power:</b> no 5 V pin. The ST-LINK only senses the target voltage on VTref; the board is powered from the pack or a bench supply on J1. Do not connect a clone's 3.3 V output while the board is powered.
- <b>ESD:</b> ESDALC6V1W5 (<code>U20</code>) right at the header on SWDIO, SWCLK and NRST (fourth line unused); VTref is the 3.3 V rail and needs none.
- <b>Pinout:</b>

| J27 pin | Signal | Board net |
| --- | --- | --- |
| 1 | VTref (target voltage sense) | 3.3 V |
| 2 | GND | GND |
| 3 | SWDIO | PA13 |
| 4 | SWCLK | PA14 |
| 5 | NRST | NRST (with SW3 and 100 nF) |

## 4.15 Schematic review — Rev A (2026-11-05)

Checked against the schematic PDF and the exported Protel netlist. Designators are not annotated yet, so findings use sheet and net names. <b>Do not start layout until S1–S5 are fixed and the netlist is re-checked.</b>

<b>Must fix before layout</b>

| # | Where | Finding | Fix |
| --- | --- | --- | --- |
| S1 | MCU\_STM — VCAP1 (pin 30) | The netlist puts VCAP1 on +3V3. VCAP1 is the core-regulator output; tying it to 3.3 V can damage the MCU. | Remove the +3V3 port from VCAP1; keep only 4.7 µF low-ESR to GND. |
| S2 | Servo\_Signal\_Buf ↔ Servo\_Signal\_Ext — SERVO\_BUF\_1…24 | Net labels do not cross sheets with the current net-identifier scope: each SERVO\_BUF net appears twice with one pin. The buffer outputs are not connected to the 330 Ω resistors. | Use ports for SERVO\_BUF\_1…24 on both sheets (or set the scope to Global), re-export and confirm there are no single-pin nets. |
| S3 | MCU\_STM, MCU\_ESP — ESDALC6V1W5 symbol | Pins 1–4 are I/O and the GND pin has no pad number. On the SOT323-5L part pin 2 is GND (VERIFY in ST's diagram). As drawn, the TVS ground pad sits on IO0 (ESP) or is left open (STM): no ESD protection, and IO0 is dragged low through the diodes whenever EN, RXD0 or TXD0 are low. | Fix the symbol: pin 2 = GND, pins 1, 3, 4, 5 = I/O; reassign NRST / SWDIO / SWCLK and EN / IO0 / RXD0 / TXD0. |
| S4 | Power\_Input — Q3 (AO3400A) gate | 10 µF with the 100 kΩ pull-down gives ≈1 s turn-off. Q3 lingers in its linear region and the main P-FETs stay half-on for hundreds of ms when the rocker opens — 10 A × ≈3.5 V for that long can destroy them. | Reduce the gate capacitor to ≤ 100 nF (≈10 ms). The 330 nF Miller capacitor already provides soft-start; the rocker needs no 90 ms debounce. |
| S5 | MCU\_STM PC1 / PC2; MCU\_ESP ESP\_EN / ESP\_IO0 | PC1 and PC2 are in no net (wires not on the pins). SW6 (BTN\_ESPIO0\_BTPAIR) reaches IO0 only through the net tie on the STM side of the DNP 330 Ω, so SW6 cannot boot or pair the ESP32. | Move the net tie / SW6 to the module-side IO0 net. Re-draw PC1 / PC2 if the STM32 links are wanted (recommended: fit the EN link so the STM32 can reset a hung ESP32). |

<b>Should fix</b>

| # | Where | Finding | Fix |
| --- | --- | --- | --- |
| S6 | Power\_Regulators — +5V\_INT | No 1 kΩ minimum load (D12). | Add 1 kΩ from +5V\_INT to GND. |
| S7 | Servo\_Signal\_Buf — SERVO\_19…24 | No pull-downs on the ESP32-driven inputs (D12). | Add 10 kΩ to GND on each input. |
| S8 | Power\_Input — INA226\_ALERT\_STM | 330 Ω to PC12: if PC12 is ever configured as an output-low, it overrides the pull-up and disables the hardware cut. | Use 100 kΩ in the PC12 branch only; keep the /OE2 branch. |
| S9 | Netlist | 25 PIN\_HEADER\_1X3 parts, only 24 connected — one 1×3 header has no nets. | Find and delete it. |
| S10 | All sheets | Designators are "?". | Annotate before updating the PCB. |
| S11 | Serial\_Interface\_I2C / UART — solder bridges | High-side pull-ups float until a bridge is closed, and the two bridges per port can be set differently. | Make the 3.3 V side a default-closed (cuttable) trace, or use one bridge per port. |
| S12 | Servo\_Signal\_Ext | Stray "ALT TPS62933FDRLR" text under the first SMS12CT1. | Delete it (it would leak into the BOM). |
| S13 | Power\_Input / Power\_Regulators | No D2 / D3: a reversed pack now also briefly reaches the logic regulators (D8), and logic hold-up depends on the whole bus. | Accept (doc updated) or add a Schottky between VBAT\_SYS and FB1. |

<b>Verify before layout</b>

| # | Item |
| --- | --- |
| V1 | HY2.0 J30 / J33: schematic pin 1 = 5 V, pin 2 = GND; M5Stack-style cables are usually GND-first. A mismatch reverse-powers peripherals. |
| V2 | SMS12CT1 has no LCSC number — confirm a stocked source before routing (footprint may change). |
| V3 | Footprints: SRN6045TA (6 × 6 mm) vs INDUCTOR\_7X6.6; DSIC01LS-P vs SW\_KAE01SGGT; LED\_0402 pin 1 = cathode; SKRPACE010 internal pin pairs (1-2 / 3-4); fuse holder rated ≥ 20 A; XT30PW-M gender vs the pack plug. |
| V4 | TS-1088-AR02016: LCSC / MPN fields are empty (C720477). |
| V5 | Crystal X32258MOB4SI: compare its load capacitance with the 20 pF caps (≈15 pF effective). |
| V6 | TPS62933: fitted part is the plain TPS62933 with the F as ALT (D6 prefers F). RT open; output ≈3.27 V; EN on at ≈4.85 V (4.3). Top divider resistor is 0.1%, bottom 1% — match them. |
| V7 | LP2985 with a 10 µF ceramic output: check the output-capacitor stability chart for the version you buy. |
| V8 | INA226 A0 / A1 go to GND through 100 kΩ; TI specifies direct connections — tie them to GND. |
| V9 | Indicator LEDs at 10 kΩ run at ≈0.15 mA (dim); 1–2.2 kΩ gives ≈1 mA. All LEDs are red in Rev A. |
| V10 | IMU CS has no pull-up — add 10 kΩ to 3.3 V; set I2C\_disable (CTRL4\_C) in firmware. |
| V11 | J28 has a 3.3 V pin — never connect an adapter's 3.3 V while the board is powered. |
| V12 | Each leg's connector is three separate 1×3 rows (signal, V+, GND): place them so each column is one servo plug, with the V+ row in the middle. |
| V13 | UART shifter with 10 kΩ pull-ups: keep J33 at ≤ 230400 baud unless the pull-ups are lowered. |
| V14 | J29 is not in the schematic (PB12–PB15, PD2, PC13 are no-connect). Confirm whether J29 is dropped. |
| V15 | Three SERVO ARM DIP switches (one per buffer) instead of one SW7. Confirm; one switch feeding all three /OE1 pins is simpler. |

<b>Doc now follows the schematic:</b> STM32↔ESP32 link 330 Ω near the ESP32; INA226 I2C 10 kΩ pull-ups at 100 kHz; HY2.0 10 kΩ pull-ups and 330 Ω series; J27 pinout above; J28 is 1×6 with 3.3 V; one 100 nF per servo group; logic input without diodes (4.12). Servo channel grouping in Rev A: header 1 = PA0 / PA1 / PA2, 2 = PA3 / PA8 / PA9, 3 = PA10 / PA15 / PB0, 4 = PB1 / PB3 / PB4, 5 = PB5 / PB6 / PB7, 6 = PB8 / PB9 / PB10. All are hardware PWM, so firmware maps channel → leg; the leg names in 4.5 follow the older grouping.

---

# 5. Components

The full BOM — LCSC numbers, unit prices, stock snapshot, lifecycle and alternates — is the database at the bottom of this page. The two Ext columns are quantity × unit price. Rows marked "Estimate" need a real quote. Rows with Block "System (off-board)" (battery, charger, gamepad) are not part of the board total.

## 5.1 Redundancy review

| Removed or changed | Replaced by | Reason |
| --- | --- | --- |
| 3× LM61495 + inductors + polymer caps | Nothing (Option A) | ≈USD 10.9 at qty 1 / 6.5 at 1k; 3–8 W less heat |
| 5 V buck + 2–3 LDOs | TPS62933F + LP2985-50 | One regulator for all 3.3 V loads |
| 74HCT541 | 74AHCT541 | 74HCT541PW is NRND at LCSC |
| LM74700-Q1 + FET | Keyed XT30 + pack BMS (no dedicated protection, D8) | Saves ≈USD 1.5 (estimate) |
| ADC battery divider | INA226 bus voltage | Duplicate measurement |
| SK6812 RGB LED | 3 discrete LEDs | Cheaper; works at 3.3 V |
| Reset button, SWD connector | Restored in Rev 0.4 (STM32 RESET / BOOT0, 1×5 headers); ESP32 RESET / BOOT added in Rev 0.9; STDC14 tried in Rev 0.13, back to 1×5 in Rev 0.15 | Simple, cheap headers; each MCU can be reset and flashed by hand |
| nRF24 module + LDO | ESP32 module | Pre-certified radio; gamepad support |
| USB-C + USBLC6-2SC6 + OR-ing Schottkys D2 / D3 | Nothing (Rev 0.17) | Simpler board; programming through J27 (SWD) and J28 |

## 5.2 Lifecycle and sourcing notes

- <b>ESP32 (original):</b> Espressif's longevity commitment ends 1 Jan 2031, and newer Espressif chips have no BT Classic. Keep the radio behind the UART link, review yearly, and keep two spare WROOM-32E modules for this build. If the gamepad list can be BLE-only, an ESP32-C6 (2035) or ESP32-C5 (2037) module is the successor.
- <b>AON6407:</b> one distributor lists it as not-for-new-designs while AOS lists it in full production. Dual-source with MSKSEMI AON6407-MS; any 30 V P-FET at or below 6 mΩ at −4.5 V Vgs is acceptable.
- <b>74HCT541PW:</b> NRND — use 74AHCT541PW.
- <b>LSM6DS3TR-C (fitted):</b> active at ST. DigiKey showed no stock in the snapshot while LCSC listed ≈14k; buy a few spares with the first order. Do not confuse it with the obsolete LSM6DS3 / LSM6DS3TR or the undocumented LSM6DSDTR.
- <b>STM32F411RET6:</b> large stock (≈11.7k at LCSC). Check ST's longevity listing before Release.
- <b>INA226AIDGSR:</b> very large stock (17k–99k across snapshots).
- <b>TPS62933F:</b> active, but with less distributor stock than the plain TPS62933, which is a pin-to-pin fallback (pulse-skipping mode). Check LCSC before ordering.
- <b>LP2985-50DBVR:</b> active TI part, LCSC C74511 (≈6.9k in stock). LP2985A-50DBVR (C109382) is the tighter-accuracy drop-in.
- <b>SMS12-class TVS arrays:</b> Semtech lists the 5-line SMS12C as not recommended for new designs; use the 4-line Semtech SMS12 or the onsemi SMS12CT1G (5-line). Check LCSC for second sources.
- <b>Panasonic EEE-FK1C471P (servo bulk capacitors):</b> active, AEC-Q200. LCSC lists the EEEFK1C471AP variant (C401707) with only ≈475 in stock — buy spares or qualify an equivalent 470 µF / 16 V / 105 °C low-ESR part. EEE-FK1C471GP is the 5000 h version.
- <b>SMD main-fuse options:</b> Schurter UST 1206 (20 / 25 A) and prosemi 1206TD-25AS were out of stock at LCSC (Oct 2026), so F1 stays a 20 A mini-blade. Revisit if board height becomes critical.
- <b>Amass XT30PW:</b> buy genuine Amass; clones have weaker contacts.
- <b>Buttons:</b> Xunpu TS-1088-AR02016 (LCSC C720477) has very large stock but is a JLCPCB extended part; check whether the Alps SKRPACE010 is basic or extended. Two button types can mean two extended-part fees per order.
- <b>ESDALC6V1W5:</b> active ST part with a 10-year longevity commitment; four needed (J27, J28, 2× J29). Check LCSC stock.

---

# 6. Cost estimate

<table header-row="true">
<tr>
<td>
Item
</td>
<td>
Prototype (qty-1 prices)
</td>
<td>
1k prices (reference only)
</td>
<td>
Basis
</td>
</tr>
<tr>
<td>
Board BOM — Option A
</td>
<td>
≈USD 20.6
</td>
<td>
≈USD 12.5
</td>
<td>
BOM database, conservative snapshot
</td>
</tr>
<tr>
<td>
Board BOM — Option B
</td>
<td>
≈USD 31.6
</td>
<td>
≈USD 19.0
</td>
<td>
  Adds 3× LM61495, inductors, polymer caps
</td>
</tr>
<tr>
<td>
PCB, 4-layer, 2 oz outer, ≈90 × 70 mm
</td>
<td>
≈USD 40–80 per lot of 5
</td>
<td>
≈USD 2–4 each
</td>
<td>
Estimate — get a JLCPCB quote
</td>
</tr>
<tr>
<td>
PCB assembly
</td>
<td>
Setup and per-part-type fees dominate small lots
</td>
<td>
≈USD 1.5–3 each
</td>
<td>
Estimate — reuse "basic" parts
</td>
</tr>
<tr>
<td>
Battery: POTECH 2S 32700 6 Ah (protected version)
</td>
<td>
237,600 VND (≈USD 9) + BMS surcharge
</td>
<td>
—
</td>
<td>
[PinShop.vn](http://PinShop.vn) listing, 16 Oct 2026
</td>
</tr>
<tr>
<td>
LiFePO4 2S charger (7.1–7.2 V)
</td>
<td>
≈USD 10–30
</td>
<td>
—
</td>
<td>
Estimate
</td>
</tr>
<tr>
<td>
Genuine PS4 DualShock 4
</td>
<td>
Market price
</td>
<td>
—
</td>
<td>
Outside the board budget
</td>
</tr>
</table>

The ESP32 is costed at the higher LCSC snapshot (USD 3.79 at qty 1; another snapshot showed USD 3.11). The 18 MG996R servos are outside this board budget. For a hobby build the prototype column is the one that matters. The LSM6DS3TR-C is costed at USD 2.61 (LCSC listing); its 1k price is an estimate. The eight Panasonic 470 µF capacitors are the largest Rev 0.6 addition (≈USD 2.4 at qty 1, estimate); an equivalent low-ESR 105 °C part from a lower-cost maker would cut that noticeably.

---

# 7. PCB design rules

- <b>Stackup:</b> 4 layers, 1.6 mm. L1 signals + high-current pours (2 oz), L2 solid GND, L3 <code>VBAT_SW</code> / servo-bus pour + 3.3 V islands, L4 signals + GND pour (2 oz).
- <b>High-current path</b> (XT30 → fuse → FETs → shunt → bus): ≈6 mm wide on 2 oz outer copper, duplicated on another layer with via arrays (≥ 10× 0.3 mm vias per layer change). VERIFY with an IPC-2152 calculator for 15 A continuous at 20 °C rise.
- <b>Shunt:</b> Kelvin sense traces from the inner pad edges, routed as a pair, away from the buck switch node.
- <b>Servo headers:</b> left legs on the left edge, right legs on the right edge, ordered coxa / femur / tibia, with leg and pin labels (S / + / −) in silkscreen. Bulk capacitor per group within 10 mm; returns straight into L2.
- <b>ESP32:</b> at a board edge, antenna facing out, keep-out on all layers per the Espressif guidelines, ≥ 15 mm from the XT30, the fuse holder, bulk caps and metal standoffs.
- <b>IMU:</b> near the centroid, ≥ 10 mm from mounting holes, away from the inductor and FETs.
- <b>Buck:</b> compact input loop, small switch node, away from the IMU, the antenna and the STM32 VDDA pin; no analog traces under the inductor.
- <b>Servo signal TVS:</b> each array within 3 mm of its header pins with a direct via to GND; series resistors between the TVS and the buffer.
- <b>Servo group capacitors:</b> each 470 µF within 10 mm of its three headers, the 10 µF beside it, and each 100 nF directly across one header's V+ / GND pins.
- <b>Expansion header J29:</b> TVS and series resistors at the connector; keep its traces away from the buck and the servo bus.
- <b>HY2.0 ports J30 / J33:</b> ESD part and series resistors at each connector; label I2C and UART clearly in silkscreen, because the two connectors are identical.
- <b>SWD header J27:</b> at a board edge; pin names in silkscreen (3V3, DIO, CLK, RST, GND). Put the ESDALC6V1W5 for J27, J28 and J29 within 3 mm of each connector, with a short via to GND.
- <b>SERVO ARM switch SW7:</b> reachable without removing the board; silkscreen ON = armed.
- <b>Buttons:</b> put SW2 MODE and SW6 ESP BOOT / PAIR where they can be pressed through the body (or under a printed plunger); SW3–SW5 can sit inside. Silkscreen labels: MODE, STM RST, STM BOOT, ESP RST, ESP BOOT/PAIR.
- <b>Thermal:</b> FETs and shunt on large copper with thermal vias; design for 45–50 °C ambient inside the body.
- <b>Mechanical:</b> copy the outline and M3 hole pattern from the original author's Gerbers.
- <b>DFM:</b> SMT on one side only; THT parts (XT30, headers, fuse holder) by selective or hand soldering; 3 fiducials; 0402 minimum; panel with rails; NSMD pads for the LGA IMU.
- <b>DFT:</b> bottom-side test pads (≥ 1 mm) for <code>VBAT_F</code>, <code>VBAT_SW</code>, <code>VBAT_LOGIC</code>, 3.3 V, 5 V, 4× GND, SWDIO, SWCLK, NRST, BOOT0, ESP32 TXD0 / RXD0 / EN / IO0, INA226 ALERT and buffer /OE1.

---

# 8. Firmware architecture

## 8.1 STM32 (FreeRTOS)

| Task | Rate | Job |
| --- | --- | --- |
| Safety / power | 100 Hz + EXTI | INA226 reads, pack state, alert handling, IWDG (100 ms) |
| Gait + IK | 50 Hz | Tripod gait, body pose; IMU levelling in v2 |
| Servo output | 50 Hz (timer update) | Write compare registers at the update event; staggered start, one leg at a time |
| IMU | 200–400 Hz | Complementary filter, tilt and fall detection |
| Link | 100 Hz | Parse ESP32 frames; failsafe after 250 ms of silence |
| Console | On demand | SEGGER RTT over SWD (J27): calibration, logs |

## 8.2 ESP32

Bluepad32 (PS4 DualShock 4 over BT Classic) runs on core 0 and the link task on core 1. The DS4 lightbar shows robot state (green ready, amber low battery, red fault) and rumble flags warnings; both are commanded by the STM32 through the link. Wi-Fi stays off in v1 to avoid Bluetooth coexistence issues. Pairing starts on a long press (3 s) of <code>SW6</code> ESP BOOT / PAIR, handled directly by the ESP32, and each robot binds to one controller. <code>SW2</code> MODE stays on the STM32 for robot modes.

## 8.3 Link protocol

Frame: <code>0xA5, LEN, SEQ, TYPE, PAYLOAD, CRC-16/CCITT</code> at 1 Mbaud. Message types: GAMEPAD\_STATE (100 Hz), HEARTBEAT (10 Hz both ways), PAIR\_CMD, STATUS, AUX\_PWM, PAD\_FEEDBACK (lightbar, rumble). The STM32 ignores the ESP32's 115200-baud boot log until valid frames arrive. The ESP32 reports pairing state back in its STATUS frame.

## 8.4 Thresholds (Option A starting values)

| Parameter | Value |
| --- | --- |
| Low-battery warning | 6.3 V under load for 5 s → beep, slow gait |
| Cutoff | 6.0 V for 2 s → crouch, outputs off |
| Hardware over-current (INA226) | 30 A, latched |
| Pack current governor | 1-s average above 12 A → slow the gait; 20 A for 300 ms → stop and crouch |
| Tip-over | Roll or pitch beyond 60° for 100 ms → outputs off |
| Link loss | 250 ms → crouch; 2 s → outputs off |
| Current without PWM | Pack current above 1.5 A for 0.5 s with all outputs disabled → servo or wiring fault: buzzer + red lightbar, prompt to switch off |

## 8.5 Calibration storage

Per-servo trim (µs), direction and limits, IMU offsets and INA226 gain are stored in the last flash sector as two A/B records, each with a CRC-32.

## 8.6 PWM configuration

- Leg channels: TIM1, TIM2, TIM3, TIM4, TIM5 at 96 MHz, prescaler 96 → 1 µs tick, ARR 19999 → 50 Hz.
- Enable compare and auto-reload preload (OCxPE, ARPE) so new pulse widths take effect only at the next period — no glitch pulses.
- Set all PWM pins to low GPIO speed (2 MHz) to cut ground bounce and EMI when outputs switch together.
- Stagger the five timers by ≈4 ms (initial counter 0, 4000, 8000, 12000, 16000). Servo current peaks then spread across the 20 ms frame instead of lining up, which lowers peak pack current (helps the 12 A governor and the 15 A pack limit).
- TIM1 needs MOE; JTAG disabled (SWD only) to free <code>PA15</code>, <code>PB3</code>, <code>PB4</code>.
- Electrical load: each PWM pin drives one buffer input (µA), far below the STM32 limits (≈25 mA per pin, ≈120 mA total).
- Aux channels: ESP32 LEDC at 50 Hz, 16-bit (≈0.3 µs steps), targets from the STM32 in AUX\_PWM frames.

## 8.7 Status and fault codes

There is no display (D18). The board reports its state with the LEDs, the buzzer and the DS4, and gives exact values over the SWD (RTT) console. This is firmware only — no extra hardware.

<b>Status LED (yellow, PC8) — robot state</b>

| Pattern | Meaning |
| --- | --- |
| Off | STM32 not running |
| Slow blink (1 Hz) | Idle — servos off or sitting |
| Solid | Standing, ready to walk |
| Fast blink (4 Hz) | Walking |
| Double blink | Calibration mode |

<b>Fault LED (red, PC9) — fault codes.</b> Blinks are 200 ms on / 300 ms off, then a 2 s pause, repeated. Only the highest-priority active fault is shown (table order, top first); the console lists all of them.

| Code | Fault | Robot action | How it clears |
| --- | --- | --- | --- |
| Solid | Watchdog reset or firmware fault | Outputs off | Power cycle |
| 2 blinks | Over-current cut latched (INA226 above 30 A) | Outputs off | Hold MODE 3 s once the cause is removed |
| 5 blinks | Current flowing with servos off (servo or wiring fault) | Outputs off; prompt to switch off | Power cycle after fixing the fault |
| Fast continuous blink | Battery cutoff (6.0 V for 2 s) | Crouch, outputs off | Charge the pack |
| 4 blinks | Tilt / fall (roll or pitch beyond 60°) | Outputs off | Set the robot upright, then hold MODE 3 s |
| 3 blinks | Gamepad link lost | Crouch after 250 ms, outputs off after 2 s | Automatic when the DS4 reconnects |
| 6 blinks | IMU not detected at start-up | Walking disabled (no tilt protection) | Power cycle; check the IMU |
| 1 blink | Low battery (6.3 V under load for 5 s) | Slow gait | Automatic after charging |

<b>Bluetooth LED (blue, ESP32 GPIO27)</b>

| Pattern | Meaning |
| --- | --- |
| Off | No controller, not pairing |
| Slow blink | Waiting for the paired DS4 or reconnecting |
| Fast blink | Pairing window open (SW6 held 3 s) |
| Solid | DS4 connected |

<b>Power LED (green):</b> on whenever the 3.3 V rail is up.

<b>Buzzer (BZ1)</b>

| Pattern | Meaning |
| --- | --- |
| 1 short beep at power-up | Self-test passed |
| 3 short beeps at power-up | Self-test failed — read the fault LED |
| Fault count in short beeps (100 ms on / 200 ms off), once when a fault starts | Same code as the fault LED |
| 1 short beep every 30 s | Low battery |
| 1 long beep (1 s) every 5 s | Battery cutoff |
| 2 short beeps | DS4 paired or reconnected |

<b>DS4 lightbar and rumble:</b> green = ready, amber = low battery, red = fault (rumble pulses the fault count once), purple = calibration mode.

<b>Debug console (RTT over SWD):</b> <code>status</code> prints pack voltage, current, 1-s average, charge used, robot mode, link state, roll / pitch and active faults. <code>faults</code> prints the last 16 faults with timestamps, kept in RAM.

---

# 9. NPI plan

Scaled for a hobby build: small lots, no certification or production line, but the same gates and tests.

| Phase | Duration (indicative) | Build | Key activities | Exit gate |
| --- | --- | --- | --- | --- |
| P0 Requirements | 1–2 weeks | CAD files; one leg (optional) | Battery bay check in CAD; mounting holes from Gerbers; PinShop BMS details; optional single-leg current test. Decided: hobby scope, PS4 DS4, LSM6DS3TR-C, POTECH pack. | Spec signed |
| P1 Proof of concept | 2–3 weeks | Nucleo-F411RE, ESP32 DevKitC, INA226 and IMU breakouts, 2S LiFePO4 test pack | Assemble the robot; port gait; DS4 link via Bluepad32; log the current profile (T15); LTspice soft-start; CubeMX pin map; servo 1 h at 7.2 V and 45 °C | Gate G1 (Option A or B); robot walks on the dev stack |
| EVT, Rev A | 4–6 weeks | 5 PCBs, 2–3 assembled | Bring-up; interlock tests; power and thermal data; RF check inside the chassis | All functions work; no blocking issues |
| DVT, Rev B | 4–8 weeks | 5 PCBs, 2–3 assembled | Full test plan (section 10); ESD and thermal tests; DFM review; optional pogo bring-up jig | All tests pass; design and BOM frozen with alternates |
| Release | 1–2 weeks | Final robot + 1 spare board | Build checklist (section 11); calibration; documentation freeze; spare parts | All tests pass on the final robot |
| Sustain | Ongoing | — | Firmware updates; change log; yearly part check; spare ESP32 and IMU | — |

---

# 10. Validation test plan

| ID | Test | Method | Pass criterion | Phase |
| --- | --- | --- | --- | --- |
| T1 | Inrush / soft-start | Scope battery current at switch-on with full bulk capacitance (≈3.8 mF from Rev 0.6) | Peak below 10 A; protected pack BMS does not trip | EVT |
| T2 | Bus droop | All 18 servos slew together with the pack at 6.2 V | Bus ≥ 5.0 V; 3.3 V within ±3%; no resets | EVT / DVT |
| T3 | Hardware interlock | Electronic-load step past 30 A | Outputs off in 5 ms or less; latched | EVT |
| T4 | Default-off | 100 power cycles and resets, logic analyzer on all 24 outputs | Zero pulses before firmware enable | EVT |
| T5 | Programming paths | Bench supply on J1; ST-LINK on J27; USB-UART adapter on J28 | STM32 flashes and the RTT console works; ESP32 flashes using SW6 + SW5 | EVT |
| T6 | Thermal | 30 min walking at 45 °C ambient | FETs, shunt and buck below 90 °C case; F1 and XT30 below 60 °C; servo bulk capacitors less than 10 °C above ambient | DVT |
| T7 | Gamepad link | Genuine DS4 (plus any clone you own): latency, reconnect, failsafe | Stick-to-PWM below 50 ms; reconnect below 3 s; crouch within 250 ms | DVT |
| T8 | Range | Inside the chassis, servos running | ≥ 10 m | DVT |
| T9 | Tip-over | Push the robot over 20 times | Outputs off within 100 ms | DVT |
| T10 | Battery | POTECH pack: warning, cutoff, BMS trips, 2 h cumulative walking | Thresholds within ±0.1 V; no faults | DVT |
| T11 | Servo at full charge | Worst-case servo at 7.2 V, 1 h, 45 °C | No failure; case temperature within servo rating | P1 |
| T12 | ESD | IEC 61000-4-2 on headers, XT30, J30 / J33, J27 / J28 / J29 | ±4 kV contact / ±8 kV air, no damage | DVT |
| T13 | EMC pre-scan | Optional for a hobby build: near-field probe over the buck and servo harness | No strong emissions; Bluetooth link unaffected | DVT |
| T14 | Drop | 0.75 m onto a hard floor | Board and connectors intact | DVT |
| T15 | Pack current profile | Log INA226 at 100 Hz during start-up, standing and a 10 min walk (per-second min / avg / max in STM32 RAM, read out over SWD (RTT)) | 1-s average ≤ 12 A; peaks ≤ 30 A for 200 ms or less | P1 |
| T16 | Logic hold-up | Step the bus from 7.2 V to 5.0 V (no hold-up diode in Rev A) | No STM32 or ESP32 reset; Bluetooth link stays up | EVT |
| T17 | Servo-header short | Short one header V+ to GND, first on a current-limited bench supply, then on the protected pack | Fuse or BMS acts; no PCB or header damage | DVT |

---

# 11. Build test and calibration (per board)

1. Incoming: check every servo (centring, deadband, current) before assembly; check pack voltage and BMS function on arrival.
2. Board: visual inspection under a microscope; ask the assembler for X-ray of the LGA IMU and SOT-583 buck on the first lot.
3. First power-up from a bench supply at 7.0 V, current-limited to 0.5 A (optional pogo jig): measure idle current, 3.3 V and 5 V.
4. Program the ESP32 first (UART0 + EN / IO0) while the STM32 pins are still Hi-Z, then the STM32 over SWD.
5. Self-test firmware: INA226 ID + gain calibration with a 5 A fixture load; IMU <code>WHO_AM_I</code>, self-test and flat-level offsets; all 24 outputs measured at 1500 µs ± 2 µs; interlock check with a temporarily lowered alert threshold; Bluetooth pairing with your DS4 (via SW6); LEDs, buzzer, all five buttons and the SERVO ARM switch (outputs off when open).
6. Write the board serial number; record the Bluetooth MAC and calibration values on this page.
7. Final assembly: servo trim calibration on the levelling jig (stored in flash), 1-minute walk test, battery check.

---

# 12. Risk register

| Risk | Impact | Mitigation | When |
| --- | --- | --- | --- |
| Option A fails gate G1 (servo heat at 7.2 V, bay fit, sustained current, runtime) | Power redesign | Option B documented; logic section unchanged | P1 |
| F411 pin budget: 18 PWM consume every hardware I2C pin | No spare timers | Bit-bang INA226; aux PWM on ESP32; move to STM32G431 or F446 if more channels are needed | P1 |
| Original ESP32 supply ends 2031; no BT Classic successor | Radio redesign | UART radio boundary; BLE-only gamepad option on ESP32-C6 / C5 | P0, yearly |
| BTstack license | Closed | Hobby, non-commercial use | Closed |
| AON6407 lifecycle unclear | Sourcing | Dual source; generic spec of 6 mΩ or less at −4.5 V | EVT |
| BMS trips on inrush or walking peaks | Random shutdowns | Soft-start (T1); protected pack version; get BMS trip specs from PinShop | EVT |
| MG996R quality variation | Weak legs, current spikes | Check every servo before assembly; buy 2–3 spares | DVT |
| High-current copper heating | Board damage | IPC-2152 sizing; thermal test T6 | EVT |
| 3D model license is non-commercial | Closed | Personal hobby use is allowed | Closed |
| Pack 15 A rating vs 25–35 A transients | Voltage sag, BMS trips, shorter pack life | Staggered start; firmware governor; T15 measurement; fallback 2S2P pack | P1 |
| DS4 clones only partly supported by Bluepad32 | Pairing or feature issues | Use a genuine DS4; test any clone before relying on it | P1 |
| Pack charged to 7.3 V exceeds the 7.2 V servo rating at rest | Servo stress | Charge to 7.1–7.2 V; voltage drops under load within seconds | P1 |
| Reverse polarity (no protection; pack lead soldered by hand) | INA226 and servo-side damage; blown F1 | Keyed XT30; multimeter polarity check after soldering; red = +, black = − discipline | EVT |
| XT30 close to its 15 A continuous rating | Connector heating and wear | 12 A governor; 30 A hardware cut; T6 temperature check; fallback XT60 | P1 |

---

# 13. Action items

- [x] P0: Scope decided — hobby build, best-quality standard (BTstack is free for non-commercial use).
- [x] P0: Gamepad decided — genuine PS4 DualShock 4 (BT Classic; original ESP32 required).
- [x] P0: IMU decided — LSM6DS3TR-C.
- [x] P0: Battery decided — POTECH LIB-6.4V6Ah-32700 (Option A).
- [ ] Deferred to P1: current profile (robot not assembled yet). Log it with the INA226 breakout on the dev stack (T15); optional single-leg bench test earlier.
- [ ] P0: Ask PinShop for the protected (BMS) version — continuous rating, over-current trip and delay, balancing, cell brand and cell datasheet.
- [ ] P0: Buy a LiFePO4 2S charger that terminates at 7.1–7.2 V.
- [ ] P0: Check the battery bay against 65 × 33 × 70 mm in the CAD files.
- [ ] P0: Extract the board outline and mounting holes from the original Gerbers.
- [ ] P1: Run gate G1 — Option A or Option B.
- [ ] P1: Check the LSM6DS3TR-C land pattern, CS / SA0 and pins 10–11 against the datasheet.
- [ ] P1: Pair a genuine DS4 with Bluepad32; measure latency and reconnect time.
- [ ] P1: Validate the pin map in STM32CubeMX (18 PWM + SPI1 + USART6; no USB).
- [ ] P1: Simulate the main-switch soft-start and check the P-FET safe operating area.
- [ ] P1: Size the TPS62933F (frequency, inductor, capacitors) in TI WEBENCH for 5.0–7.3 V in, 3.3 V / 0.6 A out.
- [x] P1: SPI2 use decided — no ADC swap and no microSD; <code>PB12</code>–<code>PB15</code> stay spare.
- [x] EVT: Per-group servo fuses — rejected in Rev 0.6 (8 groups).
- [ ] EVT: Confirm EEE-FK1C471P stock, or qualify an equivalent 470 µF / 16 V / 105 °C low-ESR part.
- [ ] P1: Decide which real-time sensors (if any) use J29; foot contacts need one input per leg.
- [ ] Firmware: enable STM32 BOR (option bytes) and the "current without PWM" fault check.
- [ ] P1: Check the HY2.0 pin order and logic level of each peripheral you plan to use; set <code>JP1</code> (J30) and <code>JP2</code> (J33) accordingly.
- [ ] P1: Bench-test the level shifter with your peripherals (I2C 100 kHz, chosen UART baud rate).
- [ ] P1: Confirm 330 Ω series resistors give clean pulses on a real MG996R with your cable length.
- [ ] EVT: Pick the SMS12-class TVS source on LCSC (4-line or 5-line).
- [ ] EVT: Solder the XT30 to the pack leads and check polarity with a multimeter before the first connection (no reverse-polarity protection, D8).
- [ ] EVT: Confirm the XT30PW gender against the pack-side plug.
- [ ] EVT: Place the F1 mini-blade holder at a board edge and check its ≈20 mm height against the chassis.
- [ ] P1: Confirm with T15 that walking fits the 12 A governor; otherwise switch to XT60.
- [ ] Order spare 20 A mini-blade fuses with the first build.
- [ ] EVT: Check the SKRPACE010 footprint and LCSC stock; place SW2 and SW6 where they can be pressed through the body.
- [ ] EVT: Get an STDC14-to-2.54 mm breakout (or jumper wires) for the ST-LINK V3 and check the J27 wiring before the first connection.
- [ ] EVT: Check the DSIC01LS-P footprint and LCSC stock; place SW7 where it can be reached on the bench.
- [ ] Every order: refresh LCSC prices and stock; check JLCPCB basic vs extended parts.
- [x] Schematic: fix S1–S5 in 4.15 (VCAP1, SERVO\_BUF connectivity, ESDALC6V1W5 symbol, Q3 gate capacitor, SW6 / PC1 / PC2) before layout. Closed in Rev A (S3: footprint correct, symbol pin names still to tidy).
- [ ] Schematic: work through S6–S13 and V1–V15 in 4.15.
- [x] Schematic: annotate, re-export the netlist and confirm there are no single-pin nets and no unconnected MCU pins that should be connected.
- [x] PCB: 4-layer layout, DRC, Gerbers, BOM and CPL; ordered from JLCPCB on 2026-12-13 (Rev 1.0).
- [ ] EVT: bring-up and tests per section 0.5.

---

# 14. Revision history

| Rev | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-10-15 | Initial NPI documentation: Option A power, STM32 + ESP32 split, INA226 interlock, IMU dual footprint, BOM snapshot |
| 0.2 | 2026-10-16 | Selected POTECH 2S 32700 pack (protected version, 15 A governor, 20 A fuse, 30 A hardware cut); LSM6DS3TR-C fitted; PS4 DualShock 4; hobby re-scope of NPI; current measurement moved to P1 (T15) |
| 0.3 | 2026-10-16 | 3.3 V buck changed to TPS62933F (FCCM, low fixed-frequency ripple); 5 V LDO changed from HT7550-1 to LP2985-50; ADC and layout notes added |
| 0.4 | 2026-10-16 | 24 servo outputs (6 aux on ESP32 LEDC); servo signal protection (330 Ω + 12 V TVS, bleeder, pull-downs); HY2.0-4P port replaces JST-SH connectors; RESET / BOOT0 buttons; 1×5 SWD and ESP32 headers; 1 kΩ link resistors; spare-pin, flashing and PWM notes; IMU kept on SPI1 (D10); cost target raised to USD 18 |
| 0.5 | 2026-10-16 | Logic input filter (D2 isolation, 100 µF hold-up, FB1 ferrite, local ceramics); both LP2985s moved to the filtered input; servo power protection layers documented; "current without PWM" check and BOR; tests T16–T17; no-ADC / no-microSD decision |
| 0.6 | 2026-10-16 | Per-leg servo decoupling: 8 groups of 3 servos, each 470 µF 16 V low-ESR SMD + 10 µF + 3× 100 nF (D14); per-group fuses rejected; STM32 expansion header J29 with protection (D13, 4.13); HY2.0-on-ESP32 rationale and rejected 100-pin STM32 recorded (D11, 4.9); soft-start inrush, layout, T1 / T6 and cost updated; cost target raised to USD 20 |
| 0.7 | 2026-10-16 | Main fuse changed to Schurter UST 1206 25 A time-lag chip fuse (D15) with copper / heat and breaking-capacity notes; fuse holder removed; XT60 confirmed over XT30 (D16); 0451020.MRL, UST 20 A and RUEF900 PTC recorded as rejected; INA226 unchanged; cost target USD 21 |
| 0.8 | 2026-10-16 | Main fuse back to a 20 A mini-blade in a PCB holder (SMD options out of stock at LCSC); battery connector changed to XT30 (D16) with the firmware governor lowered to 12 A, 16 AWG leads and T6 temperature check; reverse-polarity protection deliberately omitted (D8) with the risk recorded; cost target back to USD 20. Rev 0.7 was an unrequested edit and is superseded. |
| 0.9 | 2026-10-16 | ESP32 RESET (SW5) and BOOT / PAIR (SW6) buttons; pairing moved from SW2 to SW6; button parts chosen — Alps SKRPACE010 and Xunpu TS-1088-AR02016 (D17); plug-in debug OLED on ESP32 I2C1 (D18, 4.14); connector references fixed (HY2.0 → J30, body switch → J31, clashed with servo headers J3–J26); rail-clamp rejection recorded (D12, 4.8); review fixes — governor 12 A in 4.12, XT30 in DFM, blade-fuse wording, battery verdict, decision table order |
| 0.10 | 2026-10-24 | Debug display removed (owner decision): D18 now records "no display"; section 4.14, J32 header, pin-map rows and BOM rows removed; ESP32 GPIO32 / GPIO33 back to spare; SW6 short press no longer used |
| 0.11 | 2026-10-24 | Status and fault code table added (8.7): status, fault, Bluetooth and power LEDs, buzzer patterns, DS4 lightbar colours and console commands; MODE held 3 s clears latched faults |
| 0.12 | 2026-10-24 | Second HY2.0-4P port J33 added as a dedicated UART (ESP32 UART1, GPIO32 RX / GPIO33 TX; shifter Q5, jumper JP2, ESD U19); J30 made a dedicated I2C port; both share U14 (100 mA total); D11, 4.9, pin maps, diagrams, layout, ESD test and cost updated |
| 0.13 | 2026-10-24 | STM32 SWD connector J27 changed from a 1×5 2.54 mm header to an STDC14 header (Samtec FTSH-107-01-L-DV-K) for the ST-LINK V3; pins 13 / 14 (VCP) unconnected; new decision D19 and section 4.14 with pinout; cost target USD 23 (≈USD 20 with a generic header) |
| 0.14 | 2026-10-24 | Buzzer driver changed from an NPN to an AO3400A N-MOSFET (Q6, same part as Q3) with a 100 kΩ gate pull-down and 1N4148W flyback diode; NPN removed from the BOM; new decision D20 |
| 0.15 | 2026-11-05 | J27 back to a 1×5 2.54 mm SWD header (VTref, SWDIO, SWCLK, NRST, GND; no 5 V) — STDC14 dropped as redundant (D19, 4.14); SERVO ARM DIP switch SW7 (XKB DSIC01LS-P) in series between PC0 and /OE1 (D21, 4.4, 4.11); cost target back to about USD 20 |
| 0.16 | 2026-11-05 | ESDALC6V1W5 ESD arrays added on J27 (U20) and J28 (U21); J29 changed from 3× USBLC6-2SC6 to 2× ESDALC6V1W5; USBLC6 kept on USB-C and J30 / J33; new decision D22; ESD requirement and test T12 extended |
| 1.0 | 2026-12-13 | Design phase closed: Rev A schematic and 4-layer PCB completed (ERC / DRC clean) and ordered from JLCPCB (5 PCBs, Standard PCBA top side, 165 placed parts). New section 0 records the as-built deltas: STM32F401RCT6 replaces the F411 (firmware clock and memory changes), 18 JLCPCB Basic swaps, TPS62933 divider / soft-start values, 15 pF crystal caps, TXS0102 shifters, new designators and pin map, aux servo groups and J29 expansion dropped (18 servos), INA226 hardware cut disabled (R9 DNP), hand-solder list, Rev B limitations and next steps. Schematic review items S1, S2, S4, S5, S9, S10, S12 and V15 closed. Repo: [github.com/hieun03/Hexapod](http://github.com/hieun03/Hexapod) (tag RevA-fab) |
| 0.17 | 2026-11-05 | USB-C removed (owner decision): R9, D6, power / signal diagrams, logic power, programming (SWD + J28), console (RTT), T5, T15, T16 and BOM updated. Doc aligned with the Rev A schematic (link resistors, pull-ups, J27 / J28 pinouts, logic input without diodes). Pre-layout schematic review added (4.15): 5 must-fix items, 8 should-fix, 15 checks |

---

# 15. Sources

- [MakerWorld — Hexapod Spider Robot with Servo & Arduino](https://makerworld.com/en/models/1973965-hexapod-spider-robot-with-servo-arduino) (chassis this board is designed for)
- [GitHub — hieun03/Hexapod (Altium project and Rev A outputs)](https://github.com/hieun03/Hexapod)
- [LCSC — STM32F401RCT6 (C74524), fitted in Rev A](https://www.lcsc.com/product-detail/C74524.html)
- [MG996R specifications](https://www.makerstore.com.au/?p=3302)
- [LCSC — STM32F411RET6 (C94355)](https://www.lcsc.com/product-detail/C94355.html)
- [LCSC — ESP32-WROOM-32E-N4 (C701341)](https://fat.lcsc.com/product-detail/WiFi-Modules_Espressif-Systems-ESP32-WROOM-32E-N4_C701341.html)
- [LCSC — QMI8658A (C3021082)](https://lcsc.com/product-detail/Attitude-Sensors_QST-QMI8658A_C3021082.html)
- [ST — LSM6DS3TR-C](https://www.st.com/content/st_com/en/products/mems-and-sensors/inemo-inertial-modules/lsm6ds3tr-c.html)
- [LCSC — INA226AIDGSR (C49851)](https://lcsc.com/product-detail/image/INA226AIDGSR_C49851.html)
- [LCSC — 74AHCT541PW (C84548)](https://datasheet.lcsc.com/lcsc/Nexperia-74AHCT541PW-118_C84548.pdf)
- [LCSC — 74HCT541PW NRND notice (C131314)](https://fat.lcsc.com/product-detail/C131314.html)
- [TI — TPS62933 family datasheet (TPS62933F = FCCM)](https://ti.com/document-viewer/TPS62933/datasheet)
- [TI — TPS62933DRLR pricing](https://ti.com/product/TPS62933/part-details/TPS62933DRLR)
- [LCSC — TPS563201DDCR (C116592), rejected](https://www.lcsc.com/product-image/C116592.html)
- [LCSC — LP2985-50DBVR (C74511)](https://www.lcsc.com/product-image/C74511.html)
- [LCSC — HT7550-1 (C5273791), rejected](https://www.lcsc.com/product-detail/C5273791.html)
- [Schurter UST 1206 time-lag chip fuses (out of stock at LCSC)](https://www.digikey.com/en/product-highlight/s/schurter/surface-mount-chip-fuses)
- [prosemi 1206TD-AS datasheet (LCSC, out of stock)](https://datasheet.lcsc.com/lcsc/2202131930_prosemi-1206TD-20AS_C2838910.pdf)
- [Littelfuse RUEF900 PTC, rejected (Digi-Key)](https://digikey.cn/en/products/detail/littelfuse-inc/RUEF900/5015992)
- [Littelfuse 0451020.MRL, rejected (Farnell)](https://it.farnell.com/en-IT/littelfuse/0451020-mrl/smd-fuse-very-fast-acting-20a/dp/3995139)
- [Amass XT30PW ratings](https://probots.co.in/amass-xt30pw-f-female-2pin-high-power-polarised-connector-15a.html)
- [LCSC — Xunpu TS-1088-AR02016 (C720477)](https://datasheet.lcsc.com/lcsc/2008221234_XUNPU-TS-1088-AR02016_C720477.pdf)
- [Panasonic EEE-FK1C471P (RS listing)](https://uk.rs-online.com/web/p/aluminium-capacitors/5370477P)
- [LCSC — EEEFK1C471AP (C401707)](https://www.lcsc.com/product-detail/C401707.html)
- [LCSC — STM32F411VET6 (C382005), rejected](https://www.lcsc.com/product-image/C382005.html)
- [Semtech — SMS12 4-line TVS array](https://www.semtech.com/products/circuit-protection/esd-protection/sms12)
- [LCSC — MSKSEMI AON6407-MS (C17702953)](https://lcsc.com/product-detail/MOSFETs_MSKSEMI-AON6407-MS_C17702953.html)
- [AOS — AON6407](https://aosmd.com/products/mosfets/p-channel-mosfets-8v-60v/aon6407)
- [LCSC — LM61495RPHR (C2943584), Option B](https://www.lcsc.com/product-image/C2943584.html)
- [PCA9685 pricing (rejected option)](https://www.flux.ai/lcsc/pca9685pwc118.md)
- [Espressif longevity commitment](https://www.espressif.com/en/products/longevity-commitment)
- [Bluepad32 FAQ — chips and BT Classic](https://bluepad32.readthedocs.io/en/latest/FAQ/)
- [PinShop — LiFePO4 6.4V 6Ah 32700 pack (LIB-6.4V6Ah-32700)](https://pinshop.vn/san-pham/pin-lifepo4-6-4v-6ah-32700/)
- [Bluepad32 issue — DualShock 4 clone with partial support](https://github.com/ricardoquesada/bluepad32/issues/127)
- [LSM6DS family notes (LGA-14 pin-to-pin parts)](https://pcbsync.com/?p=32403)

---

# 16. BOM database

The database below is the <b>planning BOM</b> (October 2026 snapshot) used to choose parts. <b>For Rev A as ordered, the authoritative BOM is in the repo:</b> <code>PCB/RevA_outputs/05_fabrication/Hexapod_BOM_JLCPCB.csv</code> (165 parts placed by JLCPCB), <code>Hexapod_BOM_Full_Assembly.csv</code> (every part, with JLCPCB / hand-solder / DNP) and <code>HAND_SOLDER_SHOPPING_LIST.md</code>. Designators in this database follow the pre-annotation numbering; see section 0.2.

**[BOM — Hexapod Controller Rev A (Notion database)](https://app.notion.com/p/6d89f3b6b60646b180dffda52652b4bc)**
