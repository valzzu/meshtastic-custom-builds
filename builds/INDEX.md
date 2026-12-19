# Meshtastic Custom Firmware Builds Index

> **Last Pipeline Sync:** `2026-12-19 01:19:01 UTC`  
> **Active Release Folders:** `alpha-v2.8.3.65961e2`, `beta-v2.7.26.54e0d8d`

This directory contains automated, overlay-patched firmware binaries compiled by the CI/CD pipeline.
Outdated release directories not matching active retention rules are automatically pruned.

---

## Available Firmware Builds

| Channel | Tag | Type | Variant | Target PIO Env | Applied PRs | Local Patches | Artifacts |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ALPHA** | [`v2.8.3.65961e2`](https://github.com/meshtastic/firmware/releases/tag/v2.8.3.65961e2) | [`pr-12663 - KeiMesh`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh/README.md) | **keimesh** | `keimesh` | _None_ | _None_ | [`keimesh/`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh/keimesh/)<br>[`firmware-keimesh-2.8.4.0297928-ota.zip`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh/keimesh/firmware-keimesh-2.8.4.0297928-ota.zip)<br>[`firmware-keimesh-2.8.4.0297928.hex`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh/keimesh/firmware-keimesh-2.8.4.0297928.hex)<br>[`firmware-keimesh-2.8.4.0297928.uf2`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh/keimesh/firmware-keimesh-2.8.4.0297928.uf2) |
| **ALPHA** | [`v2.8.3.65961e2`](https://github.com/meshtastic/firmware/releases/tag/v2.8.3.65961e2) | [`pr-12663 - KeiMesh + Rebroadcast SNR`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh%20%2B%20Rebroadcast%20SNR/README.md) | **keimesh** | `keimesh` | _None_ | `rebroadcast-snr-notification.patch` | [`keimesh/`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh%20%2B%20Rebroadcast%20SNR/keimesh/)<br>[`firmware-keimesh-2.8.4.0297928-ota.zip`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh%20%2B%20Rebroadcast%20SNR/keimesh/firmware-keimesh-2.8.4.0297928-ota.zip)<br>[`firmware-keimesh-2.8.4.0297928.hex`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh%20%2B%20Rebroadcast%20SNR/keimesh/firmware-keimesh-2.8.4.0297928.hex)<br>[`firmware-keimesh-2.8.4.0297928.uf2`](alpha-v2.8.3.65961e2/pr-12663%20-%20KeiMesh%20%2B%20Rebroadcast%20SNR/keimesh/firmware-keimesh-2.8.4.0297928.uf2) |

---

### Detailed Build Manifest Information

Each variant directory includes a `build-manifest.json` file documenting the exact upstream git commit SHA, build timestamp, and applied modifications for provenance and reproducibility.
