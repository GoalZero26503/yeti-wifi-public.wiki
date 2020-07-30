# Yeti X Firmware Updates

## Firmware Update Hierarchy

The firmware for the Yeti ecosystem is made up of multiple control units. The Yeti V2 1400/3000 models are comprised of the Wifi and the Main Control Board. The Yeti 1500X/3000X/6000X are comprised of the Wifi, the Main control Board, and a separate internal Charge Controller. Additionally, if users have an accessory module connected to their Yeti, the accessory firmware is updatable via the Yeti as well. This creates a firmware installation hierarchy.

![yeti firmware installation hierarchy](https://user-images.githubusercontent.com/2783806/83657462-1c734480-a57e-11ea-9fef-523a680aa8ff.png)

The image to flash the Main Control Board is embedded in the update to the Wifi firmware. Thus, to update the control board firmware, we must also update the Wifi firmware. The Charge Controller and the Link firmware are considered "secondary component" (or accessory) firmware. The firmware version to be used for these components is determined by the Main Control Board firmware as there are communication dependencies. The Main Control Board must ensure it knows how to communicate with any given accessory.

To update Charge Controller firmware or Link firmware, we must update the Main Control Board firmware. Once the Main Control Board firmware is updated and it initiates communication with a connected accessory, the Main Control Board validates the accessory's firmware version. If the firmware version is not what the Main Control Board has defined for that accessory, it will begin a secondary component update for the given component. In a secondary component update, the Main Control Board requests an update for the component from the Wifi, the Wifi connects to AWS and requests the version specified by the Main Control Board. If the update is available the Wifi downloads the file and transfers the data to the Main Control Board. The Main Control Board then flashes the new firmware image to the appropriate component.

## Updating Process & States

1. An update is assigned or discovered
   1. Wifi goes to [Updating](Yeti-X-Wifi-Modes#Updating) Mode
   2. Wifi firmware is downloaded and installed for about 90 seconds
   3. Wifi boots new firmware
   4. [Wifi installs new firmware to Main Control Board](Yeti-X-Wifi-Modes##installing-main-controller-firmware)
       * _This state lasts about 30 seconds_
   5. Control Board boots new firmware
      * _LCD segments are re-enabled_
      * _Wifi back in [Updating](Yeti-X-Wifi-Modes#Updating) Mode_
   6. If charge controller needs new firmware:
      1. Wifi downloads new firmware for charge controller
         * _Beeping/Flashing continues for about 60 seconds_
      2. Main Control board starts [install of charge controller firmware](Yeti-X-Wifi-Modes#updating---installing-secondary-component-firmware):
         * _Install progress is shown in the percent segment_
         * _Install takes about 15 seconds_
   7. LCD segments are re-enabled
   8. Wifi back in [Updating](Yeti-X-Wifi-Modes#Updating) Mode
   9. If Yeti Link is connected:
      1.  Wifi checks for Link update
      2.  If Yeti Link update is available:
          1. Wifi downloads new firmware for Link
                * _Beeping/Flashing continues for about 60 seconds_
          2. Main Control board [install of Link firmware](Yeti-X-Wifi-Modes#updating---installing-secondary-component-firmware):
           * _Link install progress is shown in the percent segment_
           * _Install takes about 75 seconds_
   11. All components are up to date
        * _Beeping Stops_
        * _Wifi returns to previous mode_

## Warehouse Auto Update

If a new Wifi Firmware is posted to the cloud, the firmware will automatically be installed within 4 hours _(frequency is subject to change)_ if the `GZYeti` network is available.

1. If automatic updates are enabled:
   1. Every 4 hours:
      1. Wifi wakes in [Warehouse Update Check](#warehouse-update-check) mode
         * _Wifi is not shown on the LCD_
      2. If `GZYeti` network is found:
         1. Wifi checks Cloud for update to wifi firmware
         2. If new update found:
            1. Begins [update process](#updating-process--states)
         3. Otherwise, no new update found:
            1. Wifi goes back to [Off](Yeti-X-Wifi-Modes#Off)
      3. Otherwise, `GZYeti` network is not found:
            1. Wifi goes back to [Off](Yeti-X-Wifi-Modes#Off)

Once Wifi is Anywhere Connected (connected to App cloud), Factory Auto Updates are automatically disabled. If automatic updates are disabled, Wifi stays off until manually enabled.
