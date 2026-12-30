# IoT Smart Smoke Detection and Alert System

A low-cost early warning system for smoke and flammable gases, built with an ESP32 by me and my teammates.

## Overview

An MQ-2 gas sensor continuously monitors the surrounding air. When its analog reading reaches **1500 or higher**, the system raises a local alarm and sends a push notification to a phone over Wi-Fi.
![Smoke detection system setup](IMG-20261230-WA0032.jpg)

## Features

- Real-time monitoring of smoke and flammable gases
- On-site audio and visual alarm (buzzer and red LED)
- Instant remote alerts through [ntfy.sh](https://ntfy.sh)
- Live video broadcast

## Hardware

- ESP32 DevKit V1
- MQ-2 gas sensor
- Red LED
- Buzzer

## How It Works

1. The ESP32 reads the analog output of the MQ-2 sensor.
2. The reading is compared with the threshold (1500).
3. If the threshold is reached, the LED and buzzer turn on.
4. At the same time, an urgent notification is sent through ntfy.sh.

## Applications

Households, labs and other indoor facilities.

## Note

This is a student prototype and not a replacement for a certified smoke or fire alarm.
