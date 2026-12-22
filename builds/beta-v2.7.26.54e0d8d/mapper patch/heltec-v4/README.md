# Custom Build: mapper patch

> **Target Release:** `beta-v2.7.26.54e0d8d`  
> **Generated:** `2026-12-22 06:42:30 UTC`  
> **Profile Summary:** Forward overheard rebroadcasts of our own packets to the phone (every release board)  

---

## Build Profile Summary

Forward overheard rebroadcasts of our own packets to the phone (every release board)

---

## Included Board Variants

| Variant | Files Available |
| :--- | :--- |
| [`WashTastic/`](WashTastic/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-WashTastic-2.7.26.54e0d8d-ota.zip`, `firmware-WashTastic-2.7.26.54e0d8d.hex`, `firmware-WashTastic-2.7.26.54e0d8d.uf2` |
| [`heltec-v3/`](heltec-v3/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-heltec-v3-2.7.26.54e0d8d.bin`, `firmware-heltec-v3-2.7.26.54e0d8d.factory.bin`, `littlefs-heltec-v3-2.7.26.54e0d8d.bin`, `mt-esp32s3-ota.bin` |
| [`heltec-v4/`](heltec-v4/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-heltec-v4-2.7.26.54e0d8d.bin`, `firmware-heltec-v4-2.7.26.54e0d8d.factory.bin`, `littlefs-heltec-v4-2.7.26.54e0d8d.bin`, `mt-esp32s3-ota.bin` |
| [`nrf52_promicro_diy_tcxo/`](nrf52_promicro_diy_tcxo/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-nrf52_promicro_diy_tcxo-2.7.26.54e0d8d-ota.zip`, `firmware-nrf52_promicro_diy_tcxo-2.7.26.54e0d8d.hex`, `firmware-nrf52_promicro_diy_tcxo-2.7.26.54e0d8d.uf2` |
| [`rak4631/`](rak4631/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-rak4631-2.7.26.54e0d8d-ota.zip`, `firmware-rak4631-2.7.26.54e0d8d.hex`, `firmware-rak4631-2.7.26.54e0d8d.uf2` |
| [`rak_wismeshtag/`](rak_wismeshtag/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-rak_wismeshtag-2.7.26.54e0d8d-ota.zip`, `firmware-rak_wismeshtag-2.7.26.54e0d8d.hex`, `firmware-rak_wismeshtag-2.7.26.54e0d8d.uf2` |
| [`seeed-xiao-s3/`](seeed-xiao-s3/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-seeed-xiao-s3-2.7.26.54e0d8d.bin`, `firmware-seeed-xiao-s3-2.7.26.54e0d8d.factory.bin`, `littlefs-seeed-xiao-s3-2.7.26.54e0d8d.bin`, `mt-esp32s3-ota.bin` |
| [`seeed_wio_tracker_L1/`](seeed_wio_tracker_L1/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-seeed_wio_tracker_L1-2.7.26.54e0d8d-ota.zip`, `firmware-seeed_wio_tracker_L1-2.7.26.54e0d8d.hex`, `firmware-seeed_wio_tracker_L1-2.7.26.54e0d8d.uf2` |
| [`seeed_xiao_nrf52840_kit/`](seeed_xiao_nrf52840_kit/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-seeed_xiao_nrf52840_kit-2.7.26.54e0d8d-ota.zip`, `firmware-seeed_xiao_nrf52840_kit-2.7.26.54e0d8d.hex`, `firmware-seeed_xiao_nrf52840_kit-2.7.26.54e0d8d.uf2` |
| [`seeed_xiao_nrf52840_kit_i2c/`](seeed_xiao_nrf52840_kit_i2c/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-seeed_xiao_nrf52840_kit_i2c-2.7.26.54e0d8d-ota.zip`, `firmware-seeed_xiao_nrf52840_kit_i2c-2.7.26.54e0d8d.hex`, `firmware-seeed_xiao_nrf52840_kit_i2c-2.7.26.54e0d8d.uf2` |
| [`t-deck-pro/`](t-deck-pro/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-t-deck-pro-2.7.26.54e0d8d.bin`, `firmware-t-deck-pro-2.7.26.54e0d8d.factory.bin`, `littlefs-t-deck-pro-2.7.26.54e0d8d.bin`, `mt-esp32s3-ota.bin` |
| [`t-deck-tft/`](t-deck-tft/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-t-deck-tft-2.7.26.54e0d8d.bin`, `firmware-t-deck-tft-2.7.26.54e0d8d.factory.bin`, `littlefs-t-deck-tft-2.7.26.54e0d8d.bin`, `mt-esp32s3-ota.bin` |
| [`tracker-t1000-e/`](tracker-t1000-e/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-tracker-t1000-e-2.7.26.54e0d8d-ota.zip`, `firmware-tracker-t1000-e-2.7.26.54e0d8d.hex`, `firmware-tracker-t1000-e-2.7.26.54e0d8d.uf2` |
| [`wio-tracker-wm1110/`](wio-tracker-wm1110/) | `device-install.bat`, `device-install.sh`, `device-update.bat`, `device-update.sh`, `firmware-wio-tracker-wm1110-2.7.26.54e0d8d-ota.zip`, `firmware-wio-tracker-wm1110-2.7.26.54e0d8d.hex`, `firmware-wio-tracker-wm1110-2.7.26.54e0d8d.uf2` |
