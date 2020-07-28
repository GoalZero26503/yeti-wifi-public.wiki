# Buttons

## Wifi Button
  
<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88594128-e69e8980-d01d-11ea-9d3d-3fc6952c89b7.jpg" width="350px"</p>

### Short press

> Toggle Wifi off/on

1. If Wifi is off:
   1. Wifi turns on
   2. Wifi goes to last state before off
   3. If Yeti was connected to wifi in Anywhere Connect mode (paired with cloud with the app), will show "Connecting" state and attempt to reconnect to the previously connected network
      * <p><img src="https://user-images.githubusercontent.com/2783806/88595314-f4eda500-d01f-11ea-90d0-649ea158e1cc.gif" width="100px" /></p>
      1. Will stay in this state until connected or until a connection cannot be established within 30 hours.
   4. All other states will return to pairing mode
      * <p><img src="https://user-images.githubusercontent.com/2783806/88596671-d9d06480-d022-11ea-8acd-d4abf40d8782.gif" width="240px" /></p>
2. If wifi is on and not updating
   1. Wifi turns off
3. If wifi is on and updating
   1. Silences beep

### Long Press (about 4 seconds)

> Toggle mode Reconnect/Pairing

1. Beeps once
   1. If wifi is on AND in 'Pairing' Mode
      1. Switches to 'Connecting' Mode
         * <p><img src="https://user-images.githubusercontent.com/2783806/88595314-f4eda500-d01f-11ea-90d0-649ea158e1cc.gif" width="100px" /></p>
2. If wifi is on in Connecting/Connected mode
   1. Switches to 'Pairing Mode'
3. If wifi is off
   1. Turns on wifi


## Reset Button

<p><img src="https://user-images.githubusercontent.com/2783806/88594117-e1d9d580-d01d-11ea-8803-9284dc1f623a.jpg" width="250px"</p>

### Long Press (about 4 seconds):

> Soft Reset

* Yeti will beep
* Display Board will soft reset
* Wifi will soft reset
  * returns to same state before the reset

### Hold Wifi + Short Press Reset
  
> Toggle Auto Factory Update

* Beep once
* If Factory Auto Updates are enabled:
  * Factory Auto Updates disabled
  * Show "Off" in Output Segment on LCD
    * <p><img src="https://user-images.githubusercontent.com/2783806/88603712-ed83c700-d032-11ea-9aab-38de706ba8eb.jpg" width="240px" /></p>
* If Factory Auto Updates are disabled:
  * Factory Auto Updates enabled
  * Show "On" in Output Segment on LCD
    * <p><img src="https://user-images.githubusercontent.com/2783806/88603715-efe62100-d032-11ea-97bc-b5b69d36afac.jpg" width="240px" /></p>
* Once Wifi is Anywhere Connected (connected to App cloud)
  * Factory Auto Updates are automatically disabled
