# Toggle Wifi On/Off

Short Press Wifi Button

<p align="center"><img src="https://user-images.githubusercontent.com/2783806/88594128-e69e8980-d01d-11ea-9d3d-3fc6952c89b7.jpg" width="350px"</p>

1. If Wifi is off:
   1. [Turns Wifi on](#wifi---turning-on)
2. If Wifi is in any Updating State:
     * Silence Beep
1. Otherwise
   1. [Turns Wifi off](#wifi---turning-off)

## Wifi - Turning on

1. If was [Anywhere Connected](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#anywhere-connected) before Off:
   1. Go to [Connecting - Reconnect](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#connecting---reconnect)
2. If was [Direct Connected](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#direct-connected)
   1. Go to [Direct Connected](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#direct-connected)
3. All other states will return to [Pairing](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#pairing) Mode


## Wifi - Turning off

1. Saves current mode to restore when powered back on
2. Wifi is powered down
3. Wifi goes to [Off](https://github.com/GoalZero26503/yeti-wifi-public/wiki/Yeti-X-Wifi-Modes#off) Mode