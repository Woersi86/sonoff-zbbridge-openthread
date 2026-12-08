# Third-party components, provenance and redistribution review

This is a technical inventory, **not legal advice**. Third-party license obligations are not replaced by a license chosen for this project's own documentation and original work.

| Upstream | Purpose | Current disposition |
| --- | --- | --- |
| [NabuCasa/silabs-firmware-builder](https://github.com/NabuCasa/silabs-firmware-builder) | Firmware build framework; OpenThread base project and three referenced patches | Apache-2.0 upstream; use pinned upstream source instead of copying vendor components |
| [SiliconLabs/simplicity_sdk](https://github.com/SiliconLabs/simplicity_sdk) | SDK used to compile firmware | Default MSLA plus component-specific exceptions; distribution of images requires separate review |
| [openthread/openthread](https://github.com/openthread/openthread) | OpenThread stack | BSD-3-Clause: preserve applicable notices if redistributing source/binaries |
| [arendst/Tasmota](https://github.com/arendst/Tasmota) | ESP8266 UART/TCP bridge firmware | GPL-3.0; refer to official binaries/sources rather than rebundling |
| [Moxnatiy/SonoffZB-bridge-custom](https://github.com/Moxnatiy/SonoffZB-bridge-custom) | Reference custom Gecko Bootloader for SM-011 | No top-level LICENSE/COPYING/NOTICE found in locally checked Git tree; do not assume permission to redistribute upstream binaries |

## Pinned upstream revisions

- Nabu Casa builder: `b5b4abc5f688a9fc9e2ada6a2550add72fc0c235`
- Moxnatiy project: `b6d422799eb928083c8dedf1d247dcdb3823fb31`

## Files deliberately excluded from this documentation draft

- Compiled `.hex`, `.gbl`, `.bin` firmware or bootloader images
- The Silicon Labs SDK and toolchain
- Copies of Nabu Casa SDK patch files
- Private flash dumps, Thread credentials, Matter credentials or LAN-specific logs

## License for this repository's original materials

Copyright 2026 **Woersi86**, to the extent rights are held. Except where otherwise noted, the original project documentation and custom board-specific manifest are offered under the [Apache License, Version 2.0](LICENSE). Contributions are welcomed under the same license unless stated otherwise.

This license does **not** change the licenses of linked or referenced upstream repositories. It does not imply permission to redistribute the Silicon Labs SDK, third-party patches, prebuilt Gecko Bootloader images, or compiled third-party firmware.

## Outstanding legal questions

1. Does the exact Silicon Labs SDK component set permit redistribution of this compiled RCP build to arbitrary GitHub users? Check the applicable SDK version's license and any third-party notices.
2. May the prebuilt Moxnatiy bootloader image be redistributed by us? Absent a clear grant, **link to upstream only**.
3. For any future contributed or copied material, verify its provenance and compatible permissions before inclusion; do not assume Apache-2.0 grants rights to third-party content.
4. Recheck all license texts before any later binary release.
