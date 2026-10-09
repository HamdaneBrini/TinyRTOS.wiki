# Architecture

TinyRTOS separates application execution, privileged kernel services,
architecture-specific mechanisms, and hardware drivers.

## High-level execution model

```text
Unprivileged application tasks
              |
              | Public kernel interface
              v
      System-call boundary
              |
              v
 Privileged kernel services
   |-- scheduling
   |-- task management
   |-- timing
   |-- memory allocation
   |-- memory protection
   `-- console services
              |
              v
 Cortex-M33 exceptions and hardware drivers
```

## Task execution

Each application task owns an independent stack and executes in unprivileged
thread mode. The kernel retains control over scheduling, memory allocation,
timing, and protected hardware operations.

A dedicated idle task runs when no application task is ready.

## Scheduling

TinyRTOS uses preemptive fixed-priority scheduling:

1. The highest-priority ready task is selected.
2. A newly ready higher-priority task may preempt the current task.
3. Tasks with the same priority share processor time using round-robin
   scheduling.
4. A deferred exception performs the actual context switch.

This separation keeps the scheduler decision independent from the low-level
register save and restore procedure.

## Timing

A free-running hardware timer provides microsecond resolution. Output-compare
interrupts are programmed for the earliest relevant event:

```text
next timer event =
    earliest of the next scheduling boundary and task wake-up deadline
```

A separate timer-overflow mechanism extends the usable time range beyond one
32-bit counter cycle.

Long delays are represented as absolute deadlines rather than repeatedly
subtracting elapsed time. This approach simplifies deadline ordering and avoids
cumulative drift.

## Privilege model

Application tasks execute using the process stack, while exceptions and kernel
services execute using the privileged main stack.

System calls provide a controlled transition into the kernel. Context switching
is deferred to the lowest-priority kernel exception so that more urgent
interrupts can complete first.

## Memory organization

The linker configuration divides RAM into application and kernel regions.

The memory model includes:

- application data and dynamic memory;
- privileged kernel state;
- independent task stacks;
- separate kernel-owned dynamic memory;
- MPU regions updated during context switching.

The general-purpose allocator supports aligned allocation, block splitting,
reuse, and adjacent-block coalescing.

## Console output

Formatted output is prepared by a privileged console service and transmitted
through an interrupt-driven UART driver.

A fixed-capacity queue stores pending transmission descriptors. This prevents
application tasks from waiting for every character to be transmitted, although
queue capacity and memory availability remain bounded.

## Platform separation

Architecture-dependent code is isolated from the generic kernel where
practical. The Cortex-M33 port currently provides:

- exception entry and return;
- context save and restoration;
- privilege transitions;
- MPU configuration;
- context-switch requests.

Future ports should reuse the generic scheduler and kernel services while
providing their own architecture and hardware integration layers.
