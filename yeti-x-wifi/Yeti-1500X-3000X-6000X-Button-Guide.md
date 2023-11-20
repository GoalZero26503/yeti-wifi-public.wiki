← [Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# Yeti 1500X/3000X/6000X Button Guide

  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + Button Guide
      - [Info Menus](#info-menus)
        * [Temperatures](#temperatures)
        * [State of Health](#state-of-health)
        * [Firmware Versions (builds)](#firmware-versions-builds)
      - [Show Number of Battery Cycles](#show-number-of-battery-cycles)
      - [Charging Profile Toggle](#charging-profile-toggle)
        * [Toggling to Custom Profile](#toggling-to-custom-profile)
      - [Turning off Wifi Wake](#turning-off-wifi-wake)
      - [Reset Watt Hours Counter](#reset-watt-hours-counter)
      - [Toggling Units](#toggling-units)
      - [Entering Sleep Mode](#entering-sleep-mode)
      - [Charging via the USB-PD Input/Output Port](#charging-via-the-usb-pd-inputoutput-port)
      - [Toggle Wifi Enable](#toggle-wifi-enable)
      - [Toggle Wifi Mode](#toggle-wifi-mode)
      - [Reset](#reset)
      - [Factory Reset](#factory-reset)
      - [Battery Shutdown](#battery-shutdown)
      - [Resolve An Incomplete Update](#resolve-an-incomplete-update)

---
## Info Menus

To toggle through the info menus, the user can HOLD down the INFO button, and SHORT PRESS the UNITS button. Each SHORT PRESS of the INFO button will toggle to the next page in the menu. The abbreviated name of the current menu page will be displayed when toggled in the bottom left section of the LCD display.

<p align="center"><img width="450px" alt="LCD_MENU_SELECT" src="https://user-images.githubusercontent.com/2783806/119418047-60da8180-bcb4-11eb-8914-f9cbc415cc54.png"></p>

### Temperatures
> `tPS` – (Page 1)

HOLD **INFO**, PRESS **UNITS** 1 time to show internal temperature readings in degrees Celsius.

<p align="center"><img width="450px" alt="LCD_MENU_SELECT_TEMPS" src="https://user-images.githubusercontent.com/2783806/119530140-f707b980-bd3f-11eb-936e-d2609d295389.png"></p>

* `t1` – temperature of the battery input/output FET
* `t2` – temperature of the internal battery cells
* `t3` – temperature of the AC inverter

<p align="center"><img width="450px" alt="LCD_MENU_TEMP" src="https://user-images.githubusercontent.com/2783806/119415225-659c3700-bcae-11eb-9bb1-34d93316acee.png"></p>

> Example

The above example shows:
* 22°C for the internal battery cells
* 22°C for the battery input/output FET
* 25°C for the AC Inverter

### State of Health
> `SoH` – (Page 2)

HOLD **INFO**, PRESS **UNITS** 2 times to show the battery State of Health rating.

<p align="center"><img width="450px" alt="LCD_MENU_SELECT_TEMPS" src="https://user-images.githubusercontent.com/2783806/119532810-772f1e80-bd42-11eb-9e2e-4970a8387f2f.png"></p>

The battery's State of Health is the usable battery range where 100% is a battery that is able to use the full capacity of all cells as they were designed in manufacturing. Batteries will degrade as the battery is cycled over its life. Using the Yeti's Charging Profiles feature can help slow the degrading and improve the lifespan of the battery.

<p align="center"><img width="450px" alt="LCD_MENU_STATE_OF_HEALTH" src="https://user-images.githubusercontent.com/2783806/119415910-c710d580-bcaf-11eb-863b-91550f8b7076.png"></p>

> Example

The above example shows a battery with a 95% State of Health.

### Firmware Versions (builds)
> `bld` – (Page 3)

HOLD **INFO**, PRESS **UNITS** 3 times to show the Firmware Versions (Build Number) of various internal components. Generally, the versions should be the same across the components per update, but this is subject to change.

<p align="center"><img width="450px" alt="LCD_MENU_SELECT_BUILD" src="https://user-images.githubusercontent.com/2783806/119533242-e3118700-bd42-11eb-9795-92809f454177.png"></p>

* `F1` – Firmware Version of the **Charge Controller (CC)**
* `F2` – Firmware Version of the **Wireless (Wifi) Module** (or the Connected Accessory)
  * _See the [Display Firmware Versions page](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Display-Firmware-Versions) for more._
* `F3` – Firmware Version of the **Main Control Board (MCB)**
* `MOD` – Model Number

<p align="center"><img width="450px" alt="LCD_MENU_BUILD" src="https://user-images.githubusercontent.com/2783806/119533843-82367e80-bd43-11eb-90dc-c7d1c3e00c1a.png"></p>

> Example

The above example shows:
* Charge Controller: v1.5.4
* Main Control Board: v1.5.5
* Wifi: v1.5.6
* Model Number: 5

To show the firmware version of the connected Accessory (i.e. Yeti External MPPT Module, or Yeti Link Module), you must first be showing Watt-Hours in the Units segment. More info on the [Display Firmware Versions page](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Display-Firmware-Versions).

---

## Show Number of Battery Cycles

The Yeti keeps track of the number of battery cycles it has been through in its lifetime. One battery cycle is essentially a full discharge to full charge.
HOLD the **LIGHT** and the **INFO** button together for about 4 seconds. The number of Battery Cycles will be shown in the INPUT number segment.

<p align="center"><img width="450px" alt="LCD_SHOW_BATT_CYCLES" src="https://user-images.githubusercontent.com/2783806/119417720-b6faf500-bcb3-11eb-95b0-dc93ce00bd51.png"></p>

## Charging Profile Toggle

> [Find out more about the Charging Profiles Feature](Charging-Profiles)

To toggle between Charging Profiles, HOLD the **UNITS** button and PRESS the **12V** button.

<p align="center"><img width="750px" alt="LCD_TOGGLE_CHARGING_PROFILE" src="https://user-images.githubusercontent.com/34353392/119908933-f1150280-bf10-11eb-9db6-c8f0f759f26d.png"></p>

The LCD will display an abbreviated name for the selected Charging Profile and will show the charge points in the number segments on the LCD as illustrated here:

<p align="center"><img width="450px" alt="LCD_PRE_DEFINED_CHARGE_PROFILES" src="https://user-images.githubusercontent.com/2783806/119413936-d42bc580-bcab-11eb-90bf-d0029431aad2.png"></p>

### Toggling to Custom Profile

If the user has not yet defined a Custom Charging Profile via the app, they will only be able to toggle between Performance, Battery Saver, and Balanced. If the user has setup a Custom Charging Profile via the app, they will be able to toggle between Performance, Battery Saver, Balanced, and Custom.

> [Find out more about the Charging Profiles Feature](Charging-Profiles)

## Turning off Wifi Wake

When the Yeti ships from our warehouse, the Wifi will wake up every 24 hours to check for automated Factory Firmware Updates. The Wifi wakes, performs a Wifi scan searching for a dedicated network SSID. If the network is not found, it will go back to sleep within about 30 seconds.

As soon as the user takes the Yeti out of the box and pairs with the Yeti with Yeti App in Anywhere Connect mode, the Auto Update Wake feature will be disabled and cannot be re-enabled until the unit is factory reset. So now, if the Wifi is turned off, the Wifi will no longer wake every 24 hours.

Some customers may wish to never pair their Yeti with the App and also wish that the Wifi will stay off indefinitely. For this use case, the user may do the following to disable Wifi Auto Update Wake.

HOLD the **WIRELESS** button and PRESS the **RESET** button:

<p align="center"><img width="450px" alt="BUTTON_TOGGLE_AUTO_UPDATES" src="https://user-images.githubusercontent.com/34353392/119556835-b4080f00-bd5c-11eb-88dd-ca13f577345f.png"></p>

* "Off" will be displayed on the LCD when disabled

<p align="center"><img width="450px" alt="LCD_AUTOUPDATE_OFF" src="https://user-images.githubusercontent.com/2783806/119411808-397db780-bca8-11eb-88e5-eef588358335.png"></p>

* "On" will be displayed on the LCD when enabled

<p align="center"><img width="450px" alt="LCD_AUTOUPDATE_ON" src="https://user-images.githubusercontent.com/2783806/119411811-3a164e00-bca8-11eb-9e17-ce6a40f511b8.png"></p>

## Reset Watt-Hours Counter

When the battery is drained via the output ports, the energy out is measured and counted in Watt Hours. This number will persist indefinitely unless the user resets it or performs a [Factory Reset](#Factory-Reset). To reset the Watt-Hours counter, Press and Hold the **UNITS** button for about 4 seconds until a beep is heard. The Watt-Hours counter should now read `0`.

> NOTE: Resetting the Watt-Hours counter ___will not___ impact the Energy Usage History feature.

## Toggling Units

When the user presses the **UNITS** button. The OUTPUT segment on the LCD changes to display different parameters

<p align="center"><img width="700px" alt="LCD_UNITS_TOGGLE" src="https://user-images.githubusercontent.com/2783806/119413279-8bbfd800-bcaa-11eb-8edb-b6112c513741.png"></p>

## Entering Sleep Mode

The Yeti can be put into Sleep mode to preserve the battery for long-term storage. The Yeti will enter sleep mode when:

* There is no charge input connected
* All output ports are disabled
* Wifi is turned off
* LCD backlight is off

## Charging via the USB-PD Input/Output Port

To Charge the Yeti via the USB-PD Input/Output Port:

1. Set the USB Port to the On state by pressing the **USB** button
1. Connect the USB-PD power source
    1. If the Yeti doesn't start charging
        1. Disconnect the USB-PD power source
        1. Turn off the USB port by pressing the **USB** button
        1. Turn the port back on by pressing the **USB** button
        1. Reconnect the USB-PD power source
    1. If the Yeti is still not charging
        1. It's possible the USB-PD power source needs to be reset
        1. Disconnect the USB-PD power source from the wall, and try the above steps again.
    1. It's also possible the PD charger is somehow not compatible with the Yeti
1. It's also possible to charge via the USB-PD Input/Output port when the Yeti is at the Minimum Discharge Point (or 0% in most cases).
    1. Pressing the USB button when the Yeti is discharged all the way, will enable USB-PD input charging only and won't allow output.
      * The USB LED will blink if it is in PD INPUT mode only.

## Toggle Wifi Enable

Toggling the Wifi enable, means to go from **OFF** to **ON** or from **ON** to **OFF**. If the Wifi is **OFF**, a short PRESS of the **WIRELESS** button will turn it on. The Wireless module will go back to the mode it was in before it turned off.

To Toggle the Wifi Enable, PRESS the **WIRELESS** button.

<p align='center'><img width='450px' src='https://user-images.githubusercontent.com/34353392/119585651-55588a80-bd88-11eb-9dab-36e517c29bed.png'></p>

## Toggle Wifi Mode

If the Yeti has been paired to a nearby network before and is currently in **PAIRING** mode, the user can get the Yeti back on to the nearby known network by switching from **PAIRING** mode to **CONNECTING** mode. This removes the need to reconnect using the app. The Wifi will wake and search for known networks.

To Toggle the Wifi Mode, HOLD the **WIRELESS** button for about 4 seconds.

<p align='center'><img width='450px' src='https://user-images.githubusercontent.com/34353392/119585447-f4c94d80-bd87-11eb-8c04-88bb6658365e.png'></p>

## Reset

If anything seems to be behaving in an unexpected way, sometimes a Soft Reset is all that is needed to recover back to normal behavior.

To Reset the Yeti, HOLD the **RESET** button for about 4 seconds.

<p align="center"><img width="450px" alt="BUTTON_SOFT_RESET" src="https://user-images.githubusercontent.com/34353392/119559013-5aedaa80-bd5f-11eb-98a6-1b25aad558a0.png"></p>

## Factory Reset

While the Yeti is in use, it stores various bits of data long-term in internal memory. This data can be cleared by performing a Factory Reset. The data that is erased from a Factory Reset is:

* Energy Usage History
* Local Network Connection information
* Firmware Update files
* Custom Charging Profile configuration

To perform a Factory Reset, the user can HOLD the **UNITS** and **INFO** buttons together for about 5 seconds.

<p align="center"><img width="450px" alt="BUTTON_SOFT_RESET" src="https://user-images.githubusercontent.com/34353392/119570435-59c37a00-bd6d-11eb-9df0-8f223a9d41c9.png"></p>

The Yeti will beep and show the "Updating" Screen until the Factory Reset is complete:

<p align="center"><img width="450px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

Previously paired devices will no longer be able to monitor and control the Yeti and will need to be re-paired.

## Battery Shutdown

There have been reports that some Yetis can reach a state where they are unable to receive a charge. To help resolve this issue, or other issues that a simple [Reset](#reset) can't resolve, Yeti's running firmware [v176](Yeti-1500X-3000X-6000X-Firmware-Release-Notes/#176) or newer can perform a Battery Shutdown. A Battery Shutdown completely cuts power to the system for up to 1 minute. This reset should reset all components in the system to get it back into a functional state.

- Battery Shutdown
    - 1500X/3000X/6000X Hold INFO + RESET (under the lid) for about 10s
    - 1000X/1000-Core Hold INFO for about 10s
        - The system will shutdown and be unresponsive for up to 1 minute
        - Once the system restarts, it should function/charge as normal

## Resolve An Incomplete Update

### Resolve Incomplete Update Directly from the Yeti

1. **HOLD** the **Wireless Button** for about 4 seconds until you hear a beep
  1. <img width='400px' src='https://user-images.githubusercontent.com/34353392/119585447-f4c94d80-bd87-11eb-8c04-88bb6658365e.png'>
1. The Yeti will switch to [**PAIRING MODE**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#pairing)
1. Wait about 10 seconds
1. Again, **HOLD** the **Wireless Button** for about 4 seconds until you hear a beep
  1. <img width='400px' src='https://user-images.githubusercontent.com/34353392/119585447-f4c94d80-bd87-11eb-8c04-88bb6658365e.png'>
1. The Yeti will switch back to [**WIFI CONNECTING MODE**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#wifi-connecting)
1. Once the Yeti is back online and in [**CLOUD CONNECTED MODE**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#wifi-connected--cloud-connecting), the update should resume.
  * > NOTE: there won't be any progress shown in the app. You may observe the Yeti LCD screen to monitor progress.

### Resolve Incomplete Update via the App

You'll also be able to resolve an Incomplete Update via the App. If the Yeti is unable to finish the update, there will be a pop-up in the app to notify you of an incomplete update.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/121269952-fe6dad80-c87d-11eb-9778-ca8b69f5780b.png'></p>

If you don't see the pop-up or you dismissed it earlier, you can find it in Yeti Settings > Device Information:

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/121271792-ab95f500-c881-11eb-8a25-7b664860febb.gif'></p>

