# Bare-Metal STM32 Data Acquisition System & Serial CLI

Register-level data acquisition pipeline on **STM32F103RB** (ARM Cortex-M3) built from scratch with **no HAL or Standard Peripheral Libraries**.

## Architecture

`TIM3 (TRGO)` → `ADC1 (Scan: VREFINT + Temp)` → `DMA1 (Circular Ping-Pong)` → `USART2 (RX Ring Buffer CLI)`

* **TIM3:** Configured at 8 MHz HSI with `PSC = 7999` (1 ms tick) and `ARR = 999` (1 Hz default trigger) generating update events on TRGO.
* **ADC1:** External-triggered 2-channel scan mode sampling `CH17` (internal `VREFINT`) and `CH16` (internal temperature sensor) at 239.5 cycles.
* **DMA1 Channel 1:** Circular transfer into a 100-element `uint16_t` buffer (`adc_buf[100]`). Half-Transfer (`HT`) and Transfer-Complete (`FT`) interrupts trigger 25-sample averaging for each half without CPU polling.
* **Calculations:**
  * `VDDA = (1.20 * 4095) / vref_avg`
  * `V_sense = (VDDA * temp_avg) / 4095`
  * `Temp (°C) = ((1.43 - V_sense) / 0.0043) + 25.0`
* **USART2:** 9600 baud, 8N1 (`PA2` TX, `PA3` RX) with an interrupt-driven RX ring buffer (`rx_buf[32]`) and non-blocking command parser.

## CLI Commands (PuTTY / Serial Terminal)

| Command | Action |
| :--- | :--- |
| `get` | Prints the latest averaged `VDDA` and die temperature reading |
| `rate 500` | Updates `TIM3->ARR = 499` to trigger ADC conversions every 500 ms |
| `stop` | Sets `TIM3->ARR = 0` to halt sampling |

## Serial Output

*(Add your PuTTY screenshot here, e.g., `![PuTTY Output](putty_demo.png)`)*

## Hardware & Build
* **MCU:** STM32F103RB (8 MHz HSI)
* **IDE / Toolchain:** STM32CubeIDE (register-level C)
* **Serial Settings:** 9600 baud, 8 data bits, no parity, 1 stop bit (8N1), CR (`\r`) line ending

## Known Notes
* If `get` is sent before the first DMA half-transfer completes, `vref_digital` is `0`, resulting in `inf`/`nan`. Moving the `VDDA`/`temp_c` math inside the `half_ready`/`full_ready` blocks resolves this.
