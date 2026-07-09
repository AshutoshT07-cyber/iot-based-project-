# 🏥 IoT Patient Health Monitoring System

> Real-time heart rate and temperature monitoring using Arduino, ESP8266, and ThingSpeak IoT platform.

![Arduino](https://img.shields.io/badge/Arduino-Uno%20%2F%20Nano-00979D?style=flat&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/WiFi-ESP8266-blue?style=flat)
![ThingSpeak](https://img.shields.io/badge/IoT-ThingSpeak-orange?style=flat)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

---

## 📌 Overview

This project is an **IoT-based patient health monitoring system** that continuously reads a patient's **heart rate (BPM)** and **surrounding temperature (°F)** and uploads the data to the cloud in real time via **ThingSpeak**. The data can be monitored from any browser, anywhere in the world.

### Key Features

- Real-time BPM detection using interrupt-driven pulse sensing (Timer2, 500Hz sampling)
- Analog temperature measurement with LM35 (no external calibration needed)
- Live data display on a 16×2 LCD
- Wi-Fi data upload to ThingSpeak via ESP8266 AT commands
- Remote monitoring from any browser worldwide

---

## 🧰 Components

| Component | Quantity | Purpose |
|---|---|---|
| Arduino Uno / Nano | 1 | Main microcontroller |
| ESP8266-01 Wi-Fi Module | 1 | Internet connectivity |
| Pulse Sensor | 1 | Heart rate (BPM) detection |
| LM35 Temperature Sensor | 1 | Ambient temperature reading |
| 16×2 LCD Display | 1 | Local data display |
| 10K Potentiometer | 1 | LCD contrast control |
| LED (any colour) | 1 | Heartbeat blink indicator |
| 2.2K Resistor | 1 | Voltage divider (ESP8266 RX) |
| 1K Resistor | 1 | Voltage divider (ESP8266 RX) |
| 220Ω Resistor | 1 | LED current limiting |
| Breadboard + Wires | — | Circuit assembly |

---

## 🔌 Circuit Connections

### Pulse Sensor → Arduino
| Pulse Sensor Pin | Arduino Pin |
|---|---|
| Signal (S) | A0 |
| VCC | 5V |
| GND | GND |

### LM35 Temperature Sensor → Arduino
| LM35 Pin | Arduino Pin |
|---|---|
| Output (middle) | A1 |
| VCC (+) | 5V |
| GND (–) | GND |

### 16×2 LCD → Arduino
| LCD Pin | Arduino Pin | Notes |
|---|---|---|
| Pin 1 (VSS) | GND | |
| Pin 2 (VDD) | 5V | |
| Pin 3 (V0) | Potentiometer wiper | Contrast control |
| Pin 4 (RS) | D12 | |
| Pin 5 (RW) | GND | Write mode |
| Pin 6 (E) | D11 | |
| Pin 11 (D4) | D5 | |
| Pin 12 (D5) | D4 | |
| Pin 13 (D6) | D3 | |
| Pin 14 (D7) | D2 | |
| Pin 15 (A) | 5V | Backlight |
| Pin 16 (K) | GND | Backlight |

### ESP8266-01 → Arduino
| ESP8266 Pin | Connects To | Notes |
|---|---|---|
| VCC (pin 8) | 3.3V | **3.3V only — 5V will destroy it** |
| CH_EN (pin 4) | 3.3V | Must be HIGH to enable chip |
| GND (pin 1) | GND | |
| TX (pin 2) | Arduino D9 | Direct connection |
| RX (pin 7) | Arduino D10 via **2.2K + 1K voltage divider** | Converts 5V → 3.3V |

### LED → Arduino
| LED | Arduino Pin |
|---|---|
| Anode (+) | D7 via 220Ω resistor |
| Cathode (–) | GND |

> ⚠️ **Important:** The ESP8266 RX pin operates at 3.3V. Connecting it directly to Arduino's 5V TX output will permanently damage the module. Always use the 2.2K + 1K voltage divider. Formula: `Vout = 5V × 1000 / (2200 + 1000) ≈ 3.125V`

---

## ⚙️ How It Works

### System Block Diagram

```
[Pulse Sensor] ──── A0 ──┐
                          ├──► [Arduino Uno/Nano] ──► [16×2 LCD]
[LM35 Sensor]  ──── A1 ──┘         │
                                    │ SoftwareSerial (D9/D10)
                                    ▼
                              [ESP8266-01]
                                    │ HTTP GET over Wi-Fi
                                    ▼
                            [ThingSpeak Server]
                                    │
                                    ▼
                         [Remote Browser / Dashboard]
```

### Working Flow

**Step 1 — Startup**
Arduino initialises the LCD, displays "Patient Health Monitoring", then sends AT commands to configure the ESP8266: sets Wi-Fi mode, resets the module, enables multi-connections, and joins the Wi-Fi network.

**Step 2 — Pulse Detection (Interrupt-driven)**
Timer2 is configured to fire an ISR (Interrupt Service Routine) every 2ms at 500Hz. Each interrupt reads the analog signal from the pulse sensor, tracks waveform peaks and troughs, detects the heartbeat threshold crossing, and calculates:
- `IBI` = time between consecutive beats (ms)
- `BPM = 60000 / average of last 10 IBI values`

**Step 3 — Temperature Reading**
Every main loop iteration calls `read_temp()`:
```
raw  = analogRead(A1)
mV   = (raw / 1024.0) × 5000
°C   = mV / 10
°F   = (°C × 9/5) + 32
```

**Step 4 — LCD Update**
After each temperature read, the LCD is refreshed:
```
Line 1: BPM  : 82
Line 2: Temp.: 97.43 F
```

**Step 5 — Upload to ThingSpeak**
The `esp_8266()` function:
1. Opens TCP connection: `AT+CIPSTART=4,"TCP","184.106.153.149",80`
2. Sends HTTP GET: `GET /update?api_key=<KEY>&field1=<temp>&field2=<bpm>`
3. ThingSpeak stores and plots the data on the channel dashboard

---

## 🛠️ Software Setup

### Libraries Required

Install these via **Arduino IDE → Tools → Manage Libraries**:

- `LiquidCrystal` (built-in)
- `SoftwareSerial` (built-in)

### ThingSpeak Setup

1. Create a free account at [thingspeak.com](https://thingspeak.com)
2. Create a new **Channel** with two fields:
   - Field 1: `Temperature`
   - Field 2: `BPM`
3. Go to **API Keys** tab → copy your **Write API Key**
4. Paste it into the code:
   ```cpp
   String apiKey = "YOUR_API_KEY_HERE";
   ```

### Wi-Fi Credentials

Update these lines in the code with your network details:
```cpp
String cmd = "AT+CWJAP=\"YourWiFiName\",\"YourPassword\"";
```

### Upload Steps

1. Assemble the circuit as shown above
2. Open `IoT_Health_Monitor.ino` in Arduino IDE
3. Select your board: **Tools → Board → Arduino Uno** (or Nano)
4. Select the correct COM port
5. Upload the sketch
6. Open Serial Monitor at **115200 baud** to watch AT command responses

---

## 📊 Output

**LCD Display:**
```
BPM  : 82
Temp.: 97.43 F
```

**ThingSpeak Dashboard:**
- Field 1 graph: Temperature (°F) over time
- Field 2 graph: Heart rate (BPM) over time
- Accessible from any browser after logging into your ThingSpeak channel

---

## 📂 Project Structure

```
IoT-Patient-Health-Monitor/
│
├── IoT_Health_Monitor.ino     # Main Arduino sketch
├── README.md                  # This file
└── circuit/
    └── schematic.png          # Circuit diagram image
```

---

## ⚡ Technical Notes

| Parameter | Value |
|---|---|
| Pulse sensor sampling rate | 500 Hz (every 2ms via Timer2) |
| BPM calculation | Rolling average of last 10 IBI values |
| Temperature accuracy | ±0.25°C (LM35 datasheet) |
| ESP8266 operating voltage | 3.3V only |
| Serial communication | SoftwareSerial at 9600 baud |
| Hardware serial (debug) | 115200 baud |
| ThingSpeak update interval | ~3 seconds per loop |

---

## 🔍 Troubleshooting

| Problem | Likely Cause | Fix |
|---|---|---|
| ESP8266 not responding | Wrong baud rate or wiring | Check D9/D10 connections; ensure 3.3V supply |
| No BPM reading | Sensor not seated on fingertip | Press sensor firmly; reduce ambient light |
| LCD blank | Contrast not set | Adjust 10K potentiometer |
| ThingSpeak not updating | Wrong API key or Wi-Fi creds | Check apiKey variable and AT+CWJAP command |
| ESP8266 gets hot / dies | RX connected directly to 5V | Add 2.2K + 1K voltage divider on RX line |

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- Pulse sensor algorithm based on the open-source PulseSensor.com library
- IoT platform: [ThingSpeak](https://thingspeak.com) by MathWorks
- Reference: [How to Electronics](https://how2electronics.com)
