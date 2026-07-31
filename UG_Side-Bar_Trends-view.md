Side Bar: Plan and Trends views (Version 3.8)
***

![SideBar General](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar_Trends.jpg)

The `Side Bar` for the `Trends` view offers four different panes - as illustrated above.

* [Date Ranges](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#date-ranges)
* [Events](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#events)
* [Filters](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#filters)
* [Charts](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts)

The top elements inside the panes can be reordered by drag and drop.

The `Side Bar` for the `Plan` is similar but it doesn't include the `Charts` pane.

:memo: **Note:**  Summary pane was deprecated in v3.5
***

## Date Ranges

Date ranges define for which period in time data is shown/accumulated in the main view of `Trends`. GoldenCheetah comes with a number of pre-defined `Date Ranges` - which start with `All Dates` and end with `Last 12 months`. The predefined date ranges cannot be deleted, changed or reordered.

You can add you own data ranges - also called `Seasons` in multiple ways.

* Pane Header Menu (all options)

![Add Season - Border Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Date_Range-Add_Season1.jpg)

* Context Menu - predefined seasons (only Add is possible)

![Add Season - Border Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Date_Range-Add_Season2.jpg)

* Context Menu - user defined seasons (all options)

![Add Season - Border Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Date_Range-Add_Season3.jpg)

In all cases, `Add Season` opens a popup to define your new season:

![Add Season - Details](https://github.com/user-attachments/assets/ee66ca85-5077-4573-99cf-087920fad2c1)

* `Name` - your season name
* `Type` - currently 3 types are possible (Season, Cycle, Ad-hoc) - as of now they are for information purpose only, there is no functionality associated
* `Start date` - The date when the season/date range started.
  * `Absolute Start` - A fixed start date. You can select a specific date directly from the calendar.
  * `Relative Start` - The start is based on today's date. The start date can be set relative to the current date, such as in `days`, `months`, or `years`.
  * `Duration before End` - The start date is calculated retrospectively from the defined end date.
* `End date` - The date when the season/date range ended.
  * `Absolute End` - A fixed start date. You can select a specific date directly from the calendar.
  * `Relative End` - The start is based on today's date. The start date can be set relative to the current date, such as in  `days`, `months`, or `years`.
  * `Duration after Start` - The end date is calculated retrospectively from the defined Start date.
  * `Year to Date end` - defining the end as the closest day with todays day and month after start.
* `Starting LTS` - sets both the Long Term Stress (LTS) and Short Term Stress (STS) starting value for the PMC charts (independent of the PMC metrics used). 

  :memo: **Note:** Please observe, that the `Starting LTS` value set in a season, is also considered when selecting a different `Date Range` - so make sure that seasons, which shall not influence the overall PMC calculations, have the `Starting LTS` set to `0` (so they are not considered in PMC calculation)

  :bulb: **Hint:** You may need to close/restart Golden Cheetah so that the `Starting LTS` set in a Season is considered in the PMC calculation of your charts.

* `Lowest SB` - currently for information purposes only, no functionality associated 

  :memo: **Note:** Please observe that some charts can have their own date range defined in the chart specific settings. In such cases the `Date Range` in the `Side Bar` does not have any effect on the chart data.

### Other Functions on `Date Ranges`

* `Edit Season` - allows to change season settings (same fields to `Add Season`)
* `Delete Season` - deletes the selected season (please observe - no additional dialog box - the season is immediately deleted)
* `Add Event` - creates an `Event` for the selected season (see section `Events` for more details)

## Events

Events are single dates which can be races,etc. Events are created and maintained for a user defined `Date Range/Season`. When selecting a user created season, only the events created for that season are shown in the Long Term Metrics (LTM) charts. When selecting a pre-defined `Date Range/Season` all user defined events which fall into that range are shown on the charts.

* `Pane Header Menu` - allows only to create events - the `Season` for such an event is the actual selected season in the `Date Range` pane, and the event date must be between start and end dates for that season. The popup does not appear/function is not possible, if the currently selected `Date Range` is a system pre-defined range. (Events can only be created for user-defined seasons.)

![Add Event - Border Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Event-Add.jpg)

* `Context Menu of an existing event` - allows to Delete and Edit the selected event, but also to add a new event.

![Add Event - Border Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Event-Menu.jpg)

In all cases, `Add Event` opens a popup to define your new event:

![Add Event - Details](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Event_Details.jpg)

* `Name` - your event name
* `Date` - the date of the event
* `Priority` - Priority of the event
* `Description` - Description for the event 

## Filters

Filtering via the `Side Bar` is one of multiple ways, how you can select the activities, which are then analysed in the `Trends View`. The special feature of filtering in the `Side Bar`, compared to other filtering options is, the `Auto Filter` provided here:

![Filters - Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Filters_Settings.jpg)

* Section `Filters` - shows the list of your predefined filter queries - you can select one or multiple filters (using Windows, the multi-select is done via `Shift` or `CTRL` and **mouse-click**. Other OS might work differently, but offer the same feature). Multiple filters here are applied with an logical `AND`, so that only the data of activities which fulfill ALL filter rules is considered in a chart. **CTRL+Click** on a selected filter allows to deselect it.

* Sections `Workout Code`, `Sport`, ... are the `Autofilter`s. The values shown for each `Autofilter` is the list of values used in that particular `Autofilter` field of your activities. You can select one or many of these values which then limit the activities to those where one of the selected values is assigned (logical `OR`).

:memo: **Note:** All fields which are of type `ShortText` or `Text` in the `Optionen` -> `Data Fields` -> `Field` list and are assigned to a `Screen Tab`, are available as `Autofilters`.

### Filters - Menu

* `Autofilter` - the list shows all possible `Autofilter` fields - which you can either activate or de-activate to be shown/used in the `Side Bar`

* `Manage Filters` - open a dialog box which allows to create your own filter queries (the filter queries created here are available for all GoldenCheetah Filter functions)

![Filters - Manage](https://github.com/user-attachments/assets/5eb316c8-8f92-4178-92ea-a2016105029e)

Further information on filtering can be found under: [Filtering/Searching](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter)


## Charts

The `Charts` section, available on Trends but not Plan view, provides a different way to access Metrics Trends charts which are shown in the `Main View` without having the need to add every single chart to the `Charts Bar`.

![SideBar - Charts](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/SideBar-Charts.jpg)

The `Side Bar - Charts` functionality needs a special chart (Default - `Library`) on the current perspective. In tabbed mode, if you select any other chart on the `Main View`, selection of a chart in the `Side Bar - Charts` will change to the first `Library` chart provided there is at least one, and will do nothing otherwise. In v3.6 this applies at the perspective level: the current perspective needs to contain a `Library` chart to use the charts on the side bar.

Here is the configuration of the `Library` Chart:

![Library Chart](https://github.com/user-attachments/assets/f252c996-608f-4294-9319-f4c0225cc5de)


:memo: **Note:** In v3.5 a ☰ hamburger menu was added to the `Charts` pane to allow in place creation, edition and deletion of Metrics Trends charts, **export to** and **export from xml files**, and reset to default charts library from GoldenCheetah web site.
***

BACK: [Side Bar: General](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_General-handling)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)