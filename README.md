# Laboratory Automation (v1)

Multi-node IoT automation and access-control system built for the ITVER Robotics Club laboratory. Connects distributed ESP32 nodes (touchscreen HMI, IR climate/blinds controller, LoRa weather station, and admin/general clients) to a Python Flask + SQLAlchemy backend using a two-step AES-128-CBC challenge-response protocol.

> Note: This repository preserves **v1** of the system (Arduino-framework ESP32 sketches + Flask server).

---

## System Components

- **`ESP32_CYD/`**: FreeRTOS-based touchscreen HMI ("Cheap Yellow Display" with GT911 I2C touch and SPI TFT) backed by LittleFS storage.
- **`ESP32_Master/`**: Central ESP32 coordinator handling LittleFS/Preferences state, IR control, and HTTP endpoints.
- **`ESP32_AC_LORA/`**: Climate/blinds node with custom 38 kHz Coolix IR timing and LoRa/HTTP bridge.
- **`Weather_Station/`**: Environmental node reading `AM2315` (temperature/humidity) and `LTR390` (UV) over I2C and transmitting over LoRa (SPI).
- **`AdminClient/` & `General_Client/`**: Serial/HTTP client nodes for user administration and device control.
- **`ClubDeRoboticaAppWebServer/`**: Python Flask + SQLAlchemy (SQLite) backend implementing `/S1` and `/S2` encrypted session endpoints with `PyCryptodome`.

---

## Security Protocol (`/S1` -> `/S2`)

1. **Step 1 (`/S1`)**: Client generates a 16-byte `FirstNonce`, encrypts it with AES-128-CBC (random 16-byte IV, Base64), and sends it to the server. The server returns the re-encrypted `FirstNonce` alongside a server-generated `SecondNonce`.
2. **Step 2 (`/S2`)**: Client validates `FirstNonce` and sends the operation payload (`OpCode` + data) encrypted together with `SecondNonce` to prevent replay attacks.

---

## Setup

1. **Credentials**:
   - Copy `ESP32_AC_LORA/Credentials.example.h` to `Credentials.h` in each ESP32 sketch folder and fill in your Wi-Fi SSID, password, and 16-byte AES key.
   - Copy `ClubDeRoboticaAppWebServer/src/Credentials.example.py` to `Credentials.py` with the matching 16-byte `key`.
2. **Backend**:
   ```bash
   cd ClubDeRoboticaAppWebServer/src
   pip install flask sqlalchemy pycryptodome pytz requests
   python main.py
   ```
3. **Firmware**: Open the desired `.ino` sketch in Arduino IDE with ESP32 board support installed (`ArduinoJson`, `LittleFS`, `LoRa`, `Adafruit_LTR390`, `AM2315`, `TFT_eSPI`), update the server IP in the sketch header if needed, and flash.
