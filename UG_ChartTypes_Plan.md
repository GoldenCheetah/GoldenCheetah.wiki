Chart Types: Plan view **_This page is WIP and it will be updated for v3.8 release_**
***

**_TODO:_** Add description and impact of planned activities including Expected PMCs besides the new charts: Agenda and Plan Adherence

The `Plan` view offers `Chart Types` which work on a range of actual and/or planned activities. The activities which are considered when opening a chart here selected based on the `Date Range` selected - as well as the actual `Search/Filter` settings. 

* [Calendar](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#calendar)
* [Agenda](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#agenda)
* [Plan Adherence](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#plan-adherence)
* [Expected PMCs](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#expected-pmcs)
* [Navigator](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Plan#navigator)

## Calendar

**_TODO:_** Update to the new calendar

![Trends Calender](https://github.com/user-attachments/assets/bb20c358-75c8-42a6-b35e-63ad9206ddb5)

Provides a full page / monthly / calendar view. Each activity you have done is shown using the same color code like the `Side Bar` -> `Calendar` pane and the `Side Bar` -> `Activities` pane as well as the `Navigator` chart type.

You can choose an entry - which is then highlighted -to switch to the `Activities` view for detailed analysis. Then you can use the backward navigation button on the toolbar to switch back to calendar.

Depending on your preferences, certain data field content is populated as calendar text. The data fields shown as calendar text are those where the check-box `Summary` is checked. Configuration is done in [`Options`-> `Data Fields`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data%20Fields)  

## Agenda

Read-only chart to show
  * missed planned activities (configurable number of days to look back)
  * todays planned activities, phases and events
  * upcoming planned activities, phases and events (configurable number of days to look ahead)
Color of planned activities is user configurable in `Config > Appearance > Colors`
<img width="1025" height="605" alt="image" src="https://github.com/user-attachments/assets/1a4ebefb-e776-4e6b-a961-4a1e69686d95" />

## Plan Adherence

* New chart to visualize the adherence to the current plan
* Allowing retrospective analysis of behavior: Shifted, missed, completed, unplanned activities
* Grouping is always on a monthly basis

## Expected PMCs

Expected PMCs are just User or Metrics Trends charts using Expected PMC curves which are built using Actual activities until Today and Planned activities after that allowing to forecast the expected time course of the training load metrics, for example this is a TriScore based User Chart:
<img width="1030" height="660" alt="image" src="https://github.com/user-attachments/assets/bc433f74-a1d3-4d31-8dd6-67fd39b4a67b" />

and this a BikeStress based Metrics Trends chart:
<img width="1030" height="660" alt="image" src="https://github.com/user-attachments/assets/c710f30a-1983-48b5-abb6-507f8a52b1ca" />


## Navigator

Provides a full page `Activities` list, the number of rows for each activity and the summary text configuration is shared with Activities list.

<img width="1033" height="641" alt="Plan Navigator" src="https://github.com/user-attachments/assets/306514d2-cde1-4785-894c-034616cd9da1" />

You can apply an additional `Search/Filter` query to reduce the list, and you can add, remove, re-order columns.

The way how to add, remove and re-order of columns in the `Navigator` works the same as [`Side Bar` -> `Activities View` -> `Column Header`](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side%20Bar_Activities%20view#activities---column-header) but it is independent, so you can have a grater number here without overpopulating the Activities list.
***

BACK: [Chart Types](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents#chart-types-and-details) \
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)