[← Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# App Release Notes
- [App v4.4.0](#app-v440)
- [App v4.3.0](#app-v430)
- [App v4.2.1](#app-v421)
- [App v4.2.0](#app-v420)
- [App v4.1.3](#app-v413)
- [App v4.1.2](#app-v412)
- [App v4.1.1](#app-v411)
- [App v4.1.0](#app-v410)
- [App v4.0.1](#app-v401)
- [App v4.0.0](#app-v400)
- [App v3.2.1](#app-v321)
- [App v3.2.0](#app-v320)
- [App v3.1.0](#app-v310)
- [App v3.0.1](#app-v301)
- [App v3.0.0](#app-v300)
- [App v2.1.1](#app-v211)
- [App v2.1.0](#app-v210)
- [App v2.0.0](#app-v200)
- [App v1.0.0](#app-v100)

## App v4.4.0
> Released Mar 16, 2026

#### ✨ New Features

- New device support: **Yeti 1000** and **Yeti 1500**
    + Full power management features now available for this new generation of versatile power stations

#### 💪 Improvements/Enhancements

- **AC Input Limit Settings** for Yeti 1000, Yeti 1500 (in addition to the existing support for the Yeti PRO 4000)
    + Fine-tune how your Yeti draws power from wall outlets
    + Useful for managing power in RVs, workshops, or anywhere precise control is needed
- Firmware updates now require a minimum of **5% battery** to prevent interrupted updates
- Improved email form validation — all required fields must be filled before sending
- Better keyboard handling in email composition
- Android: Support for **Android 15** for improved performance and compatibility

#### 🐞 Bugfixes

- Fix notifications when logged into multiple phones
- Various stability improvements and performance optimizations


## App v4.3.0
> - Release started Jan 23, 2025
> - Release fully available to all users Jan 30, 2025

#### ✨ New Features

- New UI for Yeti PRO 4000 "Input Only" mode
    + When the Yeti's power switch is in the OFF position and the Yeti is powered by an external AC source, the Yeti will be in "Input Only" mode.
    + The Yeti will not be able to discharge power to external devices.
    + The user is able to observe the Yeti's input power, battery charge, and other  app data.
- Adds "Clear" and "Clear All" buttons to Notifications screens

#### 💪 Improvements/Enhancements

- Text changes on Yeti 300/500/700 & Yeti PRO 4000 Device Settings screens
- Improvements to Notifications syncing
- Fetch latest device data when navigating to the Device Settings screen
- Simplified AC Input Limit Settings screen on Yeti 300/500/700 & Yeti PRO 4000
- Improvements to Yeti reconnecting UI to reduce confusion
- Tank capacity is included in total battery capacity
- Add back descriptions of Yeti Wi-Fi requirements

#### 🐞 Bugfixes

- Fixes Alta Fridge temperature syncing
- Fixes Alta Fridge temperature slider functionality
- Improve setup of Direct Connect (Bluetooth) with Yeti 300/500/700 & Yeti PRO 4000 to maintain connection
- Fixes to notifications receive timestamp


## App v4.2.1
> Released Nov 25, 2024

#### 💪 Improvements/Enhancements

- Under-the-hood library, framework, SDK upgrades in support of iOS 18 and Android 15

## App v4.2.0
> Released Jun 6, 2024

#### 💪 Improvements/Enhancements

- Email Us Form - Added new optional 'Name' field
- Firmware Updates - Allow access to Firmware info while Direct Connected
- Improvements to reported device connection status

#### ❤️‍🩹 Bugfixes

- Notifications
    - Update notification messages to match across device types
    - Fix 'unread' dot to only show for correct paired device
- Yeti Li / Yeti X - Remove field for port watts (not supported)
- Yeti 300/500/700 - Firmware Release Notes link
- Firmware Updates - App could get stuck with incomplete update status
- Pairing - Fix rendering of password field 'eye' icon
- Energy History - Fix small rendering issue when toggling off/on
- Various performance & bug fixes

## App v4.1.3
> Released Mar 6, 2024

#### ❤️‍🩹 Bugfixes

- Fixes an issue that would cause a frozen splash screen for some users

## App v4.1.2
> Released Feb 28, 2024

#### 💪 Improvements/Enhancements

- Yeti PRO 4000 - Improves data used to determine 12V output port Amps
- Yeti PRO 4000, Yeti 300/500/700 - Improve app connectivity to 3 or more devices
- Send log of occurrences frozen splash screen to App Cloud for troubleshooting

#### ❤️‍🩹 Bugfixes

- Yeti PRO 4000
    - Energy History wrong peak watts number and date
    - Energy History bar chart bar placement off by one day
- Yeti 1400/3000/1500X/3000X/6000X:
    - Remove '0W' shown for each port when ports are off (these models don't support watts per port)
    - Prevent sign-in when Wi-Fi direct connected

#### 🐞 Known Issues

- If the firmware update fails on the Yeti PRO 4000, the app does not currently allow the user to retry. The user can manually force a retry by holding the PAIR button on the back of the Yeti for 10 seconds.

## App v4.1.1
> Released Feb 7, 2024

- Add logging to troubleshoot reports of frozen splash screen

## App v4.1.0

> Released Jan 30, 2024

- Introduces support for NEW Yeti 300, 500, 700 power stations
- Introduces support for NEW Alta 50 and Alta 80 fridges (Bluetooth Direct Connect only)
- View total input and output current (Amps) on Yeti 1400/3000/1500X/3000X/6000X
- Energy History for Yeti PRO 4000 (requires firmware v1.5.7 or later)

## App v4.0.1
> Released Oct 31, 2023

- iOS
    - Fixed potential crashes that could be caused by the Welcome video.
- Android
    - Compatibility updates for Android 13


## App v4.0.0
> Released Oct 23, 2023

* New:
   * Introduced support for new Yeti PRO 4000 and compatible accessories
   * Completely new redesigned experience
   * Introduced Bluetooth Direct Connect for all Yeti Devices
   * Integrates goalzero.com user accounts
   * Pairing and Connection improvements

* Fixed: 
   * Various performance and bug fixes


## App v3.2.1
> Released August 9, 2023

- This update includes a security patch and is required for continued use of Anywhere Connect


## App v3.2.0
> Released Dec 8, 2022

- Connection and pairing improvements, including Bluetooth when setting up Anywhere Connect
- Various bug fixes and performance enhancements for an improved experience
- Get help faster and easier with the updated Help Menu


## App v3.1.0
> Released Jun 18, 2021

* New: 
   * Introducing **Energy Usage History** for Yeti X Models (1500X/3000X/6000X) on Firmware v1.5.7+
   * Improved English text and language throughout
   * Added links to Yeti Help Guide throughout
   * Added Yeti Network Name + IP Address to Device Info Screen when Anywhere Connected
   * Improvements to Wifi-Select screen
   * Added links to Firmware and App Release Notes
   * Added ability to retry Incomplete Firmware Update
      * See _[Firmware Update Guide](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App-Firmware-Updates#why-is-my-yeti-x-occasionally-blinking-upd)_ for more.

<p align='center'><img width='340px' src='https://user-images.githubusercontent.com/34353392/119909854-215da080-bf13-11eb-9ad8-8429249e9a46.jpeg'>  <img width='340px' src='https://user-images.githubusercontent.com/34353392/119909858-23276400-bf13-11eb-9165-6fbd85eaa61f.jpeg'></p>

* Fixed:
   * Fix screen layouts for smaller phones and phones using text scaling


## App v3.0.1
> Released Sep 26, 2020

* Fixed:
   * Fix battery charging animation
   * Fix switch from Direct-Connect to Anywhere-Connect
   * Core improvements for iOS 14


## App v3.0.0
> Released Sep 1, 2020

* New:
   * Anywhere Connect with Bluetooth
   * Introducing Yeti Charging Profiles
      * Customize how you charge your Yeti
   * Subscribe to different types of notifications
   * Introductory Yeti Link support


## App v2.1.1
> Released Dec 14, 2018

* Fixed:
   * Fixes app compatibility issues with iOS 12.1.1
      * See _[App Notices](App-Notices)_ for more.


## App v2.1.0
> Released Dec 3, 2018

* New:
   * Direct Connect - Take your Yeti off grid and continue to use the Yeti App
      * Note: Direct Connect requires Yeti Firmware Update available in App Settings
   * Help button added - Get help from anywhere in the app
   * Option to enter WiFi credentials manually
   * Choose displayed temperature units (°F, °C)
   * Choose International AC voltage units (120V, 230V)
   * See your Yeti's WiFi signal strength
   * Change multiple ports at once
   * Receive firmware update notifications
   * Notifications now include timestamp of when they occurred

* Fixed:
   * Notifications are more informative and less intrusive
   * Correctly communicates yeti connectivity
   * Pairing process syncing fixes


## App v2.0.0
> Released Oct 31, 2018

* New:
  * Direct Connect - Take your Yeti off grid and continue to use the Yeti App
  * ***Note: Direct Connect requires Yeti Firmware Update available in App Settings***
  * Help button added - Get help from anywhere in the app
  * Option to enter WiFi credentials manually
  * Choose temperature units (°F, °C)
  * Choose International AC voltage units (120V, 230V)
  * See your Yeti's WiFi signal strength
  * Change multiple ports at once
  * Firmware update notifications
  * Notifications include the ​timestamp of when they occurred

* Fixed:
  * Notifications are more informative and less intrusive
  * Correctly communicates yeti connectivity
  

## App v1.0.0
> Released Apr 23, 2018

* New:
   * Pair Wifi-Enabled Yetis with your Mobile Device to monitor and control from Anywhere
   * Turn ports off and on
   * Monitor Power in and out, state of charge, temperature
   * Receive notifications about your Yeti's status

