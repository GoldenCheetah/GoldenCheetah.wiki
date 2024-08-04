Menu Bar: Tools (Version 3.6)
***

![Tools Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/MenuBar_Tools.jpg)

The tools menu contains functions which either manipulate activities or relate to additional features GoldenCheetah is providing.


* `CP and W' Estimator...` - opens a dialog to estimate your `CP` and `W'` based on a short and long power best. If 3 minutes and 20 minutes best are used the result aligns with Monod/Scherer algorithm. Other algorithms which are also available in GoldenCheetah are not supported by the Estimator now. 
* `CP and W' Solver...` - This is a tool for exploring rides and training status.<br> 
   Set `Exhaustion Points` for the activities you want to explore. To set `Exhaustion points`, see [Exhaustion points](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Activities#exhaustion-points). <br>
   Once you have set your `Exhaustion points`, you can open the `solver`.<br>
   On the left side you can see the activities where you have set the `Exhaustion points`. <br>
   `CP`, `W'` and `R` are the values you enter in the model. <br> 
   `R` indicates the depletion state. `1` is fresh.<br> 
   Click on `Solver` to start the process.<br> 
   See the [video](https://vimeo.com/160627324) for more information.


* `Air Density (Rho) Estimator..` - opens a tool for estimation Air Density based upon temperature and air pressure at the altitude of the test site. This is useful when working with Aerolab. If you only have barometric pressure standardized at mean sea level, it needs to be altitude adjusted to get station pressure, for example using https://www.weather.gov/epz/wxcalc_stationpressure
* `VDOT and T-Pace' Calculator...` - open a dialog to calculate your VDOT and T-Pace.



***
* `Create a new workout...` - opens a workout wizard to create a new `Train` view workout. 
* `Download workouts from TrainerDay...` - opens a dialog to select and download `Train` view workouts from the internet [TrainerDay](https://trainerday.com/) web-site, previously known as ErgDB. New in v3.7 is the ability to query workouts using name (string), duration (h:m-h:m), and dominantzone (tempo, threshold, endurance, test, vo2max, anaerobic, recovery).
* `Download workouts from Today's Plan...` - opens a dialog to select and download `Train` view workouts from the internet Today's Plan web-site. You need a Today's Plan premium account. This option was removed in v3.7 due to Today’s Plan shutdown.
* `Import Workouts, Videos or VideoSyncs ...` - opens a file dialog to select and import Workouts, Videos or VideoSyncs into your `Train` workout library. Videos are not copied, just referenced.
* `Scan disk for Workouts, Videos and VideoSyncs...` opens a file dialog to scan directories for Workouts, Videos and VideoSyncs, and reference them into your `Train` workout library.
* `Create Heat Map` - create a HTML showing a heat map of the selected activities on a map - the HTML is created for use outside GoldenCheetah under the name `HeatMap.htm` - the folder can be chosen in the creation dialog box.
* `Export Metrics as .CSV` - exports the available metrics data for all activities as .CSV file for external processing

***
* `Cloud Status...` - Check the CloudDB, if there are problems.
* `Cloud Contributuons...` - Here you can maintain your charts and metrics that you have shared with others via CloudDB. 

***


* `Options...` - only on Linux and Windows this opens the preferences pane. Since it is an application on it's own it will remain open, even when you have closed the main window. [Preferences Details](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview) 

BACK: [Menu Bar:Functions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Functions)