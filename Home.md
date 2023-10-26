# Goal Zero Yeti App Help Guide

Welcome to the Goal Zero Yeti App Help Guide. You'll find some useful resources here detailing Device and App behavior to help answer some frequently asked questions.  

* Home
  * [Yeti PRO 4000](Yeti-PRO-4000)
    + [Product Page](https://www.goalzero.com/products/yeti-pro-4000-power-station)
    + [Firmware Release Notes](Yeti-PRO-4000-Firmware-Release-Notes)
  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + [Product Pages](Yeti-1500X-3000X-6000X/#product-pages)
    + [Firmware Release Notes](Yeti-1500X-3000X-6000X-Firmware-Release-Notes)
    + [Installing Firmware Updates](Yeti-App-Firmware-Updates)
    + [Button Guide](Yeti-1500X-3000X-6000X-Button-Guide)
    + [Wireless/Pairing Guide](Yeti-1500X-3000X-6000X-Bluetooth-Wifi)
    + [Energy Usage History Guide](Energy-History-Feature)
    + [Charging Profiles Guide](Charging-Profiles)
    + [Temperature Behavior Guide](Temperature-Behavior)
  * [Yeti 1400/3000 Lithium with WiFi](Yeti-v2-1400-3000)
    + [Product Pages](#product-pages)
    + [Firmware Release Notes](Yeti-v2-1400-3000-Firmware-Release-Notes)
    + [Installing Firmware Updates](Yeti-App-Firmware-Updates)
  * [Yeti App](Yeti-App)
    * [App Release Notes](Yeti-App-Release-Notes)
    * [Pairing](Yeti-App-Pairing)
  * [Yeti Link Expansion Module](Yeti-Link)
    + [Firmware Release Notes](Yeti-Link#Release-Notes)
    + [Installing Firmware Updates](Yeti-Link-Firmware-Updates)
  * [FAQ](#faq)

----

## FAQ

- [Yeti 1500X/3000X/6000X](#Yeti-1500X-3000X-6000X)
    + [What should I do if I don't plan to use my Yeti at all for an extended period?](#what-should-i-do-if-i-dont-plan-to-use-my-yeti-at-all-for-an-extended-period)
    + [Why is my 230V Yeti showing as a 120V model in the Yeti App?](#why-is-my-230v-yeti-showing-as-a-120v-model-in-the-yeti-app)
    + [My yeti is unresponsive](#my-yeti-is-unresponsive)
    + [Yeti-X Firmware Updates](#Yeti-X-Firmware-Updates)
      * [Why is my Yeti X occasionally blinking `uPd`?](#why-is-my-yeti-x-occasionally-blinking-upd)
    + [Energy Usage History](Energy-History-Feature#faq)
    + [Charging Profiles](#charging-profiles)
        * [How do I change the Charging Profile?](e#how-do-i-change-the-charging-profile)
        * [Why can't I toggle to the Custom Profile using the buttons?](#why-cant-i-toggle-to-the-custom-profile-using-the-buttons)
- [Yeti Lithium With WiFi (1400/3000)](yeti-lithium-wifi-wifi-1400-3000)
    + [Yeti-v2 Firmware Updates](#Yeti-v2-Firmware-Updates)
        * [Why is my Yeti 1400/3000 Battery outline blinking?](#why-is-my-yeti-14003000-battery-outline-blinking)
- [Yeti Link](#Yeti-Link)
    * [How do I update the Yeti Link firmware](#how-do-i-update-the-yeti-link-firmware)

### Yeti 1500X/3000X/6000X

#### What should I do if I don't plan to use my Yeti at all for an extended period?

If you don't plan to use your Yeti for an extended period of time, you can put it into sleep mode. Just disable all the output ports, disconnect input power, turn off the WiFi, and press the **LIGHT** button to turn off of the LCD backlight. The Yeti will enter sleep mode and the battery should be able to store its power for several months.
The ideal conditions for storing your Yeti are in a cool, dry area out of direct sunlight.  The internal battery will last longest at around 70% full.  One great way to achieve this would be with through use of the Custom charge profile with the Maximum Charge set to 80% and a Recharge Point of 60% with the unit plugged into the included AC adapter.  If this is impractical, a similar effect can be had by manually charging the unit up to around 80% every few months.

#### Why is my 230V Yeti showing as a 120V model in the Yeti App?

Many users with 230V Yeti models have reported that their unit shows as a 120V model in the Yeti App. Goal Zero is aware of a firmware bug where the inverter type may be misidentified in the model identification. This does not impact the usage of the 230V inverter. The app simply shows the unit with American 120V volt ports and shows the model as "120V" instead of "230V". Goal Zero is working to resolve this issue via a firmware update; meanwhile, there is a workaround if a customer wishes for the correct identification in the Yeti App.

##### Workaround

1. [Unpair the Yeti from the Yeti App](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-App#unpair-device)
    1. Go to your Yeti Dashboard
    1. Go to Settings
    1. Tap Unpair Device
2. Turn on the AC Inverter Port on your Yeti
3. [Repeat the Pairing Setup](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Bluetooth-Wifi#pairing-1)
4. Once pairing is complete
    1. The inverter type should now correctly report as 230V
    1. You may now turn off the AC Inverter Port and it should continue to show as 230V in the Yeti App from now on
    1. If you ever change between Direct/Anywhere connect or unpair/re-pair, you will need to enable the AC port during the setup.

> NOTE: Supported on Yeti 1500X/3000X/6000X running firmware v1.5.7 or newer.


#### My Yeti is unresponsive

When a yeti is unresponsive, this means it may be exhibiting one or more of the following symptoms:

1. Does not respond to any button presses
2. Battery always shows as 0% and the BATTERY EXCLAMATION (BATT_EXCLAIM) Icon is blinking
3. The blue Charging LED is stuck on or stuck blinking and there is no power source plugged into the Yeti inputs.

If this is the case, please contact Goal Zero Support for assistance:

- ✉️ [support@goalzero.com](mailto:support@goalzero.com)


### Yeti X Firmware Updates

#### Why is my Yeti X occasionally blinking `uPd`?

If you see the Yeti occasionally blinking `uPd` in the Output Segment as indicated here:

<p align='center'><img width='500px' src='https://user-images.githubusercontent.com/2783806/121254293-52b96300-c867-11eb-84df-8ad543ad63d3.gif'></p>

This means your Yeti was unable to finish the update. The Yeti should still be usable in this state, but some things may not function as expected.

The Yeti will try to resolve the update every 2 hours if it's in this state. As long as the Yeti is able to get online, it should be able to resolve the update. If you'd prefer to try again immediately, you can try the steps to [**Resolve an Incomplete Update**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#resolve-an-incomplete-update).


#### Charging Profiles

##### How do I change the Charging Profile?

First, check that your Yeti model [supports the Charging Profile feature](#support). If your Yeti is supported, you can toggle the Charging Profile directly on the Yeti using the [Charging Profile Toggle Button Combination](./Yeti-1500X-3000X-6000X-Button-Guide#Charging-Profile-Toggle). Otherwise, you can change the Charging Profile via the app in Direct or Anywhere Connect mode by navigating to the Charging Profile settings screen.

##### Why can't I toggle to the Custom Profile using the buttons?

A Custom Charging Profile must first be setup via the Yeti App. [Read more here](Yeti-1500X-3000X-6000X-Button-Guide#Toggling-to-Custom-Profile).

## Yeti Lithium with Wifi (1400/3000)

### Yeti v2 Firmware Updates

#### Why is my Yeti 1400/3000 Battery outline blinking?

The Yeti 1400/3000 doesn't have the ability to show text messages on the LCD like the Yeti X models. When the frame that outlines the battery charge segments blinks 3x every 20+ seconds, this indicates that part of the update is incomplete.

The Yeti will try to resolve the update every 2 hours if it's in this state. As long as the Yeti is able to get online, it should be able to resolve the update. If you'd prefer to try again immediately, you can try the steps to [**Resolve an Incomplete Update**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#resolve-an-incomplete-update).

## Yeti Link

### How do I update the Yeti Link firmware

[See the Yeti Link Firmware Updates Guide](yeti-link-firmware-updates).


<!--

# Goal Zero Power App Help Guide

Welcome to the Goal Zero Power App Help Guide. You'll find some useful resources here detailing Device and App behavior to help answer some frequently asked questions.  

The newly redesigned Goal Zero Power App comes with exciting upgrades and a fresh new look! For your convenience-all from your phone, whether you're 2 feet or 2,000 miles away:  

* Monitor and control your Goal Zero devices from anywhere in the world 
* Get real-time notifications about your device's power usage 
* Customize device settings 
* Compatible with the new Haven and Escape Ecosystems 
* Get firmware updates with new features and fixes 
* Check battery levels and information 
* Track power input and output 
* Stay connected with the Goal Zero community to get tips and advice from other users 

Learn More on our website [Goal Zero Power App](https://www.goalzero.com/pages/yeti-power-app-4)

--> 



