← [Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# Yeti Firmware Updates Guide

* [Goal Zero Yeti App](Yeti-App)
  + Yeti Firmware Updates Guide
    * [Updating via Cloud Connect](#updating-via-anywhere-connect)
    * [Updating via Direct Connect](#updating-via-direct-connect)
    * [FAQ](Home#faq)

## Updating via Cloud Connect

The easiest way to update your Yeti's firmware is via Cloud Connect. Cloud Connect ensures your Yeti and your Mobile Device have an Internet connection before starting.

1. Ensure you're connected via Cloud Connect
2. Navigate to the Yeti Settings
3. Tap the **Firmware Version**
4. Tap the **INSTALL NOW** button for the latest available firmware
5. _Continue in the [**Updating Section**](#updating)_

<p align="center">
  <img width='300px' src='https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/72529188-54cb-4d19-9920-bbf1f2d9fd55'>
  <img width='300px' src='https://github.com/GoalZero26503/yeti-wifi-public/assets/121972656/0fddaf04-4881-43ba-a16c-e8b0ed52fc33'>
</p>

## Updating via Direct Connect

The steps are about the same as Cloud Connect. A nearby, known, Internet-Connected WiFi network must be available. 

1. Ensure you're paired via Direct Connect
2. Navigate to the Yeti Settings
3. Tap the **Firmware Version**
4. Tap the **INSTALL Now** button for the latest available firmware
5. Provide the SSID/Password for the nearby WiFi network to use for the update
  - Yeti will connects to the provided WiFi network for the update
    + _You will be able to see the Progress on the Yeti LCD screen_

## Updating

The app will go back to the Yeti Settings screen. Within a few moments the Yeti will begin to beep and blink the Wifi icon as it prepares to update.

<p align="center"><img width="500px" alt="LCD_PREPARING_UPDATE" src="https://user-images.githubusercontent.com/34353392/119585439-f09d3000-bd87-11eb-8326-89130e0387a6.gif"></p>

Once the update begins, the app will show the progress on the Firmware Update line on the Yeti Settings screen.

For firmware v1.5.0+, the Yeti will enter the **UPDATING** screen as soon as the update officially begins:

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

For versions prior to v1.5.0 the Yeti will remain in **PREPARING UPDATE** state for a few minutes.

After a few minutes, the Yeti will shutdown to install the Main Controller Firmware. The screen will go blank at this time. The Yeti will stay in this state for 20-30 seconds.

<p align='center'><img width='460px' src='https://user-images.githubusercontent.com/2783806/121249202-914c1f00-c861-11eb-84ff-caabe908bf44.png'></p>

Once it exits this state, the Yeti should enter the **UPDATING SCREEN** for the remainder of the install.

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

> NOTE: Yeti 1400/3000 units do not show the `uPd` text, but progress is still shown in the Battery Percentage segment.
