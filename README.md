# Smart Home Automation

A small browser-based controller for a light and fan, built around an ESP32 and a second Arduino-compatible board. The browser talks to a Python HTTP server; the Python server forwards device commands to the ESP32. The ESP32 serves sensor readings, runs scheduled routines, and sends relay commands over serial to the second board.

## Project contents

All project files are in [`Smart-Home-Automation/`](Smart-Home-Automation/):

| File | Purpose |
| --- | --- |
| `Web Application.html` | Browser controls for the light and fan, fan speed, routines, and sensor values. |
| `new_server.py` | Python HTTP server on port `8001`; handles browser requests and posts commands to the ESP32. |
| `ESP 32.ino` | ESP32 firmware: Wi-Fi, HTTP endpoints, routine scheduling, display and sensor handling, and serial commands. |
| `Serial Comm Esp arduino.ino` | Firmware for the board connected to the ESP32 over serial; switches the light and fan outputs. |

## Hardware and software

- An ESP32 board and a separate Arduino-compatible board connected over serial.
- Relay/output wiring for the light and fan. The companion sketch uses digital pins 2 (fan) and 3 (light), active-low.
- The peripherals expected by the ESP32 sketch: an SSD1306 OLED, DHT11 on GPIO 19, and the voltage sensor input on GPIO 4. Check the wiring and library requirements against your hardware before powering the circuit.
- Arduino IDE or another ESP32-compatible build/upload workflow.
- Python 3 and the `requests` package (`python -m pip install requests`).
- Both boards and the computer running the server on a network where they can reach one another.

The ESP32 sketch includes `ZMPT101B`, `ArduinoJson`, `NTPClient`, `Adafruit GFX`, `Adafruit SSD1306`, and `DHT sensor library`, in addition to the ESP32 Arduino core and built-in libraries. Install these libraries in the Arduino IDE if they are not already available.

## Configure before running

1. In `ESP 32.ino`, set `ssid` and `password` to your Wi-Fi network. The sketch currently contains Wi-Fi credentials in source; replace them with your own and avoid committing real credentials.
2. Find the ESP32's address on your network and set `ESP_ENDPOINT` in `new_server.py` to `http://<ESP32-IP>/update`.
3. In `Web Application.html`, change the address used by `fetchSensorData()` (`http://<ESP32-IP>/reqdata`) to the same ESP32 address.
4. Fix the HTML file path in `new_server.py`'s `do_GET`. It currently points to a machine-specific Windows path (`D:\College\Sem -6\Code\index.html`); serve the included `Web Application.html` instead. For example, resolve the HTML file relative to `new_server.py` so the project can be run from any working directory.
5. Upload `ESP 32.ino` to the ESP32 and `Serial Comm Esp arduino.ino` to the companion board. Connect their serial pins and grounds appropriately; the ESP32 sketch uses `Serial` at 115200 baud. Confirm voltage levels and your board's pin mapping before connecting hardware.

## Start the web server

From the project directory, install the Python dependency and start the server:

```sh
python -m pip install requests
python Smart-Home-Automation/new_server.py
```

The server listens on port `8001`. Open `http://<computer-IP>:8001/` from a browser on the same network. The IP printed by the server is its detected local address; use the computer's reachable LAN address if that detection is incorrect.

## Using the controls

- Toggle **Light** or **Fan** to send an immediate command. When the fan is enabled, the slider sends a speed value from 1 to 5.
- Add a routine using a four-digit time in `HHMM` format, such as `0830`, then select a device and action. Fan-on routines can include a speed from 1 to 100.
- Routine times are interpreted using the ESP32's NTP client with a UTC+05:30 offset. Routines live in memory in the Python server and are lost when it restarts.
- The page requests voltage and amperage readings from the ESP32 every ten seconds.

## HTTP and serial interfaces

The Python server accepts browser `POST` requests at `/` for device controls, `/submitroutines` to add a routine, and `/deleteroutine` to remove all actions at a routine time. It forwards control and routine JSON to the ESP32's `POST /update` endpoint. The ESP32 exposes `GET /reqdata` for sensor JSON. Device commands are sent over serial as `F_ON`, `F_OFF`, `L_ON`, or `L_OFF`.

## Current implementation notes

- The HTML page and ESP32 address are hard-coded in source; update them for your network and machine.
- The sensor endpoint currently generates a simulated voltage value, and the reported amperage is based on device state. The voltage sensor library is initialized but its measurement is not used for the displayed value.
- Fan speed is accepted by the interfaces, but the companion Arduino sketch only switches the fan output on or off; it does not implement speed control.
- Routine storage is in-memory, and deleting by time removes the entire time entry, including every action scheduled for that time.
- The browser uses a direct ESP32 URL for sensor requests. If the page is served over a different origin, browser cross-origin rules may require additional CORS configuration on the ESP32.
- This project is a prototype and does not provide authentication or access control. Keep it on a trusted network and do not expose its HTTP endpoints directly to the internet.
