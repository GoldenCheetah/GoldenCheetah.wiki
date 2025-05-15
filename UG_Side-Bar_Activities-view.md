Side Bar: Activities view (Version 3.7)
***

![SideBar General](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities.JPG)

The `Side Bar` for the `Activities` view offers three different panes - as illustrated above.

* [Calendar](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#calendar)
* [Activities](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#activities)
* [Intervals](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#intervals)

***

## Calendar

The calendar allows to select the activity you want to investigate by **clicking on it**, as well as monthly **scrolling** through your data. Days for which activities exist, are colored following the preferences `Options->Data Fields->Notes Keywords` color rules. Option for [Notes Keywords here](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#notes-keywords)

## Activities

The activities pane shows all activities which have been uploaded to GoldenCheetah for the specific athlete. It offers multiple functions to sort, group - and also functions which your can also reach through `Menu Bar` functions.

Each activity is represented by 2 lines: the first one with the columns explained below and the second one formed by the the concatenated contents of all data fields with the `Summary` setting checked in [Data Fields settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#fields), the second line will not be present if no data field has this property set.

Activities can be reordered clicking on a column header, a subsequent click in the same column header allows to reverse the order.

### Activities - main functions

![Activities - menu](https://github.com/user-attachments/assets/83cd7ca0-9b2f-470e-bf9e-f4482209f3f6)

* `Delete Activity` - same like `Menu Bar->Activity->Delete Activity...`
* `Split Activity` -  same like `Menu Bar->Activity->Split Activity...`
* `Upload Activity to Calendar` - same like `Menu Bar->Tools->Upload Activity to Calendar`
* `Find Intervals...` - opens a dialog box with criteria to find intervals for a activity (details below [Intervals - find intervals](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#intervals---find-intervals) )
***
* `Show Column Chooser` - opens a screen which contains all available fields for a activity. You can "drag&drop" the fields to the column header of the `Activities` pane to add additional columns here (For details see [Activities - column header](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view/#activities---column-header))
* `Scroll to current Activity`: Jumps to the currently selected activity if not visible in the `Activities` pane.
* `Group By -> <List of visible column>` - you can group your activities by each of the fields - depending on the field type different grouping logic is implemented to produce useful groupings results (just try it out). Grouping is supported for one field at a time - when you have grouped, you need to **ungroup** first before choosing a different field. The `Do Not Show In Groups` is at the same menu position like grouping.
* `Expand All` - if you have collapsed the activities within a single group or by using `Collapse All` - this function makes them all visible again
* `Collapse All` - this function hides all activities for the different groups and you will only see the group headers
* `Reset to default` - this action restores default configuration for the activities pane.

:memo: **Note**: You can also collapse and expand the activities for a single group, by **mouse double-click** in the group header.

### Activities - column header

![Activities - columns](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities-Activities_Columns.jpg)

When you open the context menu on the column header of the `Activities` pane, you have three options:

* `Remove Column` - does what it says - removes the selected column from the activities pane
* `Show in groups` - does the same like `Group By->....` as explained above for selected column 
* `Column Chooser` - opens a dialog box which contains all available fields for a activity. You can **drag&drop** the fields to the column header of the `Activities` pane to add additional columns here. Any new column added always appears as most left column on the activities pane. You can also re-order and resize the columns.

![Activities - add columns](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities_Columns_Add_Column.gif)

Here the re-ordering and resizing in more detail:

![Activities - move/resize columns](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities_Columns_Move_Resize.gif)

## Intervals

Depending which source data format you are using, you might or might not have intervals pre-defined for your activity(s) after importing/uploading. (E.g. for Garmin - .FIT the Laps created in a activity are created as `Intervals` in GoldenCheetah).

![Intervals - Overview](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities-Intervals_Overview.jpg)

The interval pane has two areas - the list of intervals and the interval data. The fields shown in the data section are defined in your preferences `Options -> Metrics -> Favourites`. see [Preferences Metrics](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Metrics)

![Intervals - Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities-Intervals_Menu.jpg)

The intervals menu offers the following functions:

* `Find Intervals...` - explained in the separate section below
* `Sort Intervals` - sorts the intervals `by starting time`
***
* `Zoom to interval / Zoom out` - shows the interval in detail and the full activity in the `Main View` - `Activity` chart

![SideBar_Activities_Intervals_Zoom](https://github.com/user-attachments/assets/dfb6627d-bbf0-451f-9a34-f1410bcd8787)

* `Edit Interval` - opens a dialog to edit interval details:

![Intervals - Edit](https://github.com/user-attachments/assets/3525cee0-25f3-4a22-97fa-0cd4231320b6)

* `Delete Interval` - removes the selected interval from the activity

:memo: **Note**: The interval list allows **multi-selection** by using `SHIFT+Mouse-Click` or `CRTL+Mouse-Click`(on Windows 7 - other OS might use different keys for that). If you have selected multiple intervals some functions are applied to all intervals, E.g. `Delete selected intervals` deletes ALL marked intervals, and `Rename selected intervals` opens a dialog box to edit the base name for the interval group.

#### New in v3.4:

* `Create a Route Segment` on the context menu will enable tracking of this segment if GPS coordinates are available; so when you drag and drop it to the compare pane all other instances of the same course, in the same or other activities, will be automatically available for comparisons.

#### New in v3.5:

Two new options are available in Edit Interval: `Color Selection` and `Performance Test`, both properties are used in some standard charts, s.t. Activity, CP and Banister; and they are available for custom charts in R or Python.

The Performance Test checkbox can also be activated using the context menu:
* `Mark as a Performance Test` on User intervals is equivalent to use Edit Interval checkbox.
* `Create Performance Test` on automatically detected intervals creates a new User interval marked as a Performance Test from the selected one.

### Intervals - find intervals

There are multiple way to define intervals - one is to just mark the in the `Main View` - `Activity` chart with a **mouse-drag** - which then automatically creates an interval in the list (with a pre-defined name.)

The other way is to search for specific data to be analysed as intervals. The rules for finding intervals this way are configured in the `Find Intervals...` dialog:

![Intervals - Edit](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Activities-Intervals_Find.jpg)

Since this dialog is mostly self-explanatory just a view details here:

* Choose a method first - `Peak Power` or `Ascent` or `W'(Energy)` or `Time/Distance`
* Enter the search criteria (which is different per method)
* Press `Find` to fill the `Results` list
* Edit the `Results` list by deselecting those entries you do NOT want to be added to your activity as an `Interval`
* Press `Add to Activity`

And you will have set of new intervals (based on your criteria) available.

:memo: **Note**: Interval information is stored with your activity data. So you need to save your activity if you want to keep you intervals.

#### New in v3.5:

Additional options to search for intervals:
* `Heart Rate` - similar to Peak Power, but using the HR channel.
* `Peak Speed` - similar to Peak Power, but using the speed channel, it may differ from average speed, which is computed from distance and time.
* `Peak Pace` - similar to Peak Power, but using the speed channel in pace units, it may differ from average pace, which is computed from time and distance.
***

## Performance Tests

### General

* `Performance tests` can be used to mark the maximum effort in a activity.
* All Interval types can be set as `Performance tests` . The marked `Performance tests` always appears under `USER`.
* In the [Critical Mean Maximal Chart](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#critical-mean-maximal) can set `Performance Tests` under `Model` at `Data to fit` if `Model` is set to `3 parameters`. 
* There are also filter options for `Performance Tests`. [Search Filter](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter#performance-tests)
* How to work with Chart and `Performance Tests`. [Formula Syntax and Expressions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#working-with-performance-tests)

### Mark Interval as Performance Tests
Right-click on the interval name to open a pop-up menu. Select `Mark as a performance test` from the menu to mark the interval.

![Activities - columns](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Performance_Tests_Set.png)

After saving, the interval name is displayed in bold.
If the interval name is not bold, the interval is not yet saved and would be lost if GoldenCheetah is closed without saving.

To change the performance test, right-click on the interval name and select `Edit interval` from the pop-up menu.
![Activities - columns](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Performance_Tests_Edit.png)
***

BACK: [Side Bar: General](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_General-handling) \
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)