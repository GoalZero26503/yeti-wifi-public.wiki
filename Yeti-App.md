Yeti App


# Goal Zero Yeti App

The Goal Zero Yeti App enhances the user experience by giving users the flexibility to monitor and control their Yeti from anywhere. It also makes it possible to receive Firmware Updates which continue to bring new features and fixes.

- [Home](Home)
  * Goal Zero Yeti App
    - [Get the App](#get-the-app)
    - [App Release Notes](Yeti-App-Release-Notes)
    - [Notices](#notices)
      * [5/13/2021 – iOS 14 "Allow Local Network"](#5132021-ios-14-allow-local-network)
      * [12/14/2018 – iOS 12.1.1 incompatibility](#12142018--ios-1211-incompatibility)
    - [Welcome Screen](#welcome)
    - [Pairing Wizard](#pairing-wizard)
    - [Device Hub](#device-hub)
        - [All Notifications](#all-notifications)
    - [Dashboard](#dashboard)
      - [Energy Usage History](#energy-usage-history)
      - [Settings](#settings)
          - [Charging Profile Settings](#charging-profile-settings)
              - [Custom Charging Profile](#custom-charging-profile)
          - [Device Information](#device-information)
          - [Manage Notifications](#manage-notifications)
          - [Display Settings](#display-settings)
          - [Firmware Updates](#firmware-updates)
          - [Unpair Device](#)
          - [Help](#)
              - [About Application](#)
      - [Yeti Notifications Screen](#)

---

## Get the App

* iOS – [Download from the App Store](https://itunes.apple.com/us/app/goal-zero-yeti/id1369567573?mt=8)
* Android – [Download from the Google Play Store](https://play.google.com/store/apps/details?id=com.goalzero.YetiApp&hl=en_US)

## Notices
### 5/13/2021 – iOS 14 "Allow Local Network"

In iOS 14, Apple [introduced a security feature](https://support.apple.com/en-us/HT211870) to let users know when an app is trying to access other devices on the network. Goal Zero Yeti App needs to be allowed local network traffic in order to find your Yeti over Wifi and to be able to send the necessary requests to the Goal Zero Yeti App Cloud. If you see the following prompt, be sure to select "OK".

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/118338065-7ab8df00-b4d2-11eb-82f7-6846148e924b.png" width="300px" /></p>

If you are still having trouble and you're not seeing the prompt. It's possible you selected "Don't Allow" when prompted before. You can go to your Phone Settings, scroll to the bottom where all the installed apps are listed and find the Goal Zero app. Ensure "Local Network" is allowed.

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/118338061-78ef1b80-b4d2-11eb-8898-1cee7b6d083b.jpeg" width="300px" /></p>

### 12/14/2018 – iOS 12.1.1 incompatibility

iOS 12.1.1 was released 12/5 and was incompatible with Yeti App 2.1. The fix was released 12/14/18 in Yeti App 2.1.1.


## App Screens

### Welcome Screen

The Welcome Screen is shown the first time the app is used and the phone has never been paired with any Yetis.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120540248-b6deb180-c3a5-11eb-8b5e-afbe3c93319b.png'></p>

### Pairing Wizard

The Pairing Wizard is a sequence of screens used to setup a pair between the mobile device and the Yeti.

#### Step 1 | Select Connection Type

The first step is to select between Direct Connect or Anywhere Connect. This screen lays out what each connection type is intended for and buttons to make the selection.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120542954-f6f36380-c3a8-11eb-8690-63ad78614c41.png'></p>

#### Step 2 | Enter Pairing Mode

Step 2 for both Direct and Anywhere Connect explains how to get and ensure your Yeti is in Pairing Mode. There's also a notice to disable VPNs or Proxies on the mobile device.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120543150-3de15900-c3a9-11eb-83a0-4377cece226d.png'></p>

#### Direct Connect | Step 3 | Connect To Yeti Wifi

This screen describes to the user that they will need to leave the app to select the `YetiABCDE12345` (or similar) network that matches their Yeti in the Phone's Wifi Settings.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120545631-2192eb80-c3ac-11eb-83eb-ac6ba71b29f4.png'></p>

* Getting an error?
  * Check out all the steps and troubleshooting tips in the [Pairing Guide](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App-Pairing#pairing-direct-connect)

#### Anywhere Connect | Step 3 | Choose Pairing Method

Step 3 when setting up Anywhere Connect, is to select between using Wifi and Bluetooth. Bluetooth is generally easier to use since the user doesn't have to leave the app to get connected to the Yeti.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120543460-90bb1080-c3a9-11eb-98fc-10bcaa3bb765.png'></p>

#### Anywhere Connect | Bluetooth | Step 3 | Select Device

Once Bluetooth is selected, the app will show nearby Yetis that are broadcasting as a Bluetooth device is Pairing mode.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120545305-b6491980-c3ab-11eb-8150-aacfc8bc9f51.PNG'></p>

#### Anywhere Connect | Bluetooth | Step 4 | Connecting

When a Yeti is selected from the list the app will go to this screen while the connection is established

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120545440-e42e5e00-c3ab-11eb-8ad8-c2cedcb18353.png'></p>

#### Anywhere Connect | Step 5 | Select Wifi Network

Once a connection has been established between the Phone and the Yeti either via Wifi or Bluetooth, the user must supply the SSID and password for a nearby 2.4GHz Internet-Connected Wifi network.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120546417-14c2c780-c3ad-11eb-9187-c4f838d2e4b8.PNG'></p>

The user should be able to find the network in the dropdown if it's broadcasting and nearby. If not, the user may enter the SSID and password manually by tapping **TAP HERE TO ENTER NETWORK MANUALLY**.

If the network says "(saved)" at the end, this means the Yeti already has a password stored for this network and the user won't have to enter the password again if "Re-use saved password" is checked.

### Device Hub

The Device Hub lists all the devices paired with the Mobile Device. Each Yeti will show it's connection status, name, model, and the timestamp for the last update received from the unit.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120550224-c82dbb00-c3b1-11eb-876f-62ace04e4821.png'></p>

From the Device Hub, the user can navigate to the [All Notifications Screen](#all-notifications) by tapping the Bell icon in the Header.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120551093-e1833700-c3b2-11eb-8873-fd3786c59e34.png'></p>

The user can also tap any Yeti in the list to navigate to the [Yeti's Dashboard](#dashboard) for a detailed view of the Yeti's status.

### Dashboard

The dashboard is the detailed view of the status of a Yeti.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120550586-4c803e00-c3b2-11eb-8d88-08c1efa23a8b.png'></p>

#### Charging Profile

The Active Charging Profile is shown on the Dashboard screen below the image of the Yeti. Tapping the Charging Profile name on the Dashboard screen will navigate to the Charging Profile Settings screen.

<p align='center'><img width='450px' src='https://user-images.githubusercontent.com/34353392/120697131-962c5f80-c46a-11eb-8d59-246e7cb4da5c.png'></p>

The active Charging Profile charge range impacts the Accessible Energy shown next to the Battery Level indicator. You can think of it like this. A Yeti 1500X in Performance Mode uses 100% of its battery's capacity. This means if a Yeti 1500X in Performance Mode is at 100% it can use all 1500 Watt-Hours stored in the battery. If the user changed the Profile to be 50%-100%, they just cut the Accessible Energy in half – they'll only have 750 Watt-Hours available from there current state of charge. As the battery discharges the Accessible Watt Hours number will decrease. So in our 50-100% Custom Profile, if the Yeti has discharged down to 75%, the accessible energy remaining is 375 Watt-Hours.

### All Notifications

The All Notifications screen will list notifications for all Yetis in one list.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120551745-9d446680-c3b3-11eb-9de7-02a932fd0b40.jpeg'></p>

Individual notifications can be removed with a left-swipe on the notification item, and press of the **Delete** button.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120677305-2ad79300-c454-11eb-8963-218c5e3b3112.gif'></p>

To remove all notifications for all devices, tap the "Clear all" button in the screen header.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120677644-899d0c80-c454-11eb-87c0-c44a607c92b2.jpeg'></p>

### Energy Usage History Screen

The History Screen Allows the user to view their Yeti's Energy Usage over time. To view the History Screen, the App must be Anywhere Connected with the Yeti. To get there Tap the **History >** button on the Yeti's Dashboard.

> Note: It may take a few hours for the latest data to show up in the app.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120698405-4058b700-c46c-11eb-9a56-45eb66eb50bf.png'></p>

> [Read more about the Energy History feature](#)

### Settings Screen

Go to the Settings Screen to view or adjust additional Device or App Settings.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120699093-34212980-c46d-11eb-889f-06207aef69aa.png'></p>

#### Device Information

Tapping **Device Information** on the Settings Screen will navigate to the Device Information Screen.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120699433-9b3ede00-c46d-11eb-8d7a-707aff671a4b.png'></p>

On this screen, the user can change the name displayed throughout the app for the selected Yeti, view the Yeti's Device ID, model, current firmware version, connected network and local network IP address (if Anywhere Connected).

Tapping the Firmware Version will take the user to a webpage to view more information about Firmware Releases.

#### Manage Notifications

The user can subscribe their phone to allow receiving Push Notifications. Once subscribed to Push Notifications, the user can enable/disable each notification type based on their needs.

#### Display Settings

The settings on this screen will only change the way information is displayed in the app. The user can choose to show temperatures in degrees Fahrenheit or Celsius. The AC Voltage is determined automatically for Yeti X Models (1500X, 3000X, 6000X), so cannot be changed in the app.

#### Charging Profile Settings

The Charging Profile Settings screen is used to select the active Charging Profile for the selected Yeti. To activate the Custom Charging Profile, **Custom** must be selected and set to custom values that differ from those of **Performance Mode**.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120700148-86af1580-c46e-11eb-8249-e369fa05ec51.png'></p>

> [Read more about the Charging Profiles feature](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Charging-Profiles)

#### Firmware Updates

Tapping **Update Firmware** on the Settings Screen will show the Firmware Update drawer which will list the firmware available for install.

At the bottom of the Firmware Update drawer there's a link **FIRMWARE RELEASE NOTES** which takes the user to the Firmware Release Notes webpage.

Tapping **INSTALL** for any firmware available will begin the firmware installation process on the Yeti and navigate the user back to the Settings Screen.

Once the update starts, the progress of the update will be displayed on the Settings Screen instead of the download icon.

#### Unpair Device

Tapping **Unpair Device** from the Settings screen will remove the cloud pairing of the mobile device from the Yeti. The Yeti will be able to remain Anywhere Connected with other paired mobile devices. If the intent is to transfer the Yeti to a new owner, the user should also perform a [Factory Reset](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#factory-reset).

#### Help

The Help Screen provides links to get more help. There are links to the Goal Zero website to find more information or user guides for our products, this Help Guide, send our Support Team an Email, or Call our Support Team. Tapping **About Application** will show the About Application screen.

##### About Application

The About Application screen shows additional details about the App, particularly the App Version number. Tapping the App Version number will take the user to the [App Release Notes page](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App-Release-Notes).

If a Link Firmware update is being installed, some Update data will be shown on this screen, i.e. a message of the current install routine.
