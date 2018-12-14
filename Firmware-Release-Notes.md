## Firmware Release Notes

### Yeti WiFi Firmware 0.7.2 (from 0.7.1)
* **Release Date 12/12/2018**
* Delete mobile pair after Factory reset
  * Previously paired devices lose ability to control Yeti after Factory Reset
* WiFi stores up to 5 WiFi networks
* WiFi search and reconnect to previous networks
* Faster response time from app changes
* Reports FW update progress percentage to app (requires fw >= 0.7.1)
* Battery Saving timeouts
  * Pair mode will timeout after 10 minutes of inactivity
  * Reconnect will timeout after 30 hours of unsuccessful reconnect
  * Direct mode will timeout after 30 hours of inactivity
* Fans turn on at 111°F instead of 95°F + any output enabled
  * Fans disabled when all outputs disabled
* Hold UNITS button to reset Watt Hour output
* Fixed WiFi enable after OTA update
* Hold LIGHTS + INFO to show Cycle Count
* Charging Blue LED indication changes
  * Blinks while charging (used to be solid ON)
  * Solid ON when done charging (used to turn OFF)