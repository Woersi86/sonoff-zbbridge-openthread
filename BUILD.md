# RCP build — reproducibility notes

## Upstream versions used in the tested setup

- Repository: https://github.com/NabuCasa/silabs-firmware-builder
- Pinned source commit: `b5b4abc5f688a9fc9e2ada6a2550add72fc0c235`
- Board-specific manifest on the original build machine: `manifests/custom/zbbridge_openthread_rcp.yaml`
- SDK: `simplicity_sdk:2026.6.1`
- Toolchain: `14.2.1.20241119`
- Base project: `src/openthread_rcp`
- UART: 115200 baud, no hardware flow control, `USART0` with PB1 TX and PB0 RX
- HFXO: 38.4 MHz, CTUNE 140 (tested manifest values)
- OpenThread NCP TX buffer: 4096; MLE max children: 64
- Watchdog extension from the Nabu Casa builder

## Referenced upstream SDK patches

The tested manifest refers to these files already versioned in the upstream Nabu Casa firmware builder:

- `src/openthread_rcp/sdk_patches/disable_gp_rx_filter.patch`
- `src/openthread_rcp/sdk_patches/uart_tx_drop_on_timeout.patch`
- `src/openthread_rcp/sdk_patches/uart_tx_bounded_wait_usart.patch`

They must **not** be presented as independently authored patches by this project.

## Rebuilding from the documented sources

The **exact manifest text exported from the working build host** is included in this repository at [`manifests/zbbridge_openthread_rcp.yaml`](manifests/zbbridge_openthread_rcp.yaml). It is copied verbatim, not reconstructed from screenshots. You need Docker and Git; while this repository is private, cloning it also requires GitHub read access.

The following Linux commands reflect the documented builder invocation. **They have not yet been independently verified by a clean rebuild from a fresh checkout.** Do not treat generated images as tested or safe to flash merely because the build completes.

```bash
# Run from a directory where you want both repositories checked out.
git clone https://github.com/Woersi86/sonoff-zbbridge-openthread.git
git clone https://github.com/NabuCasa/silabs-firmware-builder.git
git -C silabs-firmware-builder checkout b5b4abc5f688a9fc9e2ada6a2550add72fc0c235

mkdir -p silabs-firmware-builder/manifests/custom
cp sonoff-zbbridge-openthread/manifests/zbbridge_openthread_rcp.yaml \
   silabs-firmware-builder/manifests/custom/zbbridge_openthread_rcp.yaml

cd silabs-firmware-builder
# Check that the copied manifest exactly matches the source file.
cmp ../sonoff-zbbridge-openthread/manifests/zbbridge_openthread_rcp.yaml \
    manifests/custom/zbbridge_openthread_rcp.yaml

mkdir -p artifacts
docker run --rm \
  -v "$(pwd):/repo" -w /repo \
  ghcr.io/nabucasa/silabs-firmware-builder \
  --manifest manifests/custom/zbbridge_openthread_rcp.yaml \
  --output hex --output gbl --output-dir artifacts --no-clean-build-dir
```

The manifest references three SDK patches already provided by the pinned Nabu Casa builder. This project does not redistribute those patches or any SDK, bootloader or compiled firmware. The Docker image still requires digest pinning, and the complete build and flash procedure must be independently validated before treating this repository as a reproducible installation guide or providing precompiled firmware.

**Build-image reproducibility still needs checking:** the Docker image should be pinned to the exact digest used during the successful build, not only its mutable tag.

Do **not** commit `artifacts/`, `_build/`, vendor SDK files or build logs without review.
