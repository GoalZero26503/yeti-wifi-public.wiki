### 1.3.0
* **Release Date 11/9/2020**
* Subscribe/Unsubscribe different notification types
* Under-the-hood preparations for future releases

### 0.7.2 (from 0.7.1)
* **Release Date 12/11/2018**
* Faster response time from app changes
* Reports FW update progress percentage to app (requires fw >= 0.7.1)
* New Battery Saving timeouts
  * Reconnect will timeout after 30 hours of unsuccessful reconnect
  * Direct mode will timeout after 30 hours of inactivity
* Fans turn on at 111°F instead of 95°F + any output enabled
  * Fans disabled when all outputs disabled
* Hold UNITS button to reset Watt Hour output
* Hold LIGHTS + INFO to show Cycle Count
* Charging Blue LED indication changes
  * Blinks while charging (used to be solid ON)
  * Solid ON when done charging (used to turn OFF)

___

### 0.7.1 (from 0.4.26)
* **Release Date 10/30/2018**
* Direct Connect to Yeti with app
* Delete mobile pair after Factory reset
  * Previously paired devices lose ability to control Yeti after Factory Reset
* WiFi stores up to 5 WiFi networks
* WiFi search and reconnect to previous networks
* Pair mode will timeout after 10 minutes of inactivity
* AP timeout after no activity for 10 minutes
* Fixed WiFi enable after OTA update
* Adds wifi network signal strength support for app