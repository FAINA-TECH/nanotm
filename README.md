# nanotm - ESP-IDF ATM firmware releases

OTA hosting repo for the ESP-IDF ATM controller (ESP32 + SIM800L, Modbus RTU water meters).
Devices read this repo over `https://raw.githubusercontent.com/FAINA-TECH/nanotm/main`.

| File | Purpose |
|---|---|
| `idf_version.txt` | Latest firmware version. A device updates when this differs from its running version. |
| `atm_idf.bin` | Firmware image. Its built-in version must equal `idf_version.txt`. |
| `device_configs/<ID>.csv` | Per-device provisioning (ID, Modbus slaves, broker, APN). Flashed once to the `devcfg` partition; **not** pulled by devices. |

## Provision a new device
    python -m esp_idf_nvs_partition_gen generate device_configs/FQX_SM_100023.csv devcfg.bin 0x6000
    esptool.py --chip esp32 -p COMx write_flash 0x12000 devcfg.bin
First-time flash of the firmware itself is `0x1000` bootloader, `0x8000` partition table, `0x20000` app (use `idf.py flash`).
WiFi credentials are intentionally absent here (public repo) - add `wifi_en`, `wifi_ssid`, `wifi_pass` to the CSV locally before generating.

## Release a new version
1. Bump `PROJECT_VER` in the firmware's `CMakeLists.txt`, build.
2. Copy `build/atm_idf.bin` here, set `idf_version.txt` to the same string (no newline needed).
3. Commit and push. **Publish the .bin before the version file** so no device sees a version with no image.
