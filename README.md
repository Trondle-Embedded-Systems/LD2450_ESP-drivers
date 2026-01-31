# LD2450 ESP32 Human Sensor Driver

[![License](https://img.shields.io/badge/License-See%20Source-blue.svg)](LICENSE)

## About

This is an improved and modernized version of the LD2450 human sensor firmware for ESP32 devices. The original code was based on SCREEK's DIY sensors but had been left untouched for over 2 years. This repository represents ongoing efforts to modernize, test, and adapt the codebase for newer purposes and use cases.

### Key Improvements

- ✅ Updated dependencies to current versions
- ✅ Modernized configuration and GPIO handling
- ✅ Enhanced documentation and code structure
- ✅ Actively maintained and tested for contemporary applications
- ✅ Improved reliability and performance

## Original Work Acknowledgment

This project builds upon the excellent foundation laid by SCREEK and many contributors who worked on the original DIY human sensor firmware. We are grateful for their open-source principles and initial development work.

The original SCREEK project can be found at: https://www.screek.io/

## Philosophy

We continue to embrace principles of open-source development for Home Assistant sensors:

- 🔒 **Privacy-focused** - No cloud dependencies, all processing is local
- 📖 **Fully localized** - Code runs without malicious behavior and is readily available for review
- 🤝 **Community-driven** - Improvements and contributions from the community
- 🔍 **Transparent** - Auditable firmware for DIY smart home enthusiasts

## Hardware Requirements

- **ESP32 Board:** Any ESP32-compatible development board
  - ESP32-WROOM-32
  - ESP32-WROVER
  - ESP32-S2, ESP32-S3 (tested on select variants)
- **LD2450 Sensor Module:** Human presence detection radar module
- **Power Supply:** 5V USB or appropriate power supply
- **Connections:**
  - UART communication (TX/RX to ESP32)
  - 5V power and ground
  - GPIO pins as configured in `gpio-reference-config.yaml`

## Installation

### Prerequisites

1. **ESP-IDF or Arduino IDE** installed
2. **USB drivers** for your ESP32 board
3. **Python 3.x** (for ESP-IDF)

### Flashing Firmware

#### Option 1: Using ESP-IDF

```bash
# Clone this repository
git clone https://github.com/Trondle-Embedded-Systems/LD2450_ESP-drivers.git
cd LD2450_ESP-drivers

# Set up ESP-IDF environment
. $HOME/esp/esp-idf/export.sh

# Configure and build
idf.py menuconfig
idf.py build

# Flash to your ESP32
idf.py -p /dev/ttyUSB0 flash
```

#### Option 2: Using Arduino IDE

1. Open Arduino IDE
2. Install ESP32 board support
3. Install required libraries (see dependencies below)
4. Open this project
5. Select your board from Tools → Board
6. Click Upload

### Configuration

The GPIO pin configuration is defined in `gpio-reference-config.yaml`. Edit this file to customize pin assignments for your specific ESP32 board.

Example configuration:
```yaml
uart_tx: 17
uart_rx: 16
led_status: 2
```

## Usage

### Basic Output

Once flashed, the LD2450 sensor will output human presence data via UART:

```
Target 1:
  x: 123
  y: 45
  z: 10
  speed: 0.5
  distance: 130cm
```

### Home Assistant Integration

This firmware can be integrated with Home Assistant via:

1. **MQTT Broker** (recommended)
2. **UART sensor component**
3. **Custom ESPHome configuration**

### MQTT Example

```yaml
# Home Assistant configuration.yaml
sensor:
  - platform: mqtt
    name: "Human Presence X"
    state_topic: "ld2450/x"
    unit_of_measurement: "cm"
  - platform: mqtt
    name: "Human Presence Y"
    state_topic: "ld2450/y"
    unit_of_measurement: "cm"
  - platform: mqtt
    name: "Human Presence Distance"
    state_topic: "ld2450/distance"
    unit_of_measurement: "cm"
```

## Troubleshooting

### No Output on UART

- Check TX/RX connections (cross-connected: ESP TX → Sensor RX, ESP RX → Sensor TX)
- Verify baud rate matches configuration
- Ensure power supply is stable (5V required)

### Inconsistent Readings

- Ensure LD2450 sensor has clear line of sight
- Check for interference from other 24GHz devices
- Verify proper grounding

### ESP32 Won't Flash

- Check USB drivers are installed
- Try holding BOOT button while powering on
- Verify correct serial port selected

## Dependencies

See `CHANGELOG.md` for version history and dependency updates.

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/LD2450_ESP-drivers.git
cd LD2450_ESP-drivers

# Add upstream remote
git remote add upstream https://github.com/Trondle-Embedded-Systems/LD2450_ESP-drivers.git

# Sync with upstream
git fetch upstream
git checkout main
git merge upstream/main
```

## License

This project follows the license and attribution requirements of the original SCREEK project. Please see the original project's license for details.

## Support

- **Issues:** [GitHub Issues](https://github.com/Trondle-Embedded-Systems/LD2450_ESP-drivers/issues)
- **Discussions:** [GitHub Discussions](https://github.com/Trondle-Embedded-Systems/discussions)
- **Email:** [nicolas.trondle@gmail.com](mailto:nicolas.trondle@gmail.com)

## Acknowledgments

- SCREEK for the original LD2450 firmware
- All contributors to the DIY human sensor project
- The ESP32 and Arduino communities

---

*© 2026 Tröndle Embedded Systems. All rights reserved.*
