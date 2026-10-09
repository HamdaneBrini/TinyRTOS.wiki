## Prerequisites

The following tools are required:

- CMake 3.22 or newer;
- Ninja;
- GNU Arm Embedded Toolchain;
- STM32CubeProgrammer, STM32CubeIDE, or OpenOCD;
- a NUCLEO-H533RE development board.

## Debug build

```sh
cmake --preset Debug
cmake --build --preset Debug
```

The generated firmware and memory map are placed in the debug build directory.

## Release build

```sh
cmake --preset Release
cmake --build --preset Release
```

Additional presets are available for size optimization and builds that retain
debug information.

## Test firmware

```sh
cmake --preset Test
cmake --build --preset Test
```

The test firmware must be flashed to the development board. Results are
reported through USART2 using the following serial configuration:

| Setting | Value |
| --- | --- |
| Baud rate | 115200 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | None |

Building the test firmware only verifies compilation and linking. Successful
on-target execution must also be confirmed through the serial output.

## Formatting and pre-commit checks

Python is used only for the pre-commit development workflow. Python packages and
the local environment are managed with `uv`.

```sh
uv sync
uv run pre-commit install
uv run pre-commit run --all-files
```

The project uses `clang-format` to maintain consistent C and C++ formatting.
