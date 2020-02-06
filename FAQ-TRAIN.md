## TRAIN



### How can I recover my data after an abnormally terminated session?

During training, data is saved to disk each second using a file with yyyy_MM_dd_hh_mm_ss.csv name in the records folder under the athlete's directory informed in About... On session end this file is the one offered for import.

In the event of abnormal termination you can manually import that file using the standard procedures for [Importing from a file](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_First-Steps_Download-or-import#importing-from-a-file).

### Can I use the keyboard to control the Train session?

If your keyboard has multimedia keys, some of these can be used to control the Train session:

* Media Previous Button = Connect and Rewind Back in workout
* Media Stop Button = End the workout
* Media Play/Pause Button = Play/Pause the workout
* Media Next Button = Fast forward through workout
* Key 0 = New lap/interval
* Key C = Calibration
* Key + = increase load by 5w or gradient by 0.1%
* Key - = decrease load by 5w or gradient by 0.1%

### Can I use the Computrainer controller buttons during a workout?

The controller keys do the following when running an ERG file:

* STOP/Reset = Stop 
* F1  = new lap/interval 
* F2  = change display size *** DEFUNCT ***
* +/- = increase/decrease load by 5w or gradient by 0.1%
* F3  = shift key so... 
  * F3 and +  = fast forward through workout 
  * F3 and -  = rewind back in workout 
  * F3 and F1 = fast forward to next Lap marker 

Reference: https://groups.google.com/d/msg/golden-cheetah-users/eGVuPJPhICE/71FGrHNKBwAJ

### How to use an ANT+ remote to control the Train session?

It is possible to control the trainer session using an ANT+ Remote Control (just add a Remote Control sensor type in the pairing dialog).

The `Training > Remote Controls` option tab allows to define mappings for the supported commands.

There are a couple of hardware devices in this category s.t. the "O-Synce ANT+ remote" and Garmin Edge Ant+ Remote (for this one you just need to hold any 2 buttons for a few seconds to start the pairing process every time you start the ant+ in train view).

There is an Android App useful for phones with ANT+ support: https://github.com/dresco/ANTRemote

Reference: https://groups.google.com/d/msg/golden-cheetah-users/Z_fsdLVzTs0/CLHMUgnrCAAJ