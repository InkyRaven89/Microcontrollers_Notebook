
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
### Why STM32 Needs CubeMX While ESP32 Does Not

| Feature | STM32 Nucleo-F411RE (CubeMX) | M5StickC Plus / ESP32 (PlatformIO C++) |
| --- | --- | --- |
| **Pin Multiplexing** | Rigid hardware **Alternate Functions (`AF0`–`AF15`)**; changing one peripheral often forces you to shuffle other pins in a GUI to avoid collisions. | **Any-to-any GPIO Matrix**; pass any valid pin numbers directly to `Wire.begin(sda, scl)` or `ledcAttachPin(pin, ch)` in C++. |
| **Peripheral Clocks** | Complex PLL + AHB/APB1/APB2 prescaler tree where miscalculating a divider breaks UART baud rates or I2C timing. | Peripheral bus (`APB_CLK`) runs at a fixed **80 MHz**; drivers compute clock dividers automatically from your target frequency (e.g., `400000` Hz). |
| **Boilerplate Setup** | Requires enabling peripheral clock gates (`__HAL_RCC_..._CLK_ENABLE()`) and populating `GPIO_InitTypeDef` structs before using any pin. | Handled internally by the ESP-IDF / Arduino HAL when you call `.begin()`. |

If you want a quick visual reference while writing C++ in VSCode, keep the **M5StickC Plus pinout table** handy (`G32`/`G33` on the bottom Grove port, `G0`/`G26`/`G25-G36` on the top HAT header) and define them as `constexpr int` constants at the top of `main.cpp` so you can rewire any peripheral from one place.


