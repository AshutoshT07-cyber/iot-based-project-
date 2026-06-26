# IoT Patient Health Monitoring System Using Arduino UNO and ESP8266

## Abstract

The IoT Patient Health Monitoring System is designed to monitor a patient's heart rate and body temperature in real time. The system uses a Pulse Sensor and an LM35 temperature sensor connected to an Arduino UNO. The measured data is displayed on a 16×2 LCD and transmitted to the ESP8266 Wi-Fi module. The ESP8266 uploads the data to the ThingSpeak cloud platform using an HTTP GET request and a Write API Key. Doctors or caregivers can monitor the patient's health remotely through ThingSpeak graphs.

---

# 1. Introduction

Remote patient monitoring is an important application of the Internet of Things (IoT). It enables continuous monitoring of vital health parameters without requiring the patient to remain in a hospital. This project measures heart rate (BPM) and body temperature, displays the readings locally on an LCD, and uploads them to the cloud using the ESP8266 Wi-Fi module.

---

# 2. Objectives

* Measure patient's heart rate using a pulse sensor.
* Measure body temperature using an LM35 sensor.
* Display real-time values on a 16×2 LCD.
* Upload sensor data to ThingSpeak using ESP8266.
* Enable remote monitoring through the Internet.

---

# 3. Components Used

* Arduino UNO
* ESP8266 Wi-Fi Module
* Pulse Sensor
* LM35 Temperature Sensor
* 16×2 LCD Display
* 10 kΩ Potentiometer
* 220 Ω, 1 kΩ and 2 kΩ Resistors
* LED
* Breadboard
* Jumper Wires
* 5 V Power Supply

---

# 4. Software Used

* Arduino IDE
* ThingSpeak Cloud Platform
* ESP8266 AT Firmware

---

# 5. Working Principle

1. Arduino initializes all peripherals.
2. ESP8266 connects to the Wi-Fi network using AT commands.
3. The pulse sensor measures the patient's heartbeat every 2 ms using a Timer2 interrupt.
4. The LM35 measures body temperature.
5. Arduino calculates BPM and temperature.
6. Readings are displayed on the LCD.
7. Arduino sends the data to ESP8266 through UART (SoftwareSerial at 9600 baud).
8. ESP8266 sends an HTTP GET request containing the Write API Key and sensor values.
9. ThingSpeak validates the API key, stores the data, and updates the graphs.
10. The process repeats continuously.

---

# 6. Block Diagram

Pulse Sensor + LM35 → Arduino UNO → ESP8266 → Wi-Fi Router → Internet → ThingSpeak Cloud → Graphs

---

# 7. Flowchart

Start

↓

Power ON

↓

Initialize Arduino & ESP8266

↓

Connect to Wi-Fi

↓

Read Pulse & Temperature

↓

Calculate BPM & Temperature

↓

Display on LCD

↓

Send Data to ESP8266

↓

HTTP GET Request to ThingSpeak

↓

Store Data & Update Graph

↓

Repeat Continuously

---

# 8. Advantages

* Real-time health monitoring.
* Remote access through the Internet.
* Low-cost and portable.
* Easy to operate.
* Continuous patient monitoring.

---

# 9. Applications

* Hospitals
* Home healthcare
* Elderly patient monitoring
* Rural healthcare
* Telemedicine

---

# 10. Future Scope

* Add ECG sensor.
* Add SpO₂ sensor.
* Send SMS or email alerts during emergencies.
* Develop an Android mobile application.
* Store patient history in a cloud database.

---

# 11. Conclusion

The IoT Patient Health Monitoring System successfully monitors heart rate and body temperature and uploads the data to the ThingSpeak cloud using the ESP8266 Wi-Fi module. The system provides continuous and remote monitoring, making it useful for hospitals, home healthcare, and telemedicine applications.

---

# 12. References

1. Arduino UNO Documentation.
2. ESP8266 AT Command Manual.
3. ThingSpeak Documentation.
4. LM35 Datasheet.
5. Pulse Sensor Documentation.
