← [Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# Yeti PRO 4000

* Yeti PRO 4000
  + [Product Pages](#product-pages)
  + [Firmware Release Notes](Yeti-PRO-4000-Firmware-Release-Notes)

## Product Pages

* [Yeti PRO 4000](https://www.goalzero.com/products/yeti-pro-4000-power-station)

## Help Guide

* [Checking for firmware updates](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-PRO-4000#checking-for-firmware-updates)
* [Recovering from `SERIAL NUMBER MISSING` error](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-PRO-4000#recovering-from-serial-number-missing-error)

### Checking for firmware updates

Checking for firmware updates is very simple with the Goal Zero Mobile App.

1. Open the Goal Zero Mobile App.
2. Navigate to the Yeti PRO 4000's Device Home screen.
3. Tap the Device Settings button in the top right corner.
4. Tap the 'Firmware Version' option.
5. If there is a newer firmware version available, the app will show information for the new update.
6. Tap the "Install Now" button.

<p align='center'><img width='350px' src='https://github.com/user-attachments/assets/b87074fb-98db-4504-b666-3b357c87dd4e'></p>

### Recovering from `SERIAL NUMBER MISSING` error

When upgrading to firmware version 1.7.6, some users experienced an error message on the Yeti display that reads `SERIAL NUMBER MISSING`. When the Yeti is in this state, it is unable to correctly identify its hardware and prevents the unit from discharging (via output ports) and charging (via input ports).

<p align='center'><img width='400px' src='https://raw.githubusercontent.com/GoalZero26503/yeti-wifi-public/refs/heads/master/assets/images/250122_Y4000_serial_number_missing_error.jpeg'></p>

To help customers recover from this error, we developed a beta-only mobile app that is able to recover the Yeti Serial Number as well as install firmware updates.

> [!IMPORTANT]
> This app is only available to customers who have joined the [Yeti Recovery Tools App Beta program](https://goalzero-yeti-recovery-tools-app.glitch.me).

Once you have joined the beta program and installed the app, you can follow these steps to recover the Yeti Serial Number:

1. Press the POWER SWITCH button to turn the Yeti off.
2. Wait 60 seconds.
3. Press the POWER SWITCH button to turn the Yeti on.
4. Press and hold the **PAIR** button for 3 seconds.
5. Ensure that the Yeti's Bluetooth icon is blinking on the Yeti display.
6. Open the Yeti Recovery Tools app and **SCAN FOR DEVICES**.
7. Select the Yeti PRO 4000 from the list of devices.
8. Once the Yeti is connected, the app will display Yeti information and show the state of the Yeti's serial number validity.
9. If the serial number is missing, the app will offer a **RECOVER SERIAL NUMBER** button.
10. Press the **RECOVER SERIAL NUMBER** button.
11. The app will check our registry to validate the device's serial number.
12. If a serial number is not found, the user will be asked to submit a [Serial Number recovery request form](https://forms.office.com/r/QSTLfBTevK).
    - *Within 48 hours, Goal Zero will review the request and add the serial number to the device's registry if the serial number request is approved.*
    - *Once the serial number is added to the device's registry, the user will be able to use the Yeti Recovery Tools app again to recover the serial number.*
13. If the serial number is found, the app will display the serial number and the user will be able to proceed with recovering the serial number to the device.
14. The Yeti will reset and the serial number will be recovered.
15. The Recovery Tools app will be disconnected from the Yeti.
16. It's recommended that the user reconnects the Yeti to the Recovery Tools app to install the latest firmware update.
