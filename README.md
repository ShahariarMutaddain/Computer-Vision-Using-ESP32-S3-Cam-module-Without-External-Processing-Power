# InSight — On-Device Computer Vision on ESP32-S3 CAM

Standalone COCO object detection and live camera web interface running directly on an **ESP32-S3 N16R8 CAM** module using ESP-IDF and ESP-DL, with no router, cloud, or external processing hardware.

Built by **Team R.E.D.** (ESP-IDF project name: `opcv1`).

> **Repository status:** This initial upload contains the PlatformIO/ESP-IDF configuration, custom 16 MB partition table, dependency lockfile, and web UI files. Firmware source files (`src/` or `main/`, plus `idf_component.yml` / component `CMakeLists.txt`) and the custom board definition (`boards/esp32-s3-n16r8-cam.json`) still need to be added before the project can be built directly from a fresh clone.

## Key Configuration

- **MCU / Module:** ESP32-S3 N16R8 (240 MHz CPU, 64 KB data cache)
- **Flash:** 16 MB QIO at 80 MHz
- **PSRAM:** 8 MB Octal (OPI) at 80 MHz (`CONFIG_SPIRAM_USE_MALLOC=y`, `CONFIG_CAMERA_PSRAM_DMA=n`)
- **Compiler optimization:** Performance (`CONFIG_COMPILER_OPTIMIZATION_PERF=y`)
- **Camera sensor support enabled:** OV2640, OV3660, OV5640 (SCCB new I2C driver on port 1, 100 kHz, camera task on core 0)
- **Model:** YOLO11n 320x320 INT8 (`CONFIG_COCO_DETECT_YOLO11N_320_S8_V1=y`), stored in the dedicated `coco_det` flash partition (not embedded in rodata)
- **Framework:** ESP-IDF `6.1.0` via PlatformIO (`platform = espressif32`, `framework = espidf`, `monitor_speed = 115200`)

## Flash Partition Table (`partitions.csv`)

Partition table offset: `0x9000` (16 MB total flash).

| Name | Type | SubType | Offset | Size | Purpose |
| --- | --- | --- | --- | --- | --- |
| `nvs` | data | `nvs` | `0xA000` | 20 KB | Non-volatile storage |
| `phy_init` | data | `phy` | `0xF000` | 4 KB | Wi-Fi PHY calibration |
| `factory` | app | `factory` | `0x010000` | 8000 KB | Application firmware |
| `coco_det` | data | `0x40` | `0x7E0000` | 8000 KB | YOLO11n COCO model partition |

## Managed Component Dependencies (`dependencies.lock`)

Direct dependencies targeting `esp32s3` on ESP-IDF `6.1.0`:

| Component | Version | Notes |
| --- | --- | --- |
| `espressif/coco_detect` | `0.4.3` | Pulls `espressif/esp-dl` `3.3.18` (`dl_fft` `0.8.1`, `esp_new_jpeg` `1.0.2`) |
| `espressif/esp32-camera` | `2.2.0` | Pulls `espressif/esp_jpeg` `1.3.2` |
| `espressif/led_strip` | `3.1.1` | Onboard status LED |

## Web UI & Device Usage

According to `InSight.html` and `insight_page.h`:

1. Power on the ESP32-S3 CAM and wait for the status LED to turn green.
2. Connect to the open Wi-Fi access point **`esp32s3cam`** (no password).
3. Open `http://192.168.4.1/#feeds` in a browser.
4. Toggle the camera from the web UI or by sending `C` in the Serial Monitor (115200 baud).

The UI polls the following device HTTP endpoints:

- `GET /api/status` — JSON with `cameraOn`, `cameraReady`, `captureFps`, `ssid`, `ip`, `detectorReady`
- `GET /api/frame` — image frame blob with `X-Frame-Id` header
- `GET /api/detections` — JSON with `ready`, `error`, `seq`, `inferenceMs`, `width`, `height`, and `detections` (`class`, `score`, `box`)
- `POST /api/camera` — form-encoded `state=on` or `state=off`, returning JSON `{ "ok": ... }`

The detector recognizes the 80 standard COCO classes (threshold note in UI: 15% confidence or higher). This is not a distance sensor or safety system.

## Files Included

| File | Description |
| --- | --- |
| `.gitignore` | Ignores `.pio` and generated `.vscode` files |
| `CMakeLists.txt` | Root ESP-IDF CMake project file (`opcv1`) |
| `platformio.ini` | PlatformIO environment for `esp32-s3-n16r8-cam` |
| `partitions.csv` | Custom 16 MB flash partition table with 8000 KB `coco_det` partition |
| `dependencies.lock` | Locked ESP-IDF component registry versions |
| `sdkconfig.defaults` | Baseline ESP32-S3 N16R8 and YOLO11n configuration overrides |
| `sdkconfig.esp32-s3-n16r8-cam` | Full generated ESP-IDF sdkconfig for the target environment |
| `InSight.html` | Standalone copy of the InSight web UI (grayscale preview, adaptive FPS polling) |
| `insight_page.h` | C++ header embedding the web UI raw string (`kInSightPage`) |

> **Note:** `InSight.html` and `insight_page.h` are slightly out of sync in this upload. `InSight.html` renders the preview in grayscale with adaptive polling based on `captureFps`, while `insight_page.h` renders in color with a fixed 50 ms poll interval.

## Build (Once Source & Board Files Are Added)

With PlatformIO installed and the missing `boards/` and `src/` (or `main/`) files in place:

```bash
pio run -e esp32-s3-n16r8-cam
pio run -e esp32-s3-n16r8-cam -t upload
pio device monitor -b 115200
```
