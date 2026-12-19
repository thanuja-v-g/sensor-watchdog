
---

## 2. `sensor-watchdog`

```markdown
# Sensor Watchdog (STM32F4 / FreeRTOS)

A bare-metal embedded C demonstration running on an STM32F4 platform with **FreeRTOS**, implementing a multi-task sensor pipeline protected by a software watchdog. The demo intentionally hangs the sampling task after 12 readings to showcase automated stall detection and system reset recovery.

## Architecture

The firmware consists of three FreeRTOS tasks:

- **Sampling Task:** Generates simulated temperature readings and pushes them to a FreeRTOS queue.
- **Processing Task:** Consumes readings from the queue, computes a 4-sample moving average, and emits alerts over UART.
- **Health / Watchdog Task:** Monitors heartbeats from the sampling and processing tasks and triggers a system reset if either task stalls.

## Key Components

- **Cortex-M Startup & Linker Code:** Hardware vector table, reset initialization, and memory layout.
- **UART Logging:** Serial output for telemetry, moving averages, alerts, and watchdog status.
- **FreeRTOS Configuration:** Kernel settings included via Git submodule (`FreeRTOS-Kernel`).
- **Build & Simulation:** Windows ARM GCC build script and a Renode simulation script.

## Getting Started

### Prerequisites

- `arm-none-eabi-gcc` toolchain
- [Renode](https://renode.io/) (for simulation)
- Git (with submodule support)

### Clone & Build

Clone the repository including the FreeRTOS Kernel submodule:

```bash
git clone --recursive [https://github.com/thanuja-v-g/sensor-watchdog.git](https://github.com/thanuja-v-g/sensor-watchdog.git)
cd sensor-watchdog
