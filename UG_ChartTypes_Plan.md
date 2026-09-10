Chart Types: Plan view (v3.8)
***

The `Plan` view offers `Chart Types` which work on a range of actual and/or planned activities. The activities which are considered when opening a chart here selected based on the `Date Range` selected - as well as the actual `Search/Filter` settings.

Planned activities can be filtered using `isPlanned`, for example if you want you exclude Planned activities from all Trends charts in a Perspective you can add `!isPlanned` as perspective filters. For the Activities list there is a new setting for this purpose.

Plan perspectives can include some charts also available for Trends view and new charts specific for this view as shown below.

* [Calendar](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#calendar)
* [Agenda](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#agenda)
* [Plan Adherence](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#plan-adherence)
* [Expected PMCs](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#expected-pmcs)
* [Navigator](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#navigator)

Many of these charts make use of icons that can be managed in the [DataFields - Icons](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#icons) section of the Preferences.

## Calendar

Provides a full page / monthly/weekly/daily / calendar view. Each activity you have done is shown using the same icon and color code like the `Side Bar` -> `Calendar` pane and the `Side Bar` -> `Activities` pane as well as the `Navigator` chart type. 

### Visualizations

| Activity                                                 | Visualization |
| -------------------------------------------------------- |:-------------:|
| Planned, unlinked activity (→ planned but not completed) | <img width="186" height="60" alt="planned-unlinked" src="https://github.com/user-attachments/assets/35e727f4-75fe-4084-9902-c9d2e207bd03" /> |
| Planned, linked activity (→ planned and completed)       | <img width="186" height="60" alt="planned-linked" src="https://github.com/user-attachments/assets/32ca801b-eee8-4d8a-a078-2c5d8b8c9b11" /> |
| Actual, unlinked activity (→ completed but unplanned)    | <img width="186" height="60" alt="actual-unlinked" src="https://github.com/user-attachments/assets/62af4b51-4a08-4969-b351-3aceb15b787d" /> |
| Actual, linked activity (→ completed based on a plan)    | <img width="186" height="60" alt="actual-linked" src="https://github.com/user-attachments/assets/df1d60b5-2a74-491b-9e05-11759dd21d9a" /> |

| Phases and Events          | Visualization |
| -------------------------- |:-------------:|
| Phase                      | <img width="23" height="22" alt="phase" src="https://github.com/user-attachments/assets/43cfb0ff-1a4d-42da-a41d-b3953b8da3f3" /> |
| Event Cat A (or undefined) | <img width="23" height="22" alt="event-a-undef" src="https://github.com/user-attachments/assets/a503b4d3-131b-4b88-a451-8a6f231a8200" /> |
| Event Cat B                | <img width="23" height="22" alt="event-b" src="https://github.com/user-attachments/assets/1f148b5f-72f2-43b6-9350-00a57b294904" /> |
| Event Cat C                | <img width="23" height="22" alt="event-c" src="https://github.com/user-attachments/assets/5baeef08-a4ba-4dd8-ad7e-9d45bd967195" /> |
| Event Cat D                | <img width="23" height="22" alt="event-d" src="https://github.com/user-attachments/assets/41254343-347f-428e-8034-4c56d24b3097" /> |
| Event Cat E                | <img width="23" height="22" alt="event-e" src="https://github.com/user-attachments/assets/fa4fe428-e318-4dab-969e-09e9e433d674" /> |

Colors of planned activities, phases and events are user configurable in `Config > Appearance > Colors`. Actual activities follow their assigned color in `Options > Data Fields > Colour Keywords`.

### Interactions

You can choose an entry - which is then highlighted and switch to the `Activities` view for detailed analysis using double-click, then you can use the backward navigation button on the toolbar to switch back to calendar.

Planned activities can be moved by drag-n-drop and copy pasted. The new date must be today or after.

Clicking on a linked activity - actual or planned - highlights its counterpart if visible in the same view.

Context menus depend on the item selected as shown below for past day background, future day background, actual activity and planned activity:

<img width="1148" height="312" alt="Context Menus" src="https://github.com/user-attachments/assets/2d53fd3d-016b-46be-a98f-723e6c0aa241" />

Log Activity is the same as `Activity > Manual Entry` with the date preselected in Manual Activity Wizard, in the same way Plan Activity is the same as `Activity > Plan Activity` with the date preselected in Plan Activity Wizard, see [Activity Menu](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Menu-Bar_Activity) for further details.

Linking between Planned and Actual activities happens automatically when an Actual activity is created by download, import or manual entry provided there is a Planned activity for the same day an Sport, otherwise it can be realized manually using the context menus shown above. Once Planned/Actual activity are linked additional context menu options appear to show Planned/Actual or Unlink.

When activities from different days need to be linked, the Manual Link dialog searches for the best matching planned or actual activity of the same sport within the selected time range and allows the two activities to be linked. The match score is calculated from the proximity of the activity dates and the secondary metric shown in the calendar (bottom row). The best matching activity is preselected.
<img width="850" height="716" alt="manualLink" src="https://github.com/user-attachments/assets/033fbf8f-41f2-4c19-b468-f375b89ab4ca" />

**Show in train mode** is available for planned activities, switches to the Train view and selects the workout associated with the planned activity. If no workout is directly assigned, a workout filter is automatically generated from the planned activity metrics to display the best matching workouts.

**Insert rest day** inserts a rest day into the training plan on the selected day. It is available only for today and future dates that contain at least one planned activity. All planned activities on the selected day and on subsequent days are shifted one day later.

**Delete rest day** removes a rest day. It is available only for today and future dates that contain no planned activities. All planned activities after the selected day are shifted one day earlier, closing the gap in the plan.

When a planned activity is moved, its date is updated, but its original date is retained for tracking purposes. This applies to drag and drop as well as inserting or deleting rest days. Copying and pasting creates a new planned activity with its own original date.


### Export, Import and Repeat Training Plans
 
A `.gcplan` file packages planned activities so they can be shared or reused. The format of `.gcplan` files is described [here](https://github.com/GoldenCheetah/GoldenCheetah/issues/4816#issuecomment-4149770366) in case you want to change, exploit or generate them using external tools. Export creates a `.gcplan` file from planned activities, while Import places the activities into your calendar on a new set of dates. Import and Repeat Plan are available from a day's context menu for today and future dates only, since planned activities cannot be placed in the past.
 
#### Export a Plan

<img width="930" height="916" alt="Bildschirmfoto_20260806_215306" src="https://github.com/user-attachments/assets/618f6f73-2f26-4535-bc22-74f31eb153c2" />

Select the source period to export, either from one of the predefined ranges (seasons or phases) or by specifying a custom date range. The repetition strategy determines whether activities are exported using their original planned dates or their current dates. If the original dates are used, multiple activities may resolve to the same date and time; in that case, you are prompted to choose which activity to export.
 
Review the selected activities and deselect any that should not be included. The description template supports placeholders such as `$NAME`, `$AUTHOR`, `$SPORT`, and `$COPYRIGHT`, which are replaced automatically during export. Workouts linked for Train Mode are included in the `.gcplan` file. Before the export is written, a summary shows the activities that will be included and lets you choose the destination file.
 
#### Import a Plan

<img width="930" height="916" alt="import-page1" src="https://github.com/user-attachments/assets/4b8af97b-bf71-4a8c-ad7a-7fdefac0ab9a" />

Select the `.gcplan` file to import, then choose the target date range. Existing unlinked planned activities within that range are removed before the new activities are inserted. Activities already present in the library are not imported again, so importing the same plan multiple times does not create duplicates.
 
Before applying the import, you can review the activities and deselect any that should not be added. A final summary lists the activities to be imported and those that will be removed. No changes are made until you confirm.
 
#### Repeat a Plan
 
Repeat Plan copies planned activities from one date range to another without creating an intermediate `.gcplan` file. It uses the same activity selection and scheduling options as Export and Import.

### Configuration

Three configuration panes are available form Chart Settings, monthly view and 1st configuration pane:

<img width="1033" height="577" alt="Plan Calendar - Monthly" src="https://github.com/user-attachments/assets/83764730-ad34-48cf-b2ef-dda39d9d140e" />

weekly view and 2nd configuration pane:

<img width="1033" height="634" alt="Plan Calendar - Weekly" src="https://github.com/user-attachments/assets/72a80595-988d-41ff-878c-fec49591688e" />

daily view and 3rd configuration pane:

<img width="3075" height="634" alt="Plan Calendar - Daily" src="https://github.com/user-attachments/assets/4d9ccc0c-91b6-4ea5-9587-1aee31c3e02f" />


## Agenda

Agenda provides a read-only overview of past, current, and upcoming training items. It displays recently missed planned activities, today's planned activities, ongoing and upcoming phases, upcoming events, and upcoming planned activities. The number of past and future days shown can be configured. Like the Calendar, the Agenda also provides `Show in train mode` for planned activities.

<img width="1025" height="605" alt="image" src="https://github.com/user-attachments/assets/1a4ebefb-e776-4e6b-a961-4a1e69686d95" />

## Plan Adherence

Plan Adherence shows how closely the completed training followed the current plan over time. It allows retrospective analysis of training behavior, including completed, shifted, missed, and unplanned activities. For physiological adherence and training load development, use the Performance Management Chart (PMC).

Each row represents an activity. The dot in the planned activity color (orange by default) marks the original planned date. If the activity was moved to another day, a lighter version of the planned activity color (light orange in the screenshot) marks the new planned date, with a grey bar connecting the two dates to visualize the shift. The green dot marks the actual completion date. Grey dots represent unplanned activities. The summary values at the top provide monthly statistics for planned, unplanned, on-time, shifted, and missed activities, as well as the average and total number of shift days.

<img width="1534" height="556" alt="planadherence" src="https://github.com/user-attachments/assets/5c9d8048-c009-4514-a112-64dfccf447be" />


## Expected PMCs

Expected PMCs are just User or Metrics Trends charts using Expected PMC curves which are built using Actual activities until Today and Planned activities after that allowing to forecast the expected time course of the training load metrics, for example this is a TriScore based User Chart:
<img width="1030" height="660" alt="image" src="https://github.com/user-attachments/assets/bc433f74-a1d3-4d31-8dd6-67fd39b4a67b" />

and this a BikeStress based Metrics Trends chart:
<img width="1030" height="660" alt="image" src="https://github.com/user-attachments/assets/c710f30a-1983-48b5-abb6-507f8a52b1ca" />


## Navigator

Provides a full page `Activities` list, the number of rows for each activity and the summary text configuration is shared with Activities list, in particular the data fields shown there are those where the check-box `Summary` is checked in [`Options`-> `Data Fields`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data%20Fields)  

<img width="1033" height="641" alt="Plan Navigator" src="https://github.com/user-attachments/assets/306514d2-cde1-4785-894c-034616cd9da1" />

You can apply an additional `Search/Filter` query to reduce the list, and you can add, remove, re-order columns.

The way how to add, remove and re-order of columns in the `Navigator` works the same as [`Side Bar` -> `Activities View` -> `Column Header`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side%20Bar_Activities%20view#activities---column-header) but it is independent, so you can have a grater number here without overpopulating the Activities list.
***

BACK: [Chart Types](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents#chart-types-and-details) \
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)