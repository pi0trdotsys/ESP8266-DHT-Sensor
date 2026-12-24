<div align="center">

# ESP8266 DHT Sensor

**A small Wi-Fi thermometer and hygrometer, with readings on a web page and on an LCD.**

🇬🇧 English · [🇵🇱 Polski](README.pl.md)

[![CI](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/actions/workflows/ci.yml)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU-E7352C?logo=espressif&logoColor=white)
[![License](https://img.shields.io/github/license/pi0trdotsys/ESP8266-DHT-Sensor)](LICENSE)

[Report a problem](https://github.com/pi0trdotsys/ESP8266-DHT-Sensor/issues)

</div>

An ESP8266 board reads the temperature and humidity from a DHT11 or DHT22 sensor. You can check them on your phone or computer, because the board runs its own web page, or on the display next to it. It is a good first Wi-Fi project: a few cheap parts, a breadboard and one sketch.

## Photos

| Web page | Device on a breadboard |
|:---:|:---:|
| <img src="img/page.png" width="380" alt="Web page titled ESP8266 DHT Server showing the temperature 22.20 °C and humidity 64.00 %"> | <img src="img/bare_project.jpg" width="425" alt="NodeMCU board, blue DHT11 sensor and lit green LED on a breadboard, connected to a blue 20x4 LCD that shows the time, 22.20 °C and 64.00 %"> |
| Works in the browser on any device in your network | The display also shows the day and time |

## Features

- **Web page with readings:** temperature and humidity in the browser, updated every 10 seconds without reloading the page.
- **20x4 LCD:** the same readings on the device itself, plus the time and the day of the week in Polish.
- **Clock from the internet:** the time comes from an NTP server, so there is nothing to set.
- **Status LED:** on after a correct reading, off when the sensor does not respond.
- **Automatic reconnection:** when Wi-Fi goes down, the board connects again by itself.
- **DHT11 or DHT22:** you choose the sensor by changing one line of the sketch.

## Getting started

### What you need

- ESP8266 board, for example NodeMCU
- DHT11 or DHT22 sensor
- HD44780 LCD, 20x4, with an I2C adapter (the sketch uses all four lines, so a 16x2 display needs changes in the code)
- LED with a 220 Ω resistor
- 4.7 kΩ resistor for the sensor's data line
- breadboard and jumper wires

### Wiring

| Part | ESP8266 pin |
|---|---|
| DHT sensor, data | D3 (GPIO0), through the 4.7 kΩ resistor |
| LCD, SDA | D2 (GPIO4) |
| LCD, SCL | D1 (GPIO5) |
| LED, long leg | D4 (GPIO2), through the 220 Ω resistor |
| Sensor and LCD power | 3V3 |
| Ground of all parts | GND |

The sketch looks for the LCD at the I2C address 0x27. The full schematic is in `esp8266-dht.sch` (EAGLE), and a picture of the ESP8266 pins is in [`pinout/`](pinout/ESP8266-Pinout-Datasheet-Features-Applications.png).

### Upload the program

1. Download the code:

   ```bash
   git clone https://github.com/pi0trdotsys/ESP8266-DHT-Sensor.git
   ```

2. Install the Arduino IDE with [ESP8266 board support](https://github.com/esp8266/Arduino#installing-with-boards-manager) and these libraries:
   - from the Library Manager: Adafruit Unified Sensor, DHT sensor library, LiquidCrystal I2C and NTPClient
   - from GitHub: [ESPAsyncTCP](https://github.com/me-no-dev/ESPAsyncTCP) and [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
3. Next to `esp8266-dht/esp8266-dht.ino`, create a `passwords.h` file with your Wi-Fi details. Git ignores this file, so your password will not end up in the repository.

   ```cpp
   const char* ssid = "your-network";
   const char* password = "your-password";
   ```

4. The sketch is set to DHT11. If you have a DHT22, uncomment the line `#define DHTTYPE DHT22` and comment out the one with `DHT11`.
5. Choose your board (for NodeMCU: "NodeMCU 1.0 (ESP-12E Module)") and upload the sketch.
6. Open the Serial Monitor at 115200 baud, read the IP address of the board and type it into a browser on the same Wi-Fi network.

If the sensor gives no readings, upload `dht22_test/dht22_test.ino`. It is a short test that prints DHT22 readings to the Serial Monitor every 2 seconds, without Wi-Fi or the LCD.

## Web addresses

The board also gives each reading as plain text, so you can use it in your own script.

| Address | What it returns |
|---|---|
| `/` | web page with both readings |
| `/temperature` | temperature in °C, for example `22.20` |
| `/humidity` | relative humidity in %, for example `64.00` |

## Privacy

The readings stay in your home network and are not saved anywhere. The page has no password, so anyone on the same Wi-Fi can open it. For the same reason, do not make it available to the whole internet. The board gets the time from `pool.ntp.org`, and your browser loads the two icons on the page from Font Awesome.

## Tech stack

- ESP8266 with the Arduino framework (C++)
- ESPAsyncWebServer and ESPAsyncTCP, DHT and Adafruit Unified Sensor, LiquidCrystal I2C, NTPClient
- HTML, CSS and JavaScript served straight from the board's memory
- EAGLE for the schematic

## Development

| Path | What is inside |
|---|---|
| `esp8266-dht/` | the main sketch with the web page |
| `dht22_test/` | the sensor test |
| `esp8266-dht.sch` | schematic |
| `esp8266-dht.brd` | circuit board draft: the parts are placed, but there are no tracks yet |
| `i2c_adapter.scr` | unfinished EAGLE script for the LCD adapter part |
| `pinout/` | ESP8266 pinout |

On every pull request, GitHub Actions compiles both sketches for the NodeMCU board.

## Project status

Stable, with low activity. Known limitations:

- The clock always uses UTC+2, so in Poland it is right in summer and one hour ahead in winter. To change it, edit `utcOffsetInSeconds` in the sketch.
- Without Wi-Fi the board keeps trying to connect and does not take any readings.
- The LCD is not cleared between updates, so a character from a longer text can stay at the end of a line.

## License

MIT, see [LICENSE](LICENSE).
