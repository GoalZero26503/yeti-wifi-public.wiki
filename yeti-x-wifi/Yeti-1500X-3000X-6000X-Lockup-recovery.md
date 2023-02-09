
- [Back to Home](../Home.md)

# Yeti 1500X/3000X/6000X Lockup Recovery

If your Yeti is exhibiting any of the following behaviors, it's likely that an internal communication bus has locked up or a communications cable has been disconnected.

1. Does not respond to any button presses
2. Battery always shows as 0% and the BATTERY EXCLAMATION (BATT_EXCLAIM) Icon is blinking
3. The blue Charging LED is stuck on or stuck blinking and there is no power source plugged into the Yeti inputs.

Here are the recommended order of operations to recover the unit to normal behavior.

### Remove top lid screws

- Remove the two screws on each green handle using a 5/32 Allen wrench.
    - ![](../assets/images/Yeti-1500X-3000X-6000X-remove-lid-top-screws-instruction-image.jpg)

### Remove top lid handles

- Once all four screws are removed the handles can be removed.
    - ![](../assets/images/Yeti-1500X-3000X-6000X-remove-lid-handles-image.jpg)

### Carefully move the lid

- Once the screws and handles are removed the top of the product can be lifted off exposing the internal components.
    - ⚠️ NOTE: Care must be taken that when lifting the top off the Yeti X that the wires and cables not be excessively pulled as the connectors can be damaged.
    - ![](../assets/images/Yeti-1500X-3000X-6000X-carefully-move-lid-image.jpg)

### Disconnect charge controller communications cable

- You should now have access to the Charge Controller I2C communications cable
- Disconnect the cable from the Display Board.
    - ![](charge ../assets/images/Yeti-1500X-3000X-6000X-5G-Charge-Controller-I2C-Connect.jpeg)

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
    - ![](charge controller ../assets/images/Yeti-1500X-3000X-6000X-Charge-Controller-Power-Connect.jpeg)
- Wait 30 seconds
- Reconnect the power to the Charge Controller
- Reconnect the Charge Controller I2C communications cable back to the Display Board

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
    - ![](../assets/images/Yeti-1500X-3000X-6000X-BMS-I2C-Connect.jpeg)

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
    - ![](charge ../assets/images/Yeti-1500X-3000X-6000X-5G-Charge-Controller-I2C-Connect.jpeg)
- Disconnect the battery communications cable from the display board
    - ![](../assets/images/Yeti-1500X-3000X-6000X-BMS-I2C-Connect.jpeg)
- Now, disconnect the power to the display board
    - ![](../assets/images/Yeti-1500X-3000X-6000X-Display-Board-Power-Connect.jpeg)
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

### Still not working?

Contact our support team for further help at ![support@goalzero.com](mailto:support@goalzero.com).

