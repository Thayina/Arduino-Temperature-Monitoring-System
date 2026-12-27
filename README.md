# Arduino Temperature Monitoring System

## Overview
An ongoing project focused on developing a temperature monitoring system using an Arduino Uno and a DS18B20 digital temperature sensor.

The system reads temperature measurements from the sensor and displays the results through the Arduino Serial Monitor.

## Components
- Arduino Uno R3
- DS18B20 Digital Temperature Sensor
- Breadboard
- Jumper Wires
- pull-up resistor 

## Circuit Setup
The DS18B20 temperature sensor is connected to the Arduino Uno through a breadboard. The sensor communicates with the microcontroller using its OneWire communication protocol.


## Implementation
- Connected the DS18B20 temperature sensor to the Arduino Uno.
- Configured the sensor to communicate with the microcontroller.
- Used Arduino C++ to retrieve temperature measurements.
- Displayed temperature readings through the Serial Monitor.

## Results

The system successfully retrieves and displays temperature readings in degrees Celsius.

## Obstacles

- Incorrect delays
- Wrong pull-up resistors

## Skills & Concepts
- Arduino Uno
- C++ (Arduino programming)
- Digital temperature sensing
- OneWire communication
- Breadboard circuit assembly
- Hardware troubleshooting

## Future Improvements
- Implement Fahrenheit conversion.
- Add an LCD display for real-time temperature readings.
- Experiment different pull-up resistors