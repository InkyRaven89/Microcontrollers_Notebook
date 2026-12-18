
Everything runs self-contained on the ESP32 inside the M5Stick without needing a PC-side receiver or BLE stack.

* **Gesture Classification via Vector Magnitude:** You do not need complex machine learning to make the mascot feel alive. Compute total acceleration magnitude $\vert{}a\vert{} = \sqrt{a_x^2 + a_y^2 + a_z^2}$ (which sits around $1g$ at rest) and map simple thresholds to states:
* **Idle / Sleeping:** $\vert{}a\vert{} \approx 1g$ with low variance for several seconds.
* **Happy / Rocking:** Gentle, slow tilt changes along the X or Y axis.
* **Dizzy / Annoyed:** Sharp spikes ($\vert{}a\vert{} > 2g$) caused by shaking.
* **Surprised / Freefall:** $\vert{}a\vert{} \approx 0g$ briefly when tossed or dropped (the ADXL345 even includes built-in hardware registers for single-tap, double-tap, and free-fall detection).


* **Clean Embedded Architecture:** Structure the firmware around a non-blocking `millis()` loop and a **Finite State Machine (FSM)** (`IDLE`, `HAPPY`, `DIZZY`, `SLEEPING`) that swaps 16-bit bitmap sprites on the 135×240 TFT LCD using the `M5Unified` / `M5GFX` library. You can also tie in the M5Stick's physical buttons for feeding/actions and its built-in passive buzzer for sound effects.

---

### Suggested Order of Attack

Start by reading raw `ax, ay, az` values from the ADXL345 onto the M5Stick screen to verify your I2C wiring. Turn that into the **Tamagotchi FSM** first to get comfortable with the hardware, and then reuse that exact sensor-polling loop as the transmitter for your **Python 3D visualizer**.

### 1. ESP32 GPIO Matrix vs. STM32 Alternate Functions

On an **STM32 Nucleo-F411RE**, every pin is tied to a rigid hardware **Alternate Function (`AF0`–`AF15`)** table: if you want `I2C1_SCL`, the silicon forces you to use specific pins like `PB6` or `PB8`.

The **ESP32-PICO-D4** replaces that rigid mapping with a full **GPIO Matrix** (a digital crossbar switch sitting between the internal peripherals and the physical I/O pads):

* **Any-to-Any Digital Routing:** Almost any digital peripheral signal—I2C (`SDA`/`SCL`), UART (`TX`/`RX`), SPI (`MOSI`/`MISO`/`SCLK`), hardware PWM (`LEDC`), or pulse counters—can be mapped in software to any output-capable GPIO pin.
* **Runtime Reconfiguration:** You do not need static CubeMX pin assignments. In C++, you pass the desired pin numbers directly into the peripheral initialization call (e.g., `Wire.begin(sda_pin, scl_pin)` or `Serial2.begin(baud, SERIAL_8N1, rx_pin, tx_pin)`), and the ESP-IDF/Arduino HAL configures the GPIO Matrix registers for you.
* **Exception (High-Speed IO MUX):** Only a few ultra-high-speed interfaces (like native 40–80 MHz SPI or SDIO) bypass the GPIO Matrix via fixed IO MUX pins; for I2C (100–400 kHz), UART, and PWM, the GPIO Matrix has zero practical overhead.
