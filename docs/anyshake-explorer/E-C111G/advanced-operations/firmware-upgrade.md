---
sidebar_position: 1
title: Firmware Upgrade
slug: firmware-upgrade
---

The E-C111G and E-C121G use the same upgrade procedure. Download a prebuilt application from the [Explorer releases](https://github.com/anyshake/explorer/releases/latest). Match **both the PCB revision and the GNSS module** using the release notes; the enclosure model alone does not identify the right image.

## Choose an upgrade path

| What is installed?                           | What to do                                                                                                              |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Explorer bootloader and matching application | Use the serial update below. No need to open the enclosure.                                                             |
| No Explorer bootloader                       | Install it once with an ST-Link for future serial updates, or flash a standalone application with an ST-Link each time. |

Devices shipped before the end of 2026 did not come with the Explorer bootloader preinstalled. If unsure whether one has since been installed, stop Observer and run `dfu-tool -port PORT -check`. This checks bootloader communication without writing an image.

## Install with an ST-Link

Power off the Explorer before wiring. On the PCB's J5 header connect GND to GND, SWCLK to CLK and SWDIO to DIO. Power the Explorer from its normal supply, then connect the programmer to your computer. SWD is **not electrically isolated**.

![ST-Link wiring](img/firmware-upgrade/stlink-wiring.webp)

Use `st-flash` or STM32CubeProgrammer in **ST-LINK / SWD** mode. Each file has a specific address:

| Installation                     | Image                                                | Flash address |
| -------------------------------- | ---------------------------------------------------- | ------------- |
| Bootloader, step 1               | `bootloader_E-C1x1G.bin`                             | `0x08000000`  |
| Bootloader, step 2               | Matching application **ending in** `_bootloader.bin` | `0x08001000`  |
| Standalone, instead of steps 1–2 | Matching application **without** `_bootloader`       | `0x08000000`  |

For example, run `st-flash --reset write FILE ADDRESS` for each applicable row, in order. Writing a standalone application removes any existing bootloader. See the [ST-Link flashing guide](https://github.com/anyshake/explorer/blob/master/docs/flashing-with-st-link.md) for programmer setup and recovery.

## Update over serial

1. Download `dfu-tool` for your OS and CPU from the same release. Stop Observer (including its background process) to free the serial port. Use a connection that can **send and receive**.
2. Run the tool with `-list` to identify the port. Leave the baud rate switches unchanged.
3. Pass the matching `_bootloader.bin` application, **not** the bootloader itself. For example, on Linux x86-64 (substitute your actual port and filename):

    ```sh
    chmod +x dfu-tool_linux_amd64
    ./dfu-tool_linux_amd64 -port /dev/ttyUSB0 current_E-C1x1G_gnss_allystar_tau1114_bootloader.bin
    ```

4. The tool detects the baud rate, enters the bootloader, writes and verifies the application, then starts it. Restart Observer and confirm waveform reception.

If an update is interrupted, the bootloader will not start an incomplete image. Retry; if the application no longer responds, add `-no-enter` and power-cycle while the tool waits. See the [bootloader guide](https://github.com/anyshake/explorer/blob/master/docs/bootloader-guide.md) for Windows and macOS examples.

## Build from source (optional)

In `firmware/platformio.ini`, set `GNSS_MODEL` and `HARDWARE_REV` for your board. From `firmware/`, run `pio run -e genericSTM32F103C8_bootloader` for a bootloader application or `pio run -e genericSTM32F103C8_standalone` for standalone (the default). Use `.pio/build/<environment>/firmware.bin` with the corresponding procedure above. The [firmware README](https://github.com/anyshake/explorer/blob/master/firmware/README.md) lists the supported modules and build environments.
