Menu Bar: Activity
***

![Activity Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/MenuBar_Activity.jpg)

Function related to activities:

* `Download from device...` [explained here](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_First-Steps_Download-or-import)
* `Import from file...` [explained here](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_First-Steps_Download-or-import#importing-from-a-file)
* `Manual activity entry...` - Opens a wizard to manually create an actual activity in Golden Cheetah. You can set a number of metrics and metadata. The stress figures can either be estimated or manually entered.
* `Plan activity...` - Opens a wizard to manually create a Planed activity in Golden Cheetah. You can select date and time set a number of target metrics and metadata, for Bike activities you can select a workout file from the Workout Library to be executed in Train view. Plan View has charts s.t. Calendar and Agenda to work with Planned Activities and you can use !isPlanned to filter out Planned Activities from any chart or perspective where you are interested only in Actual Activities. ___New in v3.8___

***

* `Export...` - Opens a dialog box to export the currently selected activity. You can choose the directory and the file format - _Note: The file formats are implemented to best knowledge - but since formats evolve or other software does different interpretation there is a risk, that exported files cannot be interpreted, even if the software claims to be able to read a particular format._
* `Batch export...` - In addition to "Export..." allows the selection of multiple files to be exported. The files listed for selection will be those currently displayed on Activities View left side bar, so you can narrow the list using search/filter before Batch export. Files are generated in the chosen format like above, in the selected folder with names including date and time for unique identification. **_In v3.6 this was extended to running a Data Processor on, or delete the selected activities and renamed as `Batch Processing`_**.

___Export Formats:___
1. `Export all data (*.csv)` format includes the following columns: `secs,cad,hr,km,kph,nm,watts,alt,lon,lat,headwind,slope,temp,interval,lrbalance,lte,rte,lps,rps,smo2,thb,o2hb,hhb`
1. `Export W' balance (*.csv)` format includes the following columns (watts are smoothed using a 25s SMA filter) : `secs,watts,w'bal`
1. All other formats correspond to supported import formats and they provide different subsets of available data. Full data, including XData and intervals, are included in `GoldenCheetah JSON (*.json)` format only.

***

* `Save activity` - does what is says. Important to know - metrics are only updated, once the activity is saved and only based on saved data. _Note: When closing GoldenCheetah, the system checks if are still any changed but unsaved activities and shows those in a dialog box - offering to save, discard or going back to GoldenCheetah._
* `Delete activity...` - deletes the activity after confirmation in a dialog popup. _Note: Any deleted activities are really deleted - GoldenCheetah does not provide an "un-delete" or "history" function here._
* `Split activity...` - opens the split activity wizard, which searches for breaks in an activity and then allows to split the activity into separate activities. (Useful when forgetting to stop recording.)
* `Combine activities...` - opens the combine activities wizard, which allows to merge two different files from the same activity into a single file. (Useful when having 2 different recordings - e.g from 2 devices and you want to merge the data into one activity).

***

* `Find intervals...` opens a dialog to find intervals in the current activity. The same functionality is also available from the [Side Bar: Intervals](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#intervals---find-intervals) view.



BACK: [Menu Bar: Functions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Functions)