Side Bar: Training View
***

The `Side Bar` for the `Train` view offers five different panes - as illustrated below.

* [Devices](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#devices)
* [Workouts](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#workouts)
* [Workout Info](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#workout-info)
* [Media](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#media)
* [VideoSync](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#videosync)

![SideBar Training](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Train.png)

![SideBar Training Workout Info](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Train_WorkoutInfo.png)
 

Each pane can be shown/hidden independently using the 5 little icons at the bottom.

***

## Devices

In the Devices pane, you can select the device to use, typically a smart trainer, for the training session. The menu, at the right of the `Devices` title, allows to add a device (refer [UG_Preferences_Training](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Training)), or to remove the currently selected device from the list.

![btDevice1](https://github.com/GoldenCheetah/GoldenCheetah/assets/117334/f397a783-e06f-4827-8c8f-d29b680a4d5c)


## Workouts

The Workouts pane shows the imported workout files. It allows to select the workout to use for the training session. A workout specifies the intensity (power or gradient) as a function of either time or distance. Time based workouts are often used in training (e.g. 10 minutes at 300W followed by 5 minutes at 200W), while distance based workouts are used to simulate roads (e.g. 10km of flat road, then a 5km climb at 6% gradient, and a 6km descent at -5% gradient).

A special entry, `Manual Erg Mode`, is not linked to a file and simply allows to manually enter the target power from the [Intensity Adjustments and Workout Control](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Workout-Control_General) pane. The second entry, `Manual Slope Mode`, is similar but allows to manually enter the target intensity as a slope.

In Erg mode GC will control your Smart Trainer if it supports ergometer mode, if you don't like that and prefer to control intensity by yourself you can create a separate ANT+ device with your Smart Trainer paired as a power meter instead of FE-C and set resistance using a phone App or bike computer.

In slope mode, when a workout file is used, the altitude may be provided in the file (e.g. in GPS files, with the .gpx extension). Otherwise, the `relative altitude` is computed from the accumulated elevation due to the slope. The altitude affects the air density, and this may be taken into account for computing the training device resistance. If you skip (forward or backward) a section of the workout, the altitude is updated to reflect the new location. If you subsequently use this activity data to compute the elevation gain, from the altitude changes, this will include the jumps due to the skips, which should not count as elevation gain workout. In `Manual Slope Mode`, skipping does not update the altitude.

The menu, at the right of the `Workouts` title, allows to scan the disk for workout files and add them to the list, add a workout file to the list, create a new workout using a wizard user interface, or obtain a workout from the ErgDB or Today's plan. When a workout file is removed of renamed on the disk, an error will appear when the corresponding entry is selected in the list. The user is then prompted to remove the entry from the workout list, or simply ignore the error.

The supported file types (extensions) for workouts include .erg, .mrc, .crs, .pgmf, .zwo, .gpx, .tts and .json. TTS and JSON are new in v3.6.

___New in v3.6___ When a Workout is selected in Workouts list both Media and VideoSync lists are searched for matching names, and automatically selected for convenience if found. That selections can be changed afterwards as described below.

### Filtering (from v3.7 on)

![SideBar Training Filter](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Train_Workout_Filter.png)

To find workouts matching your current requirements, they can be filtered using the input field on top the Workouts list as you type.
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

#### Available keywords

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

### Workout Info

(from v3.7 on)

The Workout Info shows details about the currently selected workout and allows to rate and tag it.
To tag a workout, use the `Add Tag...` input field. If the tag does not exist, it is created automatically. By pushing the x-Button, it is removed from this workout. If the tag is already assigned to the workout, it is not added a second time.

To save space, some of the entries are collapsed by default:

![SideBar Training Workout Info Collapsed](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Train_WorkoutInfo_Collapsed.png)

By single click they can be expanded:

![SideBar Training Workout Info Expanded](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Train_WorkoutInfo_Expanded.png)

## Media

The Media pane shows the imported media files. It allows to select the media file to use for the training session. A media file (video) is shown in a Video Player chart, while the training session is under way.

If no video synchronization file is specified in the [VideoSync](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Train-view#videosync) pane, the media will be played at normal speed. Otherwise, the video playing speed will be adjusted to be synchronized with the workout. This way, the image of a climb appears when the climb is reached. Moreover, the video plays faster or slower depending on how fast you pedal.

The menu, at the right of the `Media` title, allows to scan the disk for media files and add them to the list, add a media file to the list, or remove the selected entry from the list.

The supported file types (extensions) include .3GP, .ASF, .AVI, .DIVX, .FLV, .M4V, .MKV, .MOV, .MP4, .MPEG, .MPG, .MXF, .VOB and .WMV.

## VideoSync

The VideoSync pane shows the imported video synchronization files. It allows to select the file to synchronize the workout with the media file.

The menu, at the right of the VideoSync title, allows to scan the disk for VideoSync files and add them to the list, or add a VideoSync file to the list. When a VideoSync file is removed of renamed on the disk, an error will appear when the corresponding entry is selected in the list. The user is then prompted to remove the entry from the list, or simply ignore the error.

The supported file types (extensions) include .rlv, .tts, .gpx and .json. TTS, GPX and JSON are new in v3.6.

***

Related documents: [Workouts, Media and VideoSync Library](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Workouts,-Media-and-VideoSync-Library)

BACK: [Side Bar: General](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_General-handling)