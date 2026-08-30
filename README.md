# Pyintel Lux for PlatformIO

> Ultra-lightweight, zero-allocation binary telemetry and autonomous mesh networking engine for PlatformIO embedded projects.

**Library:** `Pyintel_Lux` | **Sync Magic:** `0x4C 0x58` (`LX`) | **Status:** Production Ready

---

## Overview

**Pyintel Lux for PlatformIO** provides a professional, zero-allocation binary telemetry standard and multi-transport mesh networking engine for embedded microcontrollers. Designed for zero runtime heap allocation (`no_std` / zero `malloc`), Lux offers microsecond-level telemetry emit times over UART, UDP, ESP-NOW, BLE, and nRF radio.

### Key Features
- **Zero Heap Allocation:** Pure stack/static memory execution (`< 1 KB` RAM footprint).
- **Sub-Kilobyte Wire Frames:** 14-byte zero-copy binary frame with sync magic (`LX`), sequence tracking, and CRC validation.
- **Autonomous Multi-Transport Mesh:** Multi-hop mesh routing across ESP-NOW, BLE, nRF24/nRF52, UDP, and Serial UART.
- **Broad Hardware & Platform Support:** Espressif ESP32 (S3, C3, C6), Raspberry Pi RP2040 / RP2350, Nordic nRF52, STM32, SAMD21, and AVR.
- **Compile-Time Symbol Compression:** Tokenizes log/metric symbols to 16-bit IDs, eliminating expensive runtime string formatting.

---

## Installation

Add `Pyintel_Lux` to your project's `platformio.ini`:

```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
lib_deps =
    Pyintel_Lux
```

For direct Git repository dependency:

```ini
lib_deps =
    https://github.com/Pyintel/pyintel-lux-platformio.git
```

---

## Quickstart

### 1. Basic Serial Telemetry (`src/main.cpp`)
```cpp
#include <Arduino.h>
#include <Pyintel_Lux.h>

Lux lux;

void setup() {
    Serial.begin(115200);
    lux.begin(Serial, 115200);
}

void loop() {
    float voltage = 3.3f;
    lux.trace(0x0101, voltage); // Emit symbol 0x0101 with float payload
    lux.tick();
    delay(1000);
}
```

### 2. Autonomous Mesh Node
```cpp
#include <Arduino.h>
#include <Pyintel_Lux.h>

Lux lux;

void setup() {
    Serial.begin(115200);
    
    // Join UUID-synchronized mesh network across available hardware transports
    lux.beginMesh("f47ac10b-58cc-4372-a567-0e02b2c3d479");
    
    // Register message callback for specific symbol
    lux.onMessage(0x0200, [](const lux_frame_t *frame) {
        // Handle incoming mesh payload
    });
}

void loop() {
    lux.tick(); // Process transport queues & routing table
    lux.broadcast(0x0100, (float)36.6f); // Broadcast payload to mesh swarm
    delay(5000);
}
```

---

## Examples

Example projects are located in `examples/`:
- `01_BasicTrace` — Basic single-node binary telemetry over Serial UART.
- `02_MultiSensor` — Zero-allocation multi-sensor channel logging.
- `07_MeshPingPong` — P2P message ping-pong & round-trip timing.
- `08_MeshBroadcast` — Swarm-wide mesh telemetry broadcasting.
- `10_MeshSerialBridge` — Gateway bridge routing mesh packets to host `luxd`.
- `17_MeshESP32DevKitNode` & `18_MeshESP32S3Node` — Dual-transport ESP-NOW & Wi-Fi mesh nodes.

---

## Parent Repository & Further Information

For full wire frame specifications, empirical hardware benchmark reports, desktop/web SDKs (`luxd` Rust daemon, Python, TypeScript/WASM decoder), and symbol dictionary generation tools, please visit the parent repository:

👉 **[Pyintel Lux Parent Repository](https://github.com/Pyintel/pyintel-lux)**

---

## License

Licensed under the **MIT License**. See `LICENSE` for details.
