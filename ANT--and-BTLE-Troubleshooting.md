### Troubleshooting TacX Device FE-C connection

If you TacX trainer FE-C is not working as expected trying turning off bluetooth on your phone/ipad/other controller device. i.e. your phone connected to the trainer via bluetooth will stop the trainer from connecting via ANT+ to GC.  

NOTE: The trainer may not appear under the list of connected Bluetooth devices on your phone or tablet, but the connection may still be interfering. To ensure there is no conflict, turn bluetooth on your device off entirely when training.

### Accessing the Garmin USB stick on Linux

When using Garmin USB2 sticks on Linux the udev rules that control access to the USB devices tend to mount the Garmin stick with permissions that restrict access to normal users.

To change the way permissions are granted you need to configure udev with a rules file.

On UBUNTU and other Debian based distros this is achieved by writing a rules file and placing it in /etc/udev/rules.d.

Create a file containing the text below called 52-garmin-usb.rules and copy it into /etc/udev/rules.d for the
Garmin stick to be accessable from GoldenCheetah when run as a normal (not root) user.

```
# Garmin ANT+ - USB1
ATTRS{idVendor}=="0fcf", ATTRS{idProduct}=="1004", MODE="0666"
# Garmin ANT+ - USB2
ATTRS{idVendor}=="0fcf", ATTRS{idProduct}=="1008", MODE="0666"
# hLine USB2 ANT2
ATTRS{idVendor}=="0fcf", ATTRS{idProduct}=="1009", MODE="0666"
```

### Train Mode FE-C speed and power spikes

When connecting your smart trainer to GC you should only connect the FE-C channel. No need to select Power and Speed as your trainer already sends this data on the FE-C channel for GoldenCheetah to read.


### BTLE sensors not working on Linux

Some Linux distributions require the cap_net_admin capability for GoldenCheetah to be able to discover and use BTLE sensors, this error is reported on goldencheetah.log when the BTLE device is started in Train mode and can be fixed with the following command:

`sudo setcap cap_net_admin+eip GoldenCheetah_v3.5_amd64_Linux.AppImage`
