# Sonoff ZBBridge SM-011 → OpenThread RCP (experimental)

**Unofficial community experiment. Not affiliated with Sonoff, Silicon Labs, Nabu Casa, or Home Assistant.**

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

## Release status

**Documentation draft only — not ready for a public release.** See [Release checklist](RELEASE_CHECKLIST.md).
