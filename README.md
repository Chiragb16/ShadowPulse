# ShadowPulse

<div align="center">

<img src="images/Board.png" alt="ShadowPulse PCB" width="700"/>

### ESP32-Based Dual nRF24L01 Wireless Communication Platform

A custom embedded hardware platform built around the ESP32 and dual nRF24L01+ transceivers for long-range wireless communication, telemetry, and multi-node networking applications.

</div>

---

# Overview

ShadowPulse is a custom-designed wireless communication board developed to explore multi-radio embedded systems using the ESP32 and dual nRF24L01+ transceiver modules.

The board interfaces two independent nRF24L01+ radios over a shared SPI bus with dedicated control lines, allowing simultaneous communication with multiple wireless nodes while maintaining a compact PCB layout.

Designed entirely in KiCad, the project demonstrates embedded hardware architecture, RF module integration, SPI communication, PCB routing, and manufacturing-ready PCB development.

---

# Features

- ESP32 DevKitC
- Dual nRF24L01+ Wireless Modules
- 2.4 GHz ISM Band Communication
- Shared SPI Bus
- Independent CE & CSN Control
- Status LED
- Power Filtering
- Compact PCB Layout
- Manufacturing Ready Design

---

# PCB Preview

## Board Layout

<img src="images/Board.png" alt="ShadowPulse PCB Layout" width="700"/>

## Circuit Schematic

<img src="images/Schematic.png" alt="ShadowPulse Schematic" width="900"/>

---

# System Architecture

### Processing Unit

- ESP32 DevKitC
- Dual-Core Processor
- Wi-Fi
- Bluetooth
- GPIO Expansion

### Wireless Communication

- 2 × nRF24L01+ Modules
- 2.4 GHz RF Communication
- Shared SPI Interface
- Independent Chip Select
- Independent Chip Enable

### Communication Bus

- SPI
- MOSI
- MISO
- SCK
- CE Control
- CSN Control

### Power System

- External Power Input
- Decoupling Capacitors
- Stable RF Supply

---

# Hardware Specifications

| Parameter | Value |
|------------|---------|
| MCU | ESP32 DevKitC |
| RF Modules | 2 × nRF24L01+ |
| Communication | SPI |
| Frequency | 2.4 GHz |
| PCB Layers | 2 |
| Design Tool | KiCad |
| Status | Designed & Manufacturing Ready |

---

# Working Principle

The ESP32 communicates with both nRF24L01+ transceivers using a shared SPI bus.

Each wireless module has dedicated **CE** (Chip Enable) and **CSN** (Chip Select Not) control signals, allowing the ESP32 to independently configure and communicate with each transceiver.

This architecture enables:

- Multi-node wireless communication
- Simultaneous communication channels
- Telemetry applications
- Wireless sensor networks
- Custom RF experimentation

---

# Applications

- Wireless Sensor Networks
- IoT Communication Nodes
- Remote Telemetry
- Robotics Communication
- Mesh Networking Research
- Industrial Monitoring
- Embedded RF Development
- Long-Range Sensor Systems

---

# Design Goals

The project was developed to:

- Explore multi-radio embedded systems
- Integrate multiple SPI peripherals
- Develop a compact wireless communication board
- Practice RF PCB design
- Improve embedded hardware design skills
- Produce a manufacturing-ready PCB

---

# Skills Demonstrated

- PCB Design
- Embedded Hardware Design
- ESP32 Hardware Integration
- nRF24L01+ Integration
- SPI Bus Design
- RF Module Integration
- Signal Routing
- Power Distribution
- Schematic Capture
- Design for Manufacturing (DFM)

---

# Manufacturing Files

This repository contains:

- Gerber Files
- Drill Files
- PCB Images
- Schematic Documentation

The fabrication files can be directly uploaded to:

- JLCPCB
- PCBWay
- NextPCB
- OSH Park

---

# Repository Structure

```text
ShadowPulse/
├── README.md
├── images/
│   └── Board.png
├── docs/
│   └── Schematic.pdf
└── fabrication/
    ├── Gerber Files
    ├── Drill Files
    └── Job File
```

---

# Tools Used

- KiCad
- ESP32
- nRF24L01+
- Git
- GitHub

---

# Project Status

✔ Schematic Designed

✔ PCB Layout Completed

✔ Gerber Files Generated

✔ Manufacturing Ready

⬜ Fabricated

⬜ Assembled

⬜ Firmware Development

---

# Future Improvements

- PCB Antenna Integration
- RF Shielding
- Mesh Networking Firmware
- OTA Updates
- Battery-Powered Operation
- Low-Power Optimization
- Enclosure Design

---

# License

Shared for educational and hardware development purposes.

---

<div align="center">

Designed using KiCad

Wireless Communication • Embedded Systems • RF Design

</div>
