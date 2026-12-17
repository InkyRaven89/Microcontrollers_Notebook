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

### Project 1: Real-Time 3D Motion Display + TXT Logger

This project is very doable, provided you adjust one physical expectation about how accelerometers work.

* **The Physics Trap (Speed/Position vs. Tilt):** An accelerometer measures proper acceleration ($a_x, a_y, a_z$, including Earth's $1g$ gravity vector), not speed or spatial coordinates. If your Python script tries to double-integrate raw acceleration ($\int a\,dt \rightarrow v$, $\int v\,dt \rightarrow x$) to move a 3D object across the screen, tiny MEMS sensor noise and bias will accumulate quadratically and send the object flying off-screen within seconds. Instead, use the gravity vector to compute **3D tilt orientation (pitch and roll)** with basic trigonometry ($\text{atan2}$)—this is drift-free, responsive, and smooth. *(Keep in mind that a 3-axis accelerometer alone cannot measure yaw rotation around the vertical Z-axis because spinning flat on a table does not change the gravity vector.)*
* **Build It in Two Transport Stages:**
1. **Stage A — USB Serial (UART):** Poll the ADXL345 at 50–100 Hz on the M5Stick and print lightweight CSV lines (`timestamp,ax,ay,az\n`) over USB at 115200 baud. Read the stream in Python with `pyserial`. This eliminates wireless debugging headaches while you get the math and rendering working.
2. **Stage B — BLE Upgrade:** Once Stage A works, replace the UART print with a BLE GATT characteristic sending notifications, and swap `pyserial` on your PC for Python's `bleak` library.


* **Python Logging & 3D Rendering Stack:** Log incoming samples straight to a `.txt`/`.csv` file, and pass the latest pitch/roll angles into **VPython** (which lets you orient a 3D box in ~15 lines of code) or **PyVista**.

---

### Project 2: Motion-Reactive Tamagotchi on the M5Stick

This is arguably the **best project to build first** because everything runs self-contained on the ESP32 inside the M5Stick without needing a PC-side receiver or BLE stack.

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

---

### 2. Externally Available Pins on the M5StickC Plus

Unlike a Nucleo board with ~50 exposed header pins, most of the ESP32-PICO-D4's pins inside the M5StickC Plus are permanently wired on the PCB to the ST7789v2 screen, AXP192 power management IC, MPU6886 IMU, buzzer, IR LED, and buttons. Only **five external GPIO lines** are broken out to the bottom Grove connector and the top 8-pin HAT header:

| Location | Pin Label | ESP32 GPIO | Electrical & Peripheral Capabilities | Hardware Caveats |
| --- | --- | --- | --- | --- |
| **Grove Port (Bottom)** | Yellow | **GPIO 32** | Full I/O, ADC1, Touch, PWM, I2C, UART, SPI | Default Grove `SDA` (`Wire`) |
| **Grove Port (Bottom)** | White | **GPIO 33** | Full I/O, ADC1, Touch, PWM, I2C, UART, SPI | Default Grove `SCL` (`Wire`) |
| **Top HAT Header** | G0 | **GPIO 0** | Full I/O, ADC2, Touch, PWM, I2C, UART | **Boot strapping pin** (has pull-up; do not hold LOW during reset) |
| **Top HAT Header** | G26 | **GPIO 26** | Full I/O, DAC2, ADC2, PWM, I2C, UART, SPI | Completely free general-purpose I/O |
| **Top HAT Header** | G25 / G36 | **GPIO 25 + 36** | **G25:** Full I/O, DAC1, ADC2, PWM<br>

<br>**G36:** **Input-only**, ADC1 | **Both ESP32 pins are physically shorted to the same header pin** |

> **Three M5StickC Plus Pin Traps to Avoid:**
> 1. **`GPIO 36` is strictly input-only:** On the ESP32, `GPIO 34–39` lack output drivers and have no internal pull-up or pull-down resistors. Never configure `G36` as `OUTPUT`.
> 2. **`G25` and `G36` share one physical pin:** Because both silicon pads connect to the exact same metal pin on the top header, if you use `G25` as an output (e.g., PWM or UART TX), `G36` will see that signal; if you read `G36` as an ADC input, you must leave `G25` floating (`pinMode(25, INPUT)`).
> 3. **Do not touch `GPIO 21` and `GPIO 22`:** Those are the internal I2C bus (`Wire1`) talking to the AXP192 power controller (which keeps the screen and 3.3V rails alive) and the internal MPU6886 IMU. Keep your external Accel Unit on `GPIO 32` and `GPIO 33`.
> 
> 

---

### 3. Minimal PlatformIO Setup & Pin Remapping Example

In VSCode with PlatformIO, create a project targeting `m5stick-c` (`framework = arduino`) with `M5Unified` in `platformio.ini`:

```ini
[env:m5stick-c]
platform = espressif32
board = m5stick-c
framework = arduino
monitor_speed = 115200
lib_deps =
    m5stack/M5Unified@^0.2.2

```

In `src/main.cpp`, you can freely assign peripherals to any of the exposed pins (`32`, `33`, `0`, `25`, `26`) just like remapping `AF` registers on your Nucleo:

```cpp
#include <M5Unified.h>
#include <Wire.h>

constexpr int GROVE_SDA = 32;
constexpr int GROVE_SCL = 33;
constexpr int EXT_PWM_PIN = 26;
constexpr uint8_t ADXL345_ADDR = 0x53;

void setup() {
    auto cfg = M5.config();
    M5.begin(cfg);
    Serial.begin(115200);

    // 1. Route hardware I2C0 through the GPIO Matrix to Grove pins 32 & 33
    Wire.begin(GROVE_SDA, GROVE_SCL, 400000);

    // 2. Route a hardware PWM timer (LEDC channel 0, 5 kHz, 8-bit) to GPIO 26
    ledcSetup(0, 5000, 8);
    ledcAttachPin(EXT_PWM_PIN, 0);
    ledcWrite(0, 128); // 50% duty cycle

    // 3. Wake up the ADXL345 Accel Unit (POWER_CTL register 0x2D -> Measure bit 0x08)
    Wire.beginTransmission(ADXL345_ADDR);
    Wire.write(0x2D);
    Wire.write(0x08);
    Wire.endTransmission();
}

void loop() {
    M5.update();
    delay(20);
}

```

If you want, we can start by writing the complete **ADXL345 I2C driver + Tamagotchi state machine** in C++ for PlatformIO, or build the **USB/BLE streamer + Python 3D tilt visualizer** first—which one do you want to tackle first?

There is no direct 1:1 equivalent to **STM32CubeMX** (the graphical chip-pinout and C code generator used for Nucleo boards) in the ESP32 C++ ecosystem. Espressif never built a visual pin-muxer because the ESP32's **GPIO Matrix** allows almost any digital peripheral to route to any output-capable pin in a single line of C++ without pin-conflict puzzles.

However, three interactive GUI tools cover different parts of what STM32CubeMX does:

* **M5Stack UIFlow 2.0 (Closest Visual Hardware Configurator):** M5Stack's official web and desktop IDE gives you a graphical view of your M5StickC Plus where you click the Grove port, add the **Accel Unit** from a visual catalog, and see the exact pins (`G32`/`G33`) bound to it. The catch is that it generates **MicroPython** rather than C++.
* **SDK Configuration Editor / `menuconfig` (Peripheral & Stack GUI in VSCode):** Similar to CubeMX's middleware and system configuration tabs, Espressif provides an interactive GUI settings tree (accessible via **ESP-IDF: SDK Configuration Editor** in VSCode or `pio run -t menuconfig` if using the ESP-IDF framework in PlatformIO) that generates C preprocessor macros (`sdkconfig.h`) for hardware drivers, BLE/Wi-Fi stacks, and custom `Kconfig` pin assignments. *(Note: `M5Unified` projects in PlatformIO typically use `framework = arduino`, which pre-compiles `sdkconfig` rather than exposing `menuconfig`.)*
* **Wokwi for VSCode (Interactive Visual Wiring + C++ Simulation):** A VSCode extension that lets you visually wire components to ESP32 pins in a graphical diagram and run your compiled **PlatformIO C++** firmware directly against them.

---

### Why STM32 Needs CubeMX While ESP32 Does Not

| Feature | STM32 Nucleo-F411RE (CubeMX) | M5StickC Plus / ESP32 (PlatformIO C++) |
| --- | --- | --- |
| **Pin Multiplexing** | Rigid hardware **Alternate Functions (`AF0`–`AF15`)**; changing one peripheral often forces you to shuffle other pins in a GUI to avoid collisions. | **Any-to-any GPIO Matrix**; pass any valid pin numbers directly to `Wire.begin(sda, scl)` or `ledcAttachPin(pin, ch)` in C++. |
| **Peripheral Clocks** | Complex PLL + AHB/APB1/APB2 prescaler tree where miscalculating a divider breaks UART baud rates or I2C timing. | Peripheral bus (`APB_CLK`) runs at a fixed **80 MHz**; drivers compute clock dividers automatically from your target frequency (e.g., `400000` Hz). |
| **Boilerplate Setup** | Requires enabling peripheral clock gates (`__HAL_RCC_..._CLK_ENABLE()`) and populating `GPIO_InitTypeDef` structs before using any pin. | Handled internally by the ESP-IDF / Arduino HAL when you call `.begin()`. |

If you want a quick visual reference while writing C++ in VSCode, keep the **M5StickC Plus pinout table** handy (`G32`/`G33` on the bottom Grove port, `G0`/`G26`/`G25-G36` on the top HAT header) and define them as `constexpr int` constants at the top of `main.cpp` so you can rewire any peripheral from one place.


