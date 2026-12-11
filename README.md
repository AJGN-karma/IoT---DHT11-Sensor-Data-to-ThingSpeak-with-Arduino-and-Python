<div align="center">

<img src="./assets/iot-banner.svg" alt="DHT11 IoT monitoring system banner" width="100%">

# IoT DHT11 Sensor Data to ThingSpeak

**Measure temperature and humidity with Arduino, transmit readings through Python, and visualize live data in the ThingSpeak cloud.**

<p>
  <img src="https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white" alt="Arduino">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/DHT11-Sensor-ef4444" alt="DHT11 Sensor">
  <img src="https://img.shields.io/badge/ThingSpeak-IoT-1f6feb" alt="ThingSpeak IoT">
  <img src="https://img.shields.io/badge/License-Open%20Source-success" alt="Open Source">
</p>

</div>

## Overview

This project captures room temperature and relative humidity using a DHT11 sensor, sends the values to an Arduino Uno, reads the Arduino's serial output with Python, and uploads the measurements to ThingSpeak for storage and visualization.

<div align="center">
  <img src="./assets/project-flow.svg" alt="Data flow from DHT11 through Arduino and Python to ThingSpeak" width="100%">
</div>

## Features

- Real-time temperature and humidity measurement
- Arduino serial communication over USB
- Python bridge for ThingSpeak API uploads
- Separate cloud fields for temperature and humidity
- Live ThingSpeak charts and historical channel data
- Visual wiring reference and sample dashboard

## Hardware Requirements

| Component | Purpose |
|---|---|
| Arduino Uno | Reads the DHT11 data line |
| DHT11 sensor | Measures temperature and humidity |
| USB cable | Powers Arduino and provides serial communication |
| Windows, Linux, or macOS computer | Runs the Python upload script |

## Wiring

| DHT11 Pin | Arduino Uno |
|---|---|
| VCC | 5 V |
| DATA | Digital pin 2 |
| GND | GND |

<p align="center">
  <img src="./Conection%20Diagram.jpeg" alt="DHT11 to Arduino and Python to ThingSpeak connection diagram" width="82%">
</p>

## Getting Started

### 1. Create a ThingSpeak Channel

1. Sign in at [ThingSpeak](https://thingspeak.com/).
2. Create a channel.
3. Enable **Field 1** for temperature.
4. Enable **Field 2** for humidity.
5. Copy the channel's **Write API Key**.

### 2. Configure the Arduino

Upload Arduino code that reads from the DHT11 sensor on digital pin `2` and prints the temperature and humidity values over the serial port.

```cpp
// Example Arduino serial output format
Serial.print(temperature);
Serial.print(",");
Serial.println(humidity);
```

The serial baud rate used by Arduino and Python must match. A common default is `9600`.

### 3. Set Up Python

Install the serial library:

```bash
pip install pyserial
```

Set your serial port and ThingSpeak write key in the Python script:

```python
SERIAL_PORT = "COM3"       # Example for Windows
WRITE_API_KEY = "YOUR_THINGSPEAK_WRITE_API_KEY"
```

Typical serial ports include `COM3` on Windows and `/dev/ttyUSB0` or `/dev/ttyACM0` on Linux.

Run the upload script:

```bash
python your_script.py
```

## Cloud Data Format

Upload values to these ThingSpeak fields:

| Field | Data |
|---|---|
| `field1` | Temperature in Celsius |
| `field2` | Relative humidity in percent |

Example ThingSpeak update URL:

```text
https://api.thingspeak.com/update?api_key=YOUR_WRITE_API_KEY&field1=26.2&field2=95.0
```

## ThingSpeak Dashboard

ThingSpeak stores each reading and renders temperature and humidity in independent charts.

<p align="center">
  <img src="./IoT%20Output.png" alt="Sample ThingSpeak temperature and humidity dashboard" width="100%">
</p>

## Project Files

```text
.
├── assets/
│   ├── iot-banner.svg
│   └── project-flow.svg
├── Conection Diagram.jpeg
├── IoT Output.png
├── IoT_MANUAL.pdf
└── README.md
```

## Troubleshooting

- **No serial data:** verify the USB cable, selected serial port, and matching baud rate.
- **Missing DHT11 values:** check 5 V, GND, digital pin `2`, and all wire connections.
- **ThingSpeak rejects uploads:** confirm the write API key and channel field configuration.
- **Intermittent readings:** add a short delay between sensor requests and keep the sensor away from heat sources.

## How It Works

```mermaid
flowchart LR
    A[DHT11 Sensor] -->|Digital data| B[Arduino Uno]
    B -->|USB serial| C[Python Script]
    C -->|HTTPS API request| D[ThingSpeak Channel]
    D --> E[Temperature chart]
    D --> F[Humidity chart]
```

## Related Resource

Detailed project notes are available in [`IoT_MANUAL.pdf`](./IoT_MANUAL.pdf).
