# STM32G4XX platform

Put reusable STM32G4XX-specific adapters in `common/`. Keep startup, linker
scripts, pin mappings, clock setup, and peripheral configuration in separate
directories under `targets/`, one per MCU/board. The current `g4xx-1` through
`g4xx-3` names are placeholders for the three intended targets.
