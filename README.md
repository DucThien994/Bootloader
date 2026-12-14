# STM32F411 UART Bootloader / Firmware Updater

Register-level firmware updater for the **STM32F411E-Discovery** (STM32F411VET6, Cortex-M4, 512 KB Flash, 128 KB SRAM). It receives a new firmware image over UART with DMA, checks it, and rewrites Flash from code running in SRAM, so no ST-Link/JTAG is needed to load an application.

The repository holds three STM32CubeIDE projects:

| Project | What it does |
| :--- | :--- |
| `firmware_bootloader` | Command interface over USART1; `update` receives a `.bin` and flashes it to `0x08000000` |
| `Firmware_01` | Test application: reads the on-board **I3G4250D** 3-axis gyroscope over SPI1 every 0.5 s (TIM1) and runs an LED chase (TIM2) |
| `Firmware_02` | Test application: reads the MCU's internal temperature sensor (ADC1_IN18) every 0.5 s (TIM2) |

All peripheral access (RCC, GPIO, USART, DMA, Flash, SPI, ADC, TIM, NVIC, SCB) is written directly against the registers in RM0383. The CubeIDE projects only provide startup code and the build setup.

## Update flow

```
 PC terminal                      firmware_bootloader (running from Flash)
 -----------                      ----------------------------------------
 "update"  ───────────────────►  disable interrupts, ask for image size
 "6704"    ───────────────────►  check 1 .. 48 KB
                                 DMA2 Stream 2 / Ch 4: USART1_RX ─► rx_buf (SRAM)
 raw .bin  ───────────────────►  wait for TCIF2 (aborts if the sender stops)
                                 check vector table:
                                   initial MSP inside SRAM
                                   Reset_Handler inside the image, Thumb bit set
                                 jump to flash_and_reset()   (runs from SRAM)
                                   erase only the sectors needed (0..3)
                                   program byte by byte at 0x08000000
                                   lock Flash, reset through SCB->AIRCR
                                 MCU restarts into the new firmware
```

Why the Flash routines run from SRAM: the STM32F411 has a single Flash bank, and the updater erases the sector it is executing from. `flash_unlock`, `flash_erase_sector`, `flash_program_byte` and `flash_and_reset` carry `__attribute__((section(".Function_in_Ram")))`. The linker script places that section in `.data`, so the startup code copies it to SRAM like initialized data. Interrupts stay disabled for the whole operation because the vector table in Flash is being erased.

## Flash layout

| Sector | Address | Size | Used by |
| :--- | :--- | :--- | :--- |
| 0 | `0x08000000` | 16 KB | bootloader, then replaced by the new image |
| 1 | `0x08004000` | 16 KB | image > 16 KB |
| 2 | `0x08008000` | 16 KB | image > 32 KB |
| 3 | `0x0800C000` | 16 KB | image > 48 KB (not reached, receive buffer is 48 KB) |
| 4-7 | `0x08010000` | 64 + 3 × 128 KB | unused |

The new firmware is linked at `0x08000000` (default CubeIDE linker script) and replaces the updater. This is a one-shot loader, not a resident bootloader.

## Hardware and wiring

| Signal | Pin | Note |
| :--- | :--- | :--- |
| USART1 TX | PB6 (AF7) | to the RX of a USB-UART adapter |
| USART1 RX | PB7 (AF7) | to the TX of the adapter |
| GND | GND | common ground |
| LEDs | PD12-PD15 | on-board |
| I3G4250D (Firmware_01) | PA5 SCK, PA6 MISO, PA7 MOSI, PE3 CS | on-board gyroscope |

UART: **115200 baud, 8N1**, HSI 16 MHz (`BRR = 0x8B`).

## Build

1. Open each folder in **STM32CubeIDE** (File → Import → Existing Projects into Workspace) and build. `Debug/` is regenerated on build and is not tracked.
2. Generate a raw binary for the applications: Project → Properties → C/C++ Build → Settings → MCU Post build outputs → **Convert to binary file (-O binary)**.
3. Flash `firmware_bootloader` once with ST-Link.

## Usage

1. Open a serial terminal at 115200 8N1 (minicom, PuTTY, Hercules...).
2. Commands: `led on`, `led off`, `update`.
3. Send `update`, then type the exact size of the `.bin` in bytes and press Enter.
4. When the board prints `Ready to send new firmware by uart...`, send the `.bin` as a **raw** file (no XMODEM).
5. The board validates the image, flashes it and resets into Firmware_01 or Firmware_02.

On Linux:

```bash
stat -c %s Firmware_02.bin                   # size to type after "update"
cat Firmware_02.bin > /dev/ttyUSB0           # send the raw file
```

Error handling:
- Size of 0 or above 48 KB: rejected, nothing is erased.
- Sender stops before the announced size: receive timeout, update aborted, Flash untouched.
- Invalid vector table (wrong file, wrong link address): rejected, Flash untouched.

## Limitations and next steps

- **No recovery on power loss.** If power drops between erase and programming, the board must be reflashed with ST-Link.
- **One-shot.** The image overwrites the updater, so a second update needs ST-Link. A resident design would keep the bootloader in sectors 0-1, link the application from `0x08008000`, set `SCB->VTOR` and the MSP before jumping, and check a CRC32 before each boot.
- Byte programming (`PSIZE = x8`) is simple but about 4× slower than word programming.
- Receive timeouts are loop counts (interrupts are off, so no SysTick): roughly 30-60 s for the first byte and 5-10 s between bytes at 16 MHz.
