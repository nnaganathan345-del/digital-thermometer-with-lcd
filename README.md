# digital-thermometer-with-lcd
Arduino-based Digital Thermometer using DS18B20 Temperature Sensor and 16x2 LCD Display to measure and display temperature in Celsius.
Digital Thermometer with LCD

Project Description

The Digital Thermometer with LCD is an Arduino-based project that measures temperature using a DS18B20 temperature sensor and displays the temperature on a 16x2 LCD display.

Project Objectives

- To measure temperature accurately.
- To display temperature in Celsius.
- To understand Arduino and sensor interfacing.
- To display real-time temperature readings using an LCD.

Components Required

1. Arduino Uno
2. DS18B20 Temperature Sensor
3. 16x2 LCD I2C Display
4. 4.7kΩ Resistor
5. Jumper Wires
6. Breadboard

Connections

DS18B20 Sensor

- VCC → 5V
- GND → GND
- DATA → Digital Pin 2
- 4.7kΩ pull-up resistor between DATA and 5V.

LCD Display

- VCC → 5V
- GND → GND
- SDA → A4
- SCL → A5

Working Principle

The DS18B20 sensor senses the surrounding temperature and sends the data to the Arduino Uno. The Arduino processes the temperature value and displays it on the LCD screen in Celsius.

Software Used

- Wokwi Online Simulator
- Arduino IDE
- Arduino C++

Libraries Used

- OneWire
- DallasTemperature
- LiquidCrystal I2C

Project Scope

This project provides a simple and low-cost method of measuring and displaying temperature. It can be used as a basic temperature monitoring system for educational and learning purposes.

Intern Details

- Name: Jeya Bharathi
- Intern ID: [CIS1325]
- Number of Weeks: 4 Weeks
- Project Name: Digital Thermometer with LCD

Simulation Platform

Wokwi Online Simulator
## Wokwi Simulation Link

[Click here to view the Digital Thermometer with LCD Simulation] (https://share.google/bxs7hDwOFOz7B0JAR)