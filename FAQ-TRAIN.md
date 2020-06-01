## TRAIN

### Which devices are supported by GoldenCheetah Train?

When you use the Add Device Wizard in the Train view, the first step will show a list of available options:

![Add Device Wizard - Select Device](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/77cf334f8a6282f529e427b2c47381af11220c9c/doc/wiki/AddDeviceWizard-SelectDevice.png)

Most are self-explicative but there are a couple with more options:

* ANT+ and FE-C includes support for a large number of ANT+ sensors (Power, Heart Rate, Speed, Cadence, SmO2 and Running Footpods) and generic support for FE-C enabled smart trainers plus specific support for Tacx Vortex Smart trainers.
* Bluetooth 4.0 includes support for BTLE enabled sensors (Power, Heart Rate and Speed/Cadence) and it is available on macOS and Linux in v3.5, we plan to add Windows support for v3.6. There is no support to control smart trainers via BTLE.
* Robot may not be included in release builds.

### How to "pair" BTLE sensors?

In GoldenCheetah v3.5 BTLE sensor are supported only on macOS and Linux, while support for Windows 10 is being added in v3.6, but there is no explicit "pairing" step, the Add Device Wizard just informs the user which kind of sensors are supported (Power, Heart Rate and Speed/Cadence) and will be used automatically when the created device is started to begin a training session, these sensor need to be active at that time and the data will start to be displayed.

Any errors happening at device start time will be logged in the file goldencheetah.log, parallel to the athlete's folder. See [ANT and BTLE Troubleshooting](https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting) for additional information.

### How can I use multiple sensors in a Train session?

There are 2 scenarios to use multiple sensors s.t. Smart Trainer plus HRM:
* Sensors use the same protocol (e.g. ANT+ FE/C Smart Trainer plus ANT+ HRM), in this case all sensors need to be added to the same device, if you want to add new sensors to an existing device, that device has to be stopped removed and re-created with all connected sensors.
* Sensors use different protocols (e.g. ANT+ FE/C Smart Trainer plus BTLE HRM), in this case one device needs to be created for each protocol with its corresponding sensors, and `Allow multiple devices in Train View` enabled in `Options/Preferences > Training > Preferences` so both devices can be simultaneously selected before start.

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

### Why .erg2 workouts downloaded from ErgDB terminate immediately?

This is a bug in v3.5, it is fixed but the fix is available only in v3.6 builds.

There are a couple of workarounds:
1) Save As the downloaded workout as .erg format
2) Download the .erg files from [www.ErgDB.org](www.ErgDB.org) website, there is a Web Chart available on CloudDB which allows to do this from GoldenCheetah and import automatically the downloaded workout.