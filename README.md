# GestureX – Smart Assistive Communication & Home Automation Glove

An ESP32-based smart glove that recognizes predefined hand gestures using four flex sensors and an MPU6050 motion sensor. The ESP32 sends gesture data through Bluetooth Classic and controls light and motor outputs through relay modules.

**Maintainer:** Varun C  
**Department:** Electronics and Communication Engineering (ECE)  
**Institution:** KPR Institute of Engineering and Technology (KPRIET)  
**GitHub:** [varunc-cyber](https://github.com/varunc-cyber)

## Overview

GestureX is a wearable gesture-recognition system designed to demonstrate assistive communication and basic home-appliance control. Four flex sensors detect finger-bending patterns, while the MPU6050 measures hand acceleration. The ESP32 processes these inputs and sends the resulting values and event messages to a paired device using Bluetooth Classic.

### Features

- Reads four flex sensors to identify predefined finger positions.
- Uses an MPU6050 to measure hand acceleration on the X, Y, and Z axes.
- Sends six sensor-state values through Bluetooth Classic.
- Controls light and motor relay outputs using predefined gestures.
- Sends `HELP` and `EMERGENCY` event messages.
- Includes a basic acceleration-threshold event labelled `FALL_DETECTED`.

## Hardware Components

| Component | Purpose |
|---|---|
| ESP32 development board | Main controller |
| 4 flex sensors | Detect finger bending |
| MPU6050 | Measures hand acceleration and motion |
| 2-channel relay module | Controls the light and motor outputs |
| Glove | Holds the sensors in position |
| Resistors and connecting wires | Flex-sensor voltage-divider circuits and connections |
| Bluetooth Classic-capable device | Receives transmitted data |

## Pin Configuration

| Component / Signal | ESP32 GPIO |
|---|---:|
| Flex sensor 1 | 33 |
| Flex sensor 2 | 32 |
| Flex sensor 3 | 35 |
| Flex sensor 4 | 34 |
| Light relay | 25 |
| Motor relay | 26 |
| MPU6050 | I²C using the board's default `Wire` pins |

Connect each flex sensor using a suitable voltage-divider circuit. Check the electrical limits and pinout of your ESP32 board before connecting the components.

## Gesture Recognition

The firmware converts each flex-sensor reading into a binary state using `FLEX_THRESHOLD`, currently set to `2000`.

| Flex sensor pattern (`m1 m2 m3 m4`) | Action |
|---|---|
| `0 0 1 1` | Motor ON |
| `1 1 0 0` | Motor OFF |
| `0 1 1 1` | Light ON |
| `1 0 1 1` | Light OFF |
| `0 0 0 0` | Send `EMERGENCY` |
| `1 1 1 1` | Send `HELP` |

The threshold may need calibration based on the flex sensors, resistor values, glove fit, and ESP32 board.

The current relay logic is active-low:
- `LOW` turns the relay output ON.
- `HIGH` turns the relay output OFF.

Verify the behavior of your relay module before connecting a load.

## MPU6050 Motion Sensing

The MPU6050 provides acceleration readings. The firmware applies a dead zone of `1.5` to the X and Y axes and converts the resulting values into two binary states:

- `m5`: thresholded X-axis acceleration state.
- `m6`: thresholded Y-axis acceleration state.

The sketch also calculates the magnitude of the acceleration vector. If it exceeds `FALL_THRESHOLD`, currently `25.0`, the ESP32 sends the `FALL_DETECTED` event.

**Note:** This is a basic threshold-based prototype function. It is not a medically validated fall-detection system and should not be relied on for emergency or medical safety decisions.

## Bluetooth Communication

The ESP32 starts Bluetooth Classic serial with the device name:

```text
SenseSpeak
```

The firmware continuously transmits six pipe-separated values. Example:

```text
0|1|1|0|1|0
```

| Field | Description |
|---|---|
| `m1` | Flex sensor 1 state |
| `m2` | Flex sensor 2 state |
| `m3` | Flex sensor 3 state |
| `m4` | Flex sensor 4 state |
| `m5` | X-axis acceleration state |
| `m6` | Y-axis acceleration state |

The firmware also sends the following event messages when their corresponding conditions are met:

```text
MOTOR_ON
MOTOR_OFF
LIGHT_ON
LIGHT_OFF
EMERGENCY
HELP
FALL_DETECTED
```

A receiving application or Bluetooth serial terminal should handle both the six-value data line and the separate event messages.

## Software Requirements

- Arduino IDE
- ESP32 board support package for Arduino
- Adafruit MPU6050 library
- Adafruit Unified Sensor library

`Wire` and `BluetoothSerial` are included through the Arduino-ESP32 environment.

## Setup and Upload to ESP32

1. Install Arduino IDE.
2. Install ESP32 board support in Arduino IDE.
3. Install the **Adafruit MPU6050** and **Adafruit Unified Sensor** libraries using Library Manager.
4. Connect the flex sensors, MPU6050, and relay module according to the pin table.
5. Open `GestureX_Smart_Glove.ino` in Arduino IDE.
6. Select the correct ESP32 board and COM port.
7. Upload the sketch.
8. Open Serial Monitor at **115200 baud**.
9. Pair a Bluetooth Classic-capable device with **SenseSpeak** and test the received data.

## Troubleshooting

| Problem | What to check |
|---|---|
| MPU6050 initialization fails | Check power, ground, I²C wiring, and I²C pins |
| Flex sensor values do not change | Check voltage-divider wiring and analog readings |
| Gestures are detected incorrectly | Recalibrate `FLEX_THRESHOLD` and check sensor placement |
| Relay operates in reverse | Check whether the relay module is active-low or active-high |
| `SenseSpeak` is not visible | Confirm that the selected ESP32 board supports Bluetooth Classic |

## Repository Structure

```text
GestureX-Smart-Glove/
├── Arduino_Code/
│   └── GestureX_Smart_Glove.ino
├── Circuit_Diagram/
│   └── circuitimagegesturex.png
├── Images/
│   ├── gtiimage3.jpeg
│   ├── gtimage2.jpeg
│   ├── gtimage4.jpeg
│   └── kng pic 3.jpg
└── README.md
```

## Safety

- Use suitable voltage-divider circuits for the flex sensors.
- Test relay outputs with low-voltage loads during development.
- Use an appropriate relay module and maintain electrical isolation.
- Do not handle exposed mains wiring or connect mains-powered loads without suitable protection and qualified supervision.
- Do not treat the `HELP`, `EMERGENCY`, or `FALL_DETECTED` messages as a certified emergency-response system.

---

**GestureX – Smart Assistive Communication & Home Automation Glove**  
Developed and maintained by **Varun C**.
