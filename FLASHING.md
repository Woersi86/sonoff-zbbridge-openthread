# Flashing and recovery — important safety notes

**Status: guide not yet validated for public reproduction.**

The tested build used SWD for the initial EFR32 firmware installation. A custom Gecko Bootloader 3.2.0 from the project below was used as a reference:

- https://github.com/Moxnatiy/SonoffZB-bridge-custom
- Source revision `b6d422799eb928083c8dedf1d247dcdb3823fb31`
- The upstream project contains `efr32/prebuilt/zbbridge_bootloader_3.2.0.hex` and `.gbl` and the manifest `efr32/manifests/zbbridge_bootloader.yaml`.

That bootloader manifest uses `simplicity_sdk:2026.6.1`, UART USART0 PB1/PB0 at 115200 and a `xmodem-erase-nvm.patch`. Its ESPHome stream-server mention refers to an **upstream alternative**, not to this project's Tasmota UART-to-TCP port.

## Before attempting an initial flash

1. Identify the exact model and PCB revision. **SM-011 only** is documented; a ZBBridge-P/Pro is not assumed to be compatible.
2. Verify target wiring, logic voltage, isolation, SWDIO/SWCLK, grounding and power method for your own adapter and board.
3. Have a complete, verified firmware backup and a recovery plan, if the chip permits it. A security/device erase can permanently destroy data that cannot be reconstructed.
4. Check whether your target is locked. Do not execute device-erase commands inadvertently.
5. Independently validate the flash addresses and whether the bootloader, application and NVM3 regions overlap. Do not blindly reuse offsets from another firmware layout.
6. Do not flash a working production router purely for experimentation.

This draft intentionally omits destructive erase and programming commands pending a reviewed end-to-end flashing procedure. **The bundled package does not contain any bootloader or RCP image.**
