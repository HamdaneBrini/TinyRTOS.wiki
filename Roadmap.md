The roadmap focuses on synchronization, validation, API stabilization, and
portability.

## 1. Synchronization

The next major kernel milestone is the introduction of synchronization and
inter-task communication mechanisms:

- atomic blocking and wake-up operations;
- binary and counting semaphores;
- mutexes;
- priority inheritance;
- event flags;
- message queues;
- timeout support for kernel wait objects.

These mechanisms will require dedicated tests for contention, timeout races,
wake-up ordering, and priority inversion.

## 2. Reliability and testing

Planned validation work includes:

- longer on-target stress tests;
- scheduler testing under high interrupt activity;
- timer-overflow and deadline race testing;
- memory-allocation stress testing;
- stack-boundary and MPU fault tests;
- invalid system-call argument testing;
- fault reporting and diagnostic improvements;
- repeatable hardware test procedures.

## 3. API stabilization

Before publishing a stable release, the project will require:

- a reviewed and consistent public API;
- documented error behavior;
- stable configuration options;
- migration notes for breaking changes;
- complete usage examples;
- broader Doxygen coverage;
- clearer separation between public and internal interfaces.

## 4. Portability

TinyRTOS currently supports one reference platform. Future development will
further isolate architecture-specific and device-specific behavior.

A new platform port will need to provide:

- startup integration;
- context switching;
- exception handling;
- interrupt-priority configuration;
- a scheduler timer;
- a memory map;
- optional memory-protection support;
- board-specific console integration.

The long-term objective is to support additional MCU families and processor
architectures while reusing the generic kernel services.

## 5. Release criteria

A public release may be considered after:

- synchronization mechanisms are implemented;
- the public API is sufficiently stable;
- timing and concurrency edge cases are validated;
- on-target test coverage is expanded;
- known critical faults are resolved;
- documentation is complete enough for external users;
- at least one additional platform port has been evaluated.

Until these conditions are met, TinyRTOS should be considered an experimental
educational kernel under active development.
