# HYDROVIGIL — Hydroplaning Risk Detection

ESP32-based hardware prototype developed during **FUSION 2026 (24-Hours Hardware Hackathon, Theme 7: Smart Mobility and Transport)** at KPR Institute of Engineering and Technology (KPRIET).

## Overview
HYDROVIGIL monitors surface rainfall and standing water depth to estimate localized hydroplaning risk and drive immediate visual/audible output indicators.

## Hardware Stack
- **Microcontroller:** ESP32 Dev Module
- **Rainfall Sensing:** Analog/digital rain sensor module
- **Water-Level Sensing:** Ultrasonic distance sensor (HC-SR04 / JSN-SR04T)
- **Indicators:** Status LEDs (Safe / Caution / High Risk) and optional piezo buzzer

## Repository Layout
- `firmware/hydrovigil_esp32/` — Main ESP32 Arduino sketch and configurable thresholds
- `firmware/tests/` — Standalone sensor verification sketch
- `hardware/` — Wiring table, pinout notes, and Bill of Materials (`bom.csv`)
- `docs/` — System architecture, calibration guide, and hackathon demo checklist

## Quick Start
1. Open `firmware/hydrovigil_esp32/hydrovigil_esp32.ino` in Arduino IDE (with ESP32 board support installed).
2. Wire sensors and indicators according to `hardware/wiring_table.md`.
3. Adjust `DRY_BASELINE_CM` and `RAIN_THRESHOLD` in `firmware/hydrovigil_esp32/config.h`.
4. Flash to ESP32 and open Serial Monitor at `115200` baud.

## Status & Scope
Built as a 24-hour hackathon working prototype. Thresholds require field calibration on real pavement surfaces before any road deployment.
# hydrovigil-.-c