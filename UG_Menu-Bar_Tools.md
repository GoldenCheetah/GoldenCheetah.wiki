Menu Bar: Tools (Version 3.3)
***

![Tools Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/MenuBar_Tools.jpg)

The tools menu contains functions which either manipulate activities or relate to additional features GoldenCheetah is providing.

* `Options...` - only on Linux and Windows this opens the preferences pane. Since it is an application on it's own it will remain open, even when you have closed the main window. [Preferences Details](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview)
* `CP and W' Estimator...` - opens a dialog to estimate your CP and W' based on a short and long power best. If 3 minutes and 20 minutes best are used the result aligns with Monod/Scherer algorithm. Other algorithms which are also available in GoldenCheetah are not supported by the Estimator now. 
* `VDOT and T-Pace' Calculator...` - open a dialog to calculate your VDOT and T-Pace. 
* `Air Density (Rho) Estimator..`. opens a tool for estimation Air Density based upon temperature and air pressure at the altitude of the test site. This is useful when working with Aerolab. If you only have barometric pressure standardized at mean sea level, it needs to be altitude adjusted to get station pressure, for example using https://www.weather.gov/epz/wxcalc_stationpressure


***

* `Get Withings Data...` - downloads all measure from your Withings weight scale. You need to configure your user id and public key in the [Preferences: Passwords](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Upload_Download-to_from-external-web-sites) section for this to work.

***
* `Create a new workout...` - opens a workout wizard to create a new "Train" view workout. 
* `Download workouts from ErgDB...` - opens a dialog to select and download "Train" view workouts from the internet ErgDB web-site.
* `Import Workouts, Videos or VideoSyncs ...` - opens a file dialog to select and import Workouts, Videos or VideoSyncs into your "Train" workout library. Videos are not copied, just referenced.
* `Scan disk for Workouts, Videos and VideoSyncs...` opens a file dialog to scan directories for Workouts, Videos and VideoSyncs, and reference them into your "Train" workout library.

***

* `Create Heat Map` - create a HTML showing a heat map of the selected activities on a map - the HTML is created for use outside GoldenCheetah under the name "HeatMap.htm" - the folder can be chosen in the creation dialog box.
* `Export Metrics as .CSV` - exports the available metrics data for all activities as .CSV file for external processing

***

* `Find intervals...` - opens a dialog to find intervals in the current activity. The same functionality is also available from the "Side Bar: Intervals" view. 

BACK: [Menu Bar:Functions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Functions)