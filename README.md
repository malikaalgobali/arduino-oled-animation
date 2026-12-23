# Arduino OLED Animation

A frame-based fox animation for a 128×64 SSD1306 OLED. Bitmap frames are stored in flash and rendered in sequence using Adafruit GFX and SSD1306.

## Run

Open `arduino-oled-animation.ino` in Arduino IDE. Install Adafruit GFX Library and Adafruit SSD1306 through Library Manager, connect the OLED through I2C (address 0x3C), select the matching board and port, then upload the sketch.

The display and I2C pinout depend on the Arduino board being used.
