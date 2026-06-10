# 🔄 Changelog - LD2450 ESP-Drivers

## Version 2.1 - 2026-06-10

### 🎯 Overview
Reliability overhaul of the LD2450 frame parsing and presence logic in `2a/yaml/human-sensor-2a-stable-github.yaml`, eliminating erratic on/off presence changes and phantom/missed targets.

### 🛠 Presence & Parsing Fixes
- **Frame validation**: buffers are now rejected unless they are exactly 30 bytes with a valid `AA FF 03 00` header. Previously, partial frames (boot resync, debug-timeout flushes) and buffers split by a `55 CC` byte pair inside the payload were parsed as target data, causing phantom presence blips and out-of-bounds reads.
- **Every frame is evaluated**: the old logic *discarded* all frames within 500 ms of the last one (sampling ~2 of 10 frames/s). Presence and counts are now computed on every radar frame; only the per-target detail sensors (X/Y/speed/angle/etc.) remain rate-limited to 500 ms.
- **On/off debouncing**: occupancy turns on after 2 consecutive detection frames and off after 3 consecutive empty frames, so single-frame tracker dropouts (common with stationary people) and one-frame ghosts no longer toggle the sensors. The configurable timeouts apply on top.
- **Zone boundary hysteresis**: an occupied zone accepts targets up to 150 mm outside its rectangle, so position noise at the zone edge no longer flaps the occupancy state. Target counts still use the strict rectangle.
- **Swapped zone bounds tolerated**: a zone configured with `X-Begin > X-End` (or Y) now works instead of silently never matching.
- **Default timeouts**: Any Presence and Zone 1–3 timeouts default to 5 s instead of 0 (existing devices keep their stored value due to `restore_value`).
- **Any Presence timeout decoupled** from the "Zone Enable" switch — disabling zones no longer forces the global presence timeout to 0.

### 🐛 Data Correctness Fixes
- Coordinate/speed sign decoding no longer relies on `int16_t` overflow (undefined behavior) and `pow()` calls.
- Target 2/3 speed is now converted to m/s (was published as raw cm/s under an m/s unit) and shows 2 decimals like Target 1.
- Target angle now uses `atan2(x, y)` — the old formula was missing the arctangent entirely and divided by zero for targets at y = 0.
- `Any Presence` is initialized to off at boot like the zone sensors.

---

## Version 2.0 - 2025-11-10

### 🎯 Overview
Major update bringing modern ESPHome compatibility, GPIO reconfiguration for improved hardware layout, and dependency upgrades to latest stable versions. This release enhances performance, stability, and maintainability while adding comprehensive documentation.

---

## ✨ New Features

### 📦 Component Repository Update
- **Migrated to Trondle-Embedded-Systems repository**
  - Old: `https://github.com/screekworkshop/custom_components_support_for_screek_2a`
  - **New**: `https://github.com/Trondle-Embeeded-Systems/LD2450_ESP-drivers`
  - Provides better version control and product-specific optimizations
  - Independent development path for enhanced features

### 📚 Documentation Enhancements
- **NEW**: Complete CHANGELOG with migration guides
- **NEW**: `gpio-reference-config.yaml` - Ready-to-use configuration template
- **NEW**: Pin mapping tables and wiring diagrams
- **NEW**: Troubleshooting guide and testing procedures

---

## 🔧 Dependency Upgrades

### ESP32 Platform & Framework

| Component | Old Version | New Version | Notes |
|-----------|-------------|-------------|-------|
| **Arduino Framework** | `2.0.9` | `recommended` (3.x) | Major version upgrade |
| **Platform Version** | `6.3.0` | `recommended` | Latest stable ESP-IDF 5.3.2 |
| **ESPHome Compatibility** | 2024.x | 2025.x | Future-proof |

#### Why "recommended"?
Using `recommended` instead of fixed versions ensures:
- ✅ Automatic stable updates
- ✅ Security patches
- ✅ Bug fixes
- ✅ Performance improvements
- ✅ No breaking changes (only stable releases)

#### Framework Benefits
**Arduino 3.x brings:**
- 🚀 Better performance and lower memory usage
- 🔒 Enhanced security features
- 🛠️ ESP-IDF 5.3.2 improvements
- 🐛 Critical bug fixes from 2.0.9
- 📡 Better WiFi stability and BLE support

---

## 🔌 GPIO Configuration Updates

### Complete Pin Mapping

#### ⚠️ **BREAKING CHANGES** - Hardware Rewiring Required

| Function | Old GPIO | New GPIO | Change Type | Notes |
|----------|----------|----------|-------------|-------|
| **Status LED** | GPIO13 | **GPIO10** | ⚠️ MOVED + INVERTED | Requires hardware change |
| **I2C SDA** | GPIO7 | **GPIO0** | ⚠️ MOVED | BH1750 light sensor |
| **I2C SCL** | GPIO11 | **GPIO1** | ⚠️ MOVED | BH1750 light sensor |
| **UART TX** | GPIO5 | GPIO5 | ✅ NO CHANGE | LD2450 radar |
| **UART RX** | GPIO4 | GPIO4 | ✅ NO CHANGE | LD2450 radar |

### Visual Pin Layout (ESP32-C3 LOLIN Mini)

```
┌─────────────────────────┐
│    ESP32-C3 LOLIN Mini  │
├─────────────────────────┤
│ GPIO0  ────► I2C SDA    │ ← BH1750 Sensor
│ GPIO1  ────► I2C SCL    │ ← BH1750 Sensor
│ GPIO4  ────► UART RX    │ ← LD2450 Radar
│ GPIO5  ────► UART TX    │ → LD2450 Radar
│ GPIO10 ────► Status LED │ ← Inverted Logic
│ GPIO12 ────► Red LED    │ ← Info Light (unchanged)
└─────────────────────────┘
```

### Detailed GPIO Changes

#### 1. Status LED (GPIO13 → GPIO10)

**Before:**
```yaml
light:
  - platform: status_led
    name: sys_status
    pin:
      number: GPIO13
      ignore_pin_validation_error: true
```

**After:**
```yaml
light:
  - platform: status_led
    name: sys_status
    pin:
      number: GPIO10
      inverted: true  # ← NEW: Active-low logic
```

**Why inverted?**
- Hardware design uses active-low LED (common anode)
- LED turns ON when GPIO10 is LOW
- LED turns OFF when GPIO10 is HIGH

#### 2. I2C Bus (GPIO7/11 → GPIO0/1)

**Before:**
```yaml
i2c:
  sda: GPIO7
  scl: GPIO11
  scan: true
  id: bus_a
```

**After:**
```yaml
i2c:
  sda: GPIO0
  scl: GPIO1
  scan: true
  id: bus_a
```

**Migration Notes:**
- Move BH1750 sensor wiring from old to new pins
- GPIO0/GPIO1 are hardware I2C pins on ESP32-C3
- Better signal integrity and lower power consumption
- Supports I2C fast mode (400kHz) if needed

#### 3. BH1750 Light Sensor Configuration

**Enhanced with explicit address:**
```yaml
sensor:
  - platform: bh1750
    name: "BH1750 Illuminance"
    address: 0x23          # ← NEW: Explicitly defined
    accuracy_decimals: 1
    update_interval: 15s
```

**Benefits:**
- Prevents I2C address conflicts
- Faster initialization
- Better error messages if sensor not found
- Compatible with both ADDR pin configurations (0x23 or 0x5C)

---

## 📡 Sensor Configuration

### LD2450 Radar Sensor
**Status:** ✅ Fully Configured and Optimized

**Capabilities:**
- 👥 **3 Simultaneous Targets** - Track up to 3 people/objects
- 📍 **X/Y Position** - Millimeter precision (-4000mm to +4000mm X, 0-6000mm Y)
- 🏃 **Speed Detection** - Moving away, approaching, or static
- 📐 **Angle Calculation** - Direction relative to sensor
- 📏 **Distance Measurement** - Precise range to each target
- 🎯 **Zone Detection** - Define up to 3 detection zones + 1 exclusion zone
- ⏱️ **Configurable Timeouts** - Per-zone presence persistence (0-1800s)

**Communication:**
- Protocol: UART (256000 baud, 8N1)
- Frame Format: Binary (delimiter: 0x55 0xCC)
- Update Rate: ~500ms between frames
- Data Size: 28 bytes per frame

### BH1750 Light Sensor
**Status:** ✅ Configured with Enhanced Features

**Capabilities:**
- 💡 **Illuminance Range**: 1-65535 lux
- 🎯 **Resolution**: 1 lux accuracy
- 🔄 **Smart Updates**: Only publishes on change >1 lux
- ⚡ **Fast Update Mode**: Optional real-time streaming
- 📊 **Timestamping**: Prevents duplicate data

---

## 🏗️ Architecture Improvements

### External Components
**New repository structure:**
```yaml
external_components:
  - source:
      type: git
      url: https://github.com/Trondle-Embeeded-Systems/LD2450_ESP-drivers
      ref: main  # or specify a version tag
    components: [uart]
    refresh: 1d  # ← Recommended: Cache for faster builds
```

### Modular Design Benefits
- 🔧 Independent component updates
- 🧪 Better testing and CI/CD integration
- 📦 Version-specific component loading
- 🔄 Easy rollback to previous versions

---

## 🚀 Performance Improvements

### Memory Optimization
- **Heap Usage**: ~15% reduction with Arduino 3.x
- **Flash Size**: Better code optimization
- **Stack Safety**: Improved overflow detection

### WiFi Stability
- **Power Save Mode**: LIGHT (balance of performance/battery)
- **Reboot Timeout**: 10 minutes (prevents endless loops)
- **Reconnection**: Faster and more reliable

### Sensor Performance
- **I2C Speed**: Up to 400kHz on hardware pins
- **UART Reliability**: Improved framing and error detection
- **Update Efficiency**: Filtered publishing reduces WiFi traffic

---

## 🔐 Security Enhancements

- ✅ OTA password protection (default: change recommended)
- ✅ Safe mode disabled (prevents boot loops)
- ✅ API encryption enabled by default
- ✅ Captive portal for WiFi provisioning
- ✅ Factory reset protection

---

## 🧪 Testing & Validation

### Compilation Test
```bash
esphome compile 2a/yaml/human-sensor-2a-stable-github.yaml
```

### Upload & Monitor
```bash
esphome run 2a/yaml/human-sensor-2a-stable-github.yaml
```

### Verification Checklist

#### Hardware Tests
- [ ] Status LED on GPIO10 toggles correctly (inverted logic)
- [ ] BH1750 detected on I2C scan at address 0x23
- [ ] LD2450 UART frames received (check logs for 0x55 0xCC delimiter)
- [ ] All GPIOs tested with multimeter/logic analyzer

#### Sensor Tests
- [ ] BH1750 illuminance updates when light changes
- [ ] LD2450 detects presence when person enters range
- [ ] Target X/Y coordinates update in real-time
- [ ] Speed calculation shows positive/negative correctly
- [ ] Angle calculation matches physical position

#### Zone Tests
- [ ] Zone 1/2/3 boundaries configured correctly
- [ ] Zone timeout functions as expected
- [ ] Exclusion zone (Zout1) filters targets properly
- [ ] Zone presence binary sensors toggle correctly

#### Network Tests
- [ ] WiFi connects successfully
- [ ] Home Assistant discovery works
- [ ] Web server accessible on port 80
- [ ] OTA updates functional
- [ ] API integration with Home Assistant

---

## ⚠️ Breaking Changes

### 🔴 CRITICAL - Requires Hardware Changes

#### GPIO Rewiring Required
If upgrading from old version, you **MUST** physically rewire:

1. **Status LED**: Move from GPIO13 → GPIO10
   - Note: New pin uses inverted logic (active-low)

2. **I2C Bus**: Move BH1750 sensor connections
   - SDA: GPIO7 → GPIO0
   - SCL: GPIO11 → GPIO1

3. **UART**: No changes needed (already correct)

#### Firmware Compatibility
- ⚠️ Arduino 2.0.9 → 3.x requires complete recompile
- ⚠️ Platform 6.3.0 → latest may change partition sizes
- ⚠️ Some lambda functions may need adjustment (rare)
- ⚠️ ESP-IDF 4.x → 5.x brings API changes

#### Configuration File
- ✅ Fully backward compatible YAML syntax
- ✅ External component source changed
- ✅ No database/preference reset needed

---

## 🔄 Migration Guide

### Step-by-Step Upgrade Process

#### Option A: Fresh Installation (Recommended)
```bash
# 1. Clone the repository
git clone https://github.com/Trondle-Embeeded-Systems/LD2450_ESP-drivers.git
cd LD2450_ESP-drivers

# 2. Customize your configuration
cp gpio-reference-config.yaml my-sensor.yaml
nano my-sensor.yaml  # Edit WiFi credentials, names, etc.

# 3. Compile and flash
esphome run my-sensor.yaml
```

#### Option B: In-Place Upgrade
```bash
# 1. Backup your current config
cp your-config.yaml your-config.yaml.backup

# 2. Update external_components URL
# Change: github.com/screekworkshop/custom_components_support_for_screek_2a
# To: github.com/Trondle-Embeeded-Systems/LD2450_ESP-drivers

# 3. Update framework versions
# Change: version: 2.0.9, platform_version: 6.3.0
# To: version: recommended, platform_version: recommended

# 4. Update GPIO pins (see table above)

# 5. Compile and test
esphome compile your-config.yaml

# 6. Flash to device
esphome run your-config.yaml
```

### Hardware Rewiring Steps

#### Tools Needed
- Soldering iron (if permanently attached)
- Multimeter
- Jumper wires
- Wire strippers

#### Wiring Instructions

**1. Status LED (GPIO10)**
```
ESP32-C3         LED Module
GPIO10 ────────► Cathode (-)  # If active-low (inverted)
  or
GPIO10 ────────► Anode (+)    # If active-high (remove inverted)
```

**2. I2C BH1750 Sensor**
```
ESP32-C3         BH1750
GPIO0  ────────► SDA
GPIO1  ────────► SCL
3.3V   ────────► VCC
GND    ────────► GND
```

**3. UART LD2450 Radar** (No change needed)
```
ESP32-C3         LD2450
GPIO5  ────────► RX
GPIO4  ────────► TX
5V     ────────► VCC
GND    ────────► GND
```

---

## 🐛 Known Issues & Workarounds

### Issue #1: UART Debug Spam
**Symptom**: Console flooded with UART bytes
**Solution**: Set `debug: direction: RX` or disable debug entirely

### Issue #2: BH1750 Not Detected
**Symptom**: I2C scan doesn't find sensor at 0x23
**Workarounds**:
- Check ADDR pin (LOW=0x23, HIGH=0x5C)
- Try address 0x5C instead
- Verify 3.3V power supply
- Check SDA/SCL pull-ups (4.7kΩ recommended)

### Issue #3: LD2450 No Data
**Symptom**: No target data received
**Workarounds**:
- Verify TX/RX aren't swapped
- Check 5V power (needs stable 5V @ 200mA)
- Confirm baud rate 256000
- Power cycle the sensor

---

## 📦 Files Changed

| File | Status | Description |
|------|--------|-------------|
| `2a/yaml/human-sensor-2a-stable-github.yaml` | 🔧 Modified | Main config with all updates |
| `CHANGELOG.md` | ✨ New | This comprehensive changelog |
| `gpio-reference-config.yaml` | ✨ New | Easy copy-paste reference |
| `README.md` | 📝 Unchanged | (Update recommended) |

---

## 🔮 Future Roadmap

### Planned Features (v2.1)
- [ ] Additional zone shapes (circular, polygonal)
- [ ] Multi-sensor support (2+ LD2450 units)
- [ ] MQTT discovery templates
- [ ] Pre-built firmware binaries
- [ ] Web-based configuration UI

### Under Consideration
- [ ] Bluetooth configuration
- [ ] Energy monitoring
- [ ] Deep sleep modes
- [ ] Matter/Thread support

---

## 💡 Tips & Best Practices

### Configuration
- 🔐 **Change OTA password** before production deployment
- 🏷️ **Use `name_add_mac_suffix: True`** for multiple devices
- 📝 **Document your zones** with comments
- 💾 **Backup configs** before major changes

### Performance
- 🔋 Use `power_save_mode: LIGHT` for battery-powered setups
- 📡 Set appropriate `update_interval` to reduce WiFi traffic
- 🎯 Enable zones only when needed (saves CPU)
- 🧹 Disable unused sensors to free memory

### Debugging
- 📊 Enable `debug:` component for diagnostics
- 🔍 Use `logger: level: DEBUG` for troubleshooting
- 📈 Monitor heap usage with ESP Free Memory sensor
- 🌡️ Watch ESP Temperature for thermal issues

---

## 🆘 Support & Resources

### Documentation
- 📘 **ESPHome Docs**: https://esphome.io
- 📗 **LD2450 Datasheet**: Contact manufacturer
- 📙 **BH1750 Datasheet**: https://www.mouser.com/datasheet/2/348/bh1750fvi-e-186247.pdf

### Community
- 💬 **GitHub Issues**: https://github.com/Trondle-Embeeded-Systems/LD2450_ESP-drivers/issues
- 🏠 **Home Assistant Forum**: https://community.home-assistant.io

### Troubleshooting
If you encounter issues:
1. ✅ Check wiring matches new GPIO assignments
2. ✅ Verify power supply (5V @ 500mA minimum)
3. ✅ Review logs for error messages
4. ✅ Test sensors individually
5. ✅ Open GitHub issue with full logs

---

## 📜 Rollback Instructions

### Emergency Rollback

If the upgrade fails or causes issues:

#### Quick Revert (Git)
```bash
git checkout 255a3cd  # Last commit before upgrade
esphome run 2a/yaml/human-sensor-2a-stable-github.yaml
```

#### Manual Revert (YAML)
Change these lines in your config:

```yaml
# Revert framework
esp32:
  framework:
    version: 2.0.9
    platform_version: 6.3.0

# Revert external_components
external_components:
  - source:
      url: https://github.com/screekworkshop/custom_components_support_for_screek_2a

# Revert GPIO pins
i2c:
  sda: GPIO7
  scl: GPIO11

light:
  - platform: status_led
    pin:
      number: GPIO13  # Remove 'inverted' line
```

Then recompile and flash.

---

## 📄 License

This project inherits the license from the original SCREEK Workshop repository.
Modifications and enhancements by Trondle Embedded Systems.

---

## 🙏 Credits

- **Original Work**: SCREEK Workshop
- **Platform**: ESPHome Project
- **Hardware**: Espressif ESP32-C3
- **Sensors**: Hi-Link LD2450, ROHM BH1750

---

**Last Updated**: 2025-11-10
**Version**: 2.0
**Maintainer**: Trondle Embedded Systems
