# Pet Health Wearable PCB

> 4-layer mixed-signal wearable PCB designed for real-time health monitoring, location tracking, environmental sensing, and wireless connectivity.

<img width="603" height="317" alt="image" src="https://github.com/user-attachments/assets/119199dc-0917-4c2e-93ad-ac3e0afc6c25" />
<img width="568" height="275" alt="image" src="https://github.com/user-attachments/assets/80168d9c-e72f-427c-8b1d-37b900751007" />
<img width="542" height="281" alt="image" src="https://github.com/user-attachments/assets/d196bc0e-d42e-4676-b341-c59cc2a6c018" />
<img width="537" height="269" alt="image" src="https://github.com/user-attachments/assets/d07b835c-899e-4831-907a-9a860454987a" />
<img width="537" height="274" alt="image" src="https://github.com/user-attachments/assets/9e964c54-a8c4-489d-a758-35ef8a5d5609" />


---

## Overview

This project is a compact, battery-powered wearable PCB integrating multiple sensors and wireless interfaces on a single 4-layer board. The design focuses on low-power operation, high-density PCB layout, RF design considerations, and manufacturability for commercial production.

The project demonstrates complete hardware design, component selection, power architecture, PCB layout, RF integration, and Design for Manufacturing (DFM) practices.

**Note:** Proprietary design files, PCB source files, fabrication outputs, firmware, and manufacturing documentation are not included.

---

## Board Specifications

| Parameter | Value |
|-----------|--------|
| PCB Dimensions | 60 × 28.5 mm |
| Layer Count | 4 |
| PCB Stackup | Signal / GND Plane / Power Plane / Signal |
| PCB Thickness | 1.6 mm |
| Surface Finish | ENIG |
| Solder Mask | Matte Black |
| Silkscreen | White |
| Minimum Trace/Space | 0.1 mm |
| Minimum Via Drill | 0.3 mm |

---

## Features

- ESP32-S3 based embedded system
- GNSS location tracking
- Heart rate and SpO₂ monitoring
- Body temperature sensing
- Environmental sensing
- 6-axis IMU
- NFC communication
- I2S digital microphone
- I2S Class-D audio amplifier
- RGB status LEDs
- Haptic feedback
- Li-ion battery charging and power management
- Deep-sleep optimized power architecture
- External antenna support

---

## Hardware Architecture

```
Li-Ion Battery
      │
Reverse Polarity Protection
      │
Battery Charger / Power Management
      │
System Power Rail
      │
3.3V & 1.8V Regulators
      │
──────────────────────────────────────────
ESP32-S3
│
├── GNSS Module
├── Heart Rate Sensor
├── Temperature Sensor
├── Environmental Sensor
├── IMU
├── NFC Tag
├── Haptic Driver
├── Digital Microphone
├── Audio Amplifier
└── RGB LEDs
```

---

## Major Components

| Function | Component |
|-----------|-----------|
| MCU | ESP32-S3 |
| GNSS | u-blox MIA-M10Q |
| Heart Rate / SpO₂ | MAX30102 |
| Temperature | TMP117 |
| Environmental Sensor | BME280 |
| IMU | LSM6DSOX |
| NFC | ST25DV04K |
| Haptic Driver | DRV2605L |
| Audio Amplifier | MAX98357A |
| Digital Microphone | T5848 |
| Battery Charger | BQ25180 |
| Level Translator | PCA9306 |

---

## Communication Interfaces

- UART
- I²C (Dual Bus)
- I²S
- NFC
- Wi-Fi
- Bluetooth Low Energy

---

## Power Architecture

| Rail | Purpose |
|-------|----------|
| Battery | Li-Ion Supply |
| Protected Battery Rail | Reverse polarity protected input |
| System Rail | Main system power |
| 3.3V | MCU and peripherals |
| 1.8V | Low-voltage sensors |

The design prioritizes ultra-low power operation through:

- Multiple regulated power domains
- Sensor shutdown capability
- Deep sleep optimization
- Separate voltage domains for low-voltage peripherals

---

## RF Design

### Wi-Fi / Bluetooth

- Controlled impedance RF routing
- π-matching network
- External antenna connector
- Ground stitching vias
- RF keep-out regions

### GPS

- Ceramic patch antenna
- Full ground keep-out beneath antenna
- Controlled RF routing

### NFC

- Four-turn PCB antenna
- Tuned matching network
- Copper removal beneath antenna to minimize eddy current losses

---

## Design Highlights

### Dual I²C Architecture

Two independent I²C buses were implemented to eliminate address conflicts between peripherals while supporting mixed-voltage operation through a bidirectional level translator.

### Low-Power Design

The PCB architecture was optimized for wearable battery life by minimizing sleep current and supporting selective peripheral shutdown.

### High-Density Layout

Despite the compact PCB size, the design integrates:

- RF circuitry
- Power management
- Digital interfaces
- Mixed-signal routing
- Sensor integration
- Audio subsystem

while maintaining signal integrity and manufacturability.

### Design for Manufacturing

The PCB was designed following manufacturing best practices, including:

- Four-layer stackup
- Controlled impedance routing
- Ground stitching
- Test points for debugging
- SMT assembly optimization
- DFM-compliant footprints and clearances

---

## Engineering Challenges

- Integrating numerous peripherals within a compact wearable form factor
- Managing multiple voltage domains
- Maintaining RF performance alongside high-speed digital signals
- Reducing standby power consumption
- Avoiding I²C address conflicts
- Optimizing placement around RF antennas
- Ensuring manufacturable routing on a dense 4-layer PCB

---

## Tools Used

- Altium Designer
- ESP-IDF
- LCSC Component Library
- JLCPCB Design Rules

---

## Skills Demonstrated

- Embedded Hardware Design
- Multi-layer PCB Design
- Mixed-Signal PCB Layout
- RF PCB Design
- Power Management Design
- Sensor Integration
- Battery Powered System Design
- Design for Manufacturing (DFM)
- Design for Assembly (DFA)
- Signal Integrity Considerations
- Low Power Embedded Systems

---

## Repository

This repository showcases the project architecture and engineering approach.

To protect proprietary work, the following are intentionally excluded:

- PCB source files
- Schematic source files
- Gerber files
- Manufacturing files
- Firmware
- Bill of Materials
- Pick-and-place files
- Proprietary documentation

---

## License

This repository is intended solely for portfolio and educational purposes.

Commercial reproduction or redistribution of the design is not permitted.
