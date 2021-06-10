# Yeti Firmware Updates Guide

With Goal Zero Yeti App, users can update their Wifi-enabled Yeti's firmware to receive the latest features and fixes we have to offer.

* [Updating via Anywhere Connect](#updating-via-anywhere-connect)
* [Updating via Direct Connect](#updating-via-direct-connect)
* [FAQ](#faq)
  * [Why is my Yeti X occasionally blinking `uPd`?](#why-is-my-yeti-x-occasionally-blinking-upd)
  * [Why is my Yeti 1400/3000 Battery outline blinking?](#why-is-my-yeti-14003000-battery-outline-blinking)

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

> TODO: Insert screenshot

For firmware v1.5.0+, the Yeti will enter the **UPDATING** screen as soon as the update officially begins:

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

For versions prior to v1.5.0 the Yeti will remain in **PREPARING UPDATE** state for a few minutes.

After a few minutes, the Yeti will shutdown to install the Main Controller Firmware. The screen will go blank at this time. The Yeti will stay in this state for 20-30 seconds.

<p align='center'><img width='460px' src='https://user-images.githubusercontent.com/2783806/121249202-914c1f00-c861-11eb-84ff-caabe908bf44.png'></p>

Once it exits this state, the Yeti should enter the **UPDATING SCREEN** for the remainder of the install.

<p align="center"><img width="500px" alt="LCD_UPD_ANIMATION_TRANSPARENT" src="https://user-images.githubusercontent.com/34353392/119569799-7a3f0480-bd6c-11eb-9925-92cbe2e6d366.gif"></p>

> NOTE: Yeti 1400/3000 units do not show the `uPd` text, but progress is still shown in the Battery Percentage segment.

## FAQ

### Why is my Yeti X occasionally blinking `uPd`?

If you see the Yeti occasionally blinking `uPd` in the Output Segment as indicated here:

<p align='center'><img width='500px' src='https://user-images.githubusercontent.com/2783806/121254293-52b96300-c867-11eb-84df-8ad543ad63d3.gif'></p>

This means your Yeti was unable to finish the update. The Yeti should still be usable in this state, but some things may not function as expected.

The Yeti will try to resolve the update every 2 hours if it's in this state. As long as the Yeti is able to get online, it should be able to resolve the update. If you'd prefer to try again immediately, you can try the steps to [**Resolve an Incomplete Update**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#resolve-an-incomplete-update).

### Why is my Yeti 1400/3000 Battery outline blinking?

The Yeti 1400/3000 doesn't have the ability to show text messages on the LCD like the Yeti X models. When the frame that outlines the battery charge segments blinks 3x every 20+ seconds, this indicates that part of the update is incomplete.

The Yeti will try to resolve the update every 2 hours if it's in this state. As long as the Yeti is able to get online, it should be able to resolve the update. If you'd prefer to try again immediately, you can try the steps to [**Resolve an Incomplete Update**](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-1500X-3000X-6000X-Button-Guide#resolve-an-incomplete-update).
