Preferences: Athlete: Training Zones (Version3.7)
***

_Select:_ [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology) `->Athlete-> Settings...->Zones`. Athletes Settings is taken from the currently selected athlete.

Setting up the training zones for `Power`, `Heartrate` and `Pace` is done a a very similar way. Therefore here only the setup for `Power` is described in details - and for `Heartrate` and `Pace` just the small differences are outlined.

:memo: **Note**: To make sure that all data is correctly assigned to a specific Zone, start your Zones always with "Zero/0". Otherwise any data record who does not "find" a Zone will be added to the highest available Zone - giving wrong results. The start value is included in each zone, which extends up to, but does not include, the start of the next zone.

:memo: **Note**: Please make sure that you have valid Zone definition available for any point in time (activity date) for which you have uploaded activities into GoldenCheetah. Recommendation is to start you first Zone definition (Power, Heartrate, Pace) with your oldest training activity - or even go some further date back in case you want to add more activities in the past. Why? The Zone definitions are master data for GoldenCheetah - the definitions are not transferred into the activity files - giving you the freedom to adjust in the past - with direct effect on the respective activities in the affected period.

The drop-down list at the center top allows to select the sport to which the zones apply, in v3.6 the sport list for `Power` and `Heart rate zones` is obtained from the values of Sport data field and can be edited in `Preferences >` [`Data Fields`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data%20Fields#fields), if you don’t define zones for a sport `Bike` zones are used by default. For `Pace zones` `swim` and `run` are the only options.

![Athlete - Power - Overview](https://github.com/user-attachments/assets/abe5fa87-e9b3-49bb-8dd5-69678c345377)

## Power Zones

### Create New (for Power):

GoldenCheetah offers two methods for entering your individual power values: `Manual` and `Semi-Automatic`. These values form the basis for calculating your power zones.

* `Manual`:
    Here, you enter power values that you have determined based on external tests (e.g., a professional power diagnostics assessment or Lactate-Based Testing or Ramp Test). You can access the dialog window by clicking the `+` button under the `Zones Header`. In the dialog window you can enter your power values.

* `Semi-Automatic` **(Model-Based):**
    With this method, your power values are estimated based on a selected physiological model. For accurate estimations, each model requires specific maximal efforts from your training data. Using the `Review...` button, you can compare manually entered values with the model's estimations and, if necessary, adopt the model values. Information on the different models can be found here: [Critical Mean Maximal - Model options](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends/#critical-mean-maximal---model-options)
![Athlete - Semi-Automatic](https://github.com/user-attachments/assets/cfccaf21-3887-42da-ac83-b827b4b6274c)

    * `Model Fit` **(Model Fit Indicator):**
        This column provides visual feedback on the quality of the value determination:
        * :black_square_button: symbol: The current values can be compared with the model estimations using the `Review...` button.
        * :ballot_box_with_check: symbol: The displayed values have been adopted from the selected model.
        * :black_square_button: :clock130: symbol: The manually entered value lies outside the last model estimation and may be outdated. It is recommended to re-evaluate the model with current performance tests.
    * :information_source: symbol: shows tool tips. Move the mouse over the symbol to display the tips.

* `Start Date` - Each set of training zones is defined with a specific `Start Date` - as we assume your zones change over time. 

* `Critical Power` - This is your CP - computed using the Scherer/Monod protocol using 3 and 20 minutes. A second threshold which is commonly used in power metrics is FTP (Functional threshold power). In GoldenCheetah all metrics (whether they are in theory defined based on CP, or on FTP) are computed using the value defined in the `Critical Power` field. So depending on which metrics you want to use, you need to set this field accordingly (either CP or FTP). In all UI texts in GoldenCheetah the value is referenced as `CP` or `Critical Power`. You need to consider which concept/value you have used, if you compare metrics computed by GoldenCheetah to metrics calculated by other tools.

* `AeTP` - the Aerobic Threshold Power, also know as power at `LT1` or `VT1` in the literature. It is used to delimitate Polarized Zones I and II on histogram charts, on [Overview Zones Tile](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#overview-zones-tile) and Time in Polarized Zones metrics  with sample charts using them in: `Scope bar -> trend view -> `[`Library chart`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts).<br> The user can set it to an estimate from lab or field test, or left them unset (value 0) so they default to 85% of CP. It can be used in formulas via: `config(aetp)`.

* `W'`: (spoken W Prime) is (very simplified) the work you can deliver above CP (in Joules/kJ). It's important to be set and is also part of the CP and W' Estimator. [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)` -> tools -> `[`CP and W' Estimator...`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Tools). There are some more metrics related to it e.g. `Minimum W'bal` and `Maximum W` match.

* `'+' or 'Add'` button: Depending on your operating system, you will see either +/- buttons or Add/Delete buttons on the screen. `+` or `Add` is used to create a new set of zones using the data you entered in the `Create New` section of the screen. Newly added data sets appear in the `Zones Header` section. And if you select a line in the `Zones Header` section, the `Zones Details` section shows the different Zones for this line.

* `'-' or 'Delete'` button: The `-` or `Delete` button removes the entry marked in the `Zones Header` section from your defined zones. 

:memo: **Note**: Any changes of the data are only stored if you press `Save`. The system does not check on pending changes if you leave the dialog box with `Close`, but will just discard whatever you have changed.

The dialog box itself has two tabs available, named `Critical Power` and `Default`. It's important to understand the concept of `Default` as this can save you a lot of time when maintaining and changing zones.

### Zones/Default Tab

Before proceeding to the `Zones Details` and editing them, it's very valuable and time saving to understand the purpose of the `Default` tab.

![Athlete - Power - Default](https://github.com/user-attachments/assets/c4f7126b-2d26-4757-8287-e7ff2362e66e)

For `Power` the `Default` tab lists the common Power Zones Z1 to Z7 with 
* `Short` - text code
* `Long` - descriptive text
* `Percent of CP` - percentage value.

This default is used as basis for any new zones you create on the `Critical Power` tab and to configure zones in charts. That means, if you want to have your zones created differently for all your zone entries in future and be reflected on charts, the `Default` settings are the place to do these changes first and once.

At the lower/right corner of the screen, you also find the `+/-` or `Add/Delete` buttons. With those you can add new zones to your default, or you can remove zones. (Please observe: Maximum number of zones supported is 10). And you can also change both the `Short` and `Long` texts for a zone. This is done by moving the mouse cursor over the text to be changed and `click` on the text. In case the line of the text you want to change was not active, the first click makes the line active, and a second click opens the text field for input.

:memo: **Note**: Any changes of the default settings are automatically applied to all actual zones records, which are listed in the `Zones Header` section, as long as you have not done any specific changes to that zone record in the `Zones details` section. Zone records which have individual changes are display in `Bold`.

### Zones Header

The `Zones Header` section shows the zone records you have created sorted by `From Date`. When adding, the detailed zones are created based on the definition configured in the `Default` tab. In case you have changed any of the zone data in the `Zone detail` section, the text for this record will be displayed in `Bold` characters, and when selection such a record in the `Zone Header` section an additional button `Def` appears. By using this button you can reset the settings to `Default`. 

![Athlete - Power - Def](https://github.com/user-attachments/assets/169fcd88-f664-4c5c-896e-e3f03b848975)

### Zones Details

The `Zones Details` work very similar to the `Default` tab. You can change `Short` and `Long` text, you can add or remove zones and you can define the zone value. Difference here is that the value is not defined as `Percent of CP` but as absolute `Watts`.

If you edit anything in `Zones Details` the zone record will immediately change to `Bold` display to make you aware (of changing from Default to a specific setting).

## Heartrate Zones

The difference in zone creation for heart rate are quite small since the UI is mainly the same as for power. 

### Create New (for heartrate):

![Athlete - HR - Overview](https://github.com/user-attachments/assets/b3fd68b9-ba82-4eb0-9f9d-39273e7500c3)

* `From Date` - each set of training zones is defined with a specific `From Date` - as we assume your zones change over time. 

* `Lactate Threshold` - the lactate threshold heart rate (LTHR), anaerobic threshold (AT), LT2 or VT2 is the exercise intensity at which lactate (more specifically, lactic acid) starts to accumulate in the blood stream. The value entered here is (similar to CP for power) important for GoldenCheetah's metrics calculations. (As it e.g. sets the border between aerobic and anaerobic exercises.)

* `Aerobic Threshold` - the Aerobic Threshold Heart Rate, also know as heart rate at `LT1` or `VT1` in the literature. It is used to delimitate Polarized Zones I and II on histogram charts, on [Overview Zones Tile](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#overview-zones-tile) and Time in Polarized Zones metrics  with sample charts using them in: `Scope bar -> trend view -> `[`Library chart`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts).<br> The user can set it to an estimate from lab or field test, or left them unset (value 0) so they default to 90% of LTHR. It can be used in formulas via: `config(aethr)`.

* `Rest HR` - heart rate when resting

* `Max HR` - maximum heart rate

### Zones Details / Default Tab

Zones can be added, removed, renamed in same way as `Power`. 

Input fields are:

* `Default Tab` - percent of LT (Lactate threshold heartrate)
* `Default Tab` - Trimp k
* `Zones Details` - from BPM (Heartrate)
* `Zones Details` - Trimp k

## Pace Zones (from v3.2 on)

* Pace Zones allow the definition of Zones for Swim and Run in GoldenCheetah. Zones are calculated based on percentages of Critical Velocity and displayed in min/mile or min/km according to preferences.

![Athlete - Pace Zones - Overview](https://github.com/user-attachments/assets/a4d2cdae-62b4-47bc-b1f0-cb9978588abd)

* `Aerobic Threshold` - the Aerobic Threshold Velocity, also know as velocity at `LT1` or `VT1` in the literature. It is used to delimitate Polarized Zones I and II on histogram charts, on [Overview Zones Tile](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#overview-zones-tile) and Time in Polarized Zones metrics  with sample charts using them in: `Scope bar -> trend view -> `[`Library chart`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts).<br> The user can set it to an estimate from lab or field test, or left them unset (value 0) so they default to 90% of CV. It can be used in formulas via: `config(aetv)`.

***

Back: [Preferences: Athlete](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Athlete)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)
