# ESPHome Dashboard for Home Assistant

## Project Overview
Dashboard display for Home Assistant running on Waveshare ESP32-S3-Touch-LCD-4.3 hardware. Built with ESPHome and LVGL.

## Hardware Specs
- **Device**: Waveshare ESP32-S3-Touch-LCD-4.3
- **Display**: 4.3" IPS, 800x480 resolution
- **Touch**: Capacitive touch screen (GT911 controller)
- **SoC**: ESP32-S3, 16MB Flash, 8MB PSRAM
- **IO Expander**: CH422G (controls display reset, touch reset, backlight)
- **Docs**: https://docs.waveshare.com/ESP32-S3-Touch-LCD-4.3
- **Reference Implementation**: https://github.com/bundoon/Waveshare-ESP32-S3-Touch-LCD-4.3-Working-with-ESPHome

## Tech Stack
- **Platform**: ESPHome
- **Framework**: ESP-IDF (required, not Arduino)
- **UI**: LVGL (Light and Versatile Graphics Library)
- **Integration**: Home Assistant via ESPHome API
- **Target**: Wall-mounted dashboard for room control

## Critical Hardware Configuration

### CH422G IO Expander (Required)
The CH422G IO expander is **essential** - it controls display reset, touch reset, and backlight:

```yaml
i2c:
  sda: 8
  scl: 9
  scan: true
  id: bus_a

ch422g:
  - id: exio
    i2c_id: bus_a

# Backlight control via CH422G pin 2
output:
  - platform: gpio
    id: backlight_en_out
    pin:
      ch422g: exio
      number: 2

light:
  - platform: binary
    name: "Display Backlight"
    id: disp_backlight
    output: backlight_en_out
    restore_mode: ALWAYS_ON
```

### Display Configuration (Parallel RGB)
The Waveshare 4.3" uses **parallel RGB** (`rpi_dpi_rgb` driver), NOT SPI:

```yaml
esp32:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  framework:
    type: esp-idf  # Required, not arduino

psram:
  mode: octal      # Required for 8MB PSRAM
  speed: 80MHz

display:
  - platform: rpi_dpi_rgb
    id: main_display
    dimensions:
      width: 800
      height: 480
    color_order: RGB
    pclk_frequency: 14MHz
    pclk_pin: 7
    hsync_pin: 46
    vsync_pin: 3
    de_pin: 5
    reset_pin:
      ch422g: exio
      number: 3  # CH422G pin 3 controls display reset
    data_pins:
      red: [1, 42, 41, 40, 39]
      green: [0, 45, 48, 47, 21, 14]
      blue: [38, 18, 17, 10, 11]
    hsync_pulse_width: 10
    hsync_back_porch: 10
    hsync_front_porch: 20
    vsync_pulse_width: 10
    vsync_back_porch: 10
    vsync_front_porch: 10
    update_interval: never
    auto_clear_enabled: false
```

### Touchscreen Configuration
```yaml
touchscreen:
  - platform: gt911
    id: touch_bus
    display: main_display
    i2c_id: bus_a
    address: 0x5D
    interrupt_pin: GPIO4
    reset_pin:
      ch422g: exio
      number: 1  # CH422G pin 1 controls touch reset
```

## ESPHome/LVGL Patterns
- Use `color_depth: 16` for performance on ESP32-S3
- Use `buffer_size: 25%` for large displays with PSRAM
- Use `esp-idf` framework (not Arduino) for better PSRAM support
- Use `animated` sparingly; disable for battery/thermal efficiency
- Organize widgets by room or function (climate, lights, scenes)

### LVGL Styles (Important)
ESPHome LVGL uses a `styles` section for visual properties - they cannot be applied directly to widgets:

```yaml
# Define styles in the lvgl section
lvgl:
  styles:
    - id: header_style
      bg_color: 0x2d2d2d
      bg_opa: cover
      radius: 8          # Use 'radius', NOT 'border_radius'
      pad_all: 10        # Padding goes in styles, NOT layout

# Apply styles to widgets
widgets:
  - obj:
      styles: header_style  # Apply with 'styles:' not inline
      layout:
        type: flex
        flex_flow: row     # Layout only: type, flex_flow, flex_grow, gap
```

**Common mistakes to avoid:**
- `theme:` does not accept `bg_color` - use `styles` instead
- `pad_all` belongs in styles, not in `layout:`
- Use `radius` not `border_radius` for rounded corners
- Use `styles: style_id` to apply, don't define properties inline on widgets
- **Never use Arduino framework** - must use ESP-IDF for this board
- **CH422G is required** - display will not work without it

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

## Common Issues

### Blank screen with faint backlight
- Check CH422G configuration - backlight, display reset, and touch reset all use CH422G
- Verify ESP-IDF framework is used (not Arduino)
- Ensure PSRAM is configured in octal mode

### Touch not working
- GT911 address is `0x5D` (not the default)
- Touch reset is on CH422G pin 1
- I2C pins are GPIO8 (SDA) and GPIO9 (SCL)

### Build/flash failures
- Use `uvx esphome run` to compile and flash in one step
- Use `--device /dev/cu.usbmodem1101` to specify port non-interactively
