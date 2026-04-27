# ESPHome Dashboard for Home Assistant

## Project Overview
Dashboard display for Home Assistant running on Waveshare ESP32-S3-Touch-LCD-4.3 hardware. Built with ESPHome and LVGL.

## Hardware Specs
- **Device**: Waveshare ESP32-S3-Touch-LCD-4.3
- **Display**: 4.3" IPS, 800x480 resolution
- **Touch**: Capacitive touch screen
- **SoC**: ESP32-S3, 16MB Flash, 8MB PSRAM
- **Docs**: https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3

## Tech Stack
- **Platform**: ESPHome
- **UI**: LVGL (Light and Versatile Graphics Library)
- **Integration**: Home Assistant via Home Assistant MCP
- **Target**: Wall-mounted dashboard for room control

## ESPHome/LVGL Patterns
- Use `color_depth: 16` for performance on ESP32-S3
- Prefer `lvgl.widgets` over complex pages to reduce memory
- Use `animated` sparingly; disable for battery/thermal efficiency
- Organize widgets by room or function (climate, lights, scenes)

## Home Assistant MCP Integration
- Use `ha_search_entities` to find entity IDs by name
- Prefer `entity_id` references over `device_id`
- Use template sensors/helpers for computed values
- Cache frequently-updated sensors to reduce API calls

## ESPHome Secrets
- Store WiFi credentials in `secrets.yaml` using `wifi_ssid` and `wifi_password`
- Reference in config: `ssid: !secret wifi_ssid`
- Never commit secrets.yaml; add to `.gitignore`

## Code Style
- 2-space indentation in YAML
- Group related entities under descriptive IDs
- Comment sections: `# --- Climate Control ---`
