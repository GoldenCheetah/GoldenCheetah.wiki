If you are having issues with crashes as startup it may help to disable embedding ```R``` or ```python```.

This is often due to running a version of GoldenCheetah which is not compatible with your installed version.

At startup, pass the following on the command line (or in the shortcut parameters on Windows).

* ```--no--R``` to disable embedded R
* ```--no-python``` to disable embedded Python

In addition, once you are up and running you can disable these permanently in preferences.