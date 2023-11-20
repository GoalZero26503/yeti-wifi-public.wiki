# Yeti App Pairing Guide

- [Home](Home)
  * [Goal Zero Yeti App](Yeti-App)
    + Yeti App Pairing Guide
        - [Pairing With Your Yeti](#pairing-with-your-yeti)
  - [Getting Reconnected](#getting-reconnected)

----

## Pairing with Your Device

### Pair Device from the Welcome Screen or Sidebar

#### From The Welcome Screen

Tap **CONNECT NEW DEVICE**

<p align="center"><img width="340px" src="https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/7bab1d47-d795-43bb-815d-ecaed7548337"></p>

#### From The Sidebar Menu

Tap **CONNECT NEW DEVICE**

<p align="center"><img width="340px" src="https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/2c4c50ca-cb07-45d4-a1d5-238641434624"></p>



### Pairing Steps 

1. Stay Near device

2. Turn on Phone Bluetooth or Enable Bluetooth

> Tap on button for Turn on Phone Bluetooth for guidance in turning on phone bluetooth.  

<p align="center"><img width="340px" src="https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/0f3c95f0-17e3-4105-97db-a9185b099e4d"></p>

 + Getting an error?
        - on iOS ensure you've [allowed Local Network Access](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App#5132021-ios-14-allow-local-network)

3. Turn on Device Bluetooth or set device to pairing mode 

Ensure the Yeti is in **PAIRING MODE**, Yeti devices will show the bluetooth and wifi icons blinking. Example shown below: 
[How to enter PAIRING MODE](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#enter-pairing-mode) 

<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119583356-a87c0e80-bd83-11eb-8ab0-914cc52f223a.gif"></p>

> Tap on the button for Turn on Device bluetooth for guidance in turning on device bluetooth or setting device to pairing mode OR tap on the help question icon and tap the pairing mode icon for guidance.  

<p align="center"><img width="340px" src="https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/c397aa38-f190-4218-bc27-3b3b5a14dea6"></p>

4. Tap Scan for devices from the Pair Device screen 

> Note: if your device does not show up after scanning, make sure device bluetooth is on and in pairing mode. If it still is not showing, power cycle your device by turning the power of your device off completely...wait 20 seconds...then turn back on (makes sure the device does not have a power source plugged in while turning on and off). 

5. Select your scanned device and tap Continue

Your device is paired.  

### Connection steps

After you have paired to your device, you will not be able to select your connection.  

<p align="center"><img width="340px" src="https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/9b0d8f16-a795-464f-9739-bb7d103f29f2"></p>

        - Ensure your phone's network and the network you select for your device are both non-restricted. Restricted public networks are commonly known as captive portal networks and can limit your device from connecting.  Such as: Hotels, school dorms, conference facilities, and similar locations with public wireless Internet access often require you to interact with a web page to authenticate your access.

+ Still having trouble? 
   - Try doing the following to the pair button:
      1. Short press the pair button on the back of the Yeti 4000 to turn on/off Wifi broadcasting.
         * Short press to turn off Wifi broadcasting
         * Wait about 10 seconds 
         * Short press to turn on WiFi broadcasting
         * Wi-Fi (Cloud) icon should be blinking
      2. For Yeti 1400/3000 Lithium and Yeti X's, the Wifi off/on can be done with a short press of the **WIRELESS** button. 
<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119585651-55588a80-bd88-11eb-9dab-36e517c29bed.png"></p>
         * Short press the WIRELESS button to turn it off. 
         * Wait about 10 seconds
         * Short press the WIRELESS button to turn it on.
<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119585651-55588a80-bd88-11eb-9dab-36e517c29bed.png"></p>


### Cloud Connect Steps 

> [Read more about Cloud Connect](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#cloud-connect)

1. Tap Cloud Connect 
2. Log In or create an account, if you have not logged in or created an account
3. List of Scanned networks will show (if previously cloud connected your saved networks will show)
> If you do not see your network, you can enter network manually.  
4. Select network and Continue
5. You will be guided through the Connecting screens...
> Note: if your device is not connecting, try power cycling your device by turning the power of your device off completely...wait 20 seconds...then turn back on (makes sure the device does not have a power source plugged in while turning on and off). Then try to cloud connect again. 

You are cloud connected. 

* Now the Yeti should go through a sequence of [Wifi Connection Statuses](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#yeti-wireless-status-types)
    * _Meanwhile the app will send requests to the Yeti App Cloud backend to establish the cloud pairing._
    1. The Yeti's Wifi icon will change from [**PAIRING**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#pairing) mode to [**WIFI CONNECTING**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#wifi-connecting) mode
<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119583799-98186380-bd84-11eb-854d-80cb60f8960a.gif"></p>
    2. Once the Wifi has found and connected to the provided network, it will change to [**WIFI CONNECTED / CLOUD CONNECTING**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#wifi-connected--cloud-connecting) mode
<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119584163-53d99300-bd85-11eb-873b-0bf3794a7228.gif"></p>
    3. Once the Wifi has connected to the Yeti App Cloud, it will switch to [**ANYWHERE CONNECTED**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#cloud-connected) mode
<p align="center"><img width="340px" src="https://user-images.githubusercontent.com/34353392/119584226-7a97c980-bd85-11eb-8ce6-b26b26650071.png"></p>

#### Direct Connect Steps 

1. Tap Direct Connect 
2. You will be guided through the Connecting screens...
> Note: if your device is not connecting, try power cycling your device by turning the power of your device off completely...wait 20 seconds...then turn back on (makes sure the device does not have a power source plugged in while turning on and off). Make sure it is in pairing mode and try connecting again. 

---

## Getting Reconnected

### Loss of Connection
> Or connection timeout

If the Yeti was connected to a network via Cloud Connect and has lost connection, it will enter connection lost...reconnecting and will try to connect to its known networks.

> 💡 NOTE: Your Yeti is able to store up to 3 different networks. [Read more](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#number-of-networks-the-yeti-can-save).

If the Yeti is unable to reconnect to our Goal Zero App servers for 10 hours while in CONNECTING mode, the Wi-Fi will be disabled to stop using excess battery. If the Yeti's Wi-Fi is currently off, to get reconnected, ensure your home network is back online and within range of your Yeti. A simple press of the Wireless Button will re-enable the Wi-Fi.

<p align="center"><img width="550px" alt="BUTTON_WIFI_TOGGLE_ON_OFF" src="https://user-images.githubusercontent.com/34353392/119585651-55588a80-bd88-11eb-9dab-36e517c29bed.png"></p>

The Yeti's Wi-Fi will turn back on into [CONNECTING mode](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#wifi-connecting).

<p align="center"><img width="550px" alt="Wi-Fi Connecting Mode Indication" src="https://user-images.githubusercontent.com/34353392/119583799-98186380-bd84-11eb-854d-80cb60f8960a.gif"></p>

> 📷 Wi-Fi Connecting Mode Indication – Yeti is searching for, or trying to connect to, a known network

If you find that when you turn on the Yeti's Wi-Fi that it's in [PAIRING mode](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#pairing), try the following:

1. Hold the Wireless Button for about 4 seconds until it beeps or the blinking pattern changes on the Yeti's display.

<p align="center"><img width="550px" alt="BUTTON_SWITCH_WIFI_MODE" src="https://user-images.githubusercontent.com/34353392/119585447-f4c94d80-bd87-11eb-8c04-88bb6658365e.png"></p>

The Yeti will change from PAIRING mode to CONNECTING mode. As long as your network is connected to the Internet and within range of the Yeti's Wi-Fi, the Yeti should be able to get reconnected to your home network and the Goal Zero App servers and will should update in the app as CONNECTED.

If the above steps don't resolve your connection issue, you may need to repeat the [App Pairing Steps](#Anywhere-Connect-with-Wifi).