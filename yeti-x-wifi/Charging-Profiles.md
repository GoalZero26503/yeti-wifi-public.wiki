# [Home](Home) → [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X) → Charging Profiles

- [Home](Home)
  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + Charging Profiles
      - [About the feature](#about-the-feature)
      - [Support](#support)
      - [How it works](#how-it-works)
        * [Minimum Discharge Point](#minimum-discharge-point)
        * [Recharge Point](#recharge-point)
        * [Maximum Charge Point](#maximum-charge-point)
        * [Performance Mode](#performance-mode)
        * [Battery Saver Mode](#battery-saver-mode)
        * [Balanced Mode](#balanced-mode)
        * [Custom Mode](#custom-mode)
      - [FAQ](#faq)
        * [How do I change the Charging Profile?](#how-do-i-change-the-charging-profile)
        * [Why can't I toggle to the Custom Profile using the buttons?](#why-cant-i-toggle-to-the-custom-profile-using-the-buttons)

---

## About the feature

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/120700661-279dd080-c46f-11eb-9278-1a2e8bafea50.png'></p>

Charging Profiles give users the flexibility and choice of how their Yeti will charge and discharge, giving options to target Performance, Battery Saving, or personalization. Users can change their Charging Profile from the App or even directly from the Yeti.

## Support

The **Yeti Charging Profiles** feature is available on the following Yeti models running firmware v1.3.0 or newer:

* Goal Zero Yeti 1500X
* Goal Zero Yeti 3000X
* Goal Zero Yeti 6000X

Users will also want to ensure they keep their iOS or Android app up to date for the latest features and support.

## How it works

The Yeti stores values for the Minimum discharge point, Recharge point, and Maximum charge point. By default these are set to Performance Mode.

### Minimum Discharge Point

The Yeti will allow the user to enable ports and discharge their battery as long as the Yeti's battery is above the Minimum discharge point. If the Yeti reaches the Minimum discharge point, the ports will be disabled and can be re-enabled when the battery percentage has recovered above the minimum discharge point.

### Recharge Point

The Yeti can hold off charging the battery even while connected to a power source until the recharge point is reached. This can be good for situations where you don't want the battery to get too low, but you're okay holding off charging for a period of time. Allowing some amount of discharge is good for the battery and also can be ideal to avoid peak Time-Of-Use (TOU) Rates from some Electric Service Providers.

### Maximum Charge Point

The Yeti will stop charging when the Maximum Charge Point is reached. This again can be used to avoid charging during peak Time-Of-Use (TOU) Rates from some Electric Service Providers and also to help extend the life of the battery.

### Performance Mode

<p align="center"><img width="573" alt="LCD_CHARGE_PROFILE_PERF" src="https://user-images.githubusercontent.com/34353392/119571224-5381cd80-bd6e-11eb-8b01-13b6d14a9a13.png"></p>

* Values
  * 0% Minimum Discharge Point
  * 95% Recharge Point
  * 100% Maximum Charge Point

### Battery Saver Mode

<p align="center"><img width="573" alt="LCD_CHARGE_PROFILE_BATT" src="https://user-images.githubusercontent.com/34353392/119571222-52e93700-bd6e-11eb-82dd-6e9778324cb7.png"></p>

* Values
  * 15% Minimum Discharge Point
  * 80% Recharge Point
  * 85% Maximum Charge Point

### Balanced Mode

<p align="center"><img width="573" alt="LCD_CHARGE_PROFILE_BLNC" src="https://user-images.githubusercontent.com/34353392/119571221-5250a080-bd6e-11eb-82f9-0b51a9efc5f7.png"></p>

* Values
  * 2% Minimum Discharge Point
  * 90% Recharge Point
  * 95% Maximum Charge Point

### Custom Mode

<p align="center"><img width="573" alt="LCD_CHARGE_PROFILE_CUST" src="https://user-images.githubusercontent.com/34353392/119571563-ba9f8200-bd6e-11eb-950e-ebe6137a18a1.png"></p>

The Custom Charge Profile is set by the user in the Yeti App. The values will default to match those in Performance Mode. There are some restrictions to the values that can be used.

* The Minimum Discharge Point must be 10% less than the Maximum Charge Point.
* The Minimum Discharge Point must never be less than 0%
* The Minimum Discharge Point must never be greater than 90%
* The Recharge Point must never be less than the Minimum Discharge Point
* The Recharge Point must be at least 1% less than the Maximum Charge Point
* The Maximum Charge Point must never exceed 100%
* The Maximum Charge Point must never be less than 10%

## FAQ

* How do I change the Charging Profile?

First, check that your Yeti model [supports the Charging Profile feature](#support). If your Yeti is supported, you can toggle the Charging Profile directly on the Yeti using the [Charging Profile Toggle Button Combination](./Yeti-1500X-3000X-6000X-Button-Guide#Charging-Profile-Toggle). Otherwise, you can change the Charging Profile via the app in Direct or Anywhere Connect mode by navigating to the Charging Profile settings screen.

* Why can't I toggle to the Custom Profile using the buttons?

A Custom Charging Profile must first be setup via the Yeti App. [Read more here](Yeti-1500X-3000X-6000X-Button-Guide#Toggling-to-Custom-Profile).