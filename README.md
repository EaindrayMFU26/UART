# UART: toggle LEDs from a Bluetooth terminal

Receives single characters on USART2, for example from a phone through an HC-05/HC-06-style Bluetooth serial
module, and toggles one of the four board LEDs for each.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| UART | USART2, 9600 baud, 8N1, receive interrupt enabled |
| Pins | PA2 TX, PA3 RX; LEDs PD12 green, PD13 orange, PD14 red, PD15 blue |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

The main loop arms a one-byte interrupt receive with `HAL_UART_Receive_IT()` every 300 ms.
`HAL_UART_RxCpltCallback()` then toggles an LED by the character received:

| Send | LED |
|---|---|
| `g` | green, PD12 |
| `o` | orange, PD13 |
| `r` | red, PD14 |
| `b` | blue, PD15 |

Reception is only re-armed by the main loop, so a character that arrives less than 300 ms after the previous
one can be missed.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Wire the module's TXD to PA3, its RXD to PA2, and power and GND to the board. Set the module to 9600 baud.
3. Build and flash, pair the module with a phone, and send `g`, `o`, `r` or `b` from a Bluetooth serial app.
