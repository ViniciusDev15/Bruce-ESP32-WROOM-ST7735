# Bruce-ESP32-WROOM-ST7735
Custom Bruce firmware for ESP32-WROOM-32 with ST7735 display and joystick controls.

# Bruce ESP32-WROOM ST7735 – Custom Build

🚀 **A customized Bruce firmware build for the ESP32-WROOM-32 with a 1.77" ST7735 TFT display and joystick navigation.**

This project is a custom adaptation of [Bruce Firmware](https://github.com/pr3y/Bruce), focused on making it work with a specific ESP32-WROOM-32 hardware setup.

## ✨ Features

- ESP32-WROOM-32 support.
- 1.77" ST7735 TFT display (128×160).
- Custom GPIO pin configuration.
- Joystick navigation.
- Dedicated BACK button.
- Internal GPIO pull-ups (`INPUT_PULLUP`) to prevent floating inputs and unwanted navigation.
- Custom firmware compiled and tested on real hardware.

## 🔌 Hardware Configuration

| Component | GPIO |
|---|---:|
| TFT CS | 5 |
| TFT DC | 4 |
| TFT RST | 19 |
| TFT MOSI | 23 |
| TFT SCK | 18 |
| Joystick UP | 32 |
| Joystick DOWN | 33 |
| Joystick LEFT | 25 |
| Joystick RIGHT | 26 |
| Joystick SELECT | 27 |
| BACK | 12 |

## 📦 Firmware

The release includes the compiled factory firmware:

`Bruce-ESP32-WROOM-ST7735.bin`

Flash size: 4 MB.

## 🛠️ Build Environment

- Tails Linux
- PlatformIO
- ESP32 Arduino Framework
- ESP32-WROOM-32

## 🎯 Project Goal

The goal was to adapt Bruce to a compact, custom-built ESP32 handheld device, with reliable joystick controls and a small TFT display.

This firmware was successfully compiled, flashed, and tested on physical hardware.

## ❤️ Credits

- Original Bruce Firmware developers and contributors.
- The open-source ESP32 community.

**Built, customized, and tested from scratch.**
