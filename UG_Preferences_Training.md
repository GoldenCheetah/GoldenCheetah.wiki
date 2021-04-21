Preferences: Training (Version 3.6)
***

## Train Devices

![Preferences - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_options_devices.png)

_Click:_ `-` button to remove the selected device. 
_Click:_ `+` button to open the 'Add Device Wizard'. 


### Add Device Wizard

When you use the Add Device Wizard, the first step will show a list of available options:

![Add Device Wizard - Select Device](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/77cf334f8a6282f529e427b2c47381af11220c9c/doc/wiki/AddDeviceWizard-SelectDevice.png)

Most are self-explicative but there are a couple with more options:

* ANT+ and FE-C includes support for a large number of ANT+ sensors (Power, Heart Rate, Speed, Cadence, SmO2 and Running Footpods) and generic support for FE-C enabled smart trainers plus specific support for Tacx Vortex Smart trainers. Both Garmin and Suunto ANT+ USB sticks are known to work with GoldenCheetah and USB extender cables are recommended to minimize interferences.
* Bluetooth 4.0 includes support for BTLE enabled sensors (Power, Heart Rate and Speed/Cadence) and it is available on macOS and Linux in v3.5, and Windows in v3.6. There is no support to control smart trainers via BTLE in v3.5, for v3.6 we currently have full capabilities control for the Wahoo Kickr (Core), load and gradient control using ANT+ over BTLE for TACX trainers including the Flow Smart, and Kurt Kinetic Smart Control.
* Robot may not be included in release builds.
***

### Adding ANT+ and FE-C devices

![Pair device - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_pair_device.png)

As you can see on image, if any devices are recognized/paired 'Status' will change to 'Paired' and 'ANT+ Id' will not be 'None' anymore. It will pair Heart rate monitors as well.

And if you are wearing HR monitor and/or start pedaling, you should see some numbers (HR, Speed, Cadence, etc.).

![Paired device data - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_pair_device_data.png)
***

### Adding Bluetooth devices

In GoldenCheetah v3.5 BTLE sensor are supported only on macOS and Linux, while support for Windows 10 is being added in v3.6, but there is no explicit "pairing" step, the Add Device Wizard just informs the user which kind of sensors are supported (Power, Heart Rate, Speed/Cadence, Wahoo Kickr, Tacx Trainers using ANT+ over BLE, Kurt Kinetic Inride and SmartControl in v3.6) and will be used automatically when the created device is started to begin a training session, these sensor need to be active at that time, detection will be informed in Train bottom bar notifications panel, and the data will start to be displayed.

![Bluetooth 4.0 Sensors](https://github.com/GoldenCheetah/GoldenCheetah/blob/d881a2b3be87beae91347f02bb70a63ba12cf9ec/doc/wiki/AddDeviceWizardBT40Pair.png)

Any errors happening at device start time will be logged in the file goldencheetah.log, parallel to the athlete's folder on macOS and Linux, while starting GC with —debug command line parameter will display additional information to the launching console. See [ANT and BTLE Troubleshooting](https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting) for additional information.

_Click:_ `Next` [previous image] to go to next step, where you should setup Virtual Power in case your Trainer does NOT report Power data. If your Trainer DOES report Power data, you can skip it.

![Virtual Power - Power Curve - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_power_curve.png)
***
_Click:_ `Next` [previous image] to get to next/last step. Here you should add name for your trainer, especially if you have multiple trainers and/or will be using different protocols to connect to your trainer (Exp.: ANT+ or Bluetooth).

![Name your trainer and done - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_name_and_done.png)
***

Here you can find some extra info regarding adding/connecting devices: [https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-TRAIN](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-TRAIN)

Here you can find some info if you have problems connecting to ANT+ or Bluetooth devices: [https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting](https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting)

## Preferences

## Remote Controls

This tab allows to define mappings for the remote control supported commands.

There are a couple of hardware devices in this category s.t. the "O-Synce ANT+ remote" and Garmin Edge Ant+ Remote (for this one you just need to hold any 2 buttons for a few seconds to start the pairing process every time you start the ant+ in train view).

There is an Android App useful for phones with ANT+ support: https://github.com/dresco/ANTRemote

## Virtual Bicycle Specifications

Allows to configure the parameters used in Train View simulation rides, for an explanation of the theoretical basis see [Exploiting the trainer capabilities to simulate the physics of a bicycle ride](https://github.com/GoldenCheetah/GoldenCheetah/wiki/Simulate_the_physics_of_bicycle_ride)


BACK: [Preferences: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview)
