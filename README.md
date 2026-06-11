# HW17 – Pico Encoder and Computer Graphics

## Overview
The goal of HW17 is to read the AS5600 magnetic encoder using the Pico, stream paddle position data back to the computer, and update graphics to represent the paddle motion in real time.

In this assignment, the Pico reads the AS5600 encoder over I2C and sends the following data to the PC over USB serial:

- time in milliseconds
- raw encoder value
- angle in degrees

A Python program running on the computer reads the serial data and displays:
- a real-time paddle angle indicator
- a haptic-effect style curve
- a moving point showing the current normalized paddle position

This assignment demonstrates encoder sensing, serial data streaming, and real-time graphics.

---

## Hardware Used
- Raspberry Pi Pico
- AS5600 magnetic encoder
- magnet mounted near the encoder
- USB connection to PC

---

## Wiring
### Pico to AS5600
- `3.3V` → `VCC`
- `GND` → `GND`
- `GP4` → `SDA`
- `GP5` → `SCL`

The AS5600 I2C address is `0x36`.

---

## Pico Function
The Pico:
- initializes I2C
- reads the AS5600 raw angle registers
- converts the raw value to degrees
- streams CSV data to the computer

Example serial output:
```text
195305,888,78.05
195325,888,78.05
195346,886,77.87
