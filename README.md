# Adaptive Street Light Control Using Time and Environmental Illumination

## 📌 Project Overview

The **Adaptive Street Light Control System** is an intelligent street lighting solution designed to reduce electricity consumption by automatically controlling streetlight operation based on time and environmental illumination.

The system uses a Real-Time Clock (RTC) module to identify the current time and an LDR (Light Dependent Resistor) sensor to measure the surrounding light intensity. A microcontroller processes both inputs and controls the LED streetlight accordingly.

This system helps improve energy efficiency, reduce manual operation, and provide automatic street lighting.

## 🎯 Objectives

- Automatically switch streetlights ON and OFF based on time.
- Measure environmental illumination using an LDR sensor.
- Adjust LED brightness according to ambient light conditions.
- Reduce unnecessary electricity consumption.
- Develop an energy-efficient and intelligent street lighting system.

## ⚙️ Block Diagram

```text
       RTC Module
           |
           v
     Time Information
           |
           v
LDR Sensor ---> Microcontroller
           |         |
           |         v
           |    Decision Logic
           |         |
           |         v
           |    PWM Controller
           |         |
           |         v
           |     LED Driver
           |         |
           |         v
           |   LED Street Light
           |
     Ambient Light
```

## 🔧 Components Required

| S.No | Component | Purpose |
|---|---|---|
| 1 | Arduino Uno / ESP32 | Main controller |
| 2 | LDR Sensor | Detects ambient illumination |
| 3 | RTC DS3231 Module | Provides real-time information |
| 4 | LED Street Light | Lighting output |
| 5 | LED Driver | Controls LED power |
| 6 | Power Supply | Provides electrical power |
| 7 | Resistors | Sensor interfacing |
| 8 | Connecting Wires | Circuit connections |

## ⚙️ Working Principle

The Adaptive Street Light Control System works by combining time-based control and environmental illumination sensing to automatically manage streetlight operation. The system consists of a microcontroller, Real-Time Clock (RTC) module, Light Dependent Resistor (LDR) sensor, LED driver circuit, and LED streetlight. The RTC module continuously provides the current time information to the microcontroller, while the LDR sensor detects the intensity of natural light present in the surrounding environment.

The LDR sensor changes its resistance depending on the amount of light falling on its surface. During daytime, when sufficient natural sunlight is available, the LDR detects higher illumination levels. The microcontroller reads the sensor value and compares it with a predefined threshold. Based on this information and the time received from the RTC module, the controller keeps the streetlight switched OFF to avoid unnecessary power consumption.

During evening hours, when the natural illumination gradually decreases, the LDR sensor detects a reduction in light intensity. The microcontroller processes the sensor readings along with the RTC time information and automatically switches ON the streetlight when the required conditions are satisfied. This eliminates the need for manual switching and ensures that the streetlight operates according to the surrounding lighting conditions.

During nighttime, when the environmental illumination becomes very low, the microcontroller controls the brightness of the LED streetlight using Pulse Width Modulation (PWM) through the LED driver circuit. The brightness can be adjusted according to predefined operating conditions. For example, the streetlight can operate at medium brightness during periods of lower lighting requirements and at full brightness when maximum illumination is required.

In the early morning, when natural sunlight starts increasing, the LDR sensor detects the rise in illumination. The microcontroller continuously monitors the sensor readings and compares them with the predefined threshold values. Once sufficient natural light is detected, the controller gradually reduces the LED brightness and eventually switches OFF the streetlight.

By continuously monitoring time and environmental illumination, the system provides automatic and adaptive streetlight control. The combination of RTC-based scheduling and LDR-based illumination sensing helps minimize electricity wastage, improve energy efficiency, reduce human intervention, and provide reliable lighting during nighttime. This system can be implemented in smart cities, highways, residential streets, parking areas, and other public lighting applications.

## 📊 Expected Output

| Condition | Streetlight Status |
|---|---|
| Bright daytime | OFF |
| Evening with low illumination | ON – 50% brightness |
| Dark nighttime | ON – 100% brightness |
| Early morning | Reduced brightness / OFF |

*Note: The brightness levels and time schedules can be modified in the program.*

## 🌟 Features

- Automatic streetlight control.
- Time-based switching.
- Environmental illumination detection.
- Adaptive LED brightness control.
- Energy-saving operation.
- Reduced human intervention.
- Simple and cost-effective implementation.

## 🚀 Applications

- Smart city street lighting.
- Highway lighting systems.
- Residential street lighting.
- Parking areas.
- Campus and industrial lighting.
- Public roads and pathways.

## 🔮 Future Scope

- IoT-based remote monitoring.
- Wireless communication between streetlights.
- Solar-powered street lighting.
- Motion sensor integration for vehicle and pedestrian detection.
- Energy consumption monitoring.
- Cloud-based lighting management.

## 🛠️ Technologies Used

- Embedded Systems
- Arduino / ESP32
- C / C++ Programming
- RTC Interfacing
- LDR Sensor Interfacing
- PWM-Based LED Control




## 👨‍💻 Conclusion

The Adaptive Street Light Control System provides an efficient and intelligent approach to street lighting. By combining time-based control with environmental illumination sensing, the system automatically manages streetlight operation and brightness, helping reduce energy wastage and supporting smart city development.



