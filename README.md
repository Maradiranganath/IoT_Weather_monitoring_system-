# IoT Weather Monitoring System (ESP32-C3)

A low-cost IoT weather station built with an ESP32-C3 Super Mini, a DHT11 sensor, a TEMT6000 light sensor and a 1.8 inch TFT display.

It shows indoor data (temperature, humidity, light) and real outdoor weather on the TFT screen, and also hosts a live web dashboard that you can open from any phone or laptop on the same WiFi.

**YouTube video:** _add your video link here_
**Channel:** Maradi Innovations

---

## Features

- Two TFT screens that change every 10 seconds
  - **Indoor screen** (gray background): temperature, humidity, light %, and a status box showing "ALL OK" or warnings such as "Light is dark", "Room is too hot", "Air is too dry"
  - **Outdoor screen**: real time, outdoor temperature, rain chance and weather condition, with an animated background that matches the real weather (clear day, clear night, cloudy, rain, thunderstorm, snow, fog)
- Real weather from [Open-Meteo](https://open-meteo.com): free, no API key needed
- Live web dashboard with an animated weather background, outdoor card, indoor gauges and warning banner
- Warnings for heat, cold, rain, strong wind, fog and thunderstorms
- Demo button for filming: cycles through different weather types
- Uses very few components

---

## Components

| Component | Quantity |
|---|---|
| ESP32-C3 Super Mini | 1 |
| 1.8 inch TFT display (ST7735, 128x160) | 1 |
| DHT11 temperature and humidity sensor | 1 |
| TEMT6000 light sensor | 1 |
| LiPo battery (optional, for portable use) | 1 |

---

## Wiring

| Part | Pin | ESP32-C3 Super Mini |
|---|---|---|
| TFT | VCC, LED/BL | 3V3 |
| TFT | GND | GND |
| TFT | SCK | GPIO4 |
| TFT | SDA (MOSI) | GPIO6 |
| TFT | CS | GPIO7 |
| TFT | A0 / DC | GPIO10 |
| TFT | RESET | GPIO3 |
| DHT11 | VCC | 3V3 |
| DHT11 | GND | GND |
| DHT11 | Signal (S / OUT) | GPIO5 |
| TEMT6000 | VCC | 3V3 |
| TEMT6000 | GND | GND |
| TEMT6000 | Signal (S) | GPIO0 |
| BOOT button | (already on the board) | GPIO9 |

> Connect the sensors to **3.3 V only**. Do not use 5 V.
> When connecting a LiPo battery, check the polarity carefully.

---

## Software Setup

### 1. Install the libraries

In Arduino IDE, open **Library Manager** and install:

- Adafruit GFX Library
- Adafruit ST7735 and ST7789 Library
- DHT sensor library (by Adafruit) and Adafruit Unified Sensor
- ArduinoJson (version 7)

### 2. Board settings

- Board: **ESP32C3 Dev Module**
- USB CDC On Boot: **Enabled**

### 3. Add your WiFi details

Open `maradi_weather_station.ino` and change these two lines at the top:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";
```

Nothing else needs to change.

### 4. Upload

Keep `maradi_weather_station.ino` and `types.h` in the **same folder**, then compile and upload.

---

## Using the Dashboard

1. Power on the device and wait for it to connect to WiFi. The TFT shows the IP address for a few seconds.
2. On a phone or laptop connected to the **same WiFi**, open a browser and type one of these in the address bar:
   - `http://maradiinnovations.local`
   - or the IP address shown on the TFT (for example `http://192.168.1.50`)

The dashboard shows warnings, outdoor weather, and indoor temperature, humidity and light, each marked as comfortable or not.

> Some Android phones do not support `.local` addresses. Use the IP address in that case.

---

## Demo Mode

Press the **BOOT** button (GPIO9) to cycle through demo weather:

Live → Clear day → Clear night → Cloudy → Rain → Storm → Snow → Fog → Live

The screen stays on the outdoor view for 8 seconds after each press. The web dashboard follows the same demo weather. This is useful for filming.

---

## Settings You Can Change

At the top of the sketch:

| Setting | Default | Meaning |
|---|---|---|
| `LAT`, `LON` | Mysuru | Location used for the weather |
| `TZ_NAME`, `GMT_OFFSET` | Asia/Kolkata, +5:30 | Time zone |
| `LIGHT_DARK` | 20 | Below this light % shows "Light is dark" |
| `LIGHT_BRIGHT` | 85 | Above this light % shows "Light is too bright" |
| `TEMP_HOT`, `TEMP_COLD` | 32, 18 (°C) | Indoor temperature limits |
| `HUM_HIGH`, `HUM_LOW` | 70, 30 (%) | Indoor humidity limits |

Light % is the raw reading of the TEMT6000 as a percentage. Check it in your room and adjust the limits if needed.

---

## Applications

- Home and office rooms
- Greenhouse, nursery and kitchen garden
- Poultry farms, dairy and animal sheds
- Storage rooms and godowns
- Schools and colleges (IoT learning projects)
- Server rooms and electronics labs

---

## Troubleshooting

| Problem | What to try |
|---|---|
| `'Grad' does not name a type` | `types.h` is missing. Put it in the same folder as the `.ino` file and reopen the sketch |
| Display colours or edges look wrong | Change `INITR_BLACKTAB` to `INITR_GREENTAB` in the code |
| Display stays blank | Recheck the wiring and make sure LED/BL is connected to 3V3 |
| "WiFi failed" on screen | Check the WiFi name and password. The ESP32-C3 supports 2.4 GHz WiFi only |
| Outdoor screen shows "No data" | Check that WiFi has internet access, then wait for the next update |
| `maradiinnovations.local` does not open | Use the IP address shown on the TFT |

---

## Notes

- The dashboard works on the **local WiFi network**. To open it from outside your home you need an extra step, such as a tunnel service or sending the data to an online IoT platform.
- The DHT11 is a basic sensor and can be off by about 2 °C. It is fine for demo, home and school use. For farming or storage use, a DHT22 or BME280 is a better choice.
- Outdoor weather updates every 10 minutes.

---

## Project Files

```
maradi_weather_station/
├── maradi_weather_station.ino
├── types.h
└── README.md
```

---

## Author

**Maradi** | Maradi Innovations
GitHub: [Maradiranganath](https://github.com/Maradiranganath)

If you like this project, please star the repository and subscribe to the channel.

## License

Free to use for learning and personal projects. Add a license of your choice (for example MIT) before publishing.
