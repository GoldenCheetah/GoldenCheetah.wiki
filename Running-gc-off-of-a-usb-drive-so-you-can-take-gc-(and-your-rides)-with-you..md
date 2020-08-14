* Install the GoldenCheetah to your USB drive, thumb drive, whatever.
* Right next to the GoldenCheetah executable on the USB Drive, create a folder called "Library" and inside that folder create another folder called "GoldenCheetah".
* Launch GC from the USB drive, create your cyclist from inside GC.
* Take the rider data and copy it to Library/GoldenCheetah/<CYCLISTNAME> (on the USB drive)
* Restart GC, the rides should be there

You can also keep Mac, Linux and Windows versions of the executable on the drive so you have a multi-platform solution.

Basically, GC first looks to see if `Library/GoldenCheetah` exists next to where the executable is. If it finds those series of folders, it loads the data from there. If not, it loads the data based on the OS.

This scheme can also be used to have multiple GoldenCheetah installs in the same computer with separate data and config on a dedicated folder, for example to test a development or snapshot version without messing with the main install.

