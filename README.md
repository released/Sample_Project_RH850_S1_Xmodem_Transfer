# Sample_Project_RH850_S1_Xmodem_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

Independent RH850/F1KM-S1 Xmodem transfer project for EVM R7F701684/16MHz.

| Item | Configuration |
| --- | --- |
| Image role | Standalone Transfer; independent of paired Boot/App installation |
| UART/Xmodem data | RLIN31 TX P0_5,RX P0_4,115200/8-N-1 |
| Diagnostic Log | RLIN30 TX P0_2 / RX P0_3, 115200 8-N-1, on-board UART/USB via J14 |
| Data sink | RAM only; no Flash erase/program commands |

- `image_metadata_config.h` owns the MCU, Flash and image-format settings.
- `isp_transport_config.h` owns the selected data interface.
- Open `Sample_Project_RH850_S1_Xmodem_Transfer.mtpj` in CS+, select `DefaultBuild`, and run **Build** or **Rebuild**.
- The existing project hooks validate the sources and package `DefaultBuild/Sample_Project_RH850_S1_Xmodem_Transfer.hex`.
- After Smart Configurator Generate Code, retain the registered project sources and run CS+ **Rebuild** again.
- A failed Xmodem control-byte transmission cancels streaming without resetting the MCU.

## Hardware connection and image roles

- Data UART uses RLIN31 TX P0_5 and RX P0_4, crossed to the bridge UART at 115200, 8-N-1 with common ground.
- Disconnect the shared CAN/LPS branches. On BLDC Starter Kit V2, remove J21 3-4 and 5-6; their 10 kOhm pull-downs affect the UART pins during reset.
- Diagnostic UART0 uses RLIN30 P0_2/P0_3 through J14. It is independent of binary UART data.
- [RH850 wiring](https://released.github.io/slide_boot_loader_for_RH850/serial-device.html#rh850-uart-wiring) owns the complete board switch and pin table.
- [Xmodem operation](https://released.github.io/slide_simple_renesas_isp_tool/xmodem.html) owns Tool steps; [RH850 Xmodem](https://released.github.io/slide_boot_loader_for_RH850/xmodem-device.html#upgrade-rh850-xmodem) owns paired image settings and mechanisms.

Install only this project's standalone HEX. Transfer uses PING/ECHO, read-only counters and a CRC128 RAM sink; it does not erase/program Flash and needs no App BIN. The 960 KiB App limit belongs to the paired Boot/App contract.

```mermaid
flowchart TD
  accTitle: Standalone Xmodem Transfer
  accDescr: Foreground framed commands and CRC128 blocks are validated in RAM without Flash writes.
  A[hardware_init] --> B[loop and framed request]
  B --> C{Valid request?}
  C -->|No| B
  C -->|PING or ECHO or INFO| D[Send framed reply]
  C -->|Transfer stream| E[Validate blocks and RAM CRC32]
  E --> D
  D --> B
```

## User code entry

`custom_func.c` provides `hardware_init()` for initialization and `loop()` for
foreground service. Add application initialization and foreground work through
these callbacks, retaining the existing communication service calls.
The selected main/startup adapter owns entry and handoff. Generated peripheral
files remain under `src/`; retain the project's MTPJ source selection when using
Code Generator or Smart Configurator, then rebuild to validate the image and vectors.

## Project layout and standalone build

This project includes its own source files, configuration headers and build tools.
A sibling Boot, App or Transfer checkout is not required to compile it.
Keep the project directory name aligned with its `.mtpj` filename; remove a ZIP download suffix when necessary.
CS+ **Build / Rebuild** is the normal build entry. The registered pre/post-build hooks
run automatically with the installed CS+/CC-RH toolchain.

<details>
<summary>Optional command-line build for automation</summary>

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

This optional entry uses the same project and checks. Windows PowerShell remains
part of the existing hooks when building from CS+.

</details>

| Location | Responsibility |
| --- | --- |
| `custom_func.c` | Project initialization in `hardware_init()` and recurring work in `loop()`; runtime orchestration stays here |
| `hal/can` | CAN service, controller driver and CAN adapter, when used by this project |
| `hal/device` | Device, clock, peripheral and CPU handoff APIs |
| `hal/image` | Metadata parser/profile, image validation and software CRC |
| `hal/flash` | Flash access/geometry APIs, when required by the selected image |
| `hal/isp` | Update/Transfer protocol and transport processing APIs |
| Root configuration headers | Local MCU/Flash, handoff and communication contract |
| `tools` and root PowerShell helpers | Local metadata/IRQ generation and linked-image checks |
| `src` | Code Generator or Smart Configurator peripheral sources |

Only the sources registered in this project's CS+ configuration are linked.
Generated main/vector implementations must not become a second active entry.
Retain the `custom_func.c` callbacks and the selected startup adapter after code generation.

- Boot and App each carry local contracts. Keep MCU, Flash layout, image format, IRQ ABI, handoff and communication settings compatible when installing a pair.
- Edit App releases in `app_image_config.h` and `app_irq_handlers.h` in the App project. Rebuild the selected App to regenerate metadata, vectors, update BIN and timing BINs.
- An App-only build does not require Boot sources and does not rewrite Boot. Optional combined-image packaging may read validated Boot artifacts when available.

## Diagnostic text output

The project-local `retarget_config.h` selects the formatter at compile time:

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

Rebuild after changing the mode. Full is the default and supports C99 integer,
string/character, pointer, `f/F/e/E/g/G/a/A`, `n`, `hh/h/l/ll/j/z/t/L`, flags,
numeric/dynamic width and precision. Current retains the existing format subset,
finite rounding and attempted-character counts. Both retain streamed precision
and the project's finite UART0 wait; ISP data uses its independent interface.

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

Full uses fixed C locale and nearest/ties-to-even rounding. Its exact decimal
conversion does not delegate to the vendor `printf`. Double/long-double precision
follows the selected CC-RH `-Xdbl_size` setting (both types must match); extra
printed decimals do not add floating-point precision. `%lc`/`%ls` accept C-locale
ASCII wide characters; unrepresentable characters return a negative result.
Ordinary `%s` copies encoded bytes. `%p` uses hexadecimal `0x...`, including
`0x0` for null; pointer notation is implementation-defined by the C standard.

Full returns the count accepted by UART, or a negative result on format/count/
encoding errors or UART timeout. This is not receiver/wire acknowledgement.
`SendChar()` returns the accepted unsigned byte or -1 on its existing wait bound.
Current mode ignores the hook error and retains attempted-output counts.
Format in foreground code, not in an ISR or Flash P/E path.

Format examples and the mode table are described in the
[RH850 Log guide](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log).

## UART0 diagnostic console

- Open the separate diagnostic UART0 terminal at115200/8-N-1. Startup announces the firmware and console. UART1 remains binary-only.
- Valid framed ISP requests/replies print sequence, command, length and payload, eight hexadecimal bytes per CRLF row. CRC128 data blocks belong to the independent stream receiver rather than the framed trace.
- UART0 z/Z requests a normal MCU reset when the binary bus is idle and no stream/update/partial frame remains. The key is deferred during streaming; it does not request the Tool ENTER operation.
- Diagnostic output is bounded; text loss is reported without changing binary wire bytes or CRC acceptance.

## Role and startup flow

- Role: Transfer.
- [RH850 / Xmodem Boot/App flow and platform differences](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-xmodem).
- Transfer uses its own programmer HEX and has no Flash-update path.
- Boot and App must retain matching image and IRQ contracts.
