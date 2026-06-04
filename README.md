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

<img width="498" height="712" alt="Wirring_diagram" src="https://github.com/user-attachments/assets/25421ffd-b5e2-4b1d-8545-3a96ea4a699f" />


## Grafana Dashboard

<img width="1920" height="1080" alt="grafana" src="https://github.com/user-attachments/assets/2162d20a-1026-4fb4-8b93-ece1c72a252a" />


The dashboard provides real-time visualization of:

- Temperature
- Humidity
- Water level
- Room lighting status
- Fan state
- Gate state

## MQTT Communication

<img width="1819" height="1079" alt="MQTT_+_publisher" src="https://github.com/user-attachments/assets/3bcc3633-66f3-46ae-a7f1-8f0007944db6" />

The system uses MQTT publishers and subscribers to exchange sensor data and actuator commands.

## Hardware Setup

<img width="1600" height="1593" alt="Wirring" src="https://github.com/user-attachments/assets/f319a891-9328-444b-8dce-6778bdfd8b29" />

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
