# OpenEPT — Single-Cell Battery Charger Firmware

[![OpenEPT](Documentation/img/logo.png)](https://openept.net)

**Open-source STM32 firmware for programmable single-cell lithium battery charging, standalone operation, and integration with the Energy Profiler Probe.**

`STM32L476RG` · `Cortex-M4F` · `Programmable charging` · `EPP integration` · `CMake`

[Website](https://openept.net) · [Documentation](https://www.openept.net/pages/materials) · [Video tutorials](https://www.youtube.com/playlist?list=PLTG-EoxvlLos_3Sex3R0yfDCwpDYyRSOo) · [Support on Ko-fi](https://ko-fi.com/M4M51XTW8X)

![OpenEPT Charger Board](Documentation/img/charger-fview.png)

## Why OpenEPT Charger?

The **OpenEPT Single-Cell Battery Charger** extends the OpenEPT ecosystem with configurable battery charging. This repository contains firmware for the **STM32L476RG (Cortex-M4F)** microcontroller on the Charger board. The Charger is designed to operate independently or alongside the **Energy Profiler Probe (EPP)** through the dedicated charger interface on compatible EPP hardware.

Together, the two boards are intended to support repeatable charge/discharge experiments, battery characterization, and energy profiling within a single open-source hardware and software ecosystem. The open design gives developers a starting point for customizing charging behavior and integrating battery experiments into automated workflows.

> **Development status:** The supplied project documentation describes the Charger hardware and firmware as **under development**. Hardware details, supported functions, and procedures may change. Check the repository's latest releases and hardware documentation before using the board with a battery.

## At a glance

| Capability | Specification / implementation |
|---|---|
| Battery type | Single-cell lithium battery |
| Programmable charging current | Up to **1 A** |
| Termination voltage | Configurable from **3.65 to 4.6 V** |
| Termination current | Selectable at **5%, 10%, or 20%** of charge current |
| Operating modes | Standalone charging; intended coordinated operation with EPP |
| EPP integration | Dedicated Charger-to-EPP interface for combined charge/discharge workflows |
| MCU | **STM32L476RG**, Arm Cortex-M4F |
| Build system | **CMake**, GNU Arm Embedded GCC; STM32CubeIDE 2.x support |
| Board dimensions | **54 × 52 × 15 mm** |
| Board weight | Approximately **16 g** |

> **Safety:** Charging parameters must match the connected cell's manufacturer specifications. The supported voltage range is a configurability specification, **not** a recommendation to charge every lithium cell to 4.6 V. Use suitable battery protection and supervision, especially during experimental charging and discharge cycles.

## Contents

- [Quick start](#quick-start)
- [Firmware architecture](#firmware-architecture)
- [Repository structure](#repository-structure)
- [Configuration and firmware versioning](#configuration-and-firmware-versioning)
- [Build targets and outputs](#build-targets-and-outputs)
- [STM32CubeIDE workflow](#stm32cubeide-workflow)
- [Hardware overview](#hardware-overview)
- [Documentation and support](#documentation-and-support)
- [Contributing](#contributing)
- [Acknowledgments](#acknowledgments)

## Quick start

### Prerequisites

| Tool | Requirement |
|---|---|
| CMake | **3.22** or newer |
| GNU Arm Embedded GCC (`arm-none-eabi-gcc`) | **13** or newer; **14.x** recommended. GCC 12 and earlier are not supported. |
| Build driver | GNU Make (default) or Ninja with a compatible configuration |

Ensure `arm-none-eabi-gcc` is on your `PATH`. STM32CubeIDE includes a compatible toolchain; its executable directory is typically located under:

```text
<STM32CubeIDE>/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.<version>/tools/bin
```

From the repository root:

```bash
cd Source
cmake --preset Debug
cmake --build --preset Debug
```

For a release build:

```bash
cmake --preset Release
cmake --build --preset Release
```

The resulting firmware artifacts are written to `Source/build/Debug/` or `Source/build/Release/`.

> **Note:** These commands compile the firmware; they do not flash the board. See the [STM32CubeIDE workflow](#stm32cubeide-workflow) for programming and debugging.

## Firmware architecture

The firmware runs on the **STM32L476RG** microcontroller and provides the embedded control foundation for programmable charging and EPP-coordinated battery experiments. The diagram below is a **functional overview**, not a claim about the firmware's internal task or module structure.

```mermaid
flowchart TB
    HOST[Host / OpenEPT workflow]
    EPP[Energy Profiler Probe]
    USB[USB-C data interface]
    IF[EPP Charger interface]
    subgraph CHARGER[STM32L476RG Charger firmware]
      CONTROL[Charging control and configuration]
      MONITOR[Battery monitoring]
      OP[Standalone operation]
    end
    BAT[Single-cell lithium battery]
    PWR[5 V external power supply]
    HOST --- USB
    EPP --- IF
    USB --- CONTROL
    IF --- CONTROL
    CONTROL --- MONITOR
    CONTROL --- OP
    MONITOR --- BAT
    CONTROL --- BAT
    PWR --> CHARGER
```

*Conceptual block diagram based on the documented capabilities and interfaces. Exact firmware modules, communication protocols, and scheduling architecture should be documented once verified against the source code.*

### Main functions

| Function | Role |
|---|---|
| Charging control | Configures charging current and termination conditions |
| Battery monitoring | Supports observation of battery charging behavior |
| Standalone operation | Allows use of the Charger without a coordinated EPP cycle |
| EPP coordination | Enables intended combined charge/discharge workflows through the dedicated interface |
| Firmware version reporting | Exposes the firmware version through the `FW_VER` parameter |

## Repository structure

The CMake project is located in `Source/`:

```text
Source/
├── CMakeLists.txt       # CMake project entry point
├── CMakePresets.json    # Debug / Release configuration and version defaults
└── build/               # Generated build files and artifacts
    ├── Debug/
    └── Release/
```

*Only paths established by the supplied README are shown here. See the source tree for the MCU startup, application, and peripheral implementation files.*

## Configuration and firmware versioning

The firmware version, **`FW_VERSION`**, is a **required CMake configuration parameter**. It is supplied by `Source/CMakePresets.json` by default, can be overridden during configuration, and is propagated into the generated `version.h` header. The firmware exposes this version through the `FW_VER` parameter.

To specify a version for a release build:

```bash
cd Source
cmake --preset Release -DFW_VERSION=2.0.1
cmake --build --preset Release
```

The example version above is illustrative; use the actual release version when publishing binaries.

For charging settings, supported command interfaces, and calibration procedures, consult the current firmware source and [developer materials](https://www.openept.net/pages/materials). The supplied README does not establish specific configuration file paths or communication command formats.

## Build targets and outputs

The documented build produces the Charger firmware image.

| Artifact | Description |
|---|---|
| `Charger.elf` | Firmware executable and debugging symbols |
| `Charger.bin` | Raw firmware image |
| `Charger.hex` | Intel HEX firmware image |
| `Charger.map` | Linker memory map |
| `generated/version.h` | Generated firmware version header |

Output directory: `Source/build/<Debug|Release>/`.

## STM32CubeIDE workflow

STM32CubeIDE **2.x or newer** supports importing the CMake project directly.

1. Install [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html).
2. Clone this repository or download its ZIP archive.
3. In STM32CubeIDE, select **File → Import → STM32 Project → STM32 CMake Project**.
4. Select `Source/`, which contains `CMakeLists.txt` and `CMakePresets.json`.
5. Choose the **Debug** or **Release** preset and complete the import.
6. Use **Build Project** to generate the firmware artifacts.
7. To flash and debug, create an **STM32 C/C++ Application** debug configuration, set the application to `build/Debug/Charger.elf`, select the connected **ST-LINK**, and start debugging.

## Hardware overview

The Charger is designed for standalone charging or connection to the Energy Profiler Probe through the charger interface available on compatible EPP revisions.

![OpenEPT Charger Board](Documentation/img/charger-fview.png)

*OpenEPT Single-Cell Battery Charger board.*

### Connectors

| PCB label | Interface | Description |
|---|---|---|
| `USB-C` | USB data | Host data communication only; **does not power the board** |
| `SWD` | Debug / programming | Header with `GND`, `SWCLK`, `SWD`, `SWO`, `BOOT0`, `NRST`, `3V3` |
| `J3` | EPP charger interface | Connects the Charger to the Energy Profiler Probe |
| `XT30` | Battery | Connection for the single-cell battery being charged |
| `5 V power jack` | External supply | Barrel connector supplying **5 V** to the Charger |

### Board specifications

| Parameter | Value |
|---|---|
| Dimensions | **54 × 52 × 15 mm** (2.13 × 2.05 × 0.59 in) |
| Weight | Approximately **16 g** (0.56 oz) |
| Supported battery arrangement | Single cell |
| Charging current | Up to **1 A** |
| Configurable termination voltage | **3.65–4.6 V** |
| Configurable termination current | **5%, 10%, or 20%** of charging current |

## Documentation and support

- [OpenEPT project website](https://openept.net)
- [Developer materials and documentation](https://www.openept.net/pages/materials)
- [Official video playlist](https://www.youtube.com/playlist?list=PLTG-EoxvlLos_3Sex3R0yfDCwpDYyRSOo)
- [Support OpenEPT on Ko-fi](https://ko-fi.com/M4M51XTW8X)

Use GitHub Issues in this repository to report reproducible firmware problems or suggest improvements. Include the firmware version, board revision, reproduction steps, and relevant logs when available.

## Contributing

Contributions are welcome, including bug fixes, documentation improvements, charging-control enhancements, and automated battery-test workflows.

1. Fork the repository and create a focused branch (`feature/<name>` or `bug/<name>`).
2. Implement and test your change; document changes to charging parameters, safety behavior, or host interfaces.
3. Open a pull request describing the motivation, implementation, and validation performed.

Please consult the [developer documentation](https://www.openept.net/pages/materials) before changing charging or protection behavior.

## Acknowledgments

OpenEPT development has received support from [NLnet](https://nlnet.nl/).

[![NLnet](https://nlnet.nl/image/logo_nlnet.svg)](https://nlnet.nl/)

---

**OpenEPT** — Open hardware, open firmware, and open tools for energy-aware embedded development.
