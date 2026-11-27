PingMetrics: Wi-Fi Signal Meter and Dead-Zone Finder

A portable, low-cost signal meter built on the ESP32. It reads Wi-Fi signal strength (RSSI in dBm), classifies it as Strong / Good / Weak / Dead Zone, and shows the result on an OLED display and on a mobile-friendly web dashboard hosted by the ESP32 itself.

Built as a Design Thinking project (HS6103) at Chennai Institute of Technology (Autonomous).

PingMetrics device
<img width="540" height="1196" alt="image" src="https://github.com/user-attachments/assets/f14518a4-b3fc-4e9c-b6cc-504a2c956eb2" />

The problem

In our campus survey (34 responses) and interviews (25 students), 30 of 34 respondents reported weak or unreliable Wi-Fi at least sometimes, and 27 had noticed consistently poor locations. People say "Wi-Fi is bad" but cannot say where or how bad. PingMetrics gives a repeatable, location-tagged reading.

Features
Live RSSI (dBm) and signal category on an OLED, with signal bars
Portable: rechargeable Li-ion battery with charging and boost converter
Phone-based Wi-Fi setup using WiFiManager (no hard-coded passwords)
ESP32-hosted web dashboard: live reading and chart, settings, field log with CSV export
Adjustable thresholds (defaults: -60 / -70 / -80 dBm)
Button on GPIO 18 to switch views
Signal categories
Category	Default rule (RSSI)
STRONG	above -60 dBm
GOOD	above -70 dBm
WEAK	above -80 dBm
DEAD ZONE	-80 dBm or lower

Thresholds are rule-of-thumb values and can be changed in the web settings.

Hardware
Part	Purpose
ESP32 Dev Module	Reads RSSI, runs the web server
128x64 OLED (SH1106, I2C)	Shows reading and category
Push button	Switches views
Li-ion battery + TP4056 (USB-C)	Power and charging
MT3608 boost converter + slide switch	Regulated supply and on/off
2 x 100k resistors	Voltage divider for battery %

See docs/wiring.md for connections.

Software and libraries
Arduino IDE 2.x with the ESP32 board package
U8g2 (OLED)
WiFiManager (phone-based Wi-Fi setup)
WebServer, LittleFS, Preferences (included in the ESP32 core)
A charting library loaded from a CDN in the web page
Getting started
Install the libraries above in Arduino IDE.
Open firmware/PingMetrics/PingMetrics.ino.
Select ESP32 Dev Module and your COM port, then upload.
Upload the files in firmware/PingMetrics/data/ to LittleFS.
On first boot, connect your phone to the PingMetrics access point and choose your Wi-Fi network.
Open the dashboard address shown on the OLED.
What this project does and does not show
RSSI measures signal strength, not internet speed, latency or packet loss.
Simulation values (Wokwi, potentiometer) only verify display and classification logic.
Campus field measurements: [in progress / add results here].
Challenges and lessons
Built and tested logic in the Wokwi simulator before the hardware was available.
The OLED was detected at 0x3C but showed no text until we switched to the U8g2 library.
Designed portable power (TP4056, MT3608, switch) and battery-level monitoring.
Replaced hard-coded Wi-Fi credentials with WiFiManager.
Team

Vishva, Tharun, Karthikeyan, Vigneshwaran Guide: G. Muthupandi, Assistant Professor, CSE

License

MIT. See LICENSE.
