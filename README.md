 # Smart Farming IoT System

An automated vertical farming system built on ESP32
that monitors environmental conditions and controls
irrigation automatically — connected to Blynk for
real-time remote monitoring.

## Features

- Real-time temperature & humidity tracking (DHT11)
- Light intensity monitoring (LDR)
- Water level sensing with automated pump control
- Remote dashboard via Blynk app
- Auto pump trigger when water drops below threshold

## Hardware

- ESP32 Microcontroller
- DHT11 Temperature & Humidity Sensor
- LDR Light Sensor
- Water Level Sensor
- Water Pump + Relay Module
- LED Indicator

## Tech Stack

C++ · Arduino · ESP32 · Blynk IoT · DHT11 · WiFi

## How It Works

Sensors feed data every 2 seconds to the ESP32.
If water level drops below 500 (raw ADC), the pump
activates automatically and the LED turns on.
All data streams live to the Blynk app dashboard
via WiFi for remote monitoring.

## Status

Completed · 2024
