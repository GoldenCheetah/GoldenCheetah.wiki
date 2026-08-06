Preferences: Data Fields (Version 3.7)
***

_Select:_ [`Menu Bar`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_General_UI-Layout-and-terminology)` -> Tools -> Options...` to get to the `Options` Popup.

The `Data Fields` preferences cover five different areas:

* [Fields](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#fields) - here you define the list of additional fields available to either store additional activity data and to add/overwrite activity data.
* [Colour Keywords](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#Colour-keywords) - defines the rules, how your activities are **colored** in the `calendar`(s) and in the activities section of the `Activities` view.
* [Icons](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#icons) - manage icons and assign them to sports or subsports.
* [Defaults](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#defaults) - defines rules, how a field is filled in depending on the content in another field.
* [Processors & Automation](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#Processors--Automation) - allows the configuration of the `Fix/adjust/correct` tools build into GoldenCheetah and `Python Fix`.

## Fields

![Preferences - Datafields - Fields](https://github.com/user-attachments/assets/92a7d24a-91a2-4c8b-842b-3f8855dece81)

The data fields are structured by `Screen Tab`s which then appear on the `Activities` view in the `Details` and `Summary and Details` charts. Please do also read the description of the [`Data` Chart](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Activities#data).

* `Screen Tab` - groups the fields on different tabs 
* `Field` - **name of the field** - there are **2** cases to consider:
  * 1\. **Adding a Completely New Field**: Ensure the field name is unique and not already used elsewhere in GoldenCheetah.  
:bangbang: :memo: **Note**: For a completely new field, it is recommended to use only `0-9`, `a-z` or `A-Z` and `space` in the field name. Only those characters are recognized as part of a `field name` by the `Filter` tool in GoldenCheetah. If you use any other character e.g. `-` or a language specific character like `ä`, you will not be able to create any `Filter` queries for this new field.
  *  2\. **Make an Existing Field Editable**: You must use the exact and existing name in the `Screen Tab` (For the tab name, see [`Data` Chart](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Activities#data)) and make sure that you assign the correct `Field` name. Fields such as `Workout Code`, `Route`, `Equipment`, etc. are included in the default configuration for convenience, but they are not interpreted by GoldenCheetah, just stored to be used in filters, user metrics and displayed. 
* `Type` - technical type of a field - in case of existing GoldenCheetah fields, please use the correct field type (to understand the field types, please have a look at the standard examples GoldenCheetah is providing).
* `Values` - is a way to restrict and simplify the input into fields of type `Text` and `Short Text` - by adding a list of values, separated by `,` for a specific field, only those values can be entered into that particular field. A value of `*` indicates previous values for the same field will be used to autocomplete input.
* `Summary` - if checked, the concatenated contents of all checked fields is show in the `Trends view` -> `Chart Bar` -> `Calendar` 
also in the `Activities view` -> `Side Bar` -> `Activities Pane`.
* `Interval` - if checked, Metadata items can be defined for each interval rather the overall activity, this Checkbox has no effect on Metric or Special fields. Interval metadata fields are displayed on an `Interval` tab with a lap selector for user defined intervals in the `Data` chart. This is an experimental feature, no API (Formula/R/Python) is available to exploit interval metadata yet.
* `Expression` - Not currently implemented - see [Interval Metadata](https://github.com/GoldenCheetah/GoldenCheetah/commit/1dd7faa2762ca7edfc702f4f6c2491b00cd95ffa)
 
:memo: **Note**: You can use this to enter data for activities, where certain data was not captured at all, or to overwrite/correct certain values

## Colour Keywords

![Preferences - Datafields - ColourKeywords](https://github.com/user-attachments/assets/4fed4be5-c186-4a96-9995-cd8b8a37bf3c)

The section `Colour Keywords` defines which field / field content is used to determine the color shown for a activity in e.g. the calendar view.

* `Field` - you need to select ONE text field, which will contain the keywords relevant to set the colors - the drop-down list offers all Text, Short Text and Textbox field maintained under `Fields`.
* `Use for Background` - if checked, the color is not applied to the text, but to the text background (this provides a behavior similar to GoldenCheetah 3.0x).
* `Keyword` - this is the main keyword to determine the color - (which is set in field `Color`) - when comparing the keywords with your texts, Upper/Lower case writing is ignored (so `FTP` is treated equally to `ftp` or `fTp`).
* `Color` - is set using a `Color Chooser` dialog box which is opened by "mouse-click" on the color box.
* `Related Notes Words` - is useful, if you want more than one keyword to have the same color, instead of adding them one-by-one to the keyword list, you can just create one entry to define the color and enter all other keywords, separated by `,` into this field.

## Icons

(since Version 3.8)

<img width="1285" height="886" alt="DataFields-Icons" src="https://github.com/user-attachments/assets/7c3330a6-c0e0-459f-9590-606d2fe4c8d6" />

The left pane lists all configured sports and subsports along with their currently assigned icon, and the right pane shows all icons available to choose from.
 
To assign an icon, drag it from the right pane onto the sport or subsport it belongs to in the left pane. Dragging an icon from the left pane onto the trash unassigns it from that sport or subsport without deleting it, so it remains available in the right pane for reuse elsewhere. Dragging an icon from the right pane onto the trash removes it entirely. You can also add your own icons by dragging SVG files from another application straight onto the right pane.
 
Import and Export let you load and save whole icon packs as files, including the sport and subsport assignments. Download Default fetches a default set of icons, based on the Google Material Symbols, that isn't bundled with GoldenCheetah directly.

## Defaults

![Preferences - Datafields - Defaults](https://github.com/user-attachments/assets/eb28af50-6584-49d4-ab51-81028bc983a7)

The processing logic is: if `Field` is filled with `Value` (exact match), then `Linked Field` is filled with `Default Value`, provided `Linked Field` is not previously set. Default rules are applied on import and when metadata fields referenced by them are changed in Data chart.

## Processors & Automation

![Preferences - Datafields - Processing](https://github.com/user-attachments/assets/f49193c2-49a1-471b-abd9-866888af6851)

GoldenCheetah provides a number of fix/adjust/correct tools which are configured here. For further details, please read [Special Topics: Activity processing](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Activity-Processing)

Here you can also create and manage `Python Fixes`, provided you have enabled Python in [Preferences - General](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_General). For further details, please read  [Custom Data Processors in Python](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Custom-Data-Processors-in-Python)
***

BACK: [Preferences: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview) \
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)
