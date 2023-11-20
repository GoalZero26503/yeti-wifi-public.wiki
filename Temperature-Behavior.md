← [Home](https://github.com/GoalZero26503/yeti-wifi-public/wiki)

# [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X) → Temperature Behavior

  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + Temperature Behavior
      - [About the feature](#about-the-feature)
      - [How it works](#how-it-works)
 
---

## About the feature

_(fill in some nice words on why)_

The **Temperature Behavior** feature is available on the following Yeti models running firmware v1.3.0 or newer:

* Goal Zero Yeti 1000X
* Goal Zero Yeti 1500X
* Goal Zero Yeti 3000X
* Goal Zero Yeti 6000X

Users will also want to ensure they keep their iOS or Android app up to date for the latest features and support.

## How it works

_(fill me in)_


### 1500X and up:
* From Hot to Cold:
 * HOT on the LCD and flashing, along with the thermo icon. Activates when battery cell temp reaches 63º C while discharging (will stop for this reason when cool to 58º), or 47º C when already charging (will stop when cooled to 43º), or 45º C and above and the user tries to begin charging (will stop when cooled 41º).  Also happens when battery FET temp reaches 73º C (will stop when cooled to 63º). Also happens when the inverter temp reaches 90º C (will stop when inv cools to 80º).
 * Thermo icon appears solid. Activates when battery cell temp reaches 42º C (will stop at 39º C), or batt FET temp reaches 63º C (will stop at 53º), or inverter temp reaches 65º C (will stop when inv cools to 55º C). On the cold end, thermo icon appears solid when batt cell temp drops to 5º C (will stop when warmed to 8º C).
 * COLD on the LCD and flashing, along with the thermo icon. Activates when battery cell temp reaches -18º C while discharging (will stop for this reason when warm to -15º), or 1º C when charging (will stop when warmed to 3º).

### 1000X only:
* From Hot to Cold:
 * HOT on the LCD and flashing, along with the thermo icon. Activates when battery cell temp reaches 58º C while discharging (will stop for this reason when cool to 53º), or 50º C when already charging (will stop when cooled to 46º), or 45º C and above and the user tries to begin charging (will stop when cooled 41º).  Also happens when battery FET temp reaches 73º C (will stop when cooled to 63º). Also happens when the inverter temp reaches 90º C (will stop when inv cools to 80º).
 * Thermo icon appears solid. Activates when battery cell temp reaches 42º C (will stop at 39º C), or batt FET temp reaches 63º C (will stop at 53º), or inverter temp reaches 65º C (will stop when inv cools to 55º C). On the cold end, thermo icon appears solid when batt cell temp drops to 5º C (will stop when warmed to 8º C).
 * COLD on the LCD and flashing, along with the thermo icon. Activates when battery cell temp reaches -18º C while discharging (will stop for this reason when warm to -15º), or 1º C when charging (will stop when warmed to 3º).
