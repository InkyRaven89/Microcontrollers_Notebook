Although the M5 has 520 KB of physical SRAM and no external PSRAM, roughly 200 KB is reserved at boot for Instruction RAM (IRAM) and static system buffers—leaving around 280–320 KB of usable DRAM heap (and under 180 KB once BLE or Wi-Fi is enabled in Project 1).

### 1. Keep Bitmaps and Lookup Tables in Flash (`.rodata`)

- **Use `constexpr` or `const` on all static assets:** Unlike AVR Arduinos (where `const` arrays are copied into RAM unless tagged with `PROGMEM`), the ESP32 memory-maps Flash `.rodata` directly into the CPU's data address space (DROM) via cache—costing **0 bytes of SRAM**.
    
- **Watch out for non-const `static` arrays:** Writing `static uint16_t sprite[4096] = {...};` without `const`/`constexpr` places the entire array into the `.data` segment in DRAM. Always declare sprite bitmaps, sin/cos tables, and buzzer melodies as `constexpr`.
    

### 2. Optimize `M5GFX` Off-Screen Canvas Buffers

- **Avoid full-screen 16-bit sprites:** A single full-screen `M5Canvas` at $135 \times 240$ pixels in 16-bit `RGB565` color consumes $135 \times 240 \times 2 = 64,800\text{ bytes}$ (~63 KB) of **contiguous** heap.
    
- **Drop color depth or use dirty-rectangle sprites:**
    
    - Call `canvas.setColorDepth(8)` (`RGB332`) or `canvas.setColorDepth(4)` with a 16-color custom palette (`canvas.setPaletteColor(...)`) to cut canvas memory by **50% to 75%** (16–32 KB) while still giving plenty of colors for pixel-art Tamagotchi sprites.
        
    - Alternatively, allocate a small 16-bit sprite strictly for the animated pet (e.g., $64 \times 64 \times 2 = 8\text{ KB}$) and push it onto a static background drawn directly to `M5.Display`.
        

### 3. Eliminate Heap-Allocating Strings and Callbacks

- **Replace `String` / `std::string` with `std::string_view` and stack buffers:** `Arduino String` fragments the heap on every concatenation in `loop()`, and `std::string` falls back to heap allocation once text exceeds its ~15-byte Small String Optimization (SSO) buffer. Pass state labels using `std::string_view` and format telemetry or HUD text into fixed stack buffers (`std::array<char, 64>`) with `snprintf`.
    
- **Avoid `std::function` in your Finite State Machine:** Each `std::function` object consumes 16–32 bytes and allocates on the heap if a capturing lambda exceeds its inline storage. Use plain function pointers (`using StateHandler = void(*)(float);`), `constexpr` transition tables, or `std::variant` + `std::visit` for zero-heap-allocation polymorphism.
    

### 4. Shrink Struct Padding and Enum Sizes

- **Specify underlying enum types:** By default, `enum class State { Idle, Happy, Dizzy };` is backed by a 4-byte `int`. Declaring `enum class State : uint8_t` shrinks every state variable and lookup table entry by 75%.
    
- **Order struct fields by alignment:** Because the Xtensa LX6 is a 32-bit processor, mixing `uint8_t` and `float`/`uint32_t` fields introduces hidden padding bytes:
    
    C++
    
    ```cpp
    // 16 bytes due to 3 padding bytes after 'mood' and 2 after 'hunger'
    struct BloatedPet {
        uint8_t mood;
        float happiness;
        int16_t hunger;
        uint32_t lastFedMs;
    };
    
    // 12 bytes (25% smaller) with zero padding
    struct PackedPet {
        float happiness;     // 4-byte aligned
        uint32_t lastFedMs;  // 4-byte aligned
        int16_t hunger;      // 2-byte aligned
        uint8_t mood;        // 1-byte aligned
    };
    ```
    

### 5. Track Heap Fragmentation and Stack High-Water Marks

- **Check largest contiguous block, not just total free RAM:** `ESP.getFreeHeap()` reports total available bytes, whereas `ESP.getMaxAllocHeap()` reports the largest single contiguous block. Even with 150 KB of free heap, allocating a 64 KB `M5Canvas` will fail if fragmentation splits free memory into smaller chunks.
    
- **Trim FreeRTOS task stacks empirically:** Call `uxTaskGetStackHighWaterMark(nullptr)` during runtime to see the minimum unused stack space (returned in 4-byte words on ESP32) and right-size any custom task stacks instead of over-allocating 8–16 KB blindly.