# Smart Health Monitoring System

An ESP32-based IoT Smart Health Monitoring System designed to monitor multiple physiological parameters and visualize collected data through ThingSpeak Cloud and a mobile dashboard.

# Working Video
Drive link - https://drive.google.com/file/d/17E9CeZfE_B1PDnLZ8pAZZyXjQ6LkjkI_/view?usp=sharing

## Project Overview

The Smart Health Monitoring System integrates multiple sensors, embedded hardware, wireless communication and cloud computing to demonstrate patient-wise health monitoring.

The system monitors:

- Heart Rate (BPM)
- Oxygen Saturation (SpO2)
- ECG Signal
- Body Temperature
- Experimental Optical Glucose Estimation

The ESP32 acts as the main controller, acquiring sensor data, processing measurements, displaying results on an OLED and uploading selected information to ThingSpeak Cloud.

## Key Features

- Multi-parameter health monitoring.
- ESP32-based embedded system.
- Heart Rate and SpO2 measurement using MAX30102.
- ECG signal acquisition using AD8232 and ADS1115.
- Body temperature measurement using DS18B20.
- Experimental optical glucose estimation.
- PCA9548A I2C multiplexer for sensor interfacing.
- OLED-based real-time result display.
- Patient-wise measurement sessions.
- ThingSpeak Cloud data storage and visualization.
- Raspberry Pi 4-based serial monitoring and diagnostics.
- Mobile dashboard for viewing health-related information.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main controller |
| MAX30102 (2 Modules) | Heart Rate, SpO2 and experimental optical estimation |
| AD8232 | ECG signal acquisition |
| ADS1115 | 16-bit Analog-to-Digital Conversion |
| DS18B20 | Temperature measurement |
| PCA9548A | I2C Multiplexer |
| OLED Display | Local data visualization |
| Raspberry Pi 4 | Serial monitoring |
| Push Buttons | Measurement control |

## Software and Technologies

- Embedded C/C++
- Arduino IDE
- Python 3
- Thonny IDE
- ThingSpeak Cloud
- Wi-Fi Communication
- HTTP Communication
- I2C Protocol
- UART Serial Communication

## System Architecture

Sensors → ESP32 → Data Processing → OLED Display

ESP32 → Wi-Fi → ThingSpeak Cloud → Mobile Dashboard

ESP32 → USB Serial → Raspberry Pi 4

## ThingSpeak Cloud Data Fields

1. Heart Rate
2. SpO2
3. Experimental Glucose Estimate
4. Temperature
5. ECG Preview
6. Patient ID
7. Age
8. Gender

## Project Funding

This project received **₹40,000 under the Institution of Engineers (India) – IEI R&D Grant-in-Aid Scheme**.

## Project Team

- Yogeshwaran G R
- Yooghasurya V S

**Institution:** K.L.N. College of Engineering  
**Department:** Electronics and Communication Engineering

## Project Limitations

This is an educational and experimental prototype. The optical SpO2 and glucose estimation methods have not been clinically validated. ECG output is not intended for clinical diagnosis. The mobile dashboard is demonstrated in the project report, but its complete application source code is not included.

## Future Enhancements

- Improved sensor calibration and accuracy.
- Secure patient data storage.
- Emergency notification system.
- Enhanced mobile application.
- Authorized remote monitoring.
- AI-based health data analysis.

## Disclaimer

This project is developed for educational, research and experimental purposes only. It is not a certified medical device and must not be used for medical diagnosis or treatment decisions.
