TinyRTOS is currently an active development project. The fundamental kernel
execution path is operational on the NUCLEO-H533RE, while synchronization,
portability, and release stabilization remain future milestones.

## Status summary

| Subsystem | Status | Description |
| --- | --- | --- |
| Scheduler | Implemented | Fixed-priority preemption and round-robin scheduling |
| Context switching | Implemented | Exception-driven Cortex-M33 context switching |
| Task management | Implemented | Creation, blocking, suspension, resumption, and termination |
| System calls | Implemented | Controlled transition from application code to kernel services |
| Timing | Implemented | Short and long delays with timer-overflow support |
| Dynamic memory | Implemented | Separate application and kernel heaps |
| Stack allocation | Implemented | Dedicated, aligned task-stack allocation |
| Memory protection | Implemented | MPU regions for kernel, application, and task memory |
| Console output | Implemented | Interrupt-driven serial transmission |
| Unit testing | In progress | On-target scheduler and timing coverage |
| Synchronization | Planned | Mutexes, semaphores, events, and message queues |
| Additional platforms | Planned | Ports to other MCU families and processor architectures |
| Stable release | Not published | Pending broader validation and API stabilization |

## Scheduling status

The scheduler supports priority-based preemption. When several ready tasks have
the same priority, processor time is shared using round-robin scheduling.

Scheduling boundaries are maintained on a fixed absolute time grid. Interrupt
latency therefore does not continuously shift future scheduling points or
introduce cumulative timing drift.

The scheduler always considers both the next time-slice boundary and the
earliest blocked-task wake-up deadline when programming the hardware timer.

## Timing status

The timing subsystem uses a one-megahertz, 32-bit hardware timer.

Delays can span multiple complete timer cycles. Timer overflows are tracked as
part of the system time representation, allowing deadlines to remain ordered
beyond the range of a single hardware counter cycle.

The timer driver also detects deadlines that became outdated during interrupt
or scheduling processing and safely schedules a recovery event.

## Memory-protection status

Application tasks execute without kernel privileges. Kernel operations are
requested through a system-call boundary and processed in privileged exception
context.

The MPU separates:

- executable program memory;
- application data;
- application dynamic memory;
- privileged kernel memory;
- the stack of the currently executing task;
- device memory.

This design provides a foundation for fault isolation, although the protection
model is still being reviewed and expanded.

## Validation status

TinyRTOS currently uses firmware-based tests executed directly on the target
microcontroller. Existing coverage includes:

- priority selection;
- equal-priority task rotation;
- blocked-task wake-up;
- deadline ordering;
- timer rearming;
- counter overflow behavior;
- delays spanning timer overflows.

Build verification is available for both normal and test firmware. Additional
stress, concurrency, fault-injection, and long-duration tests are still needed.

## Current limitations

- Only the STM32H533RE and Cortex-M33 reference target are supported.
- Synchronization primitives are not yet available.
- Inter-task message queues are not yet available.
- The number of tasks is statically limited.
- Tests are primarily executed on embedded hardware.
- The public API may still change.
- No production or safety certification has been performed.
- Power management is currently limited to basic idle behavior.
