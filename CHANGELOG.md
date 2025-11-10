# Changelog - LD2450 ESP-Drivers Update

## Changes Made (2025-11-10)

### 1. **Upgraded Dependencies**
- **ESP32 Platform Version**: Updated from `6.3.0` to `recommended`
- **Arduino Framework**: Updated from `2.0.9` to `recommended`
  - This will pull the latest stable versions (Arduino 3.x series with ESP-IDF 5.3.2)
  - Using "recommended" ensures automatic updates to stable versions

### 2. **GPIO Configuration Updates**

#### Status LED
- **Old**: GPIO13 (no inversion)
- **New**: GPIO10 (inverted)
```yaml
pin:
  number: GPIO10
  inverted: true
```

#### I2C Bus Configuration
- **Old Pins**:
  - SDA: GPIO7
  - SCL: GPIO11
- **New Pins**:
  - SDA: GPIO0
  - SCL: GPIO1

#### UART Configuration (Unchanged)
- TX: GPIO5 (with pull-up)
- RX: GPIO4 (with pull-up)
- Baud Rate: 256000
- These pins remain the same as they were already correct

### 3. **BH1750 Light Sensor**
- Explicitly set I2C address to `0x23`
- Connected to I2C bus (now on GPIO0/GPIO1)
- Update interval: 1s with fast-update mode available

### 4. **LD2450 Radar Sensor**
- Remains connected via UART (GPIO5/GPIO4)
- Supports 3-target tracking
- Zone detection configured
- All functionality preserved

## Hardware Pin Summary

| Function | GPIO | Direction | Notes |
|----------|------|-----------|-------|
| Status LED | GPIO10 | Output | Inverted logic |
| I2C SDA | GPIO0 | I/O | For BH1750 sensor |
| I2C SCL | GPIO1 | Output | For BH1750 sensor |
| UART TX | GPIO5 | Output | LD2450 communication |
| UART RX | GPIO4 | Input | LD2450 communication |

## Compatibility Notes

- **Board**: LOLIN C3 Mini (ESP32-C3)
- **Framework**: Arduino (recommended version)
- **ESPHome**: Compatible with latest ESPHome releases (2025.x)

## Testing Recommendations

1. **Compile the firmware**: Run `esphome compile 2a/yaml/human-sensor-2a-stable-github.yaml`
2. **Flash to device**: Run `esphome run 2a/yaml/human-sensor-2a-stable-github.yaml`
3. **Verify sensors**:
   - Check status LED on GPIO10 is working with inverted logic
   - Verify I2C scan detects BH1750 at address 0x23
   - Confirm LD2450 radar data is being received via UART
   - Test target tracking and zone detection

## Breaking Changes

- **Framework Update**: Upgrading from Arduino 2.0.9 to 3.x may require recompilation
- **GPIO Changes**: Existing hardware must be rewired to match new GPIO assignments
- **I2C Pins**: Devices on old GPIO7/GPIO11 must be moved to GPIO0/GPIO1

## Rollback Instructions

If you need to revert to the old configuration:
1. Checkout the previous commit
2. Or manually change in the YAML file:
   - ESP32 framework version back to `2.0.9` and platform to `6.3.0`
   - Status LED back to GPIO13, remove `inverted: true`
   - I2C SDA back to GPIO7, SCL back to GPIO11
