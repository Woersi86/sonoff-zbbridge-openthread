# Pre-publication checklist

- [x] Identify original square Sonoff ZBBridge SM-011 / EFR32MG21 target.
- [x] Record Nabu Casa builder commit `b5b4abc5f688a9fc9e2ada6a2550add72fc0c235`.
- [x] Record Moxnatiy bootloader project commit `b6d422799eb928083c8dedf1d247dcdb3823fb31`.
- [x] Identify three RCP SDK patches as upstream-tracked files.
- [x] Document one successful Matter-over-Thread pairing and sensor OTA update.
- [x] Copy the **exact working** board-specific manifest to `manifests/zbbridge_openthread_rcp.yaml`, preserving the text exported from the original build host. A clean rebuild remains outstanding.
- [ ] Confirm precise OTBR/Tasmota settings and safe command examples from the running system.
- [ ] Audit all example logs and screenshots for private data and device/network secrets.
- [ ] Validate an end-to-end build from a clean checkout with a pinned Docker image digest.
- [ ] Independently verify the full SWD flashing and recovery procedure; explicitly identify irreversible steps.
- [ ] Confirm third-party license obligations for each distributed component.
- [ ] Choose a license for the author's own work and add appropriate `LICENSE` file.
- [ ] Decide whether author and contact details are to be public.
- [ ] Keep all third-party firmware binaries out of the first release unless redistribution rights are established.
- [ ] Perform a final peer review before making a GitHub repository public.
