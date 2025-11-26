You may experience "Permission denied" error messages on Linux when trying to access the USB device. This is because, under Linux, USB devices tend to have restricted access by default.

To rectify this you, on most distributions of Linux, the 'udev' daemon will monitor USB devices and adjust the permissions according to rules the user can define. So we need to create a udev rules file to ensure that when a Powertap USB cradle is plugged in the device is adjusted to have permissions that will allow normal users (not superusers) to access the device file.

To do this:

Create a file "_/etc/udev/rules/powertap.rules_" containing the following line:

`SYSFS{idVendor}=="0403", SYSFS{idProduct}=="6001", MODE="666", GROUP="plugdev"`

(Many thanks to Gary Smith for providing this information.)

If you have a Joule GPS/GPS+ device add the following line:

`SYSFS{idVendor}=="0403", SYSFS{idProduct}=="6015", MODE="666", GROUP="plugdev"`

(Thanks to Wink Saville for this information)

On a related note, if you're using the USB cradle (as opposed to the older, serial one), the FTDI driver sometimes
conflicts with the braille terminal in the default Ubuntu installation. Try unplugging the PT cradle
from the computer and uninstalling brltty: 
```
$ sudo apt-get remove brltty
```
Then plug the device back in and it should work.