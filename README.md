# ESP8266 DHT Sensor

**Temperature and humidity monitor: ESP8266 + DHT sensor · Monitor temperatury i wilgotności: ESP8266 + czujnik DHT**

![License](https://img.shields.io/github/license/pi0trdotsys/ESP8266-DHT-Sensor)

This project enables wireless monitoring of temperature and humidity using a DHT sensor connected to an ESP8266 microcontroller. The ESP8266 collects real-time data from the DHT sensor and transmits it over Wi-Fi, allowing you to access the data through a web interface using HTML.

## Web server (via IP Address)
ESP8266 acts as a web server providing the readings from the DHT sensor (e.g., DHT11 or DHT22).
<div align="left">
    <img src="img/page.png" alt="Application Screenshot 1" width="600" style="display: inline-block;"/>
</div>

## Features
- Real-Time Data Collection: Reads temperature and humidity values from the DHT sensor at regular intervals.
- Wireless Transmission: Serves the readings over Wi-Fi on a web page.
- Remote Monitoring: Access the sensor data on any device connected to the same network or via the internet if configured.
- Local display on a 20x4 HD44780 LCD through an I2C adapter. The sketch uses all four lines, so a 16x2 display needs changes in the code.

## Hardware Requirements (breadboard)
- ESP8266 Microcontroller
- DHT Sensor (e.g., DHT11 or DHT22)
- LCD HD44780 20x4
- I2C adapter for LCD
- Jumper Wires
- Breadboard
- LED
- 4.7 kΩ Resistor (DHT data line)
- 220 Ω Resistor (in series with the LED)
<div align="left">
    <img src="img/bare_project.jpg" alt="Application Screenshot 2" width="600" style="display: inline-block;"/>
</div>

The repository also contains the board and schematic files (`esp8266-dht.brd`, `esp8266-dht.sch`) and the ESP8266 pinout reference in `pinout/`.

## Tech stack
- ESP8266 (Arduino framework, `.ino` sketches)
- Libraries used in the sketch: ESP8266WiFi, ESPAsyncTCP, ESPAsyncWebServer, Adafruit Sensor, DHT, LiquidCrystal_I2C, NTPClient
- HTML served directly by the ESP8266 web server

## Getting started
1. Install the Arduino IDE with ESP8266 board support and the libraries listed above.
2. Create a `passwords.h` file next to `esp8266-dht/esp8266-dht.ino` that defines your Wi-Fi credentials (the file is not in the repository):
   ```cpp
   const char* ssid = "your-ssid";
   const char* password = "your-password";
   ```
3. In the sketch, pick the sensor type (`DHTTYPE` is set to DHT11; the DHT22 line is commented out). The DHT data pin is set to `DHTPIN 0` (D3).
4. Upload `esp8266-dht/esp8266-dht.ino` to the ESP8266, then open the board's IP address in a browser.

`dht22_test/dht22_test.ino` is a separate test sketch for the sensor.

## Project status
Stable / low activity

## License
MIT - see [LICENSE](LICENSE)
