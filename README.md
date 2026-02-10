# Arduino UNO R4 WiFi + SSD1306 I2C OLED

This project demonstrates how to integrate a 128x64 SSD1306 I2C OLED display with an Arduino UNO R4 WiFi using PlatformIO (or the Arduino IDE). The example sketch is in `src/main.cpp` and shows basic initialization and printing text to the OLED.

## Hardware
- Arduino UNO R4 WiFi (or compatible Arduino with I2C)
- SSD1306 128x64 I2C OLED module (commonly 0x3C or 0x3D)
- Jumper wires
- USB cable to program the board

## Wiring
- VCC -> 3.3V or 5V on the board (check your OLED module tolerance)
- GND -> GND
- SDA -> Board SDA pin (on classic UNO this is A4; on UNO R4 WiFi use the dedicated SDA pin — check your board pinout)
- SCL -> Board SCL pin (on classic UNO this is A5; on UNO R4 WiFi use the dedicated SCL pin — check your board pinout)

Note: If you are unsure where SDA/SCL are on the UNO R4 WiFi, consult the official board pinout. Using the wrong pins will make the OLED "not found".

## Software / Libraries
Install these libraries (PlatformIO `lib_deps` or Arduino Library Manager):
- Adafruit SSD1306
- Adafruit GFX Library

PlatformIO example `platformio.ini` snippet (change `board` if you have a specific UNO R4 WiFi board ID):
```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
lib_deps =
  adafruit/Adafruit SSD1306
  adafruit/Adafruit GFX Library
