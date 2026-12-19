# PR Build: pr-12663 - KeiMesh + Rebroadcast SNR

> **Target Release:** `alpha-v2.8.3.65961e2`  
> **Generated:** `2026-12-19 11:35:24 UTC`  
> **Profile Summary:** KeiMesh (PR #12663) + forward overheard rebroadcasts of our own packets to the phone  

---

## Upstream Pull Request Details

### [PR #12663: Add KeiMesh I2C keypad and KeiMesh variant](https://github.com/meshtastic/firmware/pull/12663)
* **Author:** [@valzzu](https://github.com/valzzu)
* **PR Link:** https://github.com/meshtastic/firmware/pull/12663

#### Description

Adds support for the KeiMesh I2C keypad and a KeiMesh board variant.

### KeiMesh I2C keypad
- 4x3 phone-style keypad driven by a CH32V003 at I2C address `0x5E`.
- The keypad does its own scanning and multi-tap, and queues CardKB-style key codes in a FIFO: count at register `0x02`, codes at register `0x03`.
- `ScanI2CTwoWire` confirms the device by reading ID register `0x00 == 'K'` (new `KEIMESHKB` device type).
- `kbI2cBase` maps the codes to InputBroker events and polls every 50 ms so multi-tap cycling stays responsive.

### KeiMesh variant (`env:keimesh`, `variants/nrf52840/diy/keimesh`)
- Pro Micro nRF52840 with an Elecrow LR1262 (SX1262, DIO2 RF switch, 1.8 V DIO3 TCXO, RXEN on P0.17).
- SH1106 OLED driven with `USE_SH1106`. `USE_OLED` auto-detection sometimes probes this panel as an SSD1306 and leaves most of the screen unwritten.
- KeiMesh keypad on P1.04/P0.11, buzzer on P1.00.
- WS-003CB scroll wheel used as a two-way rocker (`UpDownInterruptImpl1`): P1.01 CCW/up, P1.07 CW/down, P1.02 push. P1.02 is also the deep-sleep wake pin. The wheel has separate CW/CCW contacts rather than quadrature, so `QuadratureEncoder` does not apply.
- No GPS.
- Builds as `PRIVATE_HW` (hw model 255).

`pio run -e keimesh` builds.

## 🤝 Attestations

- [x] I have tested that my proposed changes behave as described.
- [x] I have tested that my proposed changes do not cause any obvious regressions on the following devices:
  - [x] KeiMesh

<!-- This is an auto-generated comment: release notes by coderabbit.ai -->

<!-- coderabbit-ai-generated:v1 -->

## Summary by CodeRabbit

* **New Features**
  * Added support for KeiMesh I²C keyboards, including automatic detection and key input handling.
  * Added a KeiMesh nRF52840 Pro Micro board variant with its hardware configuration and build support.

<!-- end of auto-generated comment: release notes by coderabbit.ai -->

---

## Included Board Variants

| Variant | Files Available |
| :--- | :--- |
| [`keimesh/`](keimesh/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-keimesh-2.8.4.0297928-ota.zip`, `firmware-keimesh-2.8.4.0297928.hex`, `firmware-keimesh-2.8.4.0297928.uf2` |
