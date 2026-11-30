# SBT-FW-Monorepo

Firmware for the STM32G4XX and ESP32 targets is organized into a portable
common layer and platform-specific layers.

```text
common/
  include/                 Public, hardware-independent interfaces
  src/                      Portable implementations
  tests/                    Host-side tests for portable code
platform/
  stm32g4xx/
    common/                 Code shared by the STM32G4XX targets
    targets/
      g4xx-1/                MCU- and board-specific configuration
      g4xx-2/
      g4xx-3/
  esp32/
    targets/
      esp32-1/               ESP32 project and target-specific configuration
```

`g4xx-1`, `g4xx-2`, `g4xx-3`, and `esp32-1` are provisional target identifiers.
Replace them with the actual MCU part numbers and board names once those are
known.

## Code boundaries

- Keep reusable logic and public interfaces in `common/`; do not depend there
  on an MCU vendor SDK or platform headers.
- Put STM32G4XX family-level adapters in `platform/stm32g4xx/common/`, and
  isolate each target's startup, linker, pin, clock, and peripheral
  configuration in its own target directory.
- Keep ESP32 SDK integration and ESP32-specific configuration under
  `platform/esp32/targets/esp32-1/`.
- Platform code may use the common interfaces. Keep dependencies flowing from
  platform implementations toward common code, not the other way around.

No build system or vendor SDK has been selected yet. Add the build entry point
and target configuration alongside the relevant platform when the MCU variants
and toolchains are confirmed. Common code should be testable on the host without
requiring an MCU SDK.
