# Goal Zero Yeti X Wifi Use Cases

## Buttons

### [Toggle Wifi On/Off](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Toggle-On-Off)

### [Toggle Wifi Mode](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Toggle-Mode)

### [Toggle Warehouse Auto Updates](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Toggle-Warehouse-Auto-Updates)

### [Soft Reset](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Soft-Reset)

### [Display Firmware Versions](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Display-Firmware-Versions)

### [Factory Reset/Update]()

## Firmware Updates

* Warehouse Auto Updates
* Updating Process

### Warehouse Auto Update

> If a new Wifi Firmware is posted to the cloud, the firmware will automatically be installed within 4 hours if the `GZYeti` network is available.

* If automatic updates are enabled:
  * Every 4 hours
    * Wifi wakes in "silent update" mode
      * _Wifi is not shown on the LCD_
      * If `GZYeti` network is found
        * Wifi checks Cloud for update to wifi firmware
        * If new update found
          * Start update to latest version
            * Wifi goes to 'Updating' Mode
            * <p><img src="https://user-images.githubusercontent.com/2783806/88605099-3721e100-d036-11ea-9845-fe1bdba92852.gif" width="100px"/></p>
            * _(Beep every ~4.2 seconds)_
        * If no new update found
          * Wifi goes back to Off
      * If `GZYeti` network is not found
        * Wifi goes back to off
  * Once Wifi is Anywhere Connected (connected to App cloud)
    * Factory Auto Updates are automatically disabled
* If automatic updates are disabled:
  * Wifi stays off until manually enabled

### General Updating Process

> How firmware is updated for any firware update method

* Wifi goes to 'Updating' Mode
  * <p><img src="https://user-images.githubusercontent.com/2783806/88605099-3721e100-d036-11ea-9845-fe1bdba92852.gif" width="100px"/></p>
  * _(Beep every ~4.2 seconds)_
  * Wifi firmware is downloaded and installed for about 90 seconds
  * New Wifi firmware installs new firmware to control board
    * Display segments are disabled
    * Some audible _grunts_ while control board firmware is installed
    * This state lasts about 30 seconds
  * Control Board boots new firmware
    * LCD segments are re-enabled
    * Wifi continues to flash
    * Beeping continues
    * If charge controller needs new firmware:
      * Wifi downloads new firmware for charge controller
      * Beeping/Flashing continues for about 60 seconds
      * control board starts install of charge controller firmware:
        * display shows "uPd" in lower left
        * charge controller install progress is shown in the percent segment
        * Wifi continues to flash
        * Battery outline segment remains
        * All other segments are off
        * Install takes about 20 seconds
    * LCD segments are re-enabled
    * Wifi continues to flash
    * Beeping continues
    * If Yeti Link is connected:
      * Wifi checks for Link update
      * If Yeti Link needs new firmware:
        * Wifi downloads new firmware for Link
        * Beeping/Flashing continues for about 60 seconds
        * control board starts install of Link firmware:
          * display shows "uPd" in lower left
          * Link install progress is shown in the percent segment
          * Wifi continues to flash
          * Battery outline segment remains
          * All other segments are off
          * Install takes about 60 seconds
    * LCD segments are re-enabled
    * Beeping stops

### Factory Reset

> Button combination will restore the unit to factory defaults

* UNITS + INFO buttons held for ~4 seconds
  * Wifi goes to 'Updating' mode
  * If `GZYeti` network is found
    * Wifi installs latest firmware (even if it matches the current firmware)
  * Wifi clears user saved network data
  * Wifi deletes cloud pairing certificates
  * Control Board clears Watt Hours counter
  * Control Board enables factory auto updates
  * `TODO`: restore charge profile defaults

# Goal Zero Yeti App 3.0 Tests

> All should be confirmed on Android and iOS versions of the app

## Launch App

1. Launch App
    1. Goes to [Splash Screen](#Splash-Screen)

## Splash Screen

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88712316-c1ba1d00-d0d6-11ea-96e7-46888ac56039.png" width="200px"></p>

Within 10 seconds goes to [Getting Started](#Getting-Started)

## Getting Started

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88710570-1740fa80-d0d4-11ea-8cb8-7da6bd8bdb75.png" width="200px"></p>

1. Tap "ORDER YETI NOW"
    1. opens goalzero.com
2. Tap "ADD NEW YETI"
    1. Goes to [Pairing Wizard - Step 1](#Pairing-Wizard---Step-1)

## Pairing Wizard - Step 1

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88710976-acdc8a00-d0d4-11ea-9b01-6a39bebccfa7.png" width="200px"></p>

1. Tap Direct Connect
    1. Goes to [Pairing Wizard - Step 2](#Pairing-Wizard---Step-2)
1. Tap Anywhere Connect
    1. Goes to [Pairing Wizard - Step 2](#Pairing-Wizard---Step-2)

## Pairing Wizard - Step 2

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88712777-7e13e300-d0d7-11ea-9007-9fbe216e9b7d.png" width="200px"></p>

1. Follow on-screen instructions to get Yeti in Pairing Mode
2. Tap 'NEXT'
   1. Goes to [Pairing Wizard - Step 3 - Direct Connect](#pairing-wizard---step-3---direct-connect)

## Pairing Wizard - Step 3 - Direct Connect

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88721483-c46f3f00-d0e3-11ea-9295-7997805135e4.png" width="200px"><img src="https://user-images.githubusercontent.com/2783806/88721489-c6390280-d0e3-11ea-8ab5-f6f9114de7dd.jpg" width="200px"></p>
