# ESPHome — JCZN ESP32-2432S028R (CYD-style) touch panel

ESPHome configuration for a **320×240 ILI9341** display with **XPT2046** resistive touch (JCZN **ESP32-2432S028R** module). The UI uses **LVGL**: a main screen with a **WEBHOOK** action and a **Wi‑Fi setup** flow (on-screen keyboard, `wifi.configure`).

Vendor module notes: [JCZN ESP32 module pack](http://pan.jczn1688.com/1/ESP32%20module) · Arduino board variant `jczn_2432s028r` (TFT **MISO=12**, MOSI=13, SCK=14, CS=15, DC=2, BL=21).

## Requirements

- [ESPHome](https://esphome.io/) **2026.4** or newer (config uses current LVGL / `mipi_spi` presets).
- **secrets**: copy `secrets.yaml.example` to `secrets.yaml` and set `wifi_ssid` / `wifi_password`.

## Quick start

```bash
cd esphome-devices
cp secrets.yaml.example secrets.yaml
# edit secrets.yaml
esphome config button.yaml
esphome run button.yaml --device /dev/cu.YOUR_SERIAL --no-logs
```

Replace the serial device with your port (e.g. macOS `cu.usbserial-*`, Linux `ttyUSB0`).

## Repository layout

| File | Purpose |
|------|--------|
| `button.yaml` | Device configuration (display, touch, LVGL pages, Wi‑Fi, webhook). |
| `secrets.yaml.example` | Template for local `secrets.yaml` (not committed). |
| `.gitignore` | Ignores `secrets.yaml` and `.esphome/` build output. |

## Touch calibration

This board often needs **`swap_xy`** and mirroring on the XPT2046, and with **`swap_xy`** the **x/y calibration min/max pairs** must match the axes *after* the swap. Values are tuned in `button.yaml` under `touchscreen:`; if your panel drifts at the edges, re-measure corners and adjust `calibration` / `transform` there.

## Flash size

Firmware is sized for a typical **4MB** ESP32 module; adjust partitions/OTA only if you change features significantly.
