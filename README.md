# Sonoff ZBBridge SM-011 → OpenThread RCP (experimental)

**Unofficial community experiment. Not affiliated with Sonoff, Silicon Labs, Nabu Casa, or Home Assistant.**

> **Public experimental preview — community feedback wanted.** A working prototype and its exact board-specific build manifest are documented here. This is **not** a validated end-to-end flashing tutorial, a supported migration path, or a recommendation to erase a production device. No precompiled firmware or third-party bootloader images are distributed.

This project documents converting the **original, square Sonoff ZBBridge (SM-011)** from a Zigbee bridge into an **OpenThread Radio Co-Processor (RCP)** for Home Assistant's OpenThread Border Router (OTBR).

The ESP8266 runs Tasmota and forwards the EFR32MG21's UART over TCP; the EFR32MG21 runs an OpenThread RCP firmware built using Nabu Casa's firmware builder and Silicon Labs Simplicity SDK. The radio remains an RCP: the Border Router logic runs in Home Assistant, not inside the ZBBridge.

> [!WARNING]
> **Experimental and potentially destructive.** The initial EFR32 SWD operation may require a device erase that destroys the stock firmware, security material and network information. Do not attempt this on hardware you cannot afford to lose. Confirm the exact board revision, verify wiring and maintain your own independent backup. These instructions are not a supported migration path.

## Tested hardware and software

| Item | Tested setup |
| --- | --- |
| Device | Original Sonoff ZBBridge SM-011 (not ZBBridge-P/Pro) |
| Radio | EFR32MG21A020F768IM32 |
| ESP firmware | Tasmota, `tasmota-zbbridge` special build (tested in this setup: 15.4.0.2) |
| UART | USART0, PB1 TX / PB0 RX, 115200 baud, no hardware flow control |
| Transport | Tasmota UART-to-TCP on port 8888 |
| RCP | OpenThread RCP, based on Simplicity SDK 2026.6.1 |
| Firmware builder | [NabuCasa/silabs-firmware-builder](https://github.com/NabuCasa/silabs-firmware-builder), commit `b5b4abc5f688a9fc9e2ada6a2550add72fc0c235` |
| Bootloader reference | [Moxnatiy/SonoffZB-bridge-custom](https://github.com/Moxnatiy/SonoffZB-bridge-custom), commit `b6d422799eb928083c8dedf1d247dcdb3823fb31` |
| Home Assistant | Official OpenThread Border Router app using a TCP UART endpoint |

## Test results so far

- Matter-over-Thread commissioning of an IKEA TIMMERFLOTTE temperature/humidity sensor succeeded.
- Temperature and humidity readings reached Home Assistant over this bridge.
- The sensor successfully installed an OTA firmware update from 1.0.21 to 1.2.2 while connected through the bridge.
- **Known limitation:** Occasional `radio tx timeout` / `RCP failure detected` messages have occurred. Automatic RCP recovery was observed, but long-term stability is **not yet proven**.
- These are observations from **one experimental installation**, not product certification or a general reliability guarantee.

See [Known issues](KNOWN_ISSUES.md) for limitations.

## Architecture

```text
Home Assistant / OTBR
        |
   TCP over LAN/Wi-Fi
        |
  ESP8266 + Tasmota
  (TCP port 8888)
        |
  UART 115200, no RTS/CTS
        |
  EFR32MG21 / OpenThread RCP
        |
  IEEE 802.15.4 / Thread
        |
  Matter-over-Thread devices
```

## Reproducing the build

The project is intentionally designed to **avoid redistributing third-party SDK files or firmware binaries**. The build uses the upstream Nabu Casa builder and a board-specific manifest maintained separately.

See [Building](BUILD.md) and the [board-specific OpenThread RCP manifest](manifests/zbbridge_openthread_rcp.yaml). The manifest was copied verbatim from the original build-host export. A clean rebuild using the documented steps, Docker image digest verification and independent flashing review are **still pending**.

## Setting up Tasmota and OTBR

See [Configuration notes](CONFIGURATION.md). In particular, keep the production Zigbee network separate from this experimental Thread radio.

## Flashing and safety

See [Flashing and recovery notes](FLASHING.md). The SWD security-erase and first-flash procedure needs a separately validated, reproducible guide before a public release.

## Third-party licenses and attribution

See [Third-party notices](THIRD_PARTY.md). No Silicon Labs SDK, bootloader HEX/GBL image, Tasmota firmware binary, private flash dump, or third-party patch is included in this draft.

## How to contribute

Community feedback is welcome. Please [open an issue](https://github.com/Woersi86/sonoff-zbbridge-openthread/issues/new) or propose a pull request, especially on:

- **RCP stability:** investigate sporadic `radio tx timeout` / `RCP failure detected` messages, possible UART/TCP timing issues, and recovery behavior. See [Known issues](KNOWN_ISSUES.md).
- **Build reproducibility:** independently rebuild the RCP using the pinned upstream commit, our [manifest](manifests/zbbridge_openthread_rcp.yaml), and a recorded Docker image digest. See [Building](BUILD.md).
- **Flashing and hardware review:** independently check the SM-011 hardware assumptions, SWD wiring, bootloader/application memory layout, erase implications, and a safe recovery strategy. See [Flashing notes](FLASHING.md).

When reporting a problem, include the hardware revision, relevant software versions, exact reproduction steps, and short **redacted** logs. Do not include private IP addresses, serial numbers, Thread datasets/keys, Matter credentials, access tokens, or unreviewed firmware dumps. Describe results separately as *observed*, *hypothesized*, or *not yet tested*. Technical corrections and independent validation are especially welcome.

## License and attribution

Copyright 2026 **Woersi86** for original materials to the extent rights are held. Except where otherwise noted, original project documentation and the board-specific manifest in this repository are offered under the [Apache License 2.0](LICENSE). **Third-party software and firmware are not relicensed**; see [Third-party notices](THIRD_PARTY.md). Their own license terms and permissions continue to apply.

Project documentation was prepared with AI assistance. The reported hardware setup and functional observations came from a real installation; the full build/flash instructions have **not** been independently reproduced end-to-end.

## Release status

**Public experimental preview — feedback welcome.** One installation has demonstrated Matter-over-Thread pairing and an OTA update, but long-term reliability and independent reproducibility remain unverified. No compiled firmware or bootloader images are provided. See the [release checklist](RELEASE_CHECKLIST.md).
