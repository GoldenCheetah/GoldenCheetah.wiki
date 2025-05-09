Side Bar: Training View (Version 3.7)
***
![SideBar Training](https://github.com/user-attachments/assets/71f82898-b8b0-4c3e-819a-ff2e0abb0123)

The `Side Bar` for the `Train` view offers five different panes - as illustrated below.
Each pane can be shown/hidden independently using the 5 little icons at the bottom.

* [Devices](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#devices)
* [Workouts](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#workouts)
* [Workout Info](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#workout-info)
* [Media](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#media)
* [VideoSync](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#videosync)

***
## Workouts filtering

**New in v3.7**
![Training Filter](https://github.com/user-attachments/assets/d22f26af-5a9b-489d-88ec-400df46bfe01)

To find workouts matching your current requirements, they can be filtered using the search field at the top right in GoldenCheetah. The Workouts list as you type.
The general syntax is: `KEYWORD RANGE, KEYWORD RANGE, ...`, AND linking each entry. All input is case insensitive. The keywords are proposed by the built-in autocompletion.

For range you can give either
* simple values (e.g. `rating 2`; not supported by all keywords; including a tolerance for some keywords)
* closed intervals: a..b (e.g. `rating 2..4`)
* open intervals:
  * a.. (e.g. `rating 2..`)
  * ..a (e.g. `rating ..4`)

The description, title, type (erg, slp, code) and tags can be searched using the "fulltext search", i.e. not giving a keyword:
Multiple words are linked OR: `less intense` returns all workouts containing the words `less` or `intense` in title, description or tags.
If you want to AND link the words, separate them with a comma: `less, intense` returns workouts containing both of these words in title, description or tags.

### Available keywords

ERG Mode and Slope Mode keywords can be combined in one query, however as the two types don't have any overlap this will always give zero results.
The tables below describe the available keywords and their supported value formats.

| Value Format | Examples |
| ------------ | ------- |
| Number | 1 / 2 / 3 / 100 |
| Float | 1.0 / 0.85 / 3.14 |
| Duration | 10 / 0:10 / 90 / 1:30 |
| Long Duration | 10d / 2w / 3m / 1y |
| Zone | z1 / z4 |
| Percent | 10% / 33% |

##### Common keywords

| Keyword | Value Format | Simple Value Tolerance | Description |
| ------- | ------------ | ---------------------- | ----------- |
| `rating` | Number | *Exact match* | User rating of the workout |
| `lastrun` | Long Duration | *Simple Value not supported* | Last execution of the workout (stop button pressed) |
| `created` | Long Duration | *Simple Value not supported* | Addition of the workout |

##### ERG Mode only keywords

| Keyword | Value Format | Simple Value Tolerance | Description |
| ------- | ------------ | ---------------------- | ----------- |
| `duration` | Duration | +- 5 minutes | Duration of the workout |
| `dominantzone` | Zone | *Exact match* | Estimated dominant zone of the workout |
| `stress` | Number | *Exact match* | BikeStress |
| `intensity` | Float | +- 0.05 | Intensity |
| `variability` | Float | +- 0.05 | Variability |
| `isopower` | Number | +- 5 Watts | IsoPower of the workout |
| `ri` | Float | +-0.05 | Relative Intensity |
| `bikescore` | Float | +- 0.05 | BikeScore |
| `svi` | Float | +- 0.05 | Skiba Variability Index |
| `xpower` | Float | +- 0.05 | XPower of the workout |
| `minpower` | Number | *Exact match* | Minimum power of the workout |
| `maxpower` | Number | *Exact match* | Maximum power of the workout |
| `power` | Number | *Simple Value not supported* | Shortcut to filter for minimum and maximum power of the workout |
| `avgpower` | Number | +- 5 Watts | Average power of the workout |
| `z1` .. `z10` | Duration / Percent | *Exact match* | Filter for the overall duration within the given powerzone (by default only 7 zones are configured in Golden Cheetah) |

##### Slope Mode only keywords

| Keyword | Value Format | Simple Value Tolerance | Description |
| ------- | ------------ | ---------------------- | ----------- |
| `distance` | Number | +- 5 | Distance in kilometers |
| `elevation` | Number | +- 5 | Elevation gain in meters |
| `grade` | Percent | +- 5 | Average elevation grade |

#### Examples

| Filter | Description |
| ------ | ----------- |
| `duration 1:00..1:15, variability 1.04..1.08, dominantzone z3..z4, rating 4..` | Your favorite (rating 4+) sweetspot like workouts |
| `duration 1:15..1:20, tough, intervals` | Workouts between 1:15 and 1:20, having both words in either the title, description or tag (not necessarily both words in the same field) |
| `duration 1:15..1:20, tough intervals` | Workouts between 1:15 and 1:20, having one of the words in either the title, description or tag (not necessarily both words in the same field) |


### Access to the Management Tools

To access the management tools, click the `☰` button located in the `search bar`. This will open a menu with the following options:

* `Select Tags...`:
    Tags that have been added via the `Workout Info` pane can be used here to search for workouts.
    * Selecting `Select Tags...` will open a dialog window.
    * At the top of the dialog, you can search for specific tags.
    * Several tags can be selected simultaneously in the list. They are inserted into the search bar as an **OR** query.
    * `Match all selected tags`: Inserts the selected tags as an **AND** query in the search bar.

* `Manage Filters...`:
    Here, you can manage your saved search filters:
    * `Execute`: Runs the currently selected filter.
    * `Update`: If a filter is entered in the search bar, it can be accepted by clicking on `Update` to override the selected filter.
    * `+` Symbol: Adds a new, empty filter to the list.
    * `-` Symbol: Deletes the currently selected filter.

* `Add Filter...`: This button adds the current content of the search bar as a new filter to the `Manage Filters...` list.
***

## Devices

In the Devices pane, you can select the device to use, typically a smart trainer, for the training session. The menu, at the right of the `Devices` title, allows to add a device (refer [UG_Preferences_Training](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Training)), or to remove the currently selected device from the list.

![btDevice1](https://github.com/GoldenCheetah/GoldenCheetah/assets/117334/f397a783-e06f-4827-8c8f-d29b680a4d5c)

## Workouts
The Workouts pane displays your imported workout files, allowing you to select the specific workout you want to use for your training session. A workout specifies the intensity (power or gradient) as a function of either time or distance. 

![SideBar Workouts](https://github.com/user-attachments/assets/cdc04793-0073-4b74-b01a-5a0f548e0892)

**Types of Workouts:**

* **Time-Based Workouts:** Commonly used for structured training intervals. For example, a workout might specify "10 minutes at 300W, followed by 5 minutes at 200W."
* **Distance-Based Workouts:** Often used to simulate outdoor rides. For instance, a workout could include "10km of flat road, then a 5km climb at a 6% gradient, and a 6km descent at a -5% gradient."

**Manual Modes:**
* `Manual Erg Mode`: This special option isn't linked to a file. Instead, it allows you to manually set your target power in real-time using the [Intensity Adjustments and Workout Control](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Workout-Control_General) pane.
* `Manual Slope Mode`: Similar to `Manual Erg Mode`, this option lets you manually set your target intensity as a slope percentage.

**Erg Mode and Smart Trainer Control:**
When using Erg mode, GoldenCheetah can directly control your smart trainer if it supports the ergometer (FE-C) protocol. If you prefer to control the resistance yourself, you can set up your smart trainer as a regular ANT+ power meter (instead of FE-C) and use a separate app or bike computer to adjust resistance.

**Slope Mode and Altitude:**
In slope mode, when a workout file is used, the altitude may be provided in the file (e.g. in GPS files, with the .gpx extension). Otherwise, the `relative altitude` is computed from the accumulated elevation due to the slope. The altitude affects the air density, and this may be taken into account for computing the training device resistance. If you skip (forward or backward) a section of the workout, the altitude is updated to reflect the new location. If you subsequently use this activity data to compute the elevation gain, from the altitude changes, this will include the jumps due to the skips, which should not count as elevation gain workout. In `Manual Slope Mode`, skipping does not update the altitude.

**Managing Your Workouts:**

The `☰` button located to the right of the `Workouts` pane provides several options for managing your workout files:
* `Import Workout from File`: Manually select and add a specific workout file to the list.
* `Get Workouts from TrainerDay`: Download workouts from TrainerDay.
  * `Query workouts`: You can search for workouts according to specific criteria. Available filters are `duration`, `dominantzone` and `title`. The syntax is equal to [workouts-filtering](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view/#workouts-filtering-from-v37-on). \
  Example 1: `FTP Builder, dominantzone z2, duration 1:00..2:30` \
  Example 2: `FTP Builder, dominantzone anaerobic, duration 1:00..2:30` 
    * Syntax:
      * name: string
      * duration: HH:MM
      * dominantzone: Z + Zone area e.g. Z4 or `tempo`, `threshold`, `endurance`, `test`, `vo2max`, `anaerobic`, `recovery`.

  * `Classic download`: You can browse a list of workouts here. To choose a workout, check the checkbox on the left side. Then, click `Download` to display the selected workout in the Workout pane.
* `Get Workouts from Strava Routs`: Download workouts from Strava
* `Create Workout via Wizard`: Open a wizard interface to create a new workout from scratch.
* `Scan Disk`: Search your computer for workout files and add them to the list.
* `Delete selected Workout`: This is not shown in the `Manual Slope Mode` and `Manual Erg Mode`.

**Handling Missing or Renamed Files:** If a workout file is removed or renamed on your computer, an error message will appear when you select the corresponding entry in the Workouts list. You will then be prompted to either remove the entry from the list or ignore the error.

**Supported Workout File Types:** GoldenCheetah supports the following workout file extensions: `.erg`, `.mrc`, `.crs`, `.pgmf`, `.zwo`, `.gpx`, and. \
**New in v3.6**: `.TTS` and `.JSON` support.

**New in v3.6**: Automatic `Media` and `VideoSync`: When you select a workout in the `Workouts` list (as of version 3.6), GoldenCheetah automatically searches your `Media` and `VideoSync` lists for files with matching names. If found, these files are automatically selected for your convenience. You can still change these selections as needed, as described in [Media](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view/#media) and [VideoSync](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view/#videosync).


## Workout Info

**New in v3.7**

The Workout Info shows details about the currently selected workout and allows to rate and tag it.
To tag a workout, use the `Add Tag...` input field. If the tag does not exist, it is created automatically. By pushing the x-Button, it is removed from this workout. If the tag is already assigned to the workout, it is not added a second time.

To save space, some of the entries are collapsed by default:

![SideBar Training Workout Info Collapsed](https://github.com/user-attachments/assets/3ea6e8d4-d39c-4a8e-95be-cc549e151972)

By single click they can be expanded:

![SideBar Training Workout Info Expanded](https://github.com/user-attachments/assets/17372aa8-f096-45cf-b855-4a9ae66eeaa1)

## Media

The Media pane shows the imported media files. It allows to select the media file to use for the training session. A media file (video) is shown in a Video Player chart, while the training session is under way.

If no video synchronization file is specified in the [VideoSync](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#videosync) pane, the media will be played at normal speed. Otherwise, the video playing speed will be adjusted to be synchronized with the workout. This way, the image of a climb appears when the climb is reached. Moreover, the video plays faster or slower depending on how fast you pedal.

The menu, at the right of the `Media` title, allows to scan the disk for media files and add them to the list, add a media file to the list, or remove the selected entry from the list.

The supported file types (extensions) include `.3GP`, `.ASF`, `.AVI`, `.DIVX`, `.FLV`, `.M4V`, `.MKV`, `.MOV`, `.MP4`, `.MPEG`, `.MPG`, `.MXF`, `.VOB` and `.WMV`.

## VideoSync

The VideoSync pane shows the imported video synchronization files. It allows to select the file to synchronize the workout with the media file.

The menu, at the right of the VideoSync title, allows to scan the disk for VideoSync files and add them to the list, or add a VideoSync file to the list. When a VideoSync file is removed of renamed on the disk, an error will appear when the corresponding entry is selected in the list. The user is then prompted to remove the entry from the list, or simply ignore the error.

The supported file types (extensions) include `.rlv`, `.tts`, `.gpx` and `.json`. \
**New in v3.6**: `.TTS`, `.GPX` and `.JSON` support.

***

Related documents: [Workouts, Media and VideoSync Library](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Workouts,-Media-and-VideoSync-Library)
***

BACK: [Side Bar: General](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_General-handling) \
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)