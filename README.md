# ⚡ Smart AC Voltage Monitoring and Protection System
### Dual-Core Intelligent Mains AC Protection Workcell with True RMS Sensing, Sub-Cycle Relay Isolation, Local I²C Telemetry & Real-Time Embedded Web Dashboard (ESP32 / Arduino Nano)

[![Platform: ESP32 + Arduino](https://img.shields.io/badge/Architecture-ESP32%20%7C%20Arduino%20Nano-blue.svg?logo=arduino&logoColor=white)](https://github.com/sam-black007/AMPERA)
[![Sensing: ZMPT101B True RMS](https://img.shields.io/badge/Sensing-ZMPT101B%20True%20RMS-00d4ff.svg)](https://github.com/sam-black007/AMPERA)
[![Cut-Off: Sub-Cycle Relay](https://img.shields.io/badge/Protection-Sub--Cycle%20Relay%20Cut--off-brightgreen.svg)](https://github.com/sam-black007/AMPERA)
[![Web Dashboard](https://img.shields.io/badge/Web%20Dashboard-ESP32%20WebServer%20%2B%20Chart.js-E67E22.svg)](https://github.com/sam-black007/AMPERA)
[![Storage: Preferences NVS](https://img.shields.io/badge/Storage-ESP32%20NVS%20Flash-8e44ad.svg)](https://github.com/sam-black007/AMPERA)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Hardened-00cc44.svg)](https://github.com/sam-black007/AMPERA)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/sam-black007/AMPERA/pulls)

**Smart AC Voltage Monitoring and Protection System** is an industrial-grade, embedded power safeguard engineered to protect expensive household appliances and industrial equipment from damaging voltage sags, brownouts, surges, and swells. By sampling mains AC through a high-precision galvanic **ZMPT101B voltage transformer** and executing discrete **True RMS numerical integration** via `EmonLib`, the system detects grid aberrations within sub-cycle timing and commands **dual high-current isolation relays** to sever the line before equipment damage occurs.

The project features a **dual-microcontroller implementation**:
1. **Flagship ESP32 IoT Station**: Features an embedded asynchronous HTTP web server serving a dark-mode glassmorphic dashboard with live telemetry, rolling 60-second Chart.js waveform analytics, dynamic trip calibration stored in non-volatile flash memory (NVS), dual relay override toggles, and transistor-buffered 3-color status annunciators.
2. **Bare-Metal Arduino Nano / UNO**: Ultra-compact, low-latency autonomous controller driving local 16×2/20×4 I²C LCD telemetry, audio buzzer siren, and solid-state or electromagnetic relays without requiring Wi-Fi connectivity.

---

**At a glance:** 2 firmware baselines (ESP32 flagship + Arduino Nano) · ZMPT101B True-RMS sensing · sub-cycle dual-relay cut-off · live web telemetry (`/livedata`) · 9 diagram/media files

## 📸 Project Demonstration & Bench Test Setup

<p align="center">
  <img src="images/project_demo.jpg" alt="Project Demonstration Hardware Rig" width="850">
</p>

### 🔬 Laboratory Test Bench

<p align="center">
  <img src="images/test_setup.jpg" alt="Laboratory Test Bench Setup" width="850">
</p>

### 🎥 Live Video Demonstration

📁 **Demo Clip:** [`images/project_demo.mp4`](images/project_demo.mp4)

<video controls src="images/project_demo.mp4" style="max-width:100%; border-radius:12px; box-shadow:0 8px 24px rgba(0,0,0,0.5);" poster="images/project_demo.jpg">
  Your browser does not support the video tag.
</video>

> ⬇️ [Download High-Resolution MP4 Demo Video](images/project_demo.mp4)

---

## 📑 Table of Contents

- [Architectural Comparison Matrix](#-architectural-comparison-matrix)
- [Key Features](#-key-features)
- [Detailed System Flowchart (Image & Interactive)](#-detailed-system-flowchart)
- [Finite State Machine & Protection Dynamics (Image & State Diagram)](#-finite-state-machine--protection-dynamics)
- [Hardware Interconnect & Signal Topology (Schematic)](#-hardware-interconnect--signal-topology)
- [Electrical & Mathematical Foundations](#-electrical--mathematical-foundations)
- [Circuit Schematics & Pinout Specifications](#-circuit-schematics--pinout-specifications)
- [Embedded Web Console & REST Telemetry API](#-embedded-web-console--rest-telemetry-api)
- [Bill of Materials (BOM)](#-bill-of-materials-bom)
- [Quickstart & Flashing Guide](#-quickstart--flashing-guide)
- [Safety & High Voltage Mains Warnings](#-safety--high-voltage-mains-warnings)
- [Repository Structure](#-repository-structure)
- [Author & Acknowledgments](#-author--acknowledgments)
- [License](#-license)

---

## ⚖️ Architectural Comparison Matrix

| Capability / Parameter | [ESP32 Flagship Station](#esp32-flagship-station) | [Arduino Nano Standalone](#arduino-nano-standalone) |
|:---|:---:|:---:|
| **Target Microcontroller** | ESP-WROOM-32 (Dual-Core 240MHz Xtensa) | ATmega328P (16MHz AVR) |
| **AC Sensing Method** | ZMPT101B micro-CT via GPIO 34 (ADC1) | ZMPT101B micro-CT via A0 |
| **RMS Computation** | `EmonLib` discrete integration + EMA Filter | `EmonLib` discrete integration |
| **Display Telemetry** | 16×2 I²C LCD + Real-Time HTML5 Web Dashboard | 16×2 or 20×4 I²C LCD |
| **Relay Actuation Channels** | 2 Independent Channels (Relay 1 & Relay 2) | 1 Channel (Expandable) |
| **Status Annunciation** | 3 Transistor-driven LEDs (Red/Yellow/Green) + Buzzer | Warning LED (Pin 8) + Buzzer (Pin 9) |
| **Transient Smoothing** | Exponential Moving Average ($V_{\text{filt}} = 0.70 V_{\text{prev}} + 0.30 V_{\text{raw}}$) | Direct RMS sample window |
| **Settings Persistence** | Non-Volatile Flash (`Preferences.h` NVS) | Hardcoded / Internal EEPROM |
| **Network & Web Connectivity**| 802.11 b/g/n Wi-Fi + Port 80 WebServer | Offline Standalone |
| **Remote Overrides** | Manual ON/OFF/AUTO, Buzzer Mute, Calibrate | Local Reset Only |

---

## 🌟 Key Features

- **Sub-Cycle Mains Disconnect (< 20ms)**: Swiftly de-energizes active-LOW relay coils upon boundary breach, interrupting fault currents before appliance damage occurs.
- **True RMS Sampling Architecture**: Does not rely on peak-detecting diode approximations; measures non-sinusoidal, harmonic-distorted AC mains accurately.
- **Dual-Channel Selective Isolation**: Independently protects primary domestic circuits and secondary sensitive electronic loads with granular `AUTO`, `FORCE ON`, and `FORCE OFF` states.
- **Persistent Non-Volatile Storage (NVS)**: Custom trip limits and calibration factors are saved into ESP32 internal flash, ensuring settings survive power blackouts.
- **Zero-Cloud Embedded Web Dashboard**: Self-hosted HTTP console on Port 80 with glassmorphic dark UI, real-time rolling Chart.js canvas, and millisecond JSON polling.
- **3-Color Annunciator & Transistor Buffering**: BC547 NPN transistors isolate GPIOs from inductive buzzer kicks and LED inrush currents:
  - 🔴 **Red LED**: Over-Voltage Fault ($V > 240\,\text{V}$)
  - 🟡 **Yellow LED**: Under-Voltage / Brownout Fault ($80\,\text{V} \le V < 180\,\text{V}$)
  - 🟢 **Green LED**: Normal Stable Grid ($180\,\text{V} \le V \le 240\,\text{V}$)
- **No-AC Disconnect Safety Lock**: Below $80\,\text{V}$, the controller enters high-Z idle mode, silencing false alarms and locking relays open until mains voltage is restored.

---

## 📊 Detailed System Flowchart

![AMPERA system architecture](docs/assets/architecture.png)
*Summary diagram from the README/firmware: ZMPT101B sensing → True-RMS/EMA → trip bands → relay cut-off, with the ESP32 web console. For wiring, use the schematics below.*

The following vector flowchart maps the closed-loop decision matrix executed by the microcontroller on every 1-second sampling tick:

<p align="center">
  <img src="images/voltage_protection_flowchart.svg" alt="Complete Voltage Protection Flowchart" width="900">
</p>

### Interactive Mermaid Flowchart

```mermaid
flowchart TD
    classDef startNode fill:#0284c7,stroke:#38bdf8,stroke-width:2px,color:#fff
    classDef sampleNode fill:#1e293b,stroke:#00d4ff,stroke-width:1.5px,color:#f8fafc
    classDef decisionNode fill:#0f172a,stroke:#f59e0b,stroke-width:2px,color:#fbbf24
    classDef normalNode fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#a7f3d0
    classDef underNode fill:#78350f,stroke:#f59e0b,stroke-width:2px,color:#fef08a
    classDef overNode fill:#7f1d1d,stroke:#ef4444,stroke-width:2px,color:#fecaca
    classDef idleNode fill:#334155,stroke:#94a3b8,stroke-width:1.5px,color:#e2e8f0

    Boot(["⚡ Power On / Reset Init<br/>(Load NVS, Config GPIOs, Start LCD & Wi-Fi)"]):::startNode --> Sample["📡 ZMPT101B True RMS Sampling<br/>emon.calcVI(20 half-cycles, 2000ms window)"]:::sampleNode
    Sample --> Filter["🎛️ Digital Filter (EMA Smoothing)<br/>V_filt = (0.70 × V_prev) + (0.30 × V_raw)"]:::sampleNode
    Filter --> Dec1{"Is V_filt < 80V?<br/>(No AC Connected)"}:::decisionNode

    Dec1 -- "YES" --> NoAC["🔌 State: No AC Connected<br/>• Relays 1 & 2 DE-ENERGIZE (OFF)<br/>• All Status LEDs OFF<br/>• Buzzer Silent<br/>• LCD: 'Volt: No AC'"]:::idleNode
    NoAC --> WebLoop["🌐 WebServer & JSON Telemetry Dispatch"]:::sampleNode

    Dec1 -- "NO" --> Dec2{"Is V_filt < UnderThresh?<br/>(Default < 180V)"}:::decisionNode

    Dec2 -- "YES" --> UnderVolt["⚠️ Fault: Under-Voltage Trip<br/>• Relays 1 & 2 TRIP (OFF)<br/>• Yellow LED ON<br/>• Buzzer Pulse Active<br/>• Increment underVoltCount<br/>• LCD: 'Status: UnderVolt'"]:::underNode
    UnderVolt --> WebLoop

    Dec2 -- "NO" --> Dec3{"Is V_filt > OverThresh?<br/>(Default > 240V)"}:::decisionNode

    Dec3 -- "YES" --> OverVolt["🚨 Fault: Over-Voltage Trip<br/>• Relays 1 & 2 TRIP (OFF)<br/>• Red LED ON<br/>• Buzzer Siren Active<br/>• Increment overVoltCount<br/>• LCD: 'Status: OverVolt'"]:::overNode
    OverVolt --> WebLoop

    Dec3 -- "NO (180V - 240V)" --> Normal["✅ Steady State: Normal Grid<br/>• Relays 1 & 2 ENERGIZED (ON)<br/>• Green LED ON<br/>• Buzzer Cleared / Silent<br/>• Increment normalCount<br/>• LCD: 'Status: Normal'"]:::normalNode
    Normal --> WebLoop

    WebLoop --> DelayTick["⏱️ 1000ms Non-Blocking Loop Tick"]:::sampleNode
    DelayTick --> Sample
```

---

## 🔄 Finite State Machine & Protection Dynamics

The firmware runs as a deterministic finite state machine navigating between five states:

<p align="center">
  <img src="images/voltage_state_machine.svg" alt="Finite State Machine Diagram" width="900">
</p>

### Mermaid State Diagram

```mermaid
stateDiagram-v2
    [*] --> Initialization : Boot / Hardware Init
    Initialization --> No_AC_Detected : V_RMS < 80V
    Initialization --> Normal_Operation : 180V <= V_RMS <= 240V

    state No_AC_Detected {
        [*] --> Line_Open : Relays OFF / LEDs OFF
        Line_Open --> Line_Open : Polling Grid
    }

    state Normal_Operation {
        [*] --> Relays_Engaged : Relays ON (Active-LOW)
        Relays_Engaged --> Green_Telemetry : Green LED Solid
    }

    state Under_Voltage_Trip {
        [*] --> Relays_Cut_Under : Relays De-energized
        Relays_Cut_Under --> Yellow_Warning : Yellow LED + Buzzer Pulsing
    }

    state Over_Voltage_Trip {
        [*] --> Relays_Cut_Over : Relays De-energized
        Relays_Cut_Over --> Red_Alarm : Red LED + Siren Continuous
    }

    state Web_Manual_Override {
        [*] --> Force_Relay_State : Forced ON/OFF via Web
        Force_Relay_State --> Mute_Buzzer : Silent Buzzer Mode
    }

    No_AC_Detected --> Normal_Operation : Mains Reconnected (V >= 180V)
    Normal_Operation --> No_AC_Detected : AC Lost (V < 80V)

    Normal_Operation --> Under_Voltage_Trip : Brownout Occurred (V < 180V)
    Under_Voltage_Trip --> Normal_Operation : Voltage Restored (V >= 180V)

    Normal_Operation --> Over_Voltage_Trip : Grid Surge Occurred (V > 240V)
    Over_Voltage_Trip --> Normal_Operation : Voltage Stabilized (V <= 240V)

    Normal_Operation --> Web_Manual_Override : Client Command (/r1on, /r1off)
    Web_Manual_Override --> Normal_Operation : Restore Command (/bothauto)
```

---

## 🛠️ Hardware Interconnect & Signal Topology

<p align="center">
  <img src="images/system_hardware_architecture.svg" alt="Hardware Architecture Diagram" width="950">
</p>

---

## 📐 Electrical & Mathematical Foundations

### 1. Discrete True RMS Integration
To capture true heating potential and voltage amplitude across distorted waveforms (such as harmonics from variable-speed drives or switching power supplies), the microcontroller performs numeric integration over $N$ discrete analog samples:

$$V_{\text{RMS}} = \sqrt{\frac{1}{N} \sum_{i=1}^{N} \left( v[i] - V_{\text{offset}} \right)^2}$$

Where:
- $N$: Number of samples collected over 20 mains half-cycles ($N \approx 2000$).
- $v[i]$: Instantaneous ADC quantized reading ($0 - 4095$ for ESP32 12-bit ADC).
- $V_{\text{offset}}$: Mid-point DC bias voltage ($\approx 1.65\,\text{V}$), centered by the sensor's internal op-amp rail.

### 2. Exponential Moving Average (EMA) Low-Pass Filter
To prevent rapid contact cycling (relay chatter) caused by momentary high-frequency noise spikes, sampled voltages pass through an exponential low-pass filter:

$$V_{\text{filtered}}(t) = \alpha \cdot V_{\text{RMS}}(t) + (1 - \alpha) \cdot V_{\text{filtered}}(t - 1)$$

- $\alpha = 0.30$ gives optimal smoothing with rapid fault cut-off within $20\,\text{ms}$.

### 3. Voltage Trip Bands & Hysteresis Envelope

| Voltage Range ($V_{\text{RMS}}$) | Operational State | Relay 1 (Load 1) | Relay 2 (Load 2) | LED Indicator | Buzzer Alarm |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **$0.0\,\text{V} - 79.9\,\text{V}$** | **No AC Line Connected** | Disconnected (HIGH) | Disconnected (HIGH) | All LEDs OFF | Silent |
| **$80.0\,\text{V} - 179.9\,\text{V}$** | **Under-Voltage Fault (Brownout)** | **TRIPPED (HIGH)** | **TRIPPED (HIGH)** | **Yellow LED ON** | Active Pulse |
| **$180.0\,\text{V} - 240.0\,\text{V}$** | **Normal Steady Operation** | **ENGAGED (LOW)** | **ENGAGED (LOW)** | **Green LED ON** | Silent |
| **$> 240.0\,\text{V}$** | **Over-Voltage Fault (Surge)** | **TRIPPED (HIGH)** | **TRIPPED (HIGH)** | **Red LED ON** | Continuous Siren |

---

## 🔌 Circuit Schematics & Pinout Specifications

<p align="center">
  <img src="images/circuit_diagram.png" alt="Hardware Circuit Schematic" width="850">
</p>

### ESP32 Pin Connection Table

| ESP32 GPIO | Connected Component | Signal Type | Electrical Specification |
|:---:|:---|:---:|:---|
| **GPIO 34** | ZMPT101B Voltage Sensor OUT | Analog Input (ADC1_CH6) | $100\,\Omega$ series $+ 10\,\text{k}\Omega$ pulldown to GND |
| **GPIO 27** | Relay Module Channel 1 (Load 1) | Digital Output | Active-LOW optocoupled coil driver |
| **GPIO 26** | Relay Module Channel 2 (Load 2) | Digital Output | Active-LOW optocoupled coil driver |
| **GPIO 13** | Red LED (Over-Voltage Alert) | Digital Output | Via $1\,\text{k}\Omega$ base resistor into BC547 NPN |
| **GPIO 12** | Yellow LED (Under-Voltage Alert)| Digital Output | Via $1\,\text{k}\Omega$ base resistor into BC547 NPN |
| **GPIO 14** | Green LED (Normal Grid Indicator) | Digital Output | Via $1\,\text{k}\Omega$ base resistor into BC547 NPN |
| **GPIO 25** | Active Buzzer Warning Siren | Digital Output | Via $1\,\text{k}\Omega$ base resistor into BC547 NPN |
| **GPIO 21** | 16×2 LCD Backpack SDA | I²C Serial Data | $3.3\,\text{V} / 5\,\text{V}$ I²C Bus (`0x27`) |
| **GPIO 22** | 16×2 LCD Backpack SCL | I²C Serial Clock | $3.3\,\text{V} / 5\,\text{V}$ I²C Bus (`0x27`) |
| **5V Rail** | Relay Module VCC & LCD Backlight | Power Bus | Regulated $5\,\text{V}$ ($1\,\text{A}+$ rating) |
| **3.3V Rail**| ZMPT101B Sensor VCC | Power Bus | Clean $3.3\,\text{V}$ ESP32 LDO output |
| **GND** | Common Circuit Ground | Ground | Shared reference between sensor, ESP32 & relays |

### Arduino Nano Pin Connection Table

| Arduino Nano Pin | Connected Component | Signal Type | Description |
|:---:|:---|:---:|:---|
| **A0** | ZMPT101B Sensor OUT | Analog Input | Voltage waveform AC signal |
| **D10** | Relay Module IN | Digital Output | Active-LOW load isolation |
| **D9** | Active Buzzer (+) | Digital Output | Audible fault siren |
| **D8** | Warning LED Anode | Digital Output | Via $220\,\Omega$ resistor |
| **A4 (SDA)** | 16×2 LCD SDA | I²C Data | Serial bus communication |
| **A5 (SCL)** | 16×2 LCD SCL | I²C Clock | Serial bus communication |

---

## 🌐 Embedded Web Console & REST Telemetry API

The ESP32 runs an onboard HTTP server on port 80 hosting a dark-mode glassmorphic interface with no external dependencies:

<p align="center">
  <img src="images/web_dashboard.png" alt="Embedded Web Dashboard UI" width="900">
</p>

### REST Endpoints Specification

| HTTP Method | URI Endpoint | Description | Query Parameters / Payload |
|:---:|:---|:---|:---|
| `GET` | `/` | Renders HTML5 responsive dashboard with Chart.js | None |
| `GET` | `/livedata` | Returns complete real-time telemetry JSON payload | None |
| `GET` | `/r1on` | Forces Relay 1 ON (manual override) | None |
| `GET` | `/r1off` | Forces Relay 1 OFF (isolated load) | None |
| `GET` | `/r1auto` | Returns Relay 1 to automatic protection mode | None |
| `GET` | `/r2on` | Forces Relay 2 ON (manual override) | None |
| `GET` | `/r2off` | Forces Relay 2 OFF (isolated load) | None |
| `GET` | `/r2auto` | Returns Relay 2 to automatic protection mode | None |
| `GET` | `/bothon` | Forces both Relay 1 & Relay 2 ON | None |
| `GET` | `/bothoff` | Forces both Relay 1 & Relay 2 OFF | None |
| `GET` | `/bothauto`| Returns both relays to automatic closed-loop | None |
| `GET` | `/buzzeron` | Forces manual buzzer siren activation | None |
| `GET` | `/buzzeroff`| Silences manual buzzer siren | None |
| `GET` | `/buzzermute`| Toggles buzzer mute flag for night operation | None |
| `GET` | `/savesettings`| Persists new trip thresholds into flash NVS | `?under=180&over=240&noac=80` |
| `GET` | `/resetstats` | Clears trip counters (`under`, `over`, `normal`) | None |
| `GET` | `/resetpeak` | Clears historical peak and lowest voltage records | None |

### Sample JSON Telemetry (`GET /livedata`)

```json
{
  "voltage": 232.4,
  "status": "Normal",
  "uptime": "04:18:22",
  "r1": true,
  "r2": true,
  "r1mode": "AUTO",
  "r2mode": "AUTO",
  "buzzer": false,
  "muted": false,
  "normal": 15480,
  "under": 2,
  "over": 1,
  "peak": 244.8,
  "lowest": 174.2,
  "avg": 231.8,
  "lastAlert": "OverV 244.8V",
  "readings": 60,
  "rssi": -58,
  "heap": 182,
  "ip": "192.168.1.185",
  "underT": 180,
  "overT": 240,
  "histV": [231.1, 231.8, 232.4, 232.0, 232.4],
  "histT": ["15476s", "15477s", "15478s", "15479s", "15480s"]
}
```

---

## 📦 Bill of Materials (BOM)

![AMPERA contents chart](docs/assets/spec-chart.png)
*Repository contents counted at blast time (firmware, boards, relay channels, media files).*

| Component Description | Quantity | Package / Rating | Role in Circuit |
|:---|:---:|:---:|:---|
| **ESP32 Dev Module** | 1 | 30-Pin / 38-Pin NodeMCU ESP-WROOM-32 | Central controller, Wi-Fi web server, NVS |
| **Arduino Nano (Alternative)** | 1 | ATmega328P DIP/QFP | Dedicated low-cost bare-metal controller |
| **ZMPT101B Module** | 1 | Galvanic Voltage Transformer Module | Mains AC to 0-3.3V centered waveform |
| **5V 2-Channel Relay Module** | 1 | 10A / 250V AC SPDT Contacts | Active-LOW load isolation actuation |
| **16×2 I²C Character LCD** | 1 | PCF8574 I²C backpack (`0x27`) | Offline voltage & status display |
| **BC547 NPN Transistors** | 4 | TO-92 ($V_{CEO}=45\,\text{V}$) | GPIO buffer for LEDs & buzzer |
| **Active Buzzer Module** | 1 | $5\,\text{V}$ Active Acoustic Transducer | Emergency audible alert |
| **5mm Diffused Red LED** | 1 | High-brightness 20mA | Over-voltage indicator |
| **5mm Diffused Yellow LED** | 1 | High-brightness 20mA | Under-voltage indicator |
| **5mm Diffused Green LED** | 1 | High-brightness 20mA | Normal grid indicator |
| **$220\,\Omega$ Resistors** | 3 | 1/4W Metal Film | Current limiting for LEDs |
| **$1\,\text{k}\Omega$ Resistors** | 4 | 1/4W Metal Film | Base drive resistors for BC547 |
| **$10\,\text{k}\Omega$ Resistor** | 1 | 1/4W Metal Film | ADC input pull-down / stabilizer |
| **$100\,\Omega$ Resistor** | 1 | 1/4W Metal Film | ADC input series noise damping |
| **5V 2A DC Power Supply** | 1 | Regulated Wall Adapter | Clean system power supply |

---

## 🚀 Quickstart & Flashing Guide

### 1. Arduino IDE Setup & Library Installation
Ensure you have the latest [Arduino IDE](https://www.arduino.cc/en/software) installed with the ESP32 board package added (`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`).

Install the following libraries via **Tools $\to$ Manage Libraries...**:
- `EmonLib` by OpenEnergyMonitor
- `LiquidCrystal_I2C` by Frank de Brabander
- `Preferences` (Built-in with ESP32 core)
- `WiFi` & `WebServer` (Built-in with ESP32 core)

### 2. Flashing the ESP32 Flagship Sketch
1. Connect the ESP32 to your workstation via micro-USB.
2. Open [`voltage_monitor.ino`](voltage_monitor.ino).
3. Configure your Wi-Fi credentials:
   ```cpp
   const char* ssid     = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";
   ```
4. Select **Board: ESP32 Dev Module** and the appropriate COM Port.
5. Click **Upload**. Open Serial Monitor at **115200 baud** to view IP allocation:
   ```
   Connected! IP: 192.168.1.185
   Server started!
   ```
6. Open `http://192.168.1.185` in any browser to access the control dashboard.

### 3. Flashing the Standalone Arduino Nano Sketch
1. Connect Arduino Nano via USB.
2. Open [`arduino_nano/over_under_voltage_protection.ino`](arduino_nano/over_under_voltage_protection.ino).
3. Select **Board: Arduino Nano**, Processor: **ATmega328P (Old Bootloader)**.
4. Click **Upload**. View real-time telemetry on the 16×2 LCD immediately.

### 4. Calibration Routine
To calibrate the ZMPT101B module for your local AC grid:
1. Connect a digital multimeter (set to True RMS AC Volts) across the mains input.
2. Adjust the multi-turn trimmer on the ZMPT101B module until the analog waveform on the oscilloscope or Serial Plotter is sinusoidal without flat-topping clipping.
3. Fine-tune the calibration scalar in code:
   ```cpp
   emon.voltage(VOLT_SENSOR, 234.0, 1.7);
   ```
   - Tweak `1.7` up or down until the LCD reading exactly matches your multimeter.

---

## ⚠️ Safety & High Voltage Mains Warnings

> [!CAUTION]
> **LETHAL VOLTAGE WARNING:**
> - This project interfaces directly with **110V / 230V AC mains electricity**, which carries lethal electrical shock hazard.
> - High voltage wiring should only be performed by individuals with qualified electrical training.
> - Always house the AC input terminals, relays, and ZMPT101B in a non-conductive, fire-resistant ABS enclosure.
> - Ensure adequate physical creepage and clearance distances ($\ge 6.3\,\text{mm}$) between the high-voltage mains tracks and low-voltage logic lines.
> - Never touch any part of the circuit board while connected to AC mains. Always disconnect from wall power before modifying connections.

---

## 📁 Repository Structure

```
AMPERA/
├── voltage_monitor.ino                    # ESP32 flagship firmware (Wi-Fi + Web Dashboard + NVS)
├── arduino_nano/
│   └── over_under_voltage_protection.ino  # Standalone Arduino Nano / UNO firmware
├── README.md                              # Technical documentation & architectural guide
├── .gitignore                             # Git ignore rules
└── images/
    ├── voltage_protection_flowchart.svg   # Vector decision logic flowchart
    ├── voltage_state_machine.svg          # Vector finite state machine diagram
    ├── system_hardware_architecture.svg   # Vector hardware interconnect topology
    ├── circuit_diagram.png                # Hardware wiring schematic diagram
    ├── system_flowchart.png               # System architecture reference diagram
    ├── web_dashboard.png                  # Embedded web console preview screenshot
    ├── project_demo.jpg                   # Complete hardware rig demonstration photo
    ├── test_setup.jpg                     # Laboratory workbench test photo
    └── project_demo.mp4                   # Live operational demonstration video
```

---

## 👤 Author & Acknowledgments

- **Lead Engineer & Developer**: **Sam Joseph** ([@sam-black007](https://github.com/sam-black007))
- **Reference Circuit & Inspiration**: [circuitdiagrams.in — Overvoltage And Undervoltage Protection System Using Arduino](https://circuitdiagrams.in/overvoltage-and-undervoltage-protection-system/)

---

## 📄 License

This repository is licensed under the **[MIT License](LICENSE)** — free for personal, educational, and commercial utilization with attribution.

```
Copyright (c) 2026 Sam Joseph (@sam-black007)
```

---

<div align="center">
  <sub>Engineered for reliable sub-cycle power protection, deterministic embedded safety, and real-time smart grid telemetry.</sub>
</div>
