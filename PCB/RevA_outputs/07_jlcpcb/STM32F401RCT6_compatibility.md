# STM32F411RET6 → STM32F401RCT6 (C74524) compatibility check

Date: 2026-12-13. Sources: ST datasheets DS10314 Rev 8 (F411, in `docs/datasheets/`) and DocID024738 Rev 8 (F401xB/xC).

**Result: hardware drop-in.** Same LQFP64 footprint and pinout. Every function the board uses exists on the same pin and in the same AF group. No schematic or PCB change is needed; only firmware settings change.

## Pinout (Table 8)
All 64 LQFP64 pins have identical names on both parts: VBAT 1, NRST 7, VSSA/VDDA 12/13, VSS/VDD 18/19, 31/32, 47/48, 63/64, VCAP_1 30, BOOT0 60. Neither part has a VCAP_2 or PDR_ON pin in LQFP64.

## Pins used by this board (Table 9, F401)

| Pin | Board net | Function needed | F401 | AF |
|---|---|---|---|---|
| PA8 / PA9 / PA10 / PA11 | SERVO_8 / 7 / 6 / 5 | TIM1_CH1–CH4 | yes | AF1 |
| PA15 / PB3 / PB10 | SERVO_4 / 3 / 12 | TIM2_CH1 / CH2 / CH3 | yes | AF1 |
| PB4 / PB5 / PB0 / PB1 | SERVO_2 / 1 / 10 / 11 | TIM3_CH1 / CH2 / CH3 / CH4 | yes | AF2 |
| PB6 / PB7 / PB8 / PB9 | SERVO_16 / 15 / 14 / 13 | TIM4_CH1–CH4 | yes | AF2 |
| PA0 / PA1 / PA3 | SERVO_23 / 24 / 9 | TIM5_CH1 / CH2 / CH4 | yes | AF2 |
| PA5 / PA6 / PA7 (+ PA4 GPIO CS) | IMU | SPI1 SCK / MISO / MOSI | yes | AF5 |
| PC6 / PC7 | ESP_RXD0 / ESP_TXD0 | USART6 TX / RX | yes | AF8 |
| PA13 / PA14 | J3 | SWDIO / SWCLK | yes | AF0 |
| PH0 / PH1 | Y1 8 MHz | HSE 4–26 MHz | yes | — |
| PC2, PA2, PB12, PB13, PC4, PC5, PC8–PC12, PB2 | /OE1, buzzer, ESP EN/IO0, IMU INT, MODE, LEDs, INA226 bit-bang + ALERT, BOOT1 | GPIO / EXTI | yes | — |

18 leg channels use 18 separate timer channels, with no conflicts. PA15/PB3/PB4 need JTAG disabled (SWD only), the same as on the F411.

## Electrical
- VCAP_1: one capacitor (2 × 2.2 µF combined, ESR < 2 Ω per the table). C39 = 4.7 µF X5R is OK.
- Timer clocks (Table 4): TIM1 up to 84 MHz; TIM2–TIM5 timer clock up to 84 MHz (their bus interface is 42 MHz). All 18 PWM channels get the same 1 µs resolution.
- Supply 1.7–3.6 V, −40…85 °C (T6), same I/O structure (FT pins).

## Firmware changes required
1. Clock tree: HSE 8 MHz → PLL M=8, N=336, P=4 → **84 MHz** SYSCLK. APB1 = 42 MHz (timers ×2 = 84 MHz), APB2 = 84 MHz. Flash latency 2 WS at 3.3 V.
2. PWM: prescaler **84 − 1** (was 96 − 1) for 1 µs ticks; ARR 19 999 is unchanged for 50 Hz.
3. USART6 at 1 Mbaud: 84 MHz / 16 = 5.25 → BRR 0x54, exact (0 % error).
4. SPI1 (IMU, max 10 MHz): prescaler /16 = 5.25 MHz (/8 = 10.5 MHz is over the limit).
5. Memory: 256 KB flash / 64 KB RAM (was 512 / 128). The calibration "last sector" becomes **sector 5 at 0x0802 0000** (128 KB). Size FreeRTOS heap and stacks for 64 KB.
6. CubeMX/CubeIDE: change the target to STM32F401RCTx and regenerate. The device ID changes (0x423); ST-LINK detects it automatically.

Saves about $7.20 per board at JLCPCB and moves from 500 parts in stock to 6.9 k.
