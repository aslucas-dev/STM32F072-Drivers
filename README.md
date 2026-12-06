# STM32F072 Register-Level Drivers

Peripheral drivers for the STM32F072, written in C using CMSIS core and device headers to access registers directly.

This repository is a space to develop and demonstrate low-level embedded programming skills through peripheral configuration, interrupt handling, and driver API design. The implementations reflect current knowledge and can evolve as new techniques are studied and applied.

## Development principles

- **Processing efficiency:** keep execution paths focused and use peripheral hardware and interrupts where appropriate.
- **Low memory usage:** favor static storage, explicit buffer sizes, and visibility into resource requirements.
- **Implementation simplicity:** keep APIs small and peripheral configuration easy to follow.
- **Hardware understanding:** relate register operations to the device documentation and make configuration decisions visible in the source.

These are development objectives. Processing time, memory footprint, and performance have not been quantified in this repository.

## Implemented drivers

| Driver | Current implementation | Interface |
| --- | --- | --- |
| SysTick | Tick counter, configurable tick frequency, and blocking delay | [systick.h](0_systick/systick.h) |
| USART1 | Interrupt-driven RX/TX, software circular buffers, and 8N1 communication on PA9/PA10 | [usart1.h](1_usart1/usart1.h) |
| TIM1 PWM | CH1 on PA8, CH1N on PA7, polarity selection, frequency configuration, and duty-cycle adjustment | [pwm_tim1_ch1.h](2_pwm_tim1_ch1/pwm_tim1_ch1.h) |

The drivers use register definitions and core functions provided by CMSIS rather than STM32 HAL or LL driver APIs. They target the STM32F072; compatibility with other STM32F0 devices is not established.

## Repository layout

```text
0_systick/          SysTick source and public header
1_usart1/           USART1 source, public header, and buffer configuration
2_pwm_tim1_ch1/     TIM1 PWM source and public header
CHANGELOG.md        Version history
CONTRIBUTING.md     GitFlow and commit conventions
```

## Integration

The repository provides driver source files for integration into an application. It does not currently include a complete firmware project, board support package, or standalone build command.

The application project must provide:

- A C toolchain suitable for the Cortex-M0 target.
- CMSIS core headers and STM32F0 device headers, including `stm32f0xx.h` and the device selection required by those headers.
- Startup code, a linker script, and system clock initialization for the selected device and board.

To integrate a driver:

1. Add its `.c` file to the application build and its directory to the include paths.
2. Add the CMSIS core and STM32F0 device include paths.
3. Configure the application clocks and pass the actual clock frequency expected by each initialization function.
4. Check GPIO availability and peripheral ownership before initialization. USART1 and PWM configure their assigned pins directly.
5. Keep a single definition of each interrupt handler. The SysTick and USART1 sources define `SysTick_Handler` and `USART1_IRQHandler`; reconcile these with any handlers already present in the application.

For example, after application clock setup and with interrupts enabled, the following illustrates a 1 kHz SysTick configuration:

```c
#include "stm32f0xx.h"
#include "systick.h"

/* Inside the application initialization and execution flow: */
SystemCoreClockUpdate();
systick_init(1000U, SystemCoreClock);
systick_delay(1000U); /* Wait for 1000 ticks. */
```

This is an integration sketch, not a complete or bench-validated firmware example. The public headers describe the available functions and parameters.

## Current constraints and validation status

- **SysTick:** delays are blocking and require the tick interrupt to keep running. Tick configuration is limited by the 24-bit reload register and depends on the supplied core clock.
- **USART1:** pins are fixed to PA9/PA10; only 8N1 is implemented, without hardware flow control. RX/TX buffer sizes are configured in [usart1_conf.h](1_usart1/usart1_conf.h). The current indices are `uint8_t`, so keep each configured size between 2 and 256 bytes; one slot is reserved to distinguish a full queue from an empty one. Incoming bytes are discarded when the RX queue is full.
- **TIM1 PWM:** pins are fixed to PA8/PA7. Frequency requests use integer Hz and are capped at 48 kHz by the implementation. Duty-cycle requests use a 0-1000 scale; actual timing and resolution depend on the supplied TIM1 clock and timer configuration.
- **Concurrency:** access to USART1 queues masks its interrupt during public read/write operations. General RTOS or multi-context safety has not been established.

Source availability describes what is implemented. The repository does not currently include automated build/test workflows, recorded bench validation, or performance measurements. Implementation and API details remain subject to review and refinement as the project develops.

## Possible future development

Areas that may be explored as part of continued learning include:

- A GitHub Actions CI/CD pipeline, starting with compilation checks and potentially extending to test and release automation.
- Bench tests for functional behavior, timing, interrupt handling, and PWM output.
- Measurements of processing time and memory usage to assess the development objectives.
- Reproducible example projects and further refinement of existing drivers and APIs.

These are possible directions, with no scheduled delivery or commitment to implementation. The table above identifies the drivers available in the current scope.

## Workflow and version history

The project follows GitFlow: `feature/*` branches feed `develop`, `release/*` branches prepare versions for `main`, and release changes are also merged back into `develop`. Hotfixes start from `main` and are integrated into the ongoing development line.

New commit messages follow Conventional Commits. See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow and [CHANGELOG.md](CHANGELOG.md) for version history.
