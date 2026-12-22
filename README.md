# Earthquake-Detection-and-Alert-System

## Overview

This project is a simple implementation of an earthquake detection and alert system using Arduino and an MPU6050 accelerometer.

The idea behind this project was to explore how vibrations and sudden changes in acceleration can be detected using a sensor and utilised to develop an automatic alert system.

The system continuously monitors acceleration along the X, Y and Z axes and activates an audio-visual alert whenever a sudden change exceeding the predefined threshold is detected.

## Components Used

- Arduino UNO 
- MPU6050 Accelerometer & Gyroscope 
- 16×2 I2C LCD 
- Buzzer 
- LED 
- 220 Ω Resistor 
- Breadboard
- Jumper Wires 

## Working Principle

The MPU6050 consists of a three-axis accelerometer and a three-axis gyroscope. For this project, the accelerometer is used to detect changes in acceleration along the three axes.

- Initially, the sensor is calibrated under stationary conditions to obtain reference acceleration values.
- Arduino continuously reads the acceleration values from the MPU6050 through I2C communication.
- The measured values are compared with the reference values obtained during calibration.
- If the absolute difference along any axis exceeds the predefined threshold, the system detects an abnormal vibration.
- The buzzer and LED are activated, and the LCD displays an alert message.
- The system subsequently returns to its normal monitoring state.

### Detection Logic

The change in acceleration along each axis is calculated as -

- ΔAx = |Ax − Ax₀|
- ΔAy = |Ay − Ay₀|
- ΔAz = |Az − Az₀|

Where Ax₀, Ay₀ and Az₀ are the reference acceleration values obtained during calibration.

The alert is triggered when -

**ΔAx > 2 m/sec² OR ΔAy > 2 m/sec² OR ΔAz > 2 m/sec²**

## Pin Configuration

| Component | Pin | Arduino UNO |
|---|---|---|
| MPU6050 | SDA | A4 |
| MPU6050 | SCL | A5 |
| MPU6050 | GND | GND |
| MPU6050 | VCC | 5V |
| I2C LCD | SDA | A4 |
| I2C LCD | SCL | A5 |
| I2C LCD | VCC | 5V |
| I2C LCD | GND | GND |
| Buzzer | Red Wire | D12 |
| Buzzer | Black Wire | GND |
| LED | Anode (through resistor) | D13 |
| LED | Cathode | GND |


## Circuit Diagram

<p align="center">
  <img src="Earthquake_Schematic.jpeg" width="600" alt="Circuit Schematic">
</p>


## System Features

- Real-time acceleration monitoring
- Three-axis vibration detection
- Automatic initial calibration
- Adjustable detection threshold
- Audio-visual alert mechanism
- LCD-based monitoring
- I2C communication

## Software & Libraries

- Arduino IDE
- Wire.h
- Adafruit_MPU6050.h
- Adafruit_Sensor.h
- LiquidCrystal_I2C.h

## Implementation

<p align="center">
  <img src="Breadboard_Circuit.jpeg" width="600" alt="Circuit Schematic">
</p>


## Learning Outcomes

Through this project, I explored -

- Accelerometer interfacing with Arduino
- Sensor calibration and reference measurement
- I2C communication with multiple devices
- Threshold-based detection
- Real-time sensor data monitoring
- Integration of sensors with an audio-visual alert mechanism

## Limitations

The system detects local vibrations and sudden acceleration changes. External disturbances, accidental movement or nearby machinery may also trigger an alert.

It is an educational prototype demonstrating the basic concept of seismic vibration detection, not a calibrated seismograph or an earthquake prediction system.

## Future Improvements

- Digital filtering to reduce false triggering
- Real-time acceleration waveform plotting
- Data logging with timestamps
- Adjustable sensitivity through user input
- Remote alerts using IoT
- Analysis of vibration frequency and intensity

## Conclusion

This project helped me understand how acceleration measurements can be utilised for vibration detection and how sensor interfacing, calibration and threshold-based logic can be combined to develop a basic monitoring and alert system.

### If you find this project useful, a star ⭐ on my repository would be memorable for me.
