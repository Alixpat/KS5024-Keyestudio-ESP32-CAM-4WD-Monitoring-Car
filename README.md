# KS5024 Keyestudio ESP32-CAM 4WD Monitoring Car

A WiFi-controlled 4WD robot car with live video streaming, built around the ESP32-CAM module and L298N motor driver.

![ESP32-CAM Robot Car](docs/media/a1.jpg)

## Features

- Real-time video streaming via web browser
- WiFi remote control (forward, backward, left, right)
- 3 speed levels (low / medium / high)
- LED on/off control
- Responsive web interface with touch support

## Hardware Components

| # | Component | Qty |
|---|-----------|-----|
| 1 | ESP32-CAM Development Board | 1 |
| 2 | ESP32-CAM Expansion Board (CH340) | 1 |
| 3 | L298N DC Motor Driver Board | 1 |
| 4 | DC Geared Motor (100mm wire) | 2 |
| 5 | DC Geared Motor (150mm wire) | 2 |
| 6 | Wheel | 4 |
| 7 | 18650 Battery Holder (batteries not included) | 1 |
| 8 | Acrylic Board | 1 |
| 9 | Antenna | 1 |
| 10 | 10P F-F DuPont Wire | 1 |

For the full kit list including screws and fasteners, see the [complete documentation](docs/4WD%20Camera%20Robot%20Car.md).

## Pin Configuration

| Function | GPIO Pins |
|----------|-----------|
| Right Motor | 14, 15 |
| Left Motor | 13, 12 |
| LED | 4 |
| Camera Data (Y2-Y9) | 5, 18, 19, 21, 36, 39, 34, 35 |
| Camera Control | 0 (XCLK), 25 (VSYNC), 23 (HREF), 22 (PCLK) |
| Camera I2C | 26 (SIOD), 27 (SIOC) |
| Camera Power | 32 (PWDN) |

> **Note:** GPIO 12, 13, 14, 15 are shared with the onboard SD card reader. The SD card cannot be used simultaneously with motor control.

## Project Structure

```
├── docs/
│   ├── 4WD Camera Robot Car.md    # Full tutorial and documentation
│   ├── codes/                     # Arduino example sketches
│   │   ├── 9_2_Control_LED/       # Basic LED blink
│   │   ├── 9_3_breathing_light/   # PWM LED breathing effect
│   │   ├── 10_5_Motor_drive/      # Motor direction control
│   │   ├── 10_6_Motor_speed/      # Motor speed control (PWM)
│   │   ├── 11_2_Print_WiFi_IP/    # WiFi connection test
│   │   ├── 11_3_Web_display/      # Basic web server
│   │   └── 11_4_Video_Car/        # Complete robot car project
│   └── media/                     # Images for documentation
├── conf.py                        # Sphinx documentation config
├── index.rst                      # Documentation index
└── requirements.txt               # Python deps for doc build
```

## Getting Started

### Prerequisites

- [Arduino IDE](https://www.arduino.cc/en/software) (1.8+ or 2.x)
- ESP32 board package installed in Arduino IDE
- [CH340 USB driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html)

### Setup

1. **Install the driver**: Install the CH340 USB driver for your OS from the [WCH website](https://www.wch-ic.com/downloads/CH341SER_EXE.html).
2. **Configure Arduino IDE**:
   - Go to **Tools > Board** and select **AI Thinker ESP32-CAM**.
   - Set **Upload Speed** to **115200**.
3. **Upload the code**:
   - Open `docs/codes/11_4_Video_Car/11_4_Video_Car.ino`.
   - Replace `your_SSID` and `your_PASSWORD` with your WiFi credentials.
   - Connect GPIO 0 to GND, press the reset button to enter download mode.
   - Upload the sketch, then disconnect GPIO 0 from GND and reset.
4. **Connect**: Open the Serial Monitor at 115200 baud to find the IP address, then open it in a browser.

### Learning Path

The example sketches are designed to be followed in order:

1. **9_2 / 9_3** — Learn LED control and PWM basics
2. **10_5 / 10_6** — Understand motor control and speed adjustment
3. **11_2 / 11_3** — Connect to WiFi and build a simple web server
4. **11_4** — Combine everything into the full video car project

## Documentation

Full documentation is available on [Read the Docs](https://keyestudio-wiki.readthedocs.io/) or in [`docs/4WD Camera Robot Car.md`](docs/4WD%20Camera%20Robot%20Car.md).

## License

Copyright (c) Shenzhen Keyestudio Technology Co., Ltd. All rights reserved.
