# Common firmware layer

Place hardware-independent interfaces in `include/`, portable implementations
in `src/`, and host-side tests in `tests/`. Code here must not include
STM32/ESP32 SDK headers or assume a specific MCU.
