# Yeti Firmware Updates Guide

- [Home](Home)
  * [Goal Zero Yeti App](Yeti-App)
    + Yeti Firmware Updates Guide
      * [Updating via Anywhere Connect](#updating-via-anywhere-connect)
      * [Updating via Direct Connect](#updating-via-direct-connect)
      * [FAQ](Home#faq)

## Updating via Anywhere Connect

The easiest way to update your Yeti's firmware is via Anywhere Connect. Anywhere Connect ensures your Yeti and your Mobile Device have an Internet connection before starting.

1. Ensure your paired via Anywhere Connect
2. Navigate to the Yeti Settings
3. Tap the **Update Firmware** line
4. Tap the **INSTALL** button for the latest available firmware
5. _Continue in the [**Updating Section**](#updating)_

## Updating via Direct Connect

> TODO:

## Updating

The app will go back to the Yeti Settings screen. Within a few moments the Yeti will begin to beep and blink the Wifi icon as it prepares to update.

<p align="center"><img width="500px" alt="LCD_PREPARING_UPDATE" src="https://user-images.githubusercontent.com/34353392/119585439-f09d3000-bd87-11eb-8326-89130e0387a6.gif"></p>

Once the update begins, the app will show the progress on the Firmware Update line on the Yeti Settings screen.

> TODO: Insert screenshot/cap

For firmware v1.5.0+, the Yeti will enter the **UPDATING** screen as soon as the update officially begins:

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

For versions prior to v1.5.0 the Yeti will remain in **PREPARING UPDATE** state for a few minutes.

After a few minutes, the Yeti will shutdown to install the Main Controller Firmware. The screen will go blank at this time. The Yeti will stay in this state for 20-30 seconds.

<p align='center'><img width='460px' src='https://user-images.githubusercontent.com/2783806/121249202-914c1f00-c861-11eb-84ff-caabe908bf44.png'></p>

Once it exits this state, the Yeti should enter the **UPDATING SCREEN** for the remainder of the install.

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

> NOTE: Yeti 1400/3000 units do not show the `uPd` text, but progress is still shown in the Battery Percentage segment.
