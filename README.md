# Smart Climate Monitoring and Environmental Management Platform
IoT groundwater monitoring and climate-linked advisory system. Pilot: SIPCOT Perundurai, Erode.
HackSprint 2026 | Team CC_MP_01 | Bannari Amman Institute of Technology

> Status: Phase 2 in progress. Items below are marked done only when working.

## Problem
Groundwater monitoring in industrial belts is periodic, so farmers rarely get timely information. This project measures water quality continuously and links it with climate data to give crop-safety advisories and alerts.

## System Architecture
Sensor node (ESP32: pH, TDS/EC, water temperature, ambient temp/humidity)
-> Wi-Fi -> Cloud database -> Dashboard (live trends)
-> Advisory engine (BIS drinking-water limits + irrigation suitability rules)
-> Alerts (when thresholds are crossed)
Public rainfall/temperature data is shown alongside sensor readings.

## Hardware (planned)
ESP32 DevKit, analog pH sensor, analog TDS/EC sensor, DS18B20, DHT22, enclosure. Full list: docs/BoM.md

## Repository Structure
- docs/ : architecture, circuit diagram, BoM, Phase 3 plan
- hardware/ : wiring, enclosure CAD
- firmware/ : ESP32 code
- simulation/ : Wokwi project, data simulator
- backend/ : ingestion + advisory engine
- dashboard/ : web dashboard
- data/ : readings, reference tables
- results/ : test results

## Status
- [ ] Architecture + circuit diagram
- [ ] Simulation (Wokwi + data simulator)
- [ ] Sensor firmware (TDS first, then pH, temperature)
- [ ] Cloud + dashboard
- [ ] Advisory rules + alerts
- [ ] Test results

## Limitations
Low-cost sensors measure indicators (pH, TDS/EC, temperature), not specific contaminants. Lab validation is planned. Simulated data is always labelled as simulated.

## Team
Leader: <name> | Members: <names> | Faculty mentor: <name>
