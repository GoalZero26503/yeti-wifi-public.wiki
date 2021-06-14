# Yeti Firmware Updates Guide

- [Home](Home)
  * [Goal Zero Yeti App](Yeti-App)
    + Yeti Firmware Updates Guide
      * [Updating via Anywhere Connect](#updating-via-anywhere-connect)
      * [Updating via Direct Connect](#updating-via-direct-connect)
      * [FAQ](Home#faq)

## Updating via Anywhere Connect

The easiest way to update your Yeti's firmware is via Anywhere Connect. Anywhere Connect ensures your Yeti and your Mobile Device have an Internet connection before starting.

1. Ensure you're paired via Anywhere Connect
2. Navigate to the Yeti Settings
3. Tap the **Update Firmware** line
4. Tap the **INSTALL** button for the latest available firmware
5. _Continue in the [**Updating Section**](#updating)_

<p align="center">
  <img width='300px' src='https://user-images.githubusercontent.com/2783806/121929697-b4ae1880-ccfe-11eb-994c-5220e24d3111.PNG'>
  <img width='300px' src='https://user-images.githubusercontent.com/2783806/121929446-74e73100-ccfe-11eb-9e9b-07825e76c44d.gif'>
</p>

## Updating via Direct Connect

The steps are about the same as Anywhere Connect. But there are some caveats:

* ⚠️ **Important Notes about Updating via Direct Connect**
  - A nearby, known, Internet-Connected WiFi network must be available
  - You will not be able to see firmware update progress in the app
    + _You will be able to see the Progress on the Yeti LCD screen_
  - You will not be automatically reconnected to the Yeti when the update is complete
  - Your phone will need to have had an Internet connection recently to have retrieved the available firmware versions before being Direct Connected to the Yeti
    * _This is because while Direct Connected, your phone is using the Yeti's WiFi and will not have an Internet connection_

Steps to update via Direct Connect:

1. Ensure you're paired via Direct Connect
2. Navigate to the Yeti Settings
3. Tap the **Update Firmware** line
4. Tap the **INSTALL** button for the latest available firmware
5. Provide the SSID/Password for the nearby WiFi network to use for the update
  - You will now be disconnected from the Yeti while it connects to the provided WiFi network for the update
  - ⚠️ _You will not see the progress in the app and you will need to re-pair with the Yeti upon completion._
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
