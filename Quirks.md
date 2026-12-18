Beyond the `gnu++20` flag and SRAM heap constraints, compiling modern C++ for the **ESP32-PICO-D4** (Xtensa LX6) under PlatformIO introduces several toolchain and runtime quirks:

- **Stock GCC 8.4.0 vs. Full C++20 Library Support:**
    
    - PlatformIO's official `espressif32` package with `framework = arduino` targets Arduino-ESP32 2.x, which compiles with **GCC 8.4.0**. Passing `-std=gnu++20` enables early C++20 syntax (designated initializers, template lambdas, `[=, this]`), **but its `libstdc++` predates GCC 10+**—so headers like `<span>`, `<ranges>`, `<format>`, `<bit>`, and keywords like `constinit` do not exist.
        
    - If you want the complete C++20 standard library (`std::span`, `std::bit_cast`, `constinit`), swap `platform = espressif32` in `platformio.ini` for the community **`pioarduino`** platform (Arduino-ESP32 3.x), which ships a modern GCC 13+/14+ Xtensa toolchain.
        
- **Exceptions (`-fno-exceptions`) and RTTI (`-fno-rtti`) Are Disabled:**
    
    - Arduino-ESP32 compiles with exceptions and RTTI turned off by default to save Flash, IRAM, and stack space, meaning `try`/`catch`, `throw`, `dynamic_cast`, and `typeid` will not compile unless you explicitly add `-fexceptions` (which significantly bloats unwind tables).
        
    - **Runtime trap:** Standard library methods that normally throw on error—such as `std::optional::value()` or `std::vector::at()`—call `abort()` directly, triggering an immediate Guru Meditation reset. Guard access with `.has_value()` / `.value_or()` or explicit bounds checks.
        
- **Single-Precision Hardware FPU Only (`float` vs. `double`):**
    
    - The Xtensa LX6 cores have a **32-bit (`float`) hardware FPU**, not a 64-bit (`double`) FPU.
        
    - Writing unsuffixed floating-point literals (`3.14159`, `0.5`) or calling `double` math functions (`std::sin(x)` instead of `std::sinf(x)`) promotes expressions to 64-bit `double`, which GCC emulates in software (~10–20× slower and larger binary size). Always suffix literals with `f` (`0.5f`) and use `float` overloads (`std::atan2f`, `std::sqrtf`) in your IMU loop.
        
- **Arduino Preprocessor Macro Collisions (`min`, `max`, `abs`, `round`):**
    
    - Including `<M5Unified.h>` transitively pulls in `Arduino.h`, which defines unnamespaced C macros `#define min(a,b)`, `#define max(a,b)`, `#define abs(x)`, and `#define round(x)`.
        
    - Calling `std::max(a, b)` or `std::min(a, b)` after `Arduino.h` causes cryptic syntax errors because the preprocessor expands `max` before C++ name resolution. Include `<algorithm>`/`<cmath>` before `<M5Unified.h>`, wrap calls in parentheses like `(std::max)(a, b)`, or `#undef min` / `#undef max`.
        
- **Global C++ Constructors Run Before Hardware Initialization:**
    
    - Non-trivial static/global objects (`static Tamagotchi pet;`) execute their constructors _before_ `app_main()` and `setup()` begin.
        
    - At that stage, FreeRTOS tasks, internal $I^2C$ buses, and the AXP192 power rails (which power the ST7789v2 LCD) are still uninitialized—calling any `M5.Display` or `M5.Imu` method inside a global constructor will fail or crash. Keep static constructors `constexpr`/trivial and put hardware setup inside an explicit `.init()` method called from `setup()`.
        
- **Flash XIP Cache & `IRAM_ATTR` on Interrupts:**
    
    - Your firmware executes in place (XIP) directly from external SPI Flash through a 32 KB instruction cache.
        
    - During Flash writes (e.g., saving Tamagotchi stats to NVS) or hardware timer/GPIO ISRs, the Flash cache is temporarily disabled. If you write a custom hardware ISR, the ISR itself—plus any C++ function, lambda, or `const` lookup table it accesses—must be marked `IRAM_ATTR` / `DRAM_ATTR` to stay in internal SRAM, or the CPU will panic with `Cache disabled but cached memory region accessed`.
        
- **64-Bit `std::atomic` Is Not Hardware Lock-Free:**
    
    - The Xtensa LX6 supports a 32-bit atomic compare-and-swap instruction (`S32C1I`), making `std::atomic<bool>` and `std::atomic<uint32_t>` genuinely lock-free. However, 64-bit atomics (`std::atomic<uint64_t>`) are not supported in hardware and fall back to `libatomic` spinlocks/interrupt-masking critical sections under the hood.