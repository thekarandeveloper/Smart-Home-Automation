# IoT Based Home Automation System

A Wi-Fi enabled smart home automation system built on the **ESP8266 NodeMCU** microcontroller. Control up to 4 electrical appliances wirelessly from your smartphone using the **Blynk IoT** platform, with physical switch override support for manual control.

---

## Overview

This project was developed as a major academic project at **Guru Nanak Dev Institute of Technology, Rohini, Delhi** (2021-22) by:

- **Karan Kumar** — 1904091035
- **Kirti Kumari** — 1904091036

Guided by **Mr. Rakesh Goswami**

The system aims to provide a low-cost, open-source solution for home automation using widely available components. It bridges the gap between traditional manual switches and modern smart home control — allowing both app-based and physical switch control to coexist seamlessly.

---

## Features

- **Remote Control** — Switch appliances ON/OFF from anywhere via the Blynk mobile app
- **Manual Override** — Physical switches work independently and keep the app state in sync
- **4-Channel Relay Control** — Control up to 4 separate electrical loads
- **Wi-Fi Configuration Portal** — Easy setup via a built-in access point and web form
- **Over-the-Air (OTA) Updates** — Update firmware remotely without physical access
- **LED Status Indicator** — Visual feedback for connection state, configuration mode, errors
- **Config Reset** — Hold the reset button for 10 seconds to wipe stored credentials
- **EEPROM Persistence** — Wi-Fi and Blynk credentials survive power cycles
- **Cloud-Connected** — Integrates with `blynk.cloud` over SSL (port 443)

---

## Hardware

| Component | Details |
|---|---|
| Microcontroller | ESP8266 NodeMCU v1.0 |
| Relay Module | 4-Channel, 5V |
| Push Button Switches | 4× SPDT tactile switches |
| Power Supply | 5V DC (USB or adapter) |
| Status LED | Single-color onboard (GPIO16 / D0) |
| Reset Button | GPIO15 / D8 |

### GPIO Pin Mapping

| Function | GPIO | NodeMCU Pin |
|---|---|---|
| Relay 1 | GPIO 5 | D1 |
| Relay 2 | GPIO 4 | D2 |
| Relay 3 | GPIO 14 | D5 |
| Relay 4 | GPIO 12 | D6 |
| Switch 1 | GPIO 10 | SD3 |
| Switch 2 | GPIO 3 | D3/RX |
| Switch 3 | GPIO 13 | D7 |
| Switch 4 | GPIO 3 | RX |
| Wi-Fi LED | GPIO 16 | D0 |
| Reset Button | GPIO 15 | D8 |

---

## Software Architecture

```
NodeMCU/
├── NodeMCU.ino       # Entry point — hardware init, relay/switch logic, Blynk virtual pins
├── BlynkEdgent.h     # Core Edgent framework — state machine, cloud & WiFi lifecycle
├── BlynkState.h      # Device state enum (connecting, running, OTA, error, etc.)
├── ConfigStore.h     # EEPROM read/write for credentials (WiFi SSID, password, auth token)
├── ConfigMode.h      # Web-based config portal (AP mode, captive portal, WiFi scan)
├── Indicator.h       # LED animation patterns per device state
├── ResetButton.h     # Interrupt-driven button handler (hold 10s to reset config)
├── OTA.h             # HTTP/HTTPS over-the-air firmware update with MD5 verification
├── Console.h         # Serial debug console (reboot, devinfo, netinfo commands)
└── Settings.h        # Board selection, LED type, AP settings, debug flags
```

### Device State Machine

```
[Boot] → [Wait Config] → [Configuring AP] → [Connecting WiFi]
                                                    ↓
                                         [Connecting to Cloud]
                                                    ↓
                                            [Running] ←→ [OTA Upgrade]
                                                    ↓
                                               [Error]
```

---

## Setup & Flashing

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software) with ESP8266 board package
- [Blynk Library](https://github.com/blynkkk/blynk-library) (via Library Manager)
- A [Blynk Cloud](https://blynk.io) account (free tier works)

### Steps

1. **Clone or download** this repository.

2. **Create a Blynk template** on [blynk.cloud](https://blynk.cloud):
   - Add 4 Button widgets mapped to virtual pins **V1, V2, V3, V4**
   - Copy your **Template ID** and **Auth Token**

3. **Update credentials** in `NodeMCU/NodeMCU.ino`:
   ```cpp
   #define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
   #define BLYNK_TEMPLATE_NAME "Smart Switch Board"
   #define BLYNK_FIRMWARE_VERSION "0.1.0"
   ```

4. **Open** `NodeMCU/NodeMCU.ino` in Arduino IDE.

5. **Select board:** `Tools → Board → NodeMCU 1.0 (ESP-12E Module)`

6. **Upload** the sketch to your NodeMCU.

### First-Time Wi-Fi Configuration

After flashing, if no credentials are stored:

1. The NodeMCU creates a Wi-Fi access point
2. Connect to it from your phone or laptop
3. Navigate to `http://blynk.setup` in a browser
4. Enter your home Wi-Fi SSID, password, and Blynk Auth Token
5. The device connects, saves credentials to EEPROM, and begins normal operation

---

## How It Works

```
User opens Blynk App
        ↓
Taps button (V1–V4)
        ↓
Blynk Cloud → NodeMCU via WiFi
        ↓
Relay toggles → Appliance ON/OFF
        ↓
App state updated ✓

--- OR ---

User presses physical switch
        ↓
NodeMCU detects state change
        ↓
Relay toggles → Appliance ON/OFF
        ↓
Blynk App state synced ✓
```

Both control paths are synchronized — the app always reflects the actual relay state regardless of how it was changed.

---

## Project Report

The full academic project report is included at:

**[Major Project File.pdf](Major%20Project%20File.pdf)**

It covers:
- Introduction to IoT and Home Automation
- Component theory (NodeMCU, relays, Blynk platform)
- Block diagram and circuit diagram
- Hardware setup and modeling
- Logic and operation walkthrough
- Bill of materials and cost analysis
- References and appendix

---

## Bill of Materials (Approx.)

| Component | Qty | Approx. Cost (INR) |
|---|---|---|
| NodeMCU ESP8266 | 1 | ₹200 |
| 4-Channel Relay Module | 1 | ₹150 |
| Push Button Switches | 4 | ₹40 |
| Jumper Wires | — | ₹50 |
| Power Supply (5V) | 1 | ₹100 |
| **Total** | | **~₹540** |

---

## Dependencies

| Library | Purpose |
|---|---|
| `Blynk` | Cloud platform SDK and Edgent framework |
| `ESP8266WiFi` | Wi-Fi connectivity |
| `ESP8266WebServer` | Configuration portal HTTP server |
| `DNSServer` | Captive portal for AP config mode |
| `EEPROM` | Credential persistence |
| `Ticker` | Non-blocking LED animation timing |

---

## License

This project was developed for academic purposes. The Blynk Edgent framework is licensed under the [MIT License](https://github.com/blynkkk/blynk-library/blob/master/LICENSE).

---

*Submitted to Guru Nanak Dev Institute of Technology, Rohini, Delhi — 2021-22*
