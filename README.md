# 🏠 Smart Home Control & Automation System (ESP32)

Designed and developed a multi-interface smart home control system 
on ESP32, integrating local and remote control into a single modular 
firmware architecture. Users can control lights, fans, and alarms 
through a Keypad, Bluetooth, Web Dashboard, or MQTT cloud communication.

## 🔧 Key Features
- Multi-interface control: Keypad · Bluetooth · Web UI · MQTT
- Modular multi-file firmware (device control, input, display, WiFi, MQTT)
- Real-time relay-based appliance control via GPIO
- Responsive mobile-friendly web dashboard (embedded HTTP server)
- Persistent device state using ESP32 NVS (survives power cycles)
- Non-blocking MQTT with stable reconnection logic
- Scalable architecture for adding more devices/features

## 🛠 Technologies Used
ESP32 · Embedded C/C++ · MQTT · HTTP · Bluetooth · 
GPIO · Relay Modules · NVS · WiFi · I2C

## 🧠 Skills Demonstrated
- Embedded Firmware Design (C/C++)
- IoT Protocols (MQTT, HTTP)
- Hardware Interfacing (Relays, GPIO)
- UI/UX for Embedded Web Interfaces
- State Management & Persistence
- Modular Driver/Module Architecture
