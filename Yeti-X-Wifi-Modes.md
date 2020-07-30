# Yeti X Wifi Modes/States

## Off

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88730521-79f5be80-d0f3-11ea-853b-1efc3590a718.jpg" width="250px"></p>

1. Wifi module is powered off
2. Wifi is not broadcasting `YetiABCDE12345` _(or similar)_ network
3. Wifi is not connected to any other networks
4. Bluetooth is not broadcasting Central Device name `YetiABCDE12345` _(or similar)_

## Pairing

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88596671-d9d06480-d022-11ea-8acd-d4abf40d8782.gif" width="250px"></p>

1. Wifi is on in Access Point (Wifi Host) Mode
   1. Wifi is broadcasting `YetiABCDE12345` _(or similar)_ network
      1. _Default Password: `GOALZERO`_
1. Bluetooth is on in Pairing Mode
   1. Broadcasting Central Device name `YetiABCDE12345` _(or similar)_
1. Wifi module will go to [off](#off) after 10 minutes if there are no connections

## Updating

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88729401-0783df00-d0f1-11ea-833f-d90b2a79fbda.gif" width="250px"></p>

1. Beep every ~4.2 seconds
2. Wifi is in the process of one of the following:
   1. Downloading new firmware
   2. Installing new firmware
   3. Transferring new firmware between internal components
   4. Resetting factory conditions

## Installing Main Controller Firmware

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88729728-cb04b300-d0f1-11ea-9916-7f2819f8e1ef.jpg" width="250px"></p>

1. Main Controller is receiving new firmware
2. No display segments are shown

## Updating - Installing Secondary Component Firmware

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88729989-4c5c4580-d0f2-11ea-81dc-07931ae1455f.gif" width="250px"></p>

Wifi is installing firmware to one of the following secondary components:

1. Internal Charge Control Module
2. External Yeti Link Module

## Connecting - Via Pairing Request

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88725315-2a11fa00-d0e9-11ea-9640-38708039418a.gif" width="250px"></p>

1. Wifi is attempting to connect to the requested network.
2. If after 122 seconds a connection is not established
   1. Go to [Pairing](#pairing) Mode
   2. network information is deleted
3. If connection is established
   1. Go to [Anywhere Connected](#anywhere-connected) Mode
   2. Warehouse Auto Updates are disabled

## Connecting - Reconnect

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88725315-2a11fa00-d0e9-11ea-9640-38708039418a.gif" width="250px"></p>

1. Wifi is reconnecting to one of up to 3 saved networks
2. If 10 hours pass without establishing a connection
   1. Go to [Off](#off)

## Direct Connected

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88738917-afe87200-d0f6-11ea-9aac-fa5c7af211ba.gif" width="250px"></p>

1. Wifi is on in Access Point Mode
   1. Wifi is broadcasting `YetiABCDE12345` _(or similar)_ network
      1. _Default Password: `GOALZERO`_
1. Bluetooth is on in Pairing Mode
   1. Broadcasting Central Device name `YetiABCDE12345` _(or similar)_
2. Functions with Paired mobile device(s) in Direct Connect mode
3. If 30 hours of inactivity pass
   1. Go to [Off](#off)

## Anywhere Connected

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88724974-9b04e200-d0e8-11ea-99c4-1f434b516b83.jpg" width="250px"></p>

1. Wifi is on in Station (Wifi client) mode
   1. Connected to nearby saved Wifi network
2. Bluetooth is off
3. Functions with Paired mobile device(s) in Anywhere Connect mode
1. If connection is disrupted
   1. Go to [Connecting - Reconnect](#connecting---reconnect) Mode

## Warehouse Update Check

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88730521-79f5be80-d0f3-11ea-853b-1efc3590a718.jpg" width="250px"></p>

1. If automatic updates are enabled:
   1. Every 4 hours:
      1. Wifi wakes in "silent update" mode
      2. _Wifi is not shown on the LCD_
      3. If `GZYeti` network is found:
         1. Wifi checks Cloud for update to wifi firmware
         2. If new update found:
            1. Start update to latest version
            2. Go to [Updating](#updating) Mode
         3. If no new update found
            1. Go to [Off](#off)
      4. If `GZYeti` network is not found
         1. Go to [Off](#off)
2. If automatic updates are disabled:
  1. Wifi stays in [Off](#off) until manually enabled
