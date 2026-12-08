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

## Draft build commands (not independently re-run for this package)

```bash
git clone https://github.com/NabuCasa/silabs-firmware-builder.git
cd silabs-firmware-builder
git checkout b5b4abc5f688a9fc9e2ada6a2550add72fc0c235

# TODO: Copy and review the original board-specific manifest into:
# manifests/custom/zbbridge_openthread_rcp.yaml

mkdir -p artifacts
docker run --rm \
  -v "$(pwd):/repo" -w /repo \
  ghcr.io/nabucasa/silabs-firmware-builder \
  --manifest manifests/custom/zbbridge_openthread_rcp.yaml \
  --output hex --output gbl --output-dir artifacts --no-clean-build-dir
```

**Build-image reproducibility still needs checking:** the Docker image should be pinned to the exact digest used during the successful build, not only its mutable tag.

Do **not** commit `artifacts/`, `_build/`, vendor SDK files or build logs without review.
