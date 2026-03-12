# shogun-plugins

Claude Code plugin marketplace from the [multi-agent-shogun](https://github.com/yasunorioi/multi-agent-shogun) ecosystem.

## Install

```shell
/plugin marketplace add yasunorioi/shogun-plugins
/plugin install agri-iot-toolkit@shogun-plugins
```

## Plugins

### agri-iot-toolkit (v1.0.0)

Smart agriculture & IoT development toolkit — 17 skills for greenhouse/field automation.

| Skill | Description |
|-------|-------------|
| `agri-iot-board-design-template` | PCB design templates for agricultural IoT nodes (Grove, relay, fan control) |
| `sensor-driver-generator` | Auto-generate CircuitPython/MicroPython I2C sensor drivers |
| `i2c-sensor-auto-detector` | Auto-detect I2C sensors on bus (SHT31, SCD40, BMP280, etc.) |
| `esp32-cam-timelapse-builder` | ESP32-CAM timelapse firmware with MQTT and deep sleep |
| `pico-mqtt-health-checker` | Health check W5500-EVB-Pico nodes (ping + MQTT) |
| `pico-mqtt-repl-tester` | Pyserial REPL tester for CircuitPython MQTT |
| `env-derived-values-calculator` | Calculate VPD, dew point, absolute humidity from sensor data |
| `iot-auto-test-generator` | Generate automated IoT device test environments |
| `iot-design-doc-generator` | Generate standardized 8-section IoT design documents |
| `iot-timer-db-generator` | SQLite schema for timer management with sunrise/sunset triggers |
| `pinout-diagram-generator` | ASCII pinout diagrams and GPIO allocation tables |
| `homeassistant-agri-starter` | Home Assistant agricultural setup (sensors, automations, dashboard) |
| `w5500-evb-pico-guide` | W5500-EVB-Pico PoE guide with CircuitPython & MQTT examples |
| `enclosure-generator` | OpenSCAD 3D-printable enclosures for IoT nodes |
| `nodered-setup-guide` | Node-RED + Mosquitto setup (Docker or native) |
| `nodered-timer-flow-generator` | Node-RED timer flows for irrigation and agricultural control |
| `nodered-error-alert-flow-generator` | Node-RED anomaly detection and alert flows |

## License

[MIT](LICENSE)
