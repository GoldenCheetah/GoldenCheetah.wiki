Intensity Adjustments and Workout Control (Version 3.7)

***
![Workout_Control](https://github.com/user-attachments/assets/2fe0b812-c926-46d7-b2dc-fc35f735e8ad)

The `Intensity Adjustments and Workout Control` pane replaces the `Compare pane` when in the `Train` view.
The interface for controlling your training device is laid out like many media players, with controls arranged from left to right:

***
* **Connect Button:** Choose a device from the sidebar and click the "Connect" button. GoldenCheetah will then establish a connection with the device, and the icon will update to show a connected plug.

***
* **Skip Backwards (\<\<):** Jumps backward by one unit (e.g., 1 km). This can be useful to retry a descent.
* **Stop (⏹️):** Ends your current training session.
* **Start/Pause (▶️/⏸️):** Starts your training session. Press again to pause, and once more to resume.
* **Skip Forwards (\>\>):** Jumps forward by one unit (e.g., 1 km). This can be helpful to skip ahead through challenging sections like a steep 15% slope.

  :memo: **Note:** When skipping in slope mode (except Manual Slope Mode), the displayed altitude will update to reflect your new position. Be aware that this can introduce artificial elevation gains if you calculate your workout elevation gain based on these changes.

***
* **Lap Controls:** These controls are available when using workout files (not in manual modes):
    * **Previous Lap (\<\):** Jumps to the previous lap marker.
    * **Time Stop Watch (⏱️):** Starts a lap timer when pressed.
    * **Next Lap (\>\):** Jumps to the next lap marker.
***
* **Calibration Button:** Used to calibrate your training device, if this feature is supported by your device.

***
* **Intensity Adjustment:** Manually adjust the training intensity.
    * **Left thermometers:** reduce the intensity
    * **Right thermometers:** increases the intensity

      :memo: **Note:** \
      **Manual Mode:** Intensity changes in increments of 0.1% slope or 5 watts. \
      **Workout Files:** The initial intensity is 100%. Each press changes the intensity by 5% for the entire workout. For example, a 10% slope will become 9.5% after one down arrow press and 9% after two presses (10% x (100 - 5 - 5) / 100).

***
* **Intensity Slider:** Located after the arrow buttons, this provides a direct way to adjust the intensity instead of using the up and down arrows.

    :memo: **Note:** Changes made using the intensity controls are reflected in the generated activity file. For ERG mode workouts, the TRAIN>LOAD XData field is updated. For SLOPE mode workouts, the Altitude/Slope fields are adjusted to show the workout you actually completed, not the original programmed values.

***
* **Notification Text Window:** Displays various messages, such as connection status, intensity changes, and pause notifications.

***
**Important Notes Before Starting:**
* Ensure all necessary adapters and sensors are properly connected and active before connecting to your device using the Connect Button.
* While the Connect Button is connectet (on), your computer may prevent the display from turning off or going to sleep to maintain a stable connection with your training device.
* To allow your display to turn off or your computer to sleep when idle, remember to turn the Connect Button off (red X) or exit Golden Cheetah to release the device connection.

BACK: [General UI](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)