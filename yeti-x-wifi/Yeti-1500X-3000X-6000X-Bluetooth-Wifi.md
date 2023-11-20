← [Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# Yeti 1500X/3000X/6000X | Bluetooth/Wifi Guide

The Yeti 1500X, 3000X, 6000X come equipped with a wireless module which augments the user experience and delivers Firmware Updates that bring new fixes and features.

  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + About Bluetooth/Wifi
      * [App Connection Types](#app-connection-types)
          + [Direct Connect](#direct-connect)
            - [What Direct Connect Can Do](#what-direct-connect-can-do)
            - [What Direct Connect Can Not Do](#what-direct-connect-can-not-do)
          + [Anywhere Connect](#anywhere-connect)
            - [What Anywhere Connect Can Do](#what-anywhere-connect-can-do)
            - [What Anywhere Connect Can Not Do](#what-anywhere-connect-can-not-do)
            - [Number of networks the Yeti can save](#number-of-networks-the-yeti-can-save)
        * [Yeti Wireless Status Types](#yeti-wireless-status-types)
          + [OFF](#off)
          + [PAIRING](#pairing)
          + [WIFI CONNECTING](#wifi-connecting)
          + [WIFI CONNECTED / CLOUD CONNECTING](#wifi-connected---cloud-connecting)
          + [ANYWHERE CONNECTED](#cloud-connected)
          + [DIRECT CONNECTED](#direct-connected)
          + [PREPARING UPDATE](#preparing-update)
          + [UPDATING](#updating)
        * [Pairing](#pairing)
          + [Get the App](#get-the-app)
            - [iOS](#ios)
            - [Android](#android)
          + [Enter Pairing Mode](#enter-pairing-mode)
            - [From Off](#from-off)
            - [From Any Other Mode](#from-any-other-mode)
          + [Follow App Instructions](#follow-app-instructions)
        * [FAQ](#faq)
          + [Why can't I select Bluetooth When using Direct Connect?](#why-cant-i-select-bluetooth-when-using-direct-connect)

## App Connection Types

When Pairing, the user is given the choice of using the Yeti in Direct Connect or Anywhere Connect mode.

### Direct Connect

Use Direct Connect to monitor your Yeti while off the grid, i.e. while camping. While in Direct Connect, the Yeti will broadcast its `Yeti12345ABCDE` SSID and Bluetooth is disabled. Monitoring the Yeti over Bluetooth is currently not supported.

#### What Direct Connect Can Do

* Monitor All Power Usage
* Toggle Output Ports
* Change Charging Profiles
* A phone can only pair with 1 Yeti
* Up to 10 phones can pair with the same Yeti
* User can Queue a Firmware Update if there is a nearby Internet-Connected Wifi network

#### What Direct Connect Can Not Do

* Monitor more than 1 Yeti with a single phone
* Phone must be connected to the Yeti's Wifi SSID
* Direct Connect via Bluetooth
* Monitor Energy Usage History
* ⚠️ <ins>The Yeti does not provide an Internet Connection</ins>
* The Yeti will not enter sleep mode while Wifi is enabled

### Anywhere Connect

Use Anywhere Connect to monitor your Yeti while away from home. Connect your Yeti to an Internet-Connected Wifi network (i.e. your home Wifi).

#### What Anywhere Connect Can Do

* Monitor All Power Usage
* Toggle Output Ports
* Change Charging Profiles
* Phone can pair with several Yetis
  * _The number of connections is not technically limited, though App performance may be hindered with more than 20 Yeti connections_
* Yeti can pair with several phones
  * _The number of connections is not technically limited, and it's not expected that hundreds of connections would hinder the Yeti's performance._
* Phone can be connected to any Internet-Connected network
* Setup Yeti's Wifi connection via Bluetooth
  * _This feature makes finding the Yeti easier, so the user doesn't have to leave the app to find the `YetiABCDE12345`, nor take their phone offline while connected to the `YetiABCDE12345` network._
* Monitor Energy Usage History
* Adjust Notifications preferences
* Perform OTA (Over-The-Air) Firmware Updates

#### What Anywhere Connect Can Not Do

* The Yeti will not enter sleep mode while Wifi is enabled

#### Number of Networks the Yeti Can Save

Your Yeti can save up to 3 different network configurations. For example, When you connect your Yeti to your home network, the configuration is stored on device. If you take your Yeti to another location (another home, vacation spot, etc.) and connect the Yeti to the network there, the Yeti will have both networks stored on device. So you could take your Yeti to both locations without needing to re-pair every time. If you connect to a fourth network, the network that was used longest ago will be forgotten.

To erase the saved network configurations, you can perform a [Factory Reset](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#factory-reset).

## Yeti Wireless Status Types

### OFF

<p align="center"><img width="500px" alt="LCD_WIFI_OFF" src="https://user-images.githubusercontent.com/34353392/119582416-b6309480-bd81-11eb-9504-c491a8372f31.png"></p>

> The Wifi/Bluetooth icons are off on the LCD

The Yeti Wireless Module is:
* Powered off
* _NOTE: If the Yeti has never been paired, the Wifi may wake every 24 hours to check for a Factory Network. If it doesn't find this specific network, it will go back to sleep within about 30 seconds._
  * _[Read more here](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#turning-off-wifi-wake)_

### PAIRING

<p align="center"><img width="500px" alt="LCD_WIFI_PAIRING" src="https://user-images.githubusercontent.com/34353392/119583356-a87c0e80-bd83-11eb-8ab0-914cc52f223a.gif"></p>

While in **PAIRING** mode, the Yeti Wireless Module is:
* Powered on
* Broadcasting its Local SSID _(similar to `YetiABCDE12345`)_
* Broadcasting Bluetooth for Pairing as a Yeti Device
* Will go to **OFF** in 10 minutes if there are no connections to the `YetiABCDE12345` Wifi or via Bluetooth.

### WIFI CONNECTING

<p align="center"><img width="500px" alt="LCD_WIFI_CONNECTING" src="https://user-images.githubusercontent.com/34353392/119583799-98186380-bd84-11eb-854d-80cb60f8960a.gif"></p>

While in **WIFI CONNECTING** mode, the Yeti Wireless Module is:
* Powered on
* Searching for or attempting to connect to a known or provided Network SSID/password.
* _Not connected to the Internet_
* Will go to **OFF** if unable to connect for 24 hours

### WIFI CONNECTED / CLOUD CONNECTING
> Note this indication is new as of Firmware v1.5.0 or newer

<p align="center"><img width="500px" alt="LCD_WIFI_CONNECTED" src="https://user-images.githubusercontent.com/34353392/119584163-53d99300-bd85-11eb-873b-0bf3794a7228.gif"></p>

While in **WIFI CONNECTED** mode, the Yeti Wireless Module is:
* Powered on
* Connected to a known or provided network
* Attempting to connect to the Yeti App Cloud
* _Not connected to the Internet_
* Will disconnect and try other known networks if fails to connect to Yeti App Cloud every 90 seconds

### ANYWHERE CONNECTED

<p align="center"><img width="500px" alt="LCD_CLOUD_CONNECTED" src="https://user-images.githubusercontent.com/34353392/119584226-7a97c980-bd85-11eb-8ce6-b26b26650071.png"></p>

While in **ANYWHERE CONNECTED** mode, the Yeti Wireless Module is:
* Powered on
* Connected to a known or provided network
* Connected to the Yeti App Cloud
* Bluetooth is disabled
* May remain in this state indefinitely
* Will upload Energy Usage History data hourly

### DIRECT CONNECTED

<p align="center"><img width="500px" alt="LCD_DIRECT_CONNECTED" src="https://user-images.githubusercontent.com/34353392/119584771-8c2da100-bd86-11eb-9be8-9f3c4961691e.gif"></p>

While in **DIRECT CONNECTED** mode, the Yeti Wireless Module is:
* Powered on
* Broadcasting its Local SSID _(similar to `YetiABCDE12345`)_
* Bluetooth is disabled
* Will go to **OFF** after 30 hours of inactivity

### PREPARING UPDATE

<p align="center"><img width="500px" alt="LCD_PREPARING_UPDATE" src="https://user-images.githubusercontent.com/34353392/119585439-f09d3000-bd87-11eb-8326-89130e0387a6.gif"></p>

While in **PREPARING UPDATE** mode, the Yeti Wireless Module is:
* Powered on
* Checking connections to file downloads

### UPDATING

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

While in **UPDATING** mode, the Yeti Wireless Module is:
* Powered on
* Downloading files from the Yeti App Cloud
* Installing firmware updates to Internal Components
* Bluetooth is disabled
* Will not upload Energy Usage History data

## Pairing

### Get the App

If you don't yet have the Goal Zero Yeti App You can get it on your mobile platforms App Store.

#### iOS

* [Get it on the App Store](https://apps.apple.com/us/app/goal-zero-yeti/id1369567573)

#### Android

* [Get it on the Play Store](https://play.google.com/store/apps/details?id=com.goalzero.YetiApp)

### Enter Pairing Mode

To start, we need to get the Yeti into **PAIRING MODE**

To get to **PAIRING MODE** it depends on what state the Yeti Wireless Module is in now.

#### From Off

Turn the Yeti Wireless Module on with a short **PRESS** of the **WIRELESS** button.

<p align="center"><img width="550px" alt="BUTTON_TOGGLE_WIRELESS_POWER" src="https://user-images.githubusercontent.com/34353392/119585651-55588a80-bd88-11eb-9dab-36e517c29bed.png"></p>

The first time turning the Wireless Module on should set it to **PAIRING MODE**. Otherwise, if the Yeti has previously been in use, it will return to the state it was in prior to shutting off.

#### From Any Other Mode

If the Yeti is in any mode other than **PAIRING**, HOLD the **WIRELESS** button for about 4 seconds to switch to **PAIRING** mode.

<p align="center"><img width="550px" alt="BUTTON_SWITCH_WIFI_MODE" src="https://user-images.githubusercontent.com/34353392/119585447-f4c94d80-bd87-11eb-8c04-88bb6658365e.png"></p>

### Follow App Instructions

Find out more in the [App Pairing Guide](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App-Pairing#yeti-app-pairing-guide).

## FAQ

### Why can't I select Bluetooth When using Direct Connect?

Bluetooth is currently only used while setting up Anywhere Connect to simplify the pairing process. It allows us to find a nearby Yeti from within the App making it so the user doesn't have to go to the Phone's settings to find a Yeti and enter a password. It's possible that Direct Connect via Bluetooth will be available at a future date.

### Why is my Yeti disconnected?

If your Yeti is out of Wi-Fi range of your network router, the Yeti may be having a hard time getting a good enough connection. Ensure your Yeti is within 2 rooms away from your network router. If the Yeti gets disconnected from your network, it will go to CONNECTING mode where it will search and retry connecting to any discovered known networks. If the Yeti is unable to find a known network for 10 hours, the Wi-Fi will be disabled to preserve battery.

> 💡 Your Yeti can save up to 3 different network configurations. [Read more about this feature here](#number-of-networks-the-yeti-can-save).