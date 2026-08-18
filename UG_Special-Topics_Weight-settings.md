Special Topics: Weight settings (Version 3.8)
***

Weight can be maintained in 3 ways:
* Every athlete is setup with a weight value - this is the fallback value used when no other weight measure be available. It can be found under [Preferences: Athlete](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Athlete)

* You can Manage Weight and other Body Measures in a time dependent way manually, download them from online services s.t. Withings and Tredict web sites automatically at startup, and import from CSV files. This is the recommended way also available to Add/Update Measures on the Daily View of the new Calendar chart for easy of access.

* The `Weight` field can be maintained for every activity. This is found under [`Scope Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)`->Activities->Data chart->Workout` tab - by default. If `Weight` is not listed then you will need to add this to the `Workout` tab - [How to add a Metric to the Details screen](https://github.com/GoldenCheetah/GoldenCheetah/wiki/FAQ-METRICS#how-do-i-add-a-metric-to-the-details-screen-so-i-can-override-it-). NB Ensure weight is defined as "Double". This is the old way maintained for backward compatibility.

To download Body Measurements from online sites the first step is to authorize via [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)`->Share->Add Account...->Measures->Service type`, where download can be enabled to happen automatically at startup or it can be performed manually via the menu option [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)`->Share->Get Measures...->Body` afterwards:

![Body Measurements Download](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/BodyMeasurementsDownload.png)

where you can select the data source and the date range and if you wish to merge with existing data or to discard them. The imported data is used to update the local measures database.

The local measures database can be managed via `Preferences->Athlete->`[`Measures`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Athlete#measures).

_Note on precedence: the weight from last entry previous to activity day in the local measures database is used, if there are none, then the activity specific value is used if present, and if that is not available we then fall back to the default value for the athlete. The weight from the local measures database and weight from the activity can both be plotted separately in the 'Metric Trends' chart(s) of 'Trends' view._

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)