# Yeti 1500X/3000X/6000X Button Guide

- [Info Menus](#info-menus)
  * [Temperatures](#temperatures)
  * [State of Health](#state-of-health)
  * [Firmware Versions (builds)](#firmware-versions--builds-)
- [Charging Profile Toggle](#charging-profile-toggle)
  * [Toggling to Custom Profile](#toggling-to-custom-profile)
- [Turning off Wifi Wake](#turning-off-wifi-wake)
- [Reset Watt Hours Counter](#reset-watt-hours-counter)
- [Toggling Units](#toggling-units)
- [Entering Sleep Mode](#entering-sleep-mode)
- [Charging via the USB-PD Input/Output Port](#charging-via-the-usb-pd-inputoutput-port)

---
## Info Menus

To toggle through the info menus, the user can HOLD down the INFO button, and SHORT PRESS the UNITS button. Each SHORT PRESS of the INFO button will toggle to the next page in the menu. The abbreviated name of the current menu page will be displayed when toggled in the bottom left section of the LCD display.

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/109569565-e380e580-7aa5-11eb-8a4a-ada69b1ae82c.jpg" width="350px"></p>

### Temperatures
> `tPS` – (Page 1)

> Coming soon

### State of Health
> `SoH` – (Page 2)

> Coming soon

### Firmware Versions (builds)
> `bld` – (Page 3)

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/109572301-365c9c00-7aaa-11eb-81da-7e0ffbb80038.jpg" width="350px"></p>

For more information go to the [Display Firmware Versions page](./Display-Firmware-Versions).


## Charging Profile Toggle

> [Find out more about the Charging Profiles Feature](Charging-Profiles)

To toggle between Charging Profiles, **Hold** the **UNITS** button and press the **12V** button. The LCD will display an abbreviated name for the selected Charging Profile and will show the charge points in the number segments on the screen as portrayed in the following image:

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/118337383-e732de80-b4d0-11eb-9b36-c9ff596bdcc5.png" width="350px"></p>

### Toggling to Custom Profile

If the user has not yet defined a Custom Charging Profile via the app, they will only be able to toggle between Performance, Battery Saver, and Balanced. If the user has setup a Custom Charging Profile via the app, they will be able to toggle between Performance, Battery Saver, Balanced, and Custom.


## Turning off Wifi Wake

When the Yeti ships from our warehouse, the Wifi will wake up every 24 hours to check for automated Factory Firmware Updates. The Wifi wakes, performs a Wifi scan searching for a dedicated network SSID. If the network is not found, it will go back to sleep within about 30 seconds.

As soon as the user takes the Yeti out of the box and pairs with the Yeti with Yeti App in Anywhere Connect mode, the Auto Update Wake feature will be disabled. So now, if the Wifi is turned off, the Wifi will no longer wake every 24 hours.

Some customers may wish to never pair their Yeti with the App and also wish that the Wifi will stay off indefinitely. For this use case, the user may hold the Wifi button and press the reset button, "On" will be displayed on the LCD like so:

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/118339069-09c6f680-b4d5-11eb-8397-26c71a5237ec.png" width="350px"></p>

## Reset Watt Hours Counter

When the battery is drained via the output ports, the energy out is measured and counted in Watt Hours. This number will persist indefinitely unless the user resets it or performs a [Factory Reset](#Factory-Reset). To reset the Watt Hours counter, Press and Hold the **UNITS** button for about 4 seconds until a beep is heard. The Watt Hours counter should now read `0`.

## Toggling Units

When the user presses the **UNITS** button. The OUTPUT segment on the LCD changes to display the different parameters.

## Entering Sleep Mode

The Yeti can be put into Sleep mode to preserve the battery for long-term storage. The Yeti will enter sleep mode when there is no charge input connected, all output ports are disabled, the Wifi is turned off, and the LCD backlight is off.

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
