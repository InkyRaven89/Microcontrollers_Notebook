The **M5StickC PLUS** (SKU: K016-P) is an ESP32-based IoT development board built around the **ESP32-PICO-D4** System-in-Package (SiP).

### Core Compute & Wireless

| Parameter | Specification |
| --- | --- |
| **SoC / SiP** | Espressif **ESP32-PICO-D4** (Xtensa® 32-bit LX6 dual-core, up to 240 MHz, 600 DMIPS) |
| **Memory** | 520 KB SRAM, 4 MB integrated SPI Flash (no external PSRAM) |
| **Wi-Fi** | 2.4 GHz IEEE 802.11 b/g/n with onboard 3D antenna |
| **Bluetooth** | Bluetooth v4.2 BR/EDR and Bluetooth Low Energy (BLE) |
| **USB-to-Serial** | FTDI USB-UART bridge via USB Type-C (supported baud rates: 1200–115200, 250K, 500K, 750K, 1500K bps) |

---

### Onboard Peripherals & Sensors

| Component | IC / Model | Details |
| --- | --- | --- |
| **Display** | **ST7789v2** | 1.14-inch color TFT LCD, $135 \times 240$ px resolution (SPI interface) |
| **6-Axis IMU** | **MPU6886** | 3-axis accelerometer + 3-axis gyroscope ($I^2C$) |
| **Microphone** | **SPM1423** | Omnidirectional PDM / $I^2S$ digital microphone |
| **RTC** | **BM8563** | Real-Time Clock with 32.768 kHz crystal oscillator and interrupt wake-up |
| **PMU** | **AXP192** | Power Management Unit handling battery charging, voltage rails, and power-button interrupts |
| **Audio / Visual** | — | Passive piezoelectric buzzer + 1 user-controllable red LED |
| **Infrared** | — | Integrated IR transmitter LED |
| **Buttons** | — | 2 programmable user buttons (Button A front, Button B side) + 1 Power/Reset button |

---

### Power & Physical Specs

* **Battery:** Internal 120 mAh @ 3.7 V LiPo battery (charged via the AXP192 PMU over USB-C or VBUS_VIN).
* **Input Voltage:** 5 V @ 500 mA (strict VBUS_VIN / VBUS_USB operating window: **4.8 V – 5.5 V**).
* **Logic Level:** 3.3 V GPIO.
* **Expansion Interfaces:**
* **1× Grove Port (HY2.0-4P):** `GND`, `5V`, `G32` (SDA), `G33` (SCL) — supports $I^2C$, UART, or GPIO.
* **1× Top 8-Pin Header (2.54 mm pitch):** `GND`, `5V_OUT`, `G26`, `G36`/`G25`, `G0`, `BAT`, `3V3`, `5V_IN` (for M5Stack HAT modules).
* **Dimensions & Weight:** $48.0 \times 24.0 \times 13.5\text{ mm}$, $16.9\text{ g}$ (polycarbonate shell, $0^\circ\text{C}$ to $60^\circ\text{C}$ operating temp).

---

### Internal GPIO Pinout Map

Because many ESP32-PICO-D4 pins are wired internally to peripherals, keep these fixed assignments in mind when configuring peripherals or bare-metal/ESP-IDF drivers:

| Subsystem | Function | ESP32 GPIO | Notes |
| --- | --- | --- | --- |
| **TFT LCD (ST7789v2)** | MOSI / CLK / DC / RST / CS | `G15` / `G13` / `G23` / `G18` / `G5` | Backlight is controlled via **AXP192 LDO2** (not an ESP32 GPIO) |
| **Internal $I^2C$ Bus** | SDA / SCL | `G21` / `G22` | Shared by **MPU6886** (IMU), **AXP192** (PMU), and **BM8563** (RTC) |
| **Microphone (SPM1423)** | CLK / DATA | `G0` / `G34` | `G0` is also exposed on the top 8-pin header |
| **User I/O** | Button A / Button B | `G37` / `G39` | Input-only GPIOs (`GPI37`, `GPI39`) |
| **Indicators / Actuators** | Red LED / IR TX / Buzzer | `G10` / `G9` / `G2` | Red LED (`G10`) and IR TX (`G9`) are active-low; buzzer (`G2`) is PWM-driven |
| **Grove Port** | SDA / SCL | `G32` / `G33` | Free for $I^2C$, UART, ADC, or general digital I/O |
| **Top HAT Header** | Exposed GPIOs | `G0`, `G26`, `G36`/`G25` | **`G36` and `G25` share a single physical pin** on the header |

**Hardware Caveats:**

* **Shared `G36`/`G25` Pin:** `G36` is an input-only ADC pin while `G25` supports digital I/O and DAC. When using one, explicitly configure the other as a floating input (`gpio_pulldown_dis` and `gpio_pullup_dis`) to avoid bus contention or skewed ADC readings.
* **Power Rail Initialization:** In custom firmware (ESP-IDF / PlatformIO without the M5StickCPlus library), you must configure the **AXP192** over $I^2C$ (`0x34`) at boot to enable `LDO2` and `LDO3`—otherwise the LCD backlight and display logic remain unpowered.

---
### 1. ESP32 GPIO Matrix vs. STM32 Alternate Functions

On an **STM32 Nucleo-F411RE**, every pin is tied to a rigid hardware **Alternate Function (`AF0`–`AF15`)** table: if you want `I2C1_SCL`, the silicon forces you to use specific pins like `PB6` or `PB8`.

The **ESP32-PICO-D4** replaces that rigid mapping with a full **GPIO Matrix** (a digital crossbar switch sitting between the internal peripherals and the physical I/O pads):

* **Any-to-Any Digital Routing:** Almost any digital peripheral signal—I2C (`SDA`/`SCL`), UART (`TX`/`RX`), SPI (`MOSI`/`MISO`/`SCLK`), hardware PWM (`LEDC`), or pulse counters—can be mapped in software to any output-capable GPIO pin.
* **Runtime Reconfiguration:** You do not need static CubeMX pin assignments. In C++, you pass the desired pin numbers directly into the peripheral initialization call (e.g., `Wire.begin(sda_pin, scl_pin)` or `Serial2.begin(baud, SERIAL_8N1, rx_pin, tx_pin)`), and the ESP-IDF/Arduino HAL configures the GPIO Matrix registers for you.
* **Exception (High-Speed IO MUX):** Only a few ultra-high-speed interfaces (like native 40–80 MHz SPI or SDIO) bypass the GPIO Matrix via fixed IO MUX pins; for I2C (100–400 kHz), UART, and PWM, the GPIO Matrix has zero practical overhead.

---

### 2. Externally Available Pins on the M5StickC Plus

Unlike a Nucleo board with ~50 exposed header pins, most of the ESP32-PICO-D4's pins inside the M5StickC Plus are permanently wired on the PCB to the ST7789v2 screen, AXP192 power management IC, MPU6886 IMU, buzzer, IR LED, and buttons. Only **five external GPIO lines** are broken out to the bottom Grove connector and the top 8-pin HAT header:

| Location                | Pin Label | ESP32 GPIO       | Electrical & Peripheral Capabilities       | Hardware Caveats                                                   |
| ----------------------- | --------- | ---------------- | ------------------------------------------ | ------------------------------------------------------------------ |
| **Grove Port (Bottom)** | Yellow    | **GPIO 32**      | Full I/O, ADC1, Touch, PWM, I2C, UART, SPI | Default Grove `SDA` (`Wire`)                                       |
| **Grove Port (Bottom)** | White     | **GPIO 33**      | Full I/O, ADC1, Touch, PWM, I2C, UART, SPI | Default Grove `SCL` (`Wire`)                                       |
| **Top HAT Header**      | G0        | **GPIO 0**       | Full I/O, ADC2, Touch, PWM, I2C, UART      | **Boot strapping pin** (has pull-up; do not hold LOW during reset) |
| **Top HAT Header**      | G26       | **GPIO 26**      | Full I/O, DAC2, ADC2, PWM, I2C, UART, SPI  | Completely free general-purpose I/O                                |
| **Top HAT Header**      | G25 / G36 | **GPIO 25 + 36** | **G25:** Full I/O, DAC1, ADC2, PWM<br>     |                                                                    |

<br>**G36:** **Input-only**, ADC1 | **Both ESP32 pins are physically shorted to the same header pin** |

> **Three M5StickC Plus Pin Traps to Avoid:**
> 1. **`GPIO 36` is strictly input-only:** On the ESP32, `GPIO 34–39` lack output drivers and have no internal pull-up or pull-down resistors. Never configure `G36` as `OUTPUT`.
> 2. **`G25` and `G36` share one physical pin:** Because both silicon pads connect to the exact same metal pin on the top header, if you use `G25` as an output (e.g., PWM or UART TX), `G36` will see that signal; if you read `G36` as an ADC input, you must leave `G25` floating (`pinMode(25, INPUT)`).
> 3. **Do not touch `GPIO 21` and `GPIO 22`:** Those are the internal I2C bus (`Wire1`) talking to the AXP192 power controller (which keeps the screen and 3.3V rails alive) and the internal MPU6886 IMU. Keep your external Accel Unit on `GPIO 32` and `GPIO 33`.
> 