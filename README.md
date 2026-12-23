# MPU6050 6-Axis IMU Sensor PCB

A custom-designed MPU6050 IMU breakout PCB developed using **KiCad** for drone, robotics, and embedded systems applications.

## Project Overview

This project focuses on designing a compact PCB for the MPU6050 six-axis Inertial Measurement Unit (IMU), integrating accelerometer and gyroscope sensing through an I2C interface.

The board is intended to interface with an external flight controller or microcontroller.

## Features

- MPU6050 3-axis accelerometer
- MPU6050 3-axis gyroscope
- I2C communication interface
- 3.3V power supply
- 4.7kΩ I2C pull-up resistors
- 6-pin external interface
- Decoupling and supporting capacitors

## Hardware Components

| Reference | Component | Value |
|---|---|---|
| U1 | MPU6050 | 6-axis IMU |
| R1, R2 | Resistors | 4.7kΩ |
| C1, C2 | Capacitors | 100nF |
| C3 | Capacitor | 10nF |
| C4 | Capacitor | 2.2nF |
| J1 | Pin Header | 1×6, 2.54mm |

## Connector Pinout

| Pin | Signal |
|---|---|
| 1 | 3.3V |
| 2 | GND |
| 3 | I2C SDA |
| 4 | I2C SCL |
| 5 | IMU INT |
| 6 | GND |

## I2C Configuration

- Interface: I2C
- Default address: `0x68`
- AD0 connected to GND
- Supply voltage: 3.3V

## Design Tools

- KiCad – Schematic capture and PCB layout
- PCB layout – Two-layer design workflow
- Gerber and NC Drill – Manufacturing outputs

## Repository Structure

```text
mpu6050-imu-pcb/
├── hardware/
├── manufacturing/
│   ├── gerbers/
│   └── drill/
├── images/
├── README.md
├── LICENSE
└── .gitignore
```

## Design Verification

- Schematic ERC: Checked
- PCB DRC: Checked
- PCB routing and connectivity: Further verification required
- Footprint and pin mapping: To be verified against the manufacturer datasheet before fabrication

## Project Status

PCB design and documentation in progress.

**Note:** Manufacturing readiness has not yet been established. All electrical connectivity, footprint dimensions, and manufacturing outputs must be verified before fabrication.

## Applications

- Drone and UAV systems
- Robotics and motion sensing
- Embedded systems
- IMU interfacing and experimentation

## Author

Gokul S

B.E. Mechatronics Engineering

[GitHub Profile](https://github.com/GokulS20G)

---

Designed and developed as a practical PCB design and embedded systems learning project.
