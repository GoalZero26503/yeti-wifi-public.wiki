# Goal Zero Yeti Energy Usage History

- [Home](Home)
  * [Yeti 1500X/3000X/6000X](Yeti-1500X-3000X-6000X)
    + Energy Usage History
      - [About the feature](#about-the-feature)
      - [Support](#support)
      - [How it works](#how-it-works)
      - [Charts](#charts)
      - [FAQ](#faq)
        * [Why does it look like I have supplied more Energy In than Energy Out?](#why-does-it-look-like-i-have-supplied-more-energy-in-than-energy-out)
        * [Why don't I see any history data?](#why-dont-i-see-any-history-data)

---

## About the feature

The Energy Usage History Screen provides energy usage in Watt-Hours (Wh) In and Watt-Hours Out so users can easily monitor the energy used over time.

<p align='center'><img width='300px' src='https://user-images.githubusercontent.com/34353392/119909854-215da080-bf13-11eb-9ad8-8429249e9a46.jpeg'></p>

## Support

The **Energy Usage History** feature is available on the following Yeti models running firmware v1.5.0 or newer:

* Goal Zero Yeti 1500X
* Goal Zero Yeti 3000X
* Goal Zero Yeti 6000X

Users will also want to ensure they keep their iOS or Android app up to date for the latest features and support.

## How it works

The Yeti constantly monitors the watts in and watts out of each of its input and output ports. This data is accumulated and logged offline. The Yeti can store about 10 days worth of energy data while offline. If the Yeti is offline for longer than 10 days, usage history data that is not uploaded to the Goal Zero Yeti App Cloud will be lost. Once the Yeti is online, it will upload any new data once per hour to the Yeti App Cloud. Once data is uploaded to the Yeti App Cloud, the data can be viewed in charts in the Goal Zero Yeti App.

## Charts

Users can select from different data views on the History screen in the App.

* The **Past day** view shows total energy usage over 1-hour periods for the past day.
* The **Past week** view shows total energy usage over 6-hour periods for the past 7 days.
* The **Past two weeks** view shows total energy usage over 12-hour periods for the past 14 days.
* The **Past month** view shows total energy usage over 1-day periods for the past month.
* The **Past two months** view shows total energy usage over 2-day periods for the past 2 months.
* The **Past half year** view shows total energy usage over 1-week periods for the past 6 months.
* The **Past year** view shows total energy usage over 2-week periods for the past year.
* The **Past two years** view shows total energy usage over 1-month periods for the past 2 years.

## FAQ

### Why does it look like I have supplied more Energy In than Energy Out?

Sometimes the charts can appear to show that for a given battery cycle, more energy was required to get back to a full charge than the energy that was used during discharge. It's natural for battery systems to require more power to be supplied than can be output due to a number of conversion losses inherent to the system. This is particularly notable in systems containing a DC to AC inverter. When the AC inverter is enabled, even without a load drawing power, energy will be lost in the process of converting the relatively low DC voltage of the battery to a high voltage AC output.  These losses are more noticeable at relatively small AC loads, i.e. 50-300W, especially as these accumulate over long periods in the historical energy view. These losses become less significant when the AC inverter operates at higher loads, i.e. the 600W-1500W range, where the conversion efficiency is over 90%.

In addition to losses, certain types of loads with poor ['power factors'](https://en.wikipedia.org/wiki/Power_factor) such as motors may consume more energy than is displayed due to the way AC power is being measured.

### Why don't I see any history data?

If you're using a Yeti 1400 or Yeti 3000, these models don't support the Energy Usage History feature due to hardware memory limitations. Check [here](#support) for the requirements for the feature.

If your Yeti is offline, you may not be able to see the latest data. Usage History is not available while Direct Connected. You must be Anywhere Connected to view the History data.
