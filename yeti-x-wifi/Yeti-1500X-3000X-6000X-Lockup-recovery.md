
- [Back to Home](Home)

# Yeti 1500X/3000X/6000X Lockup Recovery

If your Yeti is exhibiting any of the following behaviors, it's likely that an internal communication bus has locked up or a communications cable has been disconnected.

1. Does not respond to any button presses
2. Battery always shows as 0% and the BATTERY EXCLAMATION (BATT_EXCLAIM) Icon is blinking
3. The blue Charging LED is stuck on or stuck blinking and there is no power source plugged into the Yeti inputs.

Here are the recommended order of operations to recover the unit to normal behavior.

### Remove top lid screws

- Remove the two screws on each green handle using a 5/32 Allen wrench.
    - <a href="https://user-images.githubusercontent.com/3385153/217908510-f33d8be6-60de-4ff6-8cb3-b40e7739afd3.jpg"><img src="https://user-images.githubusercontent.com/3385153/217908510-f33d8be6-60de-4ff6-8cb3-b40e7739afd3.jpg" width="300px" alt="Yeti-1500X-3000X-6000X-remove-lid-top-screws-instruction-image" /></a>

> 📷 Note: Images can be clicked/tapped to view larger


### Remove top lid handles

- Once all four screws are removed the handles can be removed.
    - <a href="https://user-images.githubusercontent.com/3385153/217908494-5f342bc2-dbbd-4608-83f4-ca101e4a3a66.jpg"><img src="https://user-images.githubusercontent.com/3385153/217908494-5f342bc2-dbbd-4608-83f4-ca101e4a3a66.jpg" width="300px" alt="Yeti-1500X-3000X-6000X-remove-lid-handles-image" /></a>

> 📷 Note: Images can be clicked/tapped to view larger

### Carefully move the lid

- Once the screws and handles are removed the top of the product can be lifted off exposing the internal components.
    - ⚠️ NOTE: Care must be taken that when lifting the top off the Yeti X that the wires and cables not be excessively pulled as the connectors can be damaged.
    - <a href="https://user-images.githubusercontent.com/3385153/217908489-3cb428d5-d22d-45d3-959f-feca118e520b.jpg"><img src="https://user-images.githubusercontent.com/3385153/217908489-3cb428d5-d22d-45d3-959f-feca118e520b.jpg" width="300px" alt="Yeti-1500X-3000X-6000X-carefully-move-lid-image" /></a>

> 📷 Note: Images can be clicked/tapped to view larger

### Disconnect charge controller communications cable

- You should now have access to the Charge Controller I2C communications cable
- Disconnect the cable from the Display Board.
    - <a href="https://user-images.githubusercontent.com/3385153/217908502-750b85c5-5481-4b21-bdc4-fdaa01ef9f2e.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908502-750b85c5-5481-4b21-bdc4-fdaa01ef9f2e.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-5G-Charge-Controller-I2C-Connect" /></a>

> 📷 Note: Images can be clicked/tapped to view larger

### Observe for normal function

- Observe for normal function
    - Check for return of function to buttons, lights, and display.
        - If your buttons were previously not responsive, check if they're now responsive.
        - If the display was showing 0% battery, check if the battery state of charge has updated.
        - If the charge LED was stuck, see if it's no longer stuck.
- If the symptoms are now gone, try reconnecting the Charge Controller communication (I2C) cable to the Display Board.
- Observe again
    - If the symptoms have not returned, you have restored normal function.
        - You may now replace the lid, the handles, and the screws and return the Yeti to normal operation.
    - If the symptoms have returned, continue to the next step.

### Disconnect charge controller power

- If disconnecting and reconnecting the communications cable didn't resolve the symptoms, you'll need to try a complete reset of the charge controller.
- Disconnect the communications cable once again.
- Now disconnect power to the Charge Controller
    - <a href="https://user-images.githubusercontent.com/3385153/217908509-31a6403c-6499-4d07-aa59-d08cfa030d5f.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908509-31a6403c-6499-4d07-aa59-d08cfa030d5f.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-Charge-Controller-Power-Connect" /></a>
- Wait 30 seconds
- Reconnect the power to the Charge Controller
- Reconnect the Charge Controller I2C communications cable back to the Display Board

> 📷 Note: Images can be clicked/tapped to view larger

### Observe for normal function

- Observe for normal function
    - Check for return of function to buttons, lights, and display.
        - If your buttons were previously not responsive, check if they're now responsive.
        - If the display was showing 0% battery, check if the battery state of charge has updated.
        - If the charge LED was stuck, see if it's no longer stuck.
- If the symptoms are now gone, try reconnecting the Charge Controller communication (I2C) cable to the Display Board.
- Observe again
    - If the symptoms have not returned, you have restored normal function.
        - You may now replace the lid, the handles, and the screws and return the Yeti to normal operation.
    - If the symptoms have returned, continue to the next step.

### Disconnect battery communications cable

- If disconnecting Charge Controller communications and resetting the Charge Controller didn't resolve the symptoms, you'll need to try disconnecting the Battery (BMS) I2C Communications cable.
- Disconnect the battery communications cable
    - <a href="https://user-images.githubusercontent.com/3385153/217908496-676157e7-fb70-4259-b180-dab257bdb8ec.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908496-676157e7-fb70-4259-b180-dab257bdb8ec.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-BMS-I2C-Connect" /></a>

> 📷 Note: Images can be clicked/tapped to view larger

### Observe for normal function

- Observe for normal function
    - Check for return of function to buttons, lights, and display.
        - If your buttons were previously not responsive, check if they're now responsive.
        - If the display was showing 0% battery, check if the battery state of charge has updated.
        - If the charge LED was stuck, see if it's no longer stuck.
- If the symptoms are now gone, try reconnecting the Battery communications cable to the Display Board.
- Observe again
    - If the symptoms have not returned, you have restored normal function.
        - You may now replace the lid, the handles, and the screws and return the Yeti to normal operation.
    - If the symptoms have returned, continue to the next step.

### Disconnect display board power

- If the above steps have not resolved the symptoms, you'll need to try a complete reset of the display board.
- Disconnect the charge controller communications cable from the display board
    - <a href="https://user-images.githubusercontent.com/3385153/217908502-750b85c5-5481-4b21-bdc4-fdaa01ef9f2e.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908502-750b85c5-5481-4b21-bdc4-fdaa01ef9f2e.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-5G-Charge-Controller-I2C-Connect" /></a>
- Disconnect the battery communications cable from the display board
    - <a href="https://user-images.githubusercontent.com/3385153/217908496-676157e7-fb70-4259-b180-dab257bdb8ec.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908496-676157e7-fb70-4259-b180-dab257bdb8ec.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-BMS-I2C-Connect" /></a>
- Now, disconnect the power to the display board
    - <a href="https://user-images.githubusercontent.com/3385153/217908506-cc25be57-0b7a-4957-91cf-daaad8429df2.jpeg"><img src="https://user-images.githubusercontent.com/3385153/217908506-cc25be57-0b7a-4957-91cf-daaad8429df2.jpeg" width="300px" alt="Yeti-1500X-3000X-6000X-Display-Board-Power-Connect" /></a>
- Wait 30 seconds
- Reconnect power to the display board
    - The display should show 0% and the BATTERY EXCLAMATION icon should blink
- Reconnect the battery communications cable
    - The display should now show the correct battery state of charge and the BATTERY EXCLAMATION icon should go away
    - Buttons should be responsive
- Reconnect the charge controller communications cable
    - Buttons should be responsive
    - The unit should now be able to start charging if a power supply is connected to an input port
- If the symptoms have not returned, you have restored normal function.
    - You may now replace the lid, the handles, and the screws and return the Yeti to normal operation.

> 📷 Note: Images can be clicked/tapped to view larger

### Still not working?

Contact our support team for further help at [support@goalzero.com](mailto:support@goalzero.com).

