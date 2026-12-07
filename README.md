# Closed-Loop DC Motor Control with Encoder Feedback (STM32F407VG)

[![MCU](https://img.shields.io/badge/MCU-STM32F407VGTx-03234B.svg)](https://www.st.com/en/microcontrollers-microprocessors/stm32f407vg.html)
[![IDE](https://img.shields.io/badge/Toolchain-STM32CubeIDE%20%7C%20HAL-blue.svg)](https://www.st.com/en/development-tools/stm32cubeide.html)
[![Language](https://img.shields.io/badge/Language-C-555555.svg)](#)

Embedded C firmware for closed-loop DC motor speed/position control using quadrature encoder feedback, ADC setpoint input, hardware timers, and real-time 16x2 LCD telemetry on an **STM32F407VG** microcontroller.

## Hardware & Peripherals

- **Target MCU:** `STM32F407VGTx` (ARM Cortex-M4)
- **Timers (`tim.c`):** Hardware encoder interface / PWM motor drive generation
- **ADC (`adc.c`):** Analog reference / sensor sampling
- **Display (`LCD16x2.c`, `LCD16x2_cfg.c`):** Parallel 16x2 character LCD status readout
- **Timing (`DWT_Delay.c`):** DWT cycle-counter microsecond delays

## Repository Structure

```text
├── Core/
│   ├── Inc/          # DWT_Delay.h, LCD16x2.h, adc.h, tim.h, gpio.h, main.h
│   └── Src/          # Motor control loop, encoder/PWM, ADC, and LCD drivers
├── Drivers/          # STM32F4xx HAL & CMSIS drivers
└── MCUproject3.ioc   # STM32CubeMX hardware configuration
```

## Build & Flash

1. Open `MCUproject3.ioc` or import the project into **STM32CubeIDE**.
2. Build (`Project -> Build All`) and flash via **ST-LINK** (`Run -> Debug`).

---

## Author

**Seyed Ali Abdollahian** — B.Sc. Electrical Engineering (Control), Amirkabir University of Technology (Tehran Polytechnic)  
GitHub: [@aliansgp](https://github.com/aliansgp) · Email: `aliansgp@gmail.com`
