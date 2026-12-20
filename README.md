# ESP32 Smart Environmental Monitoring and Safety System

### An IoT-Based Real-Time Environmental Monitoring and Safety Solution

[![Platform](https://img.shields.io/badge/Platform-ESP32-blue)](https://www.espressif.com/)
[![IoT](https://img.shields.io/badge/IoT-ThingSpeak-orange)](https://thingspeak.mathworks.com/)
[![Simulation](https://img.shields.io/badge/Simulation-Wokwi-green)](https://wokwi.com/)
[![Language](https://img.shields.io/badge/Language-Embedded%20C%2FC%2B%2B-lightgrey)](https://www.arduino.cc/)

## 1. Project Overview

The **ESP32 Smart Environmental Monitoring and Safety System** is an IoT-based embedded systems project developed using the ESP32 microcontroller.

This project integrates multiple sensors to continuously monitor environmental conditions and detect potential safety hazards. It measures temperature, humidity, light intensity, smoke levels, human motion, and the distance of nearby objects.

The collected sensor readings are displayed on an OLED display and can be transmitted to the ThingSpeak IoT cloud platform for remote monitoring and data visualization.

The circuit is also designed and tested using the Wokwi online simulator.

## 2. Project Objectives

- Develop a real-time environmental monitoring system.
- Monitor temperature and humidity conditions.
- Detect smoke and potential gas-related hazards.
- Identify human movement using a PIR motion sensor.
- Detect nearby objects using an ultrasonic sensor.
- Automatically control lighting based on surrounding brightness.
- Display sensor readings through an OLED display.
- Enable IoT-based remote monitoring using ThingSpeak.

## 3. Hardware Components

| S.No | Component | Purpose |
|---|---|---|
| 1 | ESP32 DevKit V1 | Main microcontroller |
| 2 | OLED SSD1306 | Sensor data visualization |
| 3 | DHT11 | Temperature and humidity monitoring |
| 4 | LDR Sensor | Light intensity detection |
| 5 | HC-SR04 | Distance and object detection |
| 6 | PIR Motion Sensor | Human motion detection |
| 7 | MQ-2 Smoke Sensor | Smoke and gas detection |
| 8 | LEDs | Visual alerts and indication |

**Note:** The Wokwi simulation uses DHT22, while the physical hardware version uses DHT11.

## 4. Software and Technologies

- Arduino IDE
- Embedded C / C++
- ESP32 Microcontroller
- Wokwi Simulator
- ThingSpeak IoT Platform
- Wi-Fi Communication
- I2C Communication
- Git and GitHub

## 5. System Features

### Environmental Monitoring
Measures temperature and humidity using the DHT sensor.

### Smoke and Gas Detection
Uses the MQ-2 sensor to monitor smoke and gas levels.

### Human Motion Detection
Uses the PIR motion sensor to detect human movement.

### Object Detection
Uses the HC-SR04 ultrasonic sensor to measure the distance of nearby objects.

### Automatic Lighting
Uses an LDR sensor to detect darkness and automatically switch ON the night-light LED.

### OLED Monitoring
Displays sensor readings and detection status on the SSD1306 OLED display. The display cycles through different sensor information.

### IoT Cloud Monitoring
Uploads sensor readings to ThingSpeak through ESP32 Wi-Fi connectivity.

## 6. ESP32 Pin Configuration

| Component | ESP32 GPIO |
|---|---|
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| DHT Data | GPIO 4 |
| Ultrasonic TRIG | GPIO 5 |
| Ultrasonic ECHO | GPIO 18 |
| PIR OUT | GPIO 19 |
| Night Light LED | GPIO 25 |
| Alert LED | GPIO 26 |
| MQ-2 Analog Output | GPIO 34 |
| LDR Analog Output | GPIO 35 |

## 7. ThingSpeak IoT Dashboard

ThingSpeak is integrated with the ESP32 to collect, store, and visualize sensor readings through the cloud.

**Channel Name:** smart home

**Channel ID:** 3613756

**Live IoT Dashboard:**

[OPEN THINGSPEAK DASHBOARD](https://thingspeak.mathworks.com/channels/3613756)

### ThingSpeak Data Fields

| Field | Sensor Information |
|---|---|
| Field 1 | MQ-2 Smoke Sensor Value |
| Field 2 | Ultrasonic Distance (cm) |
| Field 3 | Temperature (°C) |
| Field 4 | Humidity (%) |
| Field 5 | PIR Motion Detection (0/1) |
| Field 6 | LDR Sensor Value |
| Field 7 | Darkness Status (0/1) |
| Field 8 | Alert Status (0/1) |

**Data Upload Interval:** 15 seconds

The system uses Wi-Fi connectivity to transmit sensor data to the ThingSpeak cloud platform.

## 8. Wokwi Circuit Simulation

The circuit connections and ESP32 program are also implemented in the Wokwi online simulation environment.

**Live Wokwi Simulation:**

[OPEN WOKWI PROJECT](https://wokwi.com/projects/483903623152764929)

Simulation files:

- `diagram.json` – Circuit diagram and component connections.
- `wifi-scan.ino` – ESP32 Arduino program.
- `libraries.txt` – Required library configuration, if included.

The simulation helps verify the circuit configuration and program operation before physical hardware implementation.

**Note:** The Wokwi code currently contains placeholder ThingSpeak credentials. Configure your own channel ID and write API key to enable cloud uploads from the simulation.

## 9. Working Principle

1. The ESP32 initializes all connected sensors and the OLED display.
2. The system establishes a Wi-Fi connection.
3. Sensors collect environmental and safety-related data.
4. The ESP32 processes the sensor readings.
5. The OLED displays sensor values and detection conditions.
6. The LDR automatically controls the night-light LED.
7. The alert LED indicates detected conditions.
8. Sensor data is uploaded to ThingSpeak every 15 seconds when Wi-Fi is connected.

## 10. Required Arduino Libraries

Install the following libraries through Arduino IDE Library Manager:

- ThingSpeak
- Adafruit GFX Library
- Adafruit SSD1306
- DHT sensor library by Adafruit

The ESP32 board package must also be installed in Arduino IDE.

## 11. Project Demonstration

Project hardware setup, circuit connections, and working demonstration are available in this repository.

## 12. Future Enhancements

- Mobile application integration.
- Real-time emergency notifications.
- Advanced environmental data analysis.
- Improved cloud-based monitoring.
- Additional safety sensors and automation features.

## 13. Project Developer

**Ashok Kumar S**

B.E. Electronics and Communication Engineering

**Areas of Interest:**
- Embedded Systems
- Internet of Things (IoT)
- Microcontrollers
- Sensor Integration
- Firmware Development

## 14. Repository Links

- **GitHub Repository:** [ESP32 Smart Environmental Monitoring and Safety System](https://github.com/ashokkumar8072-emd/ESP32-Smart-Environment-and-Safety-Monitoring-System)
- **Wokwi Simulation:** [View Circuit and Simulation](https://wokwi.com/projects/483903623152764929)
- **ThingSpeak Dashboard:** [View IoT Sensor Data](https://thingspeak.mathworks.com/channels/3613756)

---

**Developed as an Embedded Systems and IoT Project.**

If you find this project useful, consider giving this repository a star!
