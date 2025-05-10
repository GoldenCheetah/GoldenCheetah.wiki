Chart Types: Trends view
***

The `Trends` view offers `Chart Types` which work on a range of activities. The activities which are considered when opening a chart here selected based on the `Date Range` selected - as well as the actual `Search/Filter` settings. 

:memo: **Note:** : Both selection criteria `Date Range` and `Search/Filter` can also be configured within a concrete chart of the `Chart` bar. This means the more general settings of the `Side Bar` are ignored in such cases.

* [Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#Overview)
* [User Chart]
* [Trends](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#metric-trends)
* [Tree Map](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#collection-tree-map)
* [Power Duration](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#critical-mean-maximal)
* [Distribution](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#distribution)
* [Summary](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#summary)
* [Calendar](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#calendar)
* [Navigator](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#navigator)

## Overview

**New in v3.6**: A modern looking fully configurable dashboard introduced.

All tiles in the `Trends` `Overview` allow users to apply filter formulas to select activities within the current date range. For Example to creating tiles specific to a particular sport.

Tiles can be **reordered** via drag and drop and **resized** by dragging their right or bottom borders. Holding the **Shift key** while dragging the right border enables the tile to span multiple columns.

**Font sizes** automatically adjust when columns are added, removed, or resized. Tile settings can be configured to display a few selected metrics or metadata fields, or a more complex formula — such as those used in a **KPI tile**.

Each tile has the option to change the **background color** via the `Color` button. The `Color` button can be found in the settings of the respective tile.

Tiles can be removed and configured using the ⚙️ icon in the upper Right:
![Overview for Trends - Tile Options](https://github.com/user-attachments/assets/6108dcbb-cc31-4259-a6e4-cbc9fc41c158)

New tiles can be added using the chart menu `Add Tile...`and a dialog window will appear which allows to select the type of tile to add:
![Overview Chart Menu](https://github.com/user-attachments/assets/c93cf129-81f6-4194-aa55-fa57c4f7b91b)

Dialog window

![Add Tile Wizard](https://github.com/user-attachments/assets/c100ac3a-2030-4f17-8c84-14b50756f413)

### Overview User Chart

Embedded user defined interactive chart, see [Working with User Charts](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts)

### Overview Metric Tile

![Overview for Trends - Metric Tile](https://github.com/user-attachments/assets/b91a26b3-b915-46c2-b9aa-a7bd0a8c204b)

The Metric tile allows to display a builtin or user defined metric aggregated for the current date range according to metric type, with some context consisting of a sparkline with cumulative sum for total type metrics or previous values for other metric types, corresponding to activities in the date range. The metric to be used can be changed in tile configuration with the help of a completer, for the full list and description of available builtin metrics see [Metric Reference](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#metric-reference).

### Overview KPI

Key Performance Indicator calculation and progress bar:

![Overview - KPI Tile](https://github.com/user-attachments/assets/2b990976-0db6-47b3-899a-4e763efdc936)
* `Start`: Beginning of the progress bar.
* `Stop`: Endof the progress bar.
* `Time`: Formating the Value to HH:MM:SS

If you don’t want a progress bar set both limits to 0. For details about how to write formulas see [Formula Syntax and Expressions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions)

### Overview Table Tile

This tile allows to display information in tabular format using the formula language with 2 alternatives:
* Simple: first column is a name with optional units in brackets, second column the corresponding values
* Multi: first row is names, second row units and next rows have the values. First column typically identify an entity s.t. an interval or power zone. Data can be reordered interactively clicking on the column headers, the values can be colored according to a scale, and a click on a row can select an activity in Activities View to drilldown for more details.

Data can be exported to a CSV file using the tile config dialog.

Included `legacy` programs are intended to replace the tables in deprecated Summary chart:
* Totals, Averages, Maximums and Metrics are simple tables to display a list of metrics
* Zones and Activities are multi tables to display time in zone distributions and activity metrics

When you select one of these the program text box is filled accordingly so you can customize it to your taste, the initial list of metrics is defined in [Options > Metrics > Favourites](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Metrics#favourites), an additional User Defined option shows a template program to get you started with a simple table:

#### User Defined example

![Overview for Trends - Table User Defined](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Overview_Trends_Table_User_defined.png)

```
{

# column names, if using metrics then best
# to use metricname() to get correct name for locale
# otherwise it won't translate to other languages
names { 
    metricname(Duration,
         Time_Moving,
         Distance,
         Work,
         W'_Work,
         Elevation_Gain);
}

# column units, if using metrics then best
# to use metricunit() function to get correct string
# for locale and metric/imperial
units { 
    metricunit(Duration,
         Time_Moving,
         Distance,
         Work,
         W'_Work,
         Elevation_Gain);
}

# values to display as doubles or strings
# if using metrics always best to use asaggstring()
# to convert correctly with dp, metric/imperial
# or specific formats eg. rowing pace xx/500m
values { 
    asaggstring(Duration,
             Time_Moving,
             Distance,
             Work,
             W'_Work,
             Elevation_Gain); 
} 

}

```

`names, units and values` are the functions you need to define to return same length vectors of names, units and values respectively.

#### Power Zones example

Multi tables are similar but the values vector is the concatenation of the values vectors for each name/unit, for example the legacy Power Zones table:

![Overview for Trends - Table Zones](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Overview_Trends_Table_Zones.png)

```
{

# column names, if using metrics then best
# to use metricname() to get correct name for locale
# otherwise it won't translate to other languages
names { 
    c("Name","Description","Low","High","Time","%");
}

# column units, if using metrics then best
# to use metricunit() function to get correct string
# for locale and metric/imperial
units {

    c("",
      "",
      zones(power,units),
      zones(power,units), "", "");
}

# values to display as doubles or strings
# if using metrics always best to use asstring()
# to convert correctly with dp, metric/imperial
# or specific formats eg. rowing pace xx/500m
values { 

   c( zones(power,name),
      zones(power,description),
      zones(power,low),
      zones(power,high),
      zones(power,time),
      zones(power,percent));
} 

}
```

#### Activities Example

The Activities legacy program, customized to your current preferred metrics, is a more complete example since it also includes activity drilldown on click using the `f` function and coloring using the `heat` function:

![Overview for Trends - Table Activities](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Overview_Trends_Table_Activities.png)

```
{

# column names, if using metrics then best
# to use metricname() to get correct name for locale
# otherwise it won't translate to other languages
names {
    metricname(date,
         Duration,
         Time_Moving,
         Distance,
         Work,
         W'_Work,
         30_min_Peak_Power);
}

# column units, if using metrics then best
# to use metricunit() function to get correct string
# for locale and metric/imperial
units {
    metricunit(date,
         Duration,
         Time_Moving,
         Distance,
         Work,
         W'_Work,
         30_min_Peak_Power);
}

# values to display as doubles or strings
# if using metrics always best to use metricstrings()
# to convert correctly with dp, metric/imperial
# or specific formats eg. rowing pace xx/500m
values { 
    c(metricstrings(date),
      metricstrings(Duration),
      metricstrings(Time_Moving),
      metricstrings(Distance),
      metricstrings(Work),
      metricstrings(W'_Work),
      metricstrings(30_min_Peak_Power)); 
} 

# heat values for coloring the cell
# must be between 0 and 1 where the
heat { 
    c(normalize(0,0,metrics(date)),
      normalize(0,0,metrics(Duration)),
      normalize(0,0,metrics(Time_Moving)),
      normalize(0,0,metrics(Distance)),
      normalize(0,0,metrics(Work)),
      normalize(0,0,metrics(W'_Work)),
      normalize(0,300,metrics(30_min_Peak_Power))); 
} 

# Click thru for the row, we can set the file
# this row represents. In the same way as a user chart.
f { 
    filename();
}

}
```

#### Intervals Example

In a similar way it is possible to tabulate selected metrics for specific intervals, which can be useful to compare performance across a segment in a date range, for example the following program will show date, duration, cadence, hr, power and speed for intervals named `"My Test Segment"`:
![Overview Table Tile - My Test Segment](https://github.com/user-attachments/assets/7b94a3b0-28be-412a-bab4-eeab054e3c84)

```
{

names { 
    metricname(date,
              Duration,
              Average_Cadence,
              Average_Heart_Rate,
              Average_Power,
              Average_Speed);
}

units { 
    metricunit(date,
              Duration,
              Average_Cadence,
              Average_Heart_Rate,
              Average_Power,
              Average_Speed);
}

values {
    idx <- nonzero(sapply(intervalstrings(name), x="My Test Segment")); 
    c(intervalstrings(date)[idx],
      intervalstrings(Duration)[idx],
      intervalstrings(Average_Cadence)[idx],
      intervalstrings(Average_Heart_Rate)[idx],
      intervalstrings(Average_Power)[idx],
      intervalstrings(Average_Speed)[idx]);
}

f {
    idx <- nonzero(sapply(intervalstrings(name), x="My Test Segment")); 
    intervalstrings(filename)[idx];
}
}
```

In this case default order will be by date, it is possible to use argsort to change it, or just click on the column headers to reorder by that criterium.

#### Bests Example

The following example allows to tabulate the 20 better values of a best type metric, in this case 5 min Peak Power, together with the date of the achievement and the possibility to click-trough a row to see the activity details:

![Overview Table Tile - Bests Example](https://github.com/user-attachments/assets/c3daa088-2f36-4cd2-ab06-5c6274e5728c)

```
{

# column names, if using metrics then best
# to use metricname() to get correct name for locale
# otherwise it won't translate to other languages
names {
    c("#",metricname(5_min_Peak_Power), metricname(date));
}

# column units, if using metrics then best
# to use metricunit() function to get correct string
# for locale and metric/imperial
units {
    c("", metricunit(5_min_Peak_Power), "");
}

# values to display as doubles or strings
# if using metrics always best to use asstring()
# to convert correctly with dp, metric/imperial
# or specific formats eg. rowing pace xx/500m
values {

# Preparation and calculation for the column
    power <- round(metrics(5_min_Peak_Power));
    top20 <- tail(argsort(ascend, power),20);

    power20 <- power[top20];
    powerpos20 <- rank(descend, power20);
    date20 <- metricstrings(date)[top20];

# Plot column
    c(powerpos20,power20,date20);
}

# heatmap values are from 0-1 so we use the
# normalize() function to calculate it for the metrics
# in question. When we use normalize(0,0,metric) we
# will always get no heat, you can edit the min
# max values to set the range to set the heat color
heat {
    todayLength <-  metrics(date, today);

    if (length(todayLength) = 1) {
        heatdate <- metrics(date)[top20];
        heattoday <- today;
        heat <- sapply(heatdate,heattoday=x?1:0);

        c(
          normalize(0,3,heat),
          normalize(0,3,heat),
          normalize(0,3,heat)
         );

    } else if (length(todayLength) > 1) {
        powerHead <- metrics(5_min_Peak_Power)[top20];
        heatdate <- metrics(date)[top20];
        heattoday <- today;
        powerMax <- max(powerHead[heatdate[i]=heattoday]);
        heat <- sapply(powerHead,powerMax=x?1:0);

        c(
          normalize(0,3,heat),
          normalize(0,3,heat),
          normalize(0,3,heat)
         );
    }
}

# Click thru for the row, we can set the file
# this row represents. In the same way as a user chart.
f {
    filename()[top20];
}

}
```

The language used for the programs above is documented in [Formula Syntax and Expressions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions).


### Overview Bests Tile

![Overview for Trends - Bests Tile](https://github.com/user-attachments/assets/c1047f3a-54b3-4746-a5fa-7d0112d35c46)

Ranked list of bests based in a configurable metric ([User defined](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Creating-User-Metrics) or [built in](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#metric-reference)) which determines the ordering criteria. A click on one activity changes to Activities view to see more details, and the left arrow in the toolbar can be used to navigate back.


### Overview Zones Tile

![Overview for Trends - Zones Tile](https://github.com/user-attachments/assets/b4adaa0a-cb44-486e-8565-745da2c25a48)

Zone Histogram plotted as a bar chart using default color for the series or a selected one, series can be one of: 
* POWER
* HEARTRATE
* SPEED (Pace)
* WBAL

Standard Zones for the sport are used, unless the `Polarized` checkbox is set to use the 3 zones model.


### Overview Activities Tile

![Overview for Trends - Activities Tile](https://github.com/user-attachments/assets/1ed3194c-23dd-4eed-8796-ae6256e0fc1f)

The activities Bubble Chart allows to configure 3 metrics ([User defined](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Creating-User-Metrics) or [built in](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#metric-reference)):
1. for the x-axis value
1. for the y-axis value
1. for the bubble size

Each bubble corresponds to one activity and a click changes to Activities view to see more details, the left arrow in the toolbar can be used to navigate back.


### Overview Donut Tile

![Overview for Trends - Donut Tile](https://github.com/user-attachments/assets/789b34c2-683e-43fe-ac62-bf6a161ece50)

A Donut chart where you can specify a [metadata field](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields#fields) for the category breakdown, and a metric ([User defined](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Creating-User-Metrics) or [built in](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#metric-reference)) for the percentages calculation.

## Metric Trends

The long term metrics provided by the `Trends` covers all pre-defined metrics but allows also to add self-defined `Best value` metrics as well as `Estimate` metrics.

### Basic Settings

The first screen of the dialog box to add a `Trends` chart are the basic settings. To ease the configuration, you will see the results of your configuration already in the `Preview` section on the left side of the dialog box. This simplifies configuration without a lot navigation between the settings and the resulting chart.

![Metric Trends - New Basic](https://github.com/user-attachments/assets/5e7c2feb-ccd2-4b5b-a53b-33235ebb6bb6)

* [Filter](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter) - define chart specific `Search/Filter` criteria 
* [Date Range](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#date-range-selection) - define chart specific `Date Range` settings
* `Group by` - defines the default grouping setting of the metrics - you can interactively change the grouping when displaying the chart
* `Data Table` - if checked, not curves, but a table with the data / curve values used is shown. **Note:** table rows are truncated to the shortest data series, unlike the curves plot, there is no zero padding.
* `Show Stack` - if checked, the different curves are shown separately one above the other (see also `Stack Zoom`)
* `Shade Zones` - if checked / and the chart has a power related metrics - shows the power-zones
* `Show Legend` - if checked, shows the legend of the curves included in the chart
* `Show Events` - if checked, shows events (if events are defined)
* `Stack Zoom` - zooms the diagrams if `Show Stack` is checked

### Presets

GoldenCheetah comes with a number of `Presets` for your charts - when creating a new `Athlete` the presets are taken over to the athlete's library - and from that point on, any changes, enhancements of this presets are athlete specific.

![Metric Trends - New Basic](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/MetricTrends_New_Preset.jpg)

The `Presets` view of the dialog box is multi-functional, so besides using a `Preset` to configure a new chart, the dialog box offers a full set of `Preset` administration functions.

* Using a preset
  * `Apply` - applies the settings of the currently selected preset in the list (= takes over the `Curves` defined in the `Preset`)

* Maintain presets
  * `Rename` - change the name
  * `Delete` - removes/delete a preset
  * `Move Up` - moves the selected preset `up` in the list
  * `Move Down` - moves the selected preset `down` in the list

___Note: most preset administrative functions, except for `Apply` and `Add Current`, were moved to the hamburger menu in Trends Sidebar Charts pane. See [Side Bar - Trends View](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts)___

* Get more presets
  * `Import...` - imports an XML File with presets - the imported presets are ADDED to the current preset - the import does not check of duplicates,... (_Note: since the file format of the XML is specific to GoldenCheetah and also contains "serialized" for certain configuration settings, manual creation of a valid XML file is not recommended (and will most likely not work)_)
  * `Export...` - exports ALL presets available in the list to an XML File (_Note: Only by using the `Export...` function you get a valid XML file which can be imported to other GoldenCheetah installations. Please observe - since the file format might differ between GoldenCheetah version, you can only expect this to work when using the same GoldenCheetah version.)
  * `Add current` - adds the chart definition (curves, settings,...) you are currently working on, to the `Preset` list as a new preset. (Basically this feature provides a `Create Preset` function using the settings in focus.

### Curves

The curves are what is actually shown on the charts. The curves can either come from presets, or are defined here by adding them. Also editing / adjustments of existing curves is possible.

![Metric Trends - New Curves](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/MetricTrends_New_Curve.jpg)

* `Edit` - changes the settings of the selected curve
* `+` - opens the dialog to add a new curve
* `-` - removes a curve
* `Up`, `Down` (or `Arrows`) - move the metric up/down within the list - this is useful mainly in "Stack" view, since the sequence of metrics in this list determines the sequence in the stack
* `User sidebar chart settings` - if checked, any curve settings are ignored, and the created chart serves as a proxy for the [Side Bar - Charts](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Trends-view#charts))

### Curves Details

#### Curves - Details - Metric

A large number of commonly used `Metric`s are pre-defined in GoldenCheetah and new ones can added as User Metrics. Each metric determines the data to be shown in the curve/diagram. This option also allows to plot numeric metadata fields defined in [Data Fields](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data-Fields) configuration.

![Metric Trends - New Curve - Metric](https://github.com/user-attachments/assets/4adbb2e9-d557-4d3a-b18c-0ba97afc2d53)

Metrics are computed for each activity and their aggregation method and properties define how the computed values for each activity are combined when there are more than one activity for the aggregation period.

The value will be zero if no activities are included in the aggregation period (Day/Week/Month/Year).

Currently a metric can be used only once in a chart, if you want to plot the same metric using different filters -for example to have separate curves by sport- use a formula containing just the metric name.

For the further settings see: [Curve Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#curve-settings)

#### Curves - Details - Best

`Best`s are user-defined metrics. `Best` delivers curves which show the best value / for a defined period in time / for a defined data series.

![Metric Trends - New Curve - Best](https://github.com/user-attachments/assets/1be20811-c025-4c72-afa9-0ee2f9be2df6))

Supported data series are visible in the drop-down list - starting with `Power`,...

For the further settings see: [Curve Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#curve-settings)


#### Curves - Details - Estimates

_Estimates_ are metric curves derived based on the CP models.

![Metric Trends - New Curve -Estimates](https://github.com/user-attachments/assets/6ed79326-90ac-4b49-af9d-37b910616975)

As parameter you need to choose the CP model to use and the data series to estimate on that model. Since not all models support all data series, depending on the selected model, some data series cannot be selected.

Estimates for sports with power data are computed weekly based on the last 6 weeks of data at startup and when new activities are imported. Maximal efforts in the 2-20’ are required for a good fit and extended CP model requires activities longer than 1hr.

For the further settings see: [Curve Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#curve-settings)

#### Curves - Details - PMC

`PMC` metrics allows to have user defined stress metric (like Long Term Stress, Short Term Stress, Stress Balance and Stress Ramp Rate) depending on any other metric as an input parameter. So you can e.g. define a Stress Metric which only considers "Duration" if you training as an input parameter - (probably not the best example - but just to illustrate the option). 

![Metric Trends - New Curve - PMC](https://github.com/user-attachments/assets/8a3f0c1a-d973-41b9-a45e-6d5fe8f183a6)

As parameter you need to choose the metric for which the Stress shall be calculated and the `Stress Type` which shall be calculated for the selected metric.

For the further settings see: [Curve Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#curve-settings)

#### Curves - Details - Banister

For Banister curves you have to select the curve type, the metric used to quantify training load (BikeStress in this example, but others can be selected s.t. BikeScore, TRIMPS, GOVSS, SwimScore, etc.) and the metric used to quantify performance (Power Index in this example, but it can be any Peak type metric):

![Metric Trends - New Curve - Banister](https://github.com/user-attachments/assets/641850f9-7c60-4894-99aa-ae846ad09afc)

Banister fitting uses all athlete’s activities without filters.

#### Curves - Details - Performance

![Metric Trends - New Curve - Performance](https://github.com/user-attachments/assets/0e893b5d-9d98-47fe-84eb-9de58990137d)

#### Curves - Details - Formula

In this case the curve is generated form a formula written in the same language used for filters, see [Formula Syntax and Expressions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions) for details and beware all metric values are returned in SI units, independently of unit preferences.

Formulas are computed for each activity and the aggregation method specifies how the computed values for each activity are combined when there are more than one activity for the aggregation period.

The value will be zero if no activities are included in the aggregation period (Day/Week/Month/Year).
![Metric Trends - New Curve - Formula](https://github.com/user-attachments/assets/af7666fd-5d68-45ca-ae89-287befbc8ddc)

_NB:_ Average aggregation is weighted by Duration, so it correctly averages formulas computing averages over duration, but may give unexpected results otherwise. An alternative is to define an average type user metric using the [count function](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Creating-User-Metrics#count-function) to set the averaging base.

#### Curves - Details - Measure

![Metric Trends - New Curve - Measure](https://github.com/user-attachments/assets/d4188143-a89f-4555-a1b5-0e18f97a67f6)

### Curve Settings

The `Curve` settings configure how a `Metric`, `Best`, `Estimate`, etc. curve is plotted in your diagram. 

![Curve - Settings](https://github.com/user-attachments/assets/53f74b67-0282-4563-b2e2-4f31f296e137))

* General
  * `Name` - is a user defined name for the curve 
  * `Axis Label / Units` - is the description shown on the axis labels, curves with the same setting share the same y-axis. If you change units settings after chart creation, s.t. from metric to imperial, this field will not change automatically, and you may need to edit it for consistency. This is on purpose to preserve customizations and translations.

* Style and Color
  * `Style` - is the plot style (you can have a line, dots, bars,...)
  * `Symbol` - is an additional marker for the single data point - works for the style, where adding a symbol makes sense
  * `Stack` - is special - it works only for curves where the style is set to `Bar` AND you need to define more that one curve where style is `Bar` - when checking `Stack` for such 2 or more curves then, there is just ONE bar which contains the different curve data as sections in the bar 
  * `Color` - the color to be used for the curve (to select a color, "Mouse-Click" on the color box to open a `Color Chooser` dialog box
  * `Fill curve` - fills the area "below" the curve with a color shade

* Special Options
  * `Highlight Highest` - puts markers on the curve for the `X` highest values (if `0` - no point is marked)
  * `Highlight Lowest` - puts markers on the curve for the `X` lowest values (if `0` - no point is marked)
  * `Highlight Outliers` - puts markers on the curve for the `X` outliers (if `0` - no point is marked)
  * `Baseline` - sets a value for the curve which is considered as `0` regarding the Y-Axis scale (Example: If you set 100 as the `Baseline` for your TSS curve, any value above 100 will be treated as positive, every value below 100 negative so 150 TSS shows +50 on the Y-Axis, 70 TSS shows -30 on the Y-Axis.)
  * `Trend Line` - `No trend Line` or `Linear Trend` or `Quadratic Trend` decides if a `Trend Line` for the curve data is shown at all, and if yes, how the trend is calculated
  * `Smooth Curve` - makes curves with many small peaks/changes better readable/understandable  
  * `Data labels` - if checked, also the value for a data point is shown in the plot

***

## Tree Map

The `Collection Tree Map` is an very useful tool to analyse how your activities distribute - e.g. regarding your "Workout Codes", or equipment (if you maintain it).

What the graphics does is a 2-dimensional map where you can 
* define the 2 Dimensions (here called `First` and `Second`) and
* define the metrics used to calculate the size of a tree/map-segment.

What GoldenCheetah does is to summarize the selected metrics for all selected activities (`Date Range` and `Filter` is considered) and shows for each separate value combination of the configured dimensions, a tile which goes in line with the accumulated metric value for the tile.

_Note: Possible dimensions for `First` and `Second` are all text fields from the activities - details (as defined in the preferences). So like for `Search/Filter` only if you maintain data and the values are consistent, you will get useful output here._

_Note2: Unlike `Search/Filter` the field content is treated as `Case Sensitive`_

The example summarizes `TSS` values, first by `Workout Code` and second by `Keywords` (which in the example data was to defined the bicycle used for a workout).

![Collection Tree Map - First](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CollectionTree_First.jpg)

![Collection Tree Map - Second](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CollectionTree_Second.jpg)

***

If you do a `Mouse-Click` on one of the tiles, the list of activities which added up to this tile are shown - together with their metric values. You can scroll through the list to get some activity detail information displayed.

![Collection Tree Map - Activities](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CollectionTree_ActivityPopup.jpg)


## Power Duration (Critical Mean Maximal)

This curve, also called `MMP` curve is again one of the central and assumed `Standard` ways for analyzing power. Here only the handling / available option are described.

![CP](https://github.com/user-attachments/assets/39031716-9ea2-4022-b0a0-c9605814ea48)

As in most other charts, also here you have several options, and the options partly relate to each other. Knowing which combinations are supported (and also which not) - is important to maximize the use of the chart.

* [Filter](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter) - define chart specific `Search/Filter` criteria 
* [Date Range](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#date-range-selection) - define chart specific `Date Range` settings
_Note: On the `Activities View` the `Date Range` parameter are a drop-down list, where you can select `Date Range` which are then considered in the `Bests` calculation._
* `Data series `- here you have multiple sets of data which can be analyzed in the `MMP` curve style. Important to know is that you also need to check `Show Bests` to show the curve for any of the `Data Series` - otherwise you might see only the `CP Model` curve (for `Data Series` = `Power`, or an empty chart for any other `Data Series`). `Veloclinic Plot` produces the W' plot explained in [Veloclinic Plot (W' plot)](http://veloclinic.com/veloclinic-plot-w-cp-subtraction-plot/).
* `Zone Shading `- if checked, shows the power zones, along the curve. Only has effect for `Data Series` = `Power`.
* `Show Power Profile` - show curves representing percentiles from contributing GC users, coloring separates the central (50%), medium (>50% but < 95% or <50% but >5%), and extremes (>=95% or <=5%). Data used is available at [Power Profile Tables](https://github.com/GoldenCheetah/GoldenCheetah/tree/master/src/Resources/data)
* `Show grid`- if checked, the plot area get's a grid for easier analysis
* `Show Performance Tests` - shows the intervals that have been marked as performance tests. [Set performance tests](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side-Bar_Activities-view#performance-tests)
* `Show Bests `- if checked, shows the `MMP` curve (the best value for point of duration of the X-Axis) for the `Data Series` selected
* `Filter Unique Bests` - The best value with the highest power output and the longest duration is filtered out of each activity. The option [Sustained efforts and matches using power](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Intervals) must be enabled.
* `Show Sustained Eofforts` - Displayed only when under `Menu Bar -> Tools -> Options... -> Intervals` the option [Sustained efforts and matches using power](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Intervals) be enabled.
* Show as Power Index - 
* `Show as percentage` - only for single activities on the `Activities` view - if checked, it shows not the absolute values, but the percentage of the actual activity value in relation to `Bests`
* `Show curve heat` - shows the number of activities, whose maximal power duration is within 10% of the best
* `Show curve heat by date` - ...
* `Shade Intervals` - only for single activities on the `Activities` view - shows separate curves for an interval, if you select it on the `Side Bar` - multiple selection of intervals is possible
* `Delta compare` and `as percentage` - Only for compare mode - shows differences with respect to the first item as absolute values or percentages. 

![CP Model](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/CriticalMeanMaximal_CP_Model_Extended.jpg)

You can show the theoretical CP curve, based on one of GoldenCheetah's models, by going to the `CP Model` tab in the configuration, selecting one of the available models and either using the default parameters (of the model) or adjusting them to your needs.\
___Note:___ to use the Extended model you need some activities longer than 1hr to fit the model.

## Distribution

This chart type allows to show the distribution of either `Activity Data Samples` or `Activity Metric` in different dimensions. 

![Distribution - Activity Data](https://github.com/user-attachments/assets/f05e5751-b3b5-4889-b918-f743fac14ff2)

When choosing `Activity Data Samples` the selected data series applies to the X-Axis, where the time is shown on the Y-Axis:

* [Filter](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter) - define chart specific `Search/Filter` criteria 
* [Date Range](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#date-range-selection) - define chart specific `Date Range` settings
* `Plot` section 
  * `Activity Data Samples` has to be checked for this variant
  * `Data Series Box` - Selection of available activity data series
* `Show` section
  * `Time` - select between `Absolute Time` or `Percentage Time`
  * `Log Y` - if checked, shows the time axis (here Y) in logarithmic scale
  * `With zeros` - if checked, also zeros are considered in the plot
  * `Shade zones` - only for single activities on the `Activities` view - if checked, the power and HR zones are shown (available for data series: `Power`, `Watts per Kilogram` and `Heart rate`) 
  * `Show in zones` - if checked shows the data according to your zone settings (available for data series: `Power`, `Watts per Kilogram` and `Heart rate`)
  * `Use polarized zones` - you need to have `Show in zones` checked as well - if checked, shows for `Power` and `Watts per Kilogram` series the distribution to 3 fix defined zones (I = 0 to 85% of CP, II = 85 to 100% of CP and III > 100% of CP), for `Heartrate` the zones are (I - 0 to 90% of LTHR, II - 90% of LTHR to LTHR, III > 100% of CV) and for `Speed` the zones depend on sport: Run (I - 0 to 90% of CV, II - 90% of CV to CV, III > 100% of CV) and Swim (I - 0 to 97.5% of CV, II - 97.5% of CV to CV, III > 100% of CV).

* `Bin width `- both input field and slider to set the value - defines the X-Size of data range accumulated into one bar of the diagram (the size defined here is not used if `Show in zones` is checked)

_Note: `Bin width`, `Shade Zones` and `Show in Zones` are also available in the drop down area on the upper border of the graphics view pane._

***

![Distribution - Activity Metrics](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/Distribution%20-%20Activity%20Metrics.jpg)

When choosing `Activity Metrics` you can select both X-Axis and Y-Axis metrics from the provided lists. Besides the metrics the only other parameter is the `Color` for drawing and the `Bin width` (like before).

## Summary

___Note:___ This chart was deprecated for v3.6

A summary chart is chart with fixed structure, which displays a summary about the selected `Date Range`. `Search/Filter` settings are considered when creating the charts.

* Contents Section are:
  * Totals, Average, Maximums, Metrics, Model information - the `Metrics` shown are configurable through `Preferences -> Metrics -> Summary` and Model estimates computed weekly, based on the last 6 weeks of data using the CP Extended model, which requires activities with power data longer than 1hr in that period. PMC derived metrics are added automatically using a base metric dependent on activity sport:
    * BikeStress for all Bike
    * GOVSS for all Run
    * SwimScore for all Swim
    * TriScore otherwise

  * Athlete Best - the fields shown are configurable through `Preferences`, results are ordered from best to worst, displayed with the date it happened (today is highlighted) and stress balance (aka TSB) for the day in brackets.
  * Power Zones - the power zones as configured in `Preferences`, considering the `Date Range` settings (as far as they fit to the date ranges in your power zone settings) for Cycling or Running, displayed only when all the involved activities are Rides or Runs, use a sport filter if you have mixed activities.
  * Heart Rate Zones - the heart rate zones as configured in `Preferences`, considering the `Date Range` settings (as far as they fit to the date ranges in your heart rate zone settings) for Cycling or Running, displayed only when all the involved activities are Rides or Runs, use a sport filter if you have mixed activities.
  * Pace Zones - the pace rate zones as configured in `Preferences`, considering the `Date Range` settings (as far as they fit to the date ranges in your pace zone settings) for Running or Swimming, displayed only when all the involved activities are Runs or Swims, use a sport filter if you have mixed activities.
  * "##" Activities - activity list - the fields shown are configurable through `Preferences -> `Metrics -> Summary`

* Configuration of `Summary` chart itself offers:
  * [Filter](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter) - define chart specific `Search/Filter` criteria 
  * [Date Range](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_ChartTypes_Trends#date-range-selection) - define chart specific `Date Range` settings


### Date Range Selection

![Date Range](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/ChartsGeneral_DateRange.jpg)

* `Current selection` - uses the date range active in the `Date Ranges` pane of the `Side Bar`
* `Current selection thru today` - uses the date range active, (like the one before), but limits the `to-date` to the current date
* `From 'date' to today` - starts with the defined `date` and ends today
* `Between 'from' and 'to' ` - does what is says
* `Last `x` (days, weeks, months or years)` - goes backward the given time frame
* `This (week, month, year) prior 'x' ` - subtracts a number of (weeks, months, years) from the actual (week, month, year) to define the new date range (e.g. "This `month` prior `3` " - means the time range 3 month back - so if it is `July` , date range will be `April` ). 

## Calendar
![Trends Calender](https://github.com/user-attachments/assets/bb20c358-75c8-42a6-b35e-63ad9206ddb5)

Provides a full page / monthly / calendar view. Each activity you have done is shown using the same color code like the `Side Bar` -> `Calendar` pane and the `Side Bar` -> `Activities` pane as well as the `Navigator` chart type.

You can choose an entry - which is then highlighted -to switch to the `Activities` view for detailed analysis. Then you can use the backward navigation button on the toolbar to switch back to calendar.

Depending on your preferences, certain data field content is populated as calendar text. The data fields shown as calendar text are those where the check-box `Diary` is checked. Configuration is done in `Options`-> `Data Fields`(https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Data%20Fields)  

## Navigator
![Trends Navigator](https://github.com/user-attachments/assets/8f84fa9e-afef-42ca-96c4-bbb13521a8eb)

Provides a full page `Activities` list. You can apply an additional `Search/Filter` query to reduce the list. And you can add, remove, re-order columns.

The way how to add, remove and re-order of columns in the `Navigator` works the same as `Side Bar` -> `Activities View` -> `Column Header`
(https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Side%20Bar_Activities%20view#activities---column-header)

BACK: [Chart Types](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents#chart-types-and-details)