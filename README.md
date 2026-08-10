# ESP8266 Weather Station

Arduino/ESP8266 weather-station sketch for an ST7735 TFT display. It connects to Wi-Fi, retrieves weather data from OpenWeatherMap, synchronizes time through NTP, and renders temperature, pressure, humidity, wind speed, and a clock.

## Hardware

- ESP8266 development board.
- ST7735 TFT display.
- Arduino libraries: Adafruit GFX, Adafruit ST7735, Arduino_JSON, NTPClient, and the ESP8266 core.

## Configuration

Before flashing, replace the three placeholders near the top of `weather.ino`:

- `YOUR_WIFI_SSID`
- `YOUR_WIFI_PASSWORD`
- `YOUR_OPENWEATHERMAP_API_KEY`

Do not commit real credentials. The published sketch intentionally contains placeholders only.

## Upload

Open `weather.ino` in Arduino IDE, select the appropriate ESP8266 board and serial port, install the listed libraries, then upload. The display wiring is documented by the `TFT_*` pin definitions.

## License

MIT License. See `LICENSE`.
