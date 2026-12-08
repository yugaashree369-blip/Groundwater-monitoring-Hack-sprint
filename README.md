# Smart Climate Monitoring and Environmental Management Platform

## Problem Statement

Groundwater contamination is a major environmental concern in industrial areas such as the SIPCOT Perundurai industrial belt, Erode District. Industrial activities can increase chloride, hardness and dissolved solids in groundwater, affecting farmers and local communities who depend on groundwater for their daily needs and agriculture.

Existing groundwater monitoring is generally periodic, which makes it difficult to identify changing water-quality conditions in a timely manner. Climate variations, particularly irregular rainfall, may also influence groundwater conditions. Therefore, continuous groundwater monitoring combined with climate information is needed to support better environmental monitoring and agricultural decisions.

## Description

The Smart Climate Monitoring and Environmental Management Platform is an IoT-based solution proposed to monitor groundwater quality and study climate-linked environmental changes in the SIPCOT Perundurai industrial belt.

The system uses an ESP32-based sensor node with pH, TDS/EC, DS18B20 and DHT22 sensors to collect groundwater and environmental measurements. The collected readings are transmitted through Wi-Fi to a Supabase cloud database and displayed through a dashboard for monitoring and trend visualization.

The platform also integrates public rainfall and temperature data to examine the relationship between climate variability and groundwater contamination severity. A rule-based advisory system provides crop-suitability recommendations based on water and soil conditions and generates alerts when predefined unsafe water-quality thresholds are crossed.

**Project Status:** HackSprint 2026 – Phase 2, Design and Development.

## Key Features

- Continuous groundwater quality monitoring using pH, TDS and EC sensors.
- Water temperature monitoring using DS18B20.
- Ambient temperature and humidity monitoring using DHT22.
- ESP32-based sensor data acquisition and Wi-Fi communication.
- Cloud-based data storage using Supabase.
- Dashboard visualization of groundwater and environmental readings.
- Integration of rainfall and temperature data for climate-linked analysis.
- Rule-based crop-suitability advisories and alerts for unsafe water-quality thresholds.

## Technologies Used

- **Microcontroller:** ESP32 DevKit
- **Sensors:** Analog pH Sensor, Analog TDS/EC Sensor, DS18B20, DHT22
- **Communication:** Wi-Fi
- **Cloud Database:** Supabase
- **Data Sources:** IMD / data.gov.in rainfall and temperature datasets
- **Advisory Logic:** Rule-based water-quality and crop-suitability assessment

## Tools Used

- Visual Studio Code (VS Code)
- Arduino IDE
- Git and GitHub
- Wokwi – Hardware Simulation

## Team Members

| Name | Roll Number | Role |
|---|---|---|
| Yuga Shree K N | 7376241EC351 | Team Leader, Alert + Dashboard |
| Neelanjana O S | 7376241EC236 | Groundwater Sensing |
| Bala Ishwarya A | 7376251EE108 | Groundwater Sensing |
| Sanjai Vikash B | 7376252BT195 | Climate Data and Advisory |
| Saru Pandi Meena K | 7376252BT197 | Climate Data and Advisory |
| Manikandan G | 7376252AD231 | Alert + Dashboard |

**Faculty Mentor:** Monisha B

## How to Run

To be added.

