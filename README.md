# Smart Home IoT System

## Overview

This project was developed as part of the Embedded Systems course at SRH Berlin University of Applied Sciences.

The system integrates multiple sensors and actuators using a Raspberry Pi and provides real-time monitoring and automation through MQTT, InfluxDB, and Grafana.

## Features

- Temperature and humidity monitoring (DHT11)
- Motion-triggered room lighting (PIR sensor)
- Automatic gate control (Ultrasonic sensor + Servo)
- Water level monitoring and pump control
- Real-time Grafana dashboard
- MQTT-based communication architecture

## Technologies

- Raspberry Pi 4B
- Python
- MQTT
- InfluxDB
- Grafana
- VNC Viewer
- I²C Communication
- Linux

## System Architecture

[Insert Wiring Diagram]

## Grafana Dashboard

[Insert Grafana Screenshot]

The dashboard provides real-time visualization of:

- Temperature
- Humidity
- Water level
- Room lighting status
- Fan state
- Gate state

## MQTT Communication

[Insert MQTT Screenshot]

The system uses MQTT publishers and subscribers to exchange sensor data and actuator commands.

## Hardware Setup

[Insert Breadboard Photo]

The hardware integrates multiple sensors and actuators connected to a Raspberry Pi using both 3.3V and 5V power rails.

## Challenges and Debugging

During development several issues were encountered and resolved:

- Incorrect resistor values affecting water sensor readings
- Ultrasonic sensor wiring errors
- MQTT network configuration issues

These debugging sessions significantly improved system reliability.

## Full Documentation

A complete technical report is included in this repository:

📄 Final Lab Report.pdf

## Learning Outcomes

Through this project I gained practical experience with:

- Embedded Systems
- IoT Architectures
- MQTT Communication
- Sensor Integration
- Raspberry Pi Development
- Grafana Visualization
- I²C Communication
- Hardware Debugging
