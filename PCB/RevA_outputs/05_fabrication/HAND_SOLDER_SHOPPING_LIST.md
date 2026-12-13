# Hand-solder parts: shopping list

Parts JLCPCB does **not** place (quote 2026-12-13 23:35). Multiply by the number of boards you assemble, and buy 1–2 spares of the small parts.

| Part | Per board | Designators | Buy (VN shop / LCSC) | Must match |
|---|---|---|---|---|
| ESP32-WROOM-32E-**N4** module | 1 | U7 | VN or LCSC C701341 | WROOM-32**E** (not 32D/32U/S3); PCB antenna; 4 MB |
| 470 µF 16 V SMD electrolytic, 8 × 10.2 mm | 6 | C47 C50 C53 C56 C59 C68 | LCSC C79121 or equivalent | ≥ 16 V, 105 °C, low-ESR, **8 mm diameter, 10.2 mm tall** SMD can |
| USBLC6-2SC6 | 2 | U18 U19 | VN / LCSC C7519 | SOT-23-6 |
| 5 V active buzzer Ø12 mm | 1 | LS1 | VN ("còi chip 5V 12mm") | **Active** (built-in oscillator), 7.6 mm pin pitch |
| Red LED 0402 | 5 | D3 D4 D5 D6 D7 | VN / LCSC C25503345 | 0402 size; cathode = pin 1 |
| Alps SKRPACE010 tactile | 2 | SW5 SW6 | LCSC C139797 | SMD 4.2 × 3.2 mm, 4 pads |
| Amass XT30PW-M | 1 | J1 | VN (genuine Amass) | Male PCB type; mates with the pack plug |
| 20 A mini-blade fuse | 1 + spares | F1 | VN auto-parts shop | **Mini** (ATM) size, 20 A |
| JST XH 2-pin right-angle | 1 | J2 | VN | 2.5 mm pitch, right-angle |
| 1 × 5 male header 2.54 mm | 1 | J3 | VN | Vertical |
| 1 × 6 male header 2.54 mm | 1 | J4 | VN | Vertical |
| 1 × 3 male header 2.54 mm, gold | 18 | J5–J9, J12–J17, J20–J25, J28 | VN (cut from 1 × 40 strips: 54 pins per board) | Vertical, gold-plated |
| HY2.0-4P right-angle | 2 | J29 J30 | VN / LCSC C55381784 | 2.0 mm pitch, right-angle |

Also on each board: bridge **SB1** and **SB2** (centre pad to **one** side, 3V3 or 5V).

**Tip:** if you also order the LCSC-only items (SKRPACE010, the electrolytics) through LCSC with the JLCPCB order, they ship together and there are no assembly fees.
