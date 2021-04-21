Preferences: Training (Version 3.6)
***

## Train Devices

![Preferences - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_options_devices.png)
***

_Click:_ `+` button [previous image] to open the 'Add Device Wizard'. 

### Add Device Wizard

When you use the Add Device Wizard, the first step will show a list of available options:

![Add Device Wizard - Select Device](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/77cf334f8a6282f529e427b2c47381af11220c9c/doc/wiki/AddDeviceWizard-SelectDevice.png)

Most are self-explicative but there are a couple with more options:

* ANT+ and FE-C includes support for a large number of ANT+ sensors (Power, Heart Rate, Speed, Cadence, SmO2 and Running Footpods) and generic support for FE-C enabled smart trainers plus specific support for Tacx Vortex Smart trainers. Both Garmin and Suunto ANT+ USB sticks are known to work with GoldenCheetah and USB extender cables are recommended to minimize interferences.
* Bluetooth 4.0 includes support for BTLE enabled sensors (Power, Heart Rate and Speed/Cadence) and it is available on macOS and Linux in v3.5, and Windows in v3.6. There is no support to control smart trainers via BTLE in v3.5, for v3.6 we currently have full capabilities control for the Wahoo Kickr (Core), load and gradient control using ANT+ over BTLE for TACX trainers including the Flow Smart, and Kurt Kinetic Smart Control.
* Robot may not be included in release builds.
***

### Adding ANT+ and FE-C devices
_Select:_ `ANT+ and FE-C` [previous image] to open 'Pair devices' window. You will need ANT+ dongle to be able to connect with ANT+ devices.

![Pair device - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_pair_device.png)

As you can see on image, if any devices are recognized/paired 'Status' will change to 'Paired' and 'ANT+ Id' will not be 'None' anymore. It will pair Heart rate monitors as well.

And if you are wearing HR monitor and/or start pedaling, you should see some numbers (HR, Speed, Cadence, etc.).

![Paired device data - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_pair_device_data.png)
***
_Click:_ `Next` [previous image] to go to next step, where you should setup Virtual Power in case your Trainer does NOT report Power data. If your Trainer DOES report Power data, you can skip it.

![Virtual Power - Power Curve - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_power_curve.png)
***
_Click:_ `Next` [previous image] to get to next/last step. Here you should add name for your trainer, especially if you have multiple trainers and/or will be using different protocols to connect to your trainer (Exp.: ANT+ or Bluetooth).

![Name your trainer and done - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_name_and_done.png)
***
### Adding Bluetooth devices
_Select:_ `Bluetooth 4.0` [2nd image from top] to pair Bluetooth devices. You need Bluetooth dongle or motherboard with Bluetooth to be able to connect with Bluetooth devices.
After you select `Bluetooth 4.0` it will open 'Bluetooth 4.0 Search' window. 

![Bluetooth device search - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_BT_search.png)
***
If your search is successful it will automatically open 'Pair Devices' window. It will not show any data for Heartrate and/or trainer (Speed, Cadence, etc.). As is stated in 'Status', it will auto detect it when you connect to Bluetooth device in Train view.

![Bluetooth pair devices - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_pair_BT.png)
***
_Click:_ `Next` [previous image] to go to next step, where you should setup Virtual Power in case your Trainer does NOT report Power data. If your Trainer DOES report Power data, you can skip it.

![Virtual Power - Power Curve - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_power_curve.png)
***
_Click:_ `Next` [previous image] to get to next/last step. Here you should add name for your trainer, especially if you have multiple trainers and/or will be using different protocols to connect to your trainer (Exp.: ANT+ or Bluetooth).

![Name your trainer and done - Train](https://github.com/kub3r4/GC_images_etc/blob/main/img/GC_device_BT_name_and_done.png)
***
Here you can find some extra info regarding adding/connecting devices: [https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-TRAIN](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-TRAIN)

Here you can find some info if you have problems connecting to ANT+ or Bluetooth devices: [https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting](https://github.com/GoldenCheetah/GoldenCheetah/wiki/ANT--and-BTLE-Troubleshooting)

## Preferences

## Remote Controls

## Virtual Bicycle Specifications

Allows to configure the parameters used in Train View simulation rides, for an explanation of the theoretical basis see [Exploiting the trainer capabilities to simulate the physics of a bicycle ride](https://github.com/GoldenCheetah/GoldenCheetah/wiki/Simulate_the_physics_of_bicycle_ride)


BACK: [Preferences: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview)
