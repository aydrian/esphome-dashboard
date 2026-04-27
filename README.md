# ESPHome Dashboard for Home Assistant

A wall-mounted touchscreen dashboard built with ESPHome and LVGL, running on Waveshare ESP32-S3-Touch-LCD-4.3 hardware.

## Hardware Requirements

- **Device**: Waveshare ESP32-S3-Touch-LCD-4.3
- **Display**: 4.3" IPS LCD, 800x480 resolution
- **Touch**: Capacitive touchscreen
- **SoC**: ESP32-S3 (16MB Flash, 8MB PSRAM)
- **Documentation**: [Waveshare Wiki](https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3)

## Tech Stack

- **Platform**: ESPHome
- **UI Framework**: LVGL (Light and Versatile Graphics Library)
- **Integration**: Home Assistant via native API
- **Connectivity**: WiFi with captive portal fallback

## Project Structure

```
.
├── ha-dashboard-43.yaml     # Main ESPHome configuration
├── secrets.yaml             # WiFi/API credentials (gitignored)
├── secrets.yaml.example     # Template for secrets
├── .gitignore               # Git ignore rules
├── CLAUDE.md               # Project context for Claude Code
└── README.md               # This file
```

## Setup Instructions

### 1. Install ESPHome

```bash
# Using pip
pip install esphome

# Or with Home Assistant add-on
# Install ESPHome add-on from Home Assistant Community Add-ons
```

### 2. Configure Secrets

```bash
# Copy the template
cp secrets.yaml.example secrets.yaml

# Edit secrets.yaml with your values
# - WiFi credentials
# - API encryption key (generate with: openssl rand -base64 32)
# - OTA password
```

### 3. Validate Configuration

```bash
esphome config ha-dashboard-43.yaml
```

### 4. Build and Flash

#### First Flash (USB/Serial)

```bash
# Connect device via USB-C, then:
esphome run ha-dashboard-43.yaml

# Or for initial flash only:
esphome upload ha-dashboard-43.yaml --device /dev/ttyUSB0
```

#### Subsequent Updates (OTA)

```bash
# After initial flash, updates can be done wirelessly:
esphome run ha-dashboard-43.yaml
```

## Home Assistant Integration

1. The device will auto-discover in Home Assistant
2. Add the integration when prompted
3. Entities will be available for:
   - Uptime sensor
   - WiFi signal strength
   - IP address
   - API status

## Display Layout

The dashboard is organized with:

- **Header**: Title and status
- **Status Row**: Time and WiFi indicator
- **Content Area**: Room widgets (lights, climate, scenes)
- **Footer**: Connection status

## Customization

### Adding Home Assistant Entities

Edit `ha-dashboard-43.yaml` and add Home Assistant sensors:

```yaml
sensor:
  - platform: homeassistant
    name: Living Room Temperature
    entity_id: sensor.living_room_temperature
    id: living_room_temp
```

### Adding Room Widgets

Extend the LVGL pages section to add room controls:

```yaml
widgets:
  - button:
      text: "Living Room Lights"
      on_press:
        - homeassistant.action:
            action: light.toggle
            data:
              entity_id: light.living_room
```

## Troubleshooting

### Display Not Working

- Check SPI pin connections
- Verify `color_order` (try `rgb` vs `bgr`)
- Check `rotation` value (0, 90, 180, 270)

### Touch Not Working

- Verify I2C pins
- Check `swap_xy` setting in transform
- Verify touchscreen model (cst226)

### WiFi Connection Issues

- Check credentials in secrets.yaml
- Use fallback AP to reconfigure
- Check WiFi signal strength

### Build Errors

```bash
# Clean build files
esphome clean ha-dashboard-43.yaml

# Rebuild
esphome run ha-dashboard-43.yaml
```

## Development

This project uses Claude Code for development. See `CLAUDE.md` for project-specific patterns and guidelines.

## License

MIT License - Feel free to use and modify for your own dashboard needs.
