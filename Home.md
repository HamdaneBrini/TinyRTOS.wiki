# TinyRTOS

TinyRTOS is an educational real-time operating system written from scratch for
the STM32H533RE microcontroller and the Arm Cortex-M33 architecture.

The project was created by **Hamdane BRINI** to explore how an RTOS works below
its public API: task scheduling, exception-driven context switching, timing,
system calls, dynamic memory management, and hardware-assisted memory
protection.

TinyRTOS is not intended to replace production kernels such as FreeRTOS or
Zephyr. Its purpose is to make embedded kernel design concrete through a
complete implementation running on real hardware.

> [!IMPORTANT]
> TinyRTOS is under active development. It is not currently intended for
> production, safety-critical, or security-critical systems.

## Current state

The kernel currently provides:

- preemptive fixed-priority scheduling;
- round-robin execution for tasks with equal priority;
- task creation, suspension, resumption, blocking, and termination;
- context switching on Arm Cortex-M33;
- privileged system calls for kernel services;
- short and multi-cycle task delays;
- timer-overflow-aware deadline management;
- separate kernel and application memory regions;
- dynamic memory allocation;
- MPU-based memory protection;
- interrupt-driven console output;
- on-target scheduler and timing tests.

Synchronization primitives and inter-task communication mechanisms are planned
but are not yet implemented.

## Reference platform

| Component | Current target |
| --- | --- |
| Development board | NUCLEO-H533RE |
| Microcontroller | STM32H533RE |
| Processor | Arm Cortex-M33 |
| Language | C11 and Arm assembly |
| Toolchain | GNU Arm Embedded Toolchain |
| Build system | CMake and Ninja |
| Scheduler time source | 32-bit hardware timer at 1 MHz |
| Console | USART2 at 115200 baud |

## Wiki navigation

- [[Current Status]]
- [[Architecture]]
- [[Build and Test]]
- [[Roadmap]]

## Project ownership

The TinyRTOS kernel is entirely designed and written from scratch by
**Hamdane BRINI**.

STM32CubeMX-generated sections are limited to parts of the platform
initialization and build integration. STM32 HAL and CMSIS are third-party
components and remain subject to their respective licenses.

## Contact

- Author: **Hamdane BRINI**
- LinkedIn: [linkedin.com/in/hamdane-brini-60b840290](https://www.linkedin.com/in/hamdane-brini-60b840290/)
