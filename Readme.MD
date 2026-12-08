OpenEPT is an open-source hardware and software platform designed to help engineers measure, analyze, and optimize energy consumption in battery-powered embedded systems. Unlike conventional power analyzers that offer limited functionality and rely on proprietary software, OpenEPT combines energy profiling, programmable load emulation, and battery characterization in a single, fully open-source ecosystem. Its open architecture allows developers to easily extend its capabilities, customize its functionality, and integrate it into automated testing and measurement workflows.

[![Properties](Documentation/img/logo.png)](https://openept.net)

Official [youtube](https://www.youtube.com/playlist?list=PLTG-EoxvlLos_3Sex3R0yfDCwpDYyRSOo) channel

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/M4M51XTW8X)

---

# Content

- [Features](#features)
- [Charger Board](#charger-board)
- [Import and build project](#import-and-build-project)
- [Contributor guide](#contributor-guide)
- [Documentation](#documentation)
- [Acknowledgments](#acknowledgments)

---

# Features

The OpenEPT Charger is being developed as an extension of the OpenEPT hardware platform, providing dedicated battery-charging functionality and integration with the Energy Profiler Probe.

The Charger board is designed to operate together with the Energy Profiler Probe through the dedicated charger interface available on the latest EPP hardware revision.

## Single-Cell Battery Charger

![OpenEPT Single-Cell Battery Charger](Documentation/img/openept-charger-board-top-view-on-orange-backdrop.png)

* Programmable charging of single-cell lithium batteries at up to 1 A
* Programmable termination voltage (3.65 to 4.6 V) and termination current (5, 10, or 20% of charge current)
* Standalone operation, or automated charge/discharge cycles together with the EPP
* Dimensions: 54 x 52 x 15 mm (2.13 x 2.05 x 0.59 in)
* Weight: ~16 g (0.56 oz)

> **Note:** The Charger hardware and firmware are currently under development. Additional features, hardware documentation, firmware instructions, and board specifications will be added as development progresses.

---

# Charger Board

The OpenEPT Charger board provides the hardware platform for adding controlled battery charging to the OpenEPT ecosystem. Together with the Energy Profiler Probe, it is intended to enable experiments that combine battery charging, controlled discharge, battery characterization, and energy profiling within the same platform.

The first revision of the Charger board is currently under development.

![OpenEPT Charger Board](Documentation/img/charger-fview.png)

*OpenEPT Charger board.*

### Connectors

The main external connections and interfaces of the Charger board are listed below.

| PCB Label | Interface | Description |
|-----------|-----------|-------------|
| **USB-C** | USB (data only) | USB-C connector used for data communication with the host computer only; it does not power the board. |
| **SWD** (`GND`, `SWCLK`, `SWD`, `SWO`, `BOOT0`, `NRST`, `3V3`) | Debug / programming | Serial-wire debug header used to flash and debug the on-board MCU. |
| **J3** | EPP charger interface | Interface used to connect the Charger to the Energy Profiler Probe for combined charge and discharge operation. |
| **XT30** | Battery | XT30 connector for the single-cell battery being charged. |
| **5 V power jack** | Power supply (5 V) | Barrel connector providing the 5 V supply that powers the Charger board. |

---

# Import and build project

The Charger firmware uses a **CMake** build system together with the **GNU Arm Embedded** toolchain (`arm-none-eabi-gcc`). The CMake project is located in `Source` and can be built either directly from the command line or by importing it into STM32CubeIDE. The target MCU is the **STM32L476RG** (Cortex-M4F).

The firmware version (`FW_VERSION`) is a **mandatory** build parameter. It is supplied by the CMake presets (and can be overridden on the command line) and is propagated into the generated `version.h` header, which the firmware reports through its `FW_VER` parameter.

## Build from binary

### Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| CMake | ≥ 3.22 | |
| GNU Arm Embedded (`arm-none-eabi-gcc`) | **≥ 13** (14.x recommended) | GCC ≤ 12 is not supported. The toolchain bundled with STM32CubeIDE works. |
| GNU Make *(default)* or Ninja | — | Build driver; `make` is preinstalled on most Linux systems. |

The `arm-none-eabi-gcc` toolchain must be on your `PATH`. If you use the copy bundled with STM32CubeIDE, it is located under:

```
<STM32CubeIDE>/plugins/com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.<version>/tools/bin
```

### Configure and build

From the firmware root (`Source`):

```bash
cmake --preset Debug          # or: cmake --preset Release
cmake --build --preset Debug
```

To override the firmware version (e.g. for a release build):

```bash
cmake --preset Release -DFW_VERSION=2.0.1
cmake --build --preset Release
```

> The default firmware version is configured in `Source/CMakePresets.json`.

### Output files

After a successful build, the artifacts are placed in `Source/build/<Debug|Release>/`:

| File | Description |
|------|-------------|
| `Charger.elf` / `.bin` / `.hex` / `.map` | Charger firmware image |
| `generated/version.h` | Auto-generated version header |

## Import and build inside STM32CubeIDE

STM32CubeIDE (2.x or newer, providing the native **STM32 CMake Project** importer) can build the project directly. It bundles a compatible CMake, build driver, and `arm-none-eabi-gcc`, so no additional tools are required.

### Step 1: Install STM32CubeIDE

Download the latest version from [this link](https://www.st.com/en/development-tools/stm32cubeide.html) and install it following the standard STMicroelectronics instructions.

### Step 2: Import the CMake project

1. In STM32CubeIDE, open **File → Import…**.
2. Select **STM32 Project → STM32 CMake Project**, then click **Next**.
3. For the project location, browse to **`Source`** (the folder that contains `CMakeLists.txt` and `CMakePresets.json`).
4. Select the **Debug** (or **Release**) preset and finish the wizard.

### Step 3: Build

Right-click the imported project and choose **Build Project** (or use the hammer icon). The resulting `Charger.elf`, `.bin`, and `.hex` files appear under `build/Debug/` (or `build/Release/`).

### Step 4: Run and debug

Create an **STM32 C/C++ Application** debug configuration, set the **C/C++ Application** field to `build/Debug/Charger.elf`, select your ST-LINK, and start the session to flash and debug the board.

---

# Contributor guide

## Step 1:  Fork the Repository

To start contributing, fork the main repository to your own GitHub account:

1. Navigate to the repository you want to contribute to.
2. Click the **Fork** button in the upper-right corner. *(This is an example for `OpenEPT/FEPLib` repo.)*
![Fork](Documentation/img/fork.png)
3. This will create a copy of the repository under your GitHub account.

## Step 2: Clone the Forked Repository

Once the repository is forked, clone it to your local machine:

```bash
# Replace <your-username> with your GitHub username
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

## Step 3: Create a New Branch

Before making changes, create a new branch based on the type of contribution:
- For new features, name the branch `feature/<name>`.
- For bug fixes, name the branch `bug/<name>`.

To create a branch:

```bash
# Replace <branch-name> with your branch name
# Example for a feature: feature/apard32690_lib
# Example for a bug fix: bug/fix_esp12e_lib
git checkout -b <branch-name>
```
## Step 4: Make your changes

Make the necessary changes to your branch. Test thoroughly to ensure your contribution does not introduce new issues.

Before any changes, please read developer [Documentation](#documentation)

## Step 5: Commit your changes

Once your changes are ready, stage and commit them:

```bash
git add .
# Write a descriptive commit message
git commit -m "Description of the changes made"
```
## Step 6: Push Your Changes to Your Fork

Push the changes to your forked repository:

```bash
# Push the branch to your fork
git push origin <branch-name>
```
## Step 7: Create a Pull Request
1. Navigate to your forked repository on GitHub.
2. Switch to the branch you just pushed.
3. Click the **Compare & pull request** button.
![PullRequest](Documentation/img/pull-request.png)
4. Ensure the base repository is set to the main/master repository and the base branch is `main
5. Provide a descriptive title and detailed description for your pull request.
6. Add appropriate reviewers
7. Submit the pull request.

## Step 8: Collaborate on the Review Process

Once the pull request is submitted:
1. Wait for project maintainers to review your changes.
2. Address any feedback provided by making additional commits to your branch.
3. Once approved, the maintainers will merge your changes.

## Step 9: Sync with the Main Repository

After your changes are merged, keep your fork updated with the main repository to avoid conflicts:
```bash
git remote add upstream https://github.com/<original-owner>/<repository-name>.git
git fetch upstream
git checkout main
git merge upstream/main
```
---

# Documentation

For detailed developer instructions and additional OpenEPT materials, please see the [Materials](https://www.openept.net/pages/materials) section on the official project website.

---

# Acknowledgments

[![NLNet](https://nlnet.nl/image/logo_nlnet.svg)](https://nlnet.nl/)
