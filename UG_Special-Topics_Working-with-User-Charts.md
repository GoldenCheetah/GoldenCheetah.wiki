Special Topics: Working with User Charts (Version 3.7)
***
__Contents__ 
* [Introduction](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#introduction)
* [Chart Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#chart-settings)
* [Data Series Program](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#the-series-program)
* [Example Programs](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#example-programs)

__Related Topics__
* [Formula Syntax and Expressions](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions)
* [Creating User Metrics](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Creating-User-Metrics)

# Introduction

The user chart was introduced in version 3.6 and can be used on both `analysis` and `trend views`. Users can write small, simple formulas and programs to generate data to be plotted.

The user chart provides settings to control how data is visualised (bar, pie, scatter, line) and aesthetics such as `size`, `pen styles` and `colors`.

![Work/Time User Chart](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/worktime.png)

In the chart above (on `trends view`) the mean max power data has been used to calculate work aggregated over time. The selection rectangle on a scatter plot has been used which calculates a number of statistics, one of which is a linear regression, yielding an estimate of `CP` and `W'`.

The chart colors and point size have also been configured, including axis limits and axis type (showing as continuous data, but could have used a time axis instead).

For this chart, the data is prepared by a fairly interesting program:

![series program](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/dataseries.png)

If we ignore a bit of the detail and focus in on the heart of this, you can see that the data is prepared using what looks like a fairly torturous formula:

```
work <- sapply(head(meanmax(POWER),3600),(x*i)/1000)[seq(0,3600,30)];
```

This is basically retrieving meanmax power, using the function ```meanmax(POWER)```, truncating the data retrieved to the first hour using the function ```head(..., 3600)``` and then performing a calculation on each element using the function ```sapply(..., (x*i)/1000)```. Lastly the result of this calculation filtered to one point every 30 seconds with a selection at the very end of ```[seq(0,3600,30)]```.

At first glance this probably looks like gibberish ... this page is an attempt to explain how some of this works and enable you to develop your own charts. Along the way you will learn a little about functional programming and become familiar with concepts heavily borrowed from both R and Python.

# Chart Settings

There are three sets of settings, basic `chart` settings such as type, `series` settings such as the formula to prepare data and the color of the curves and lastly, `axis` settings, such as the range or axis style.

![Chart Settings overall](https://github.com/user-attachments/assets/c9d130af-0b62-49db-8626-2c67d21df68b)

**Charts and Plotting Behavior**
* **Single Chart**: If different data series share the same `X units` or `Y units` name under `Series Settings` -> `Edit Data Series`, the graphs will be displayed together in a single chart.
* **Multiple Charts**:
    * If `X units` or `Y units` name are different there will plot multiple Charts.
    * If the ‘Single series per plot’ checkbox is checked, all data series will be plotted in a single chart.
    * Series Grouping : When series are internally separated into groups by the charting engine, typically related to differing X-axes or specific data configurations.
   Note on Series Grouping (Future Feature): While the charting engine internally manages `groups` for plotting, direct user control over placing individual series into user-defined groups for more detailed control (e.g., flexible faceting) is not yet supported. This functionality is planned for future development.

## Chart Settings
![Chart Settings](https://github.com/user-attachments/assets/6e5badb6-69e8-406b-8a0a-fbfc266dda33)


* `Title` - The `title` will be displayed in the chat bar.
* `Sub-Title` -  The `Sub-Title` will display in the chart him self.
* `Description` - Add a description of the diagram here.
* `Type` - Defines how the chart is displayed.
  * `Line Chart`
  * `Scatter Chart`
  * `Bar Chart`
  * `Stacked Bar Chart`
  * `Stacked Percent Bar Chart`
  * `Pie Chart`
* `Layout` - The layout direction controls whether separate charts are laid out left to right horizontally or top to bottom vertically.
* `Legend` - Each chart will have a separate legend which can be placed at the top, bottom, left or right of the chart. It can also be set to 'none' which hides the legend from view.
* `Font scaling` - Adjusts axis labels, annotations, and X/Y axis values.
* `Background` - the color can be fixed but also can be one of the standard colors defined in preferences for a better match with the color theme, the same applies to series colors.
* `Animate` - Animates the plot when the chart is opened.
* `Single series per plot` - You can force each plotted onto its own plot by checking the `single series per plot` checkbox.
* `Refresh for intervals` - forces the execution of the chart program each time the selected intervals change in Analysis sidebar, it is useful for charts showing data or markers for selected intervals, but otherwise better left disabled for performance reasons.

:memo: **Note**: `Animate` setting has been reported to provoke crashes is some setups, if you are experiencing them, please disable `Animate`.

## Series Settings
The series tab lists all the series available, they can be created, edited and removed. Additionally the sequence they appear can also be controlled by moving them up and down in the list. Series at the top of the list will be painted before series at the bottom.

![Series Settings](https://github.com/user-attachments/assets/23e7ec8b-9445-4653-b72c-b03614967cba)

To open the `Edit Data Series` editor, use the `Edit` or `+` button or double-click on a series `Name`.

![Edit Data Series](https://github.com/user-attachments/assets/0f949100-1cee-4c06-a1f8-c29986afa8ed)

When editing a series you write a small program that fetches and formats the data to plot. This program is described below.

* `Series Name` – Label shown in the chart legend.
* `Y units` – Measurement units for the Y-axis values.
* `X units` – Measurement units for the X-axis values.
* `Aggregate` – works in pair with the `Group By` setting for `Date` type x-axes.
* `Line Style` – Defines the appearance of the line (solid, dashed, dot, etc.).
* `Symbol` – Marker shape for data points (circle or rectangle).
* `Color` – Color used for the series line or symbols.
* `Fill Curve` – Fills the area under the line with the selected color. **Only** `Line Chart`
* `Opacity (%)` – Transparency level of linen or symbols.
* `Size/Width` – Thickness of the line or size of symbols.
* `Fast Graphics` – Simplified rendering for faster drawing of large datasets.
* `Show Data Labels` – Displays numeric values next to points. **Only** for `Line` and `Scatter charts`. For `scatter charts`, the `Symbol` must be set.

:memo: **Note**: That ```fast graphics``` means opengl will be used for rendering. This is very fast and highly recommended for plotting sample by sample data. One of the drawbacks of this is the opengl functions used tend to ignore most of the aesthetic options like transparency and datalabels. 

## Axis Settings
Axes are generated from the series settings; the names you use there will be remembered and listed in the axis list. Each axis will automatically be set to continuous and max/min values will adjust to reflect the data you are plotting. You can override these and maintain them directly.

![Axis Settings](https://github.com/user-attachments/assets/9dc294d3-239e-40d8-b4bf-ba0d2367f997)

The axis type can be ```Continuous``` for normal y data such as power, cadence etc. with an option for a ```log scale```.

![Continuous](https://github.com/user-attachments/assets/6a37b026-7284-4013-9196-65b63b35e2f9)

The ```Date``` axis will format in dates, and is useful for the trends view, with an option to `Group By` `Days`, `Weeks`, `Months` or `Years`; which works in pair with the `Aggregate` option for the corresponding series.

![Date](https://github.com/user-attachments/assets/ccbfa7a7-1523-4872-a44a-e4f33edd568b)

Lastly, the ```Time``` view will expect data to be recorded in seconds and will be displayed with a time format eg. 01:23:45, with an optional `Smoothing` to reduce the points in the plot.

![Time](https://github.com/user-attachments/assets/1f65f891-3358-4845-80b0-048ba15d274a)

:memo: **Note**:
* At this point it is not possible to customize major and minor ticks, but this may be added in the future.
* Mixing log scale and date/time axes is not possible at present due to a qt bug.
* Date and Time axis only work as x-axis.

# The Series Program
```
{
    init {
        activities<-0;
    }

    activity {
        # as we iterate over activities
        activities <- activities + 1;
    }

    finalise {
        # we just fetch metrics at the end
        xx <- metrics(date);
        yy <- metrics(BikeStress);
    }

    x { xx; }
    y { yy; }
}
```

The following functions are supported:
* ```init``` - intialise called at the very start
* ```relevant``` - return true or false if the series is relevant for this activity/date range
* ```sample``` - called on analysis view for every data point in the activity
* ```activity``` - called on trends view for every activity in the date range selected
* ```finalise``` - after iterating and before calling x,y (and z,d,t)
* ```x``` - returns the data series x values as a vector
* ```y``` - returns the data series y values as a vector
* ```z``` - returns the data series z values as a vector
* ```f``` - returns the filenames for each point as a vector (for click-thru on a scatter trends chart)

### Functions: x,y,z and f
In order to retrieve, wrangle and prepare data for a series the user writes a small program. Like the user metrics program there are a number of functions available, and are all optional. If you do not provide an ```x``` or ```y``` function nothing will be plotted.

There are four functions that are expected to return data, they are called last:
* ```x``` returns the x-axis data for all points to plot as a ```vector```
* ```y``` returns the y-axis data for all points to plot as a ```vector```
* ```z``` returns an optional set of data to augment the points when hovering over a data point.
* ```f``` returns an optional filename (as returned by the datafilter function ```filename```)

:memo: **Note**: 
```z``` is not currently used, but will be added as an enhancement as development completes.

Typically, when working with activities, ```x``` and ```y``` will be ```SECS``` and a data series like ```POWER```. When working with seasons (on the trends view) ```x``` and ```y``` might be ```DATE``` and a metric like ```BikeStress```.

So, a very simple program on activities view to plot power over time would be as simple as:
```
{
   x { samples(DATE); }
   y { samples(POWER); }
}
```

This program uses the ```samples``` function to retrieve a vector of all sample data in one go. If it needs to do more, such as work with data and perform calculations to generate x and y data then there are other options available.

For obvious reasons the ```x,y,z,d``` and ```t``` functions must all return vectors of the same length. Since each element is related to the same data point. ie. ```x[0]```, ```y[0]```, ```z[0]```, ```d[0]``` and ```t[0]``` are all related to ```'point'[0]```.

### Functions: relevant, init and finalise

The ```init``` function is always called, regardless of anything else. It is an opportunity to set variables and get ready. Typically it is used to set values to a starting point. It is called _before_ ```relevant```.

The ```relevant``` function returns a zero or non-zero value to indicate if this data series is relevant to the plot. For example, if you are plotting power related data and the power series is not present in the activity you might return a zero value. This means that no further processing will take place (and make your plotting a little faster).<br>
Here are a few examples of the data series:

* T - Time
* D - Distance
* S - Speed
* P - Power
* H - Heartrate
* C - Cadence
* N - Torque
* A - Altitude
* G - GPS
* L - Slope
* W - Windspeed
* E - Temperature
* V - "Vector" aka Left/Right pedal data
* O - "Moxy" SMO2/Haemoglobin
* R - Garmin Running Dynamics


In this example, smoothed power is being plotted, but only if POWER is present in the activity:
```
{
    relevant { Data contains "P"; }

    x { samples(SECS); }
    y { smooth(samples(POWER),sma,centered,25); }
}
```

The function ```finalise``` is called just before calling ```x,y,z,d``` and ```t```. This is an excellent opportunity to either finish off calculations (see iterating with the ```sample``` or ```activity``` function below). 

In many cases the ```finalise``` function might be the only thing you do (aside from ```x``` and ```y``` to return the data). If you avoid using iteration, and instead collect data using functions like ```meanmax```. ```samples``` and ```metrics``` then you should do this in the finalise function.

Here is an example from a trends plot that fits a model to filtered mean-maximal power data to draw a power-duration curve. Note how the program prepares two variables ```xx``` and ```yy```, these are the values returned by ```x``` and ```y``` functions. We will explain the ```lm``` and ```efforts``` functions later, so don't worry too much about the details at this point.

__IMPORTANT__: The variables ```x``` and ```i``` have special meaning (which will be covered below), you should avoid ever using variables with these names as unexpected things will happen !!.

```
{

    finalise {
        # raw data to fit with, just first 20 minutes
        mmp <- meanmax(POWER);
        len <- length(mmp);
        efforts <- meanmax(efforts);
        secs <- seq(1,1200,1)[efforts]; # limit to first 1200s
        mmp <- mmp[i<1200][efforts];    # limit to first 1200s


        # fit starting values, then LM fit the Morton 3p model to first 20 min data
        cp <- 200; W<-11000; pmax <- 1000;
        fit <- lm((W / (x - (W/(cp-pmax)))) + cp, secs, mmp);

        # success, generate prediction data
        if (fit[0] <> 0) { 
            annotate(label, "CP", round(cp));
            annotate(label, "W'", round(W));
            annotate(label, "CV=", round(fit[2]*100)/100, "%");
            xx <- seq(1, len, 1);
            yy <- sapply(xx, (W / (x - (W/(cp-pmax)))) + cp); 
        }

    }

    x { xx; }
    y { yy; }
}
```

### Functions: iterating with sample, activity and sapply

When the user chart is present on the ```Analysis``` view an additional function ```sample``` is called once for each sample in the activity in sequence. i.e. to iterate over activity data points.

When the user chart is present on the ```Trends``` view, it will call ```activity``` to iterate over each activity in date range selected, in its body the iterated activity becomes the current activity for all functions which use it. 

These iteration functions may be useful for collecting data and computing across the activity. In practice this is less likely, since the ```sapply``` function also allows you to iterate over activities, samples and any other vectors s.t. measures, intervals, bests, etc.

So for example, these two programs are equivalent (put aside the ```c()``` and ```append()``` functions we will explain them later).

#### Iterating with sample()

Plotting power above CP as a data series, collecting the series by iterating.

```
{
    init { xx <- c(); yy<- c(); }

    sample {
        append(xx, max(0,POWER-config(cp)));
        append(yy, SECS);
    }

    x { xx; }
    y { yy; }
```

#### Iterating with sapply()

Plotting power above CP by using ```sapply``` with a vector of all data samples. When using ```sapply``` the 2nd parameter is an expression to evaluate for each element in the vector. Variables ```x``` refer to the value being evaluated and ```i``` refer to the index in the vector.

```
{
    finalise {
        xx <- samples(SECS);
        yy <- sapply(samples(POWER), { max(0, x - config(cp)); } );
    }

    x { xx; }
    y { yy; }
}
```

#### Iterating with activity()

Plotting configured Bike CP as a data series by iterating over activities in the selected date range of Trends View:

```
{
    init { xx <- c(); yy<- c(); }

    activity {
        if (isRide) {
            append(xx, Date);
            append(yy, config(cp));
        }
    }

    x { xx; }
    y { yy; }
}
```

Alternatively the [activities() function](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Formula-Syntax-and-Expressions#activitiesfilter-expression-expression---since-v36) allows to apply an expression to a filtered list of activities. 

### Retrieving curve data

Often you want to avoid recomputing the same data series as you plot, a good example is when plotting models and actuals and wanting to compute the residuals. In this case the ```curve(series, x|y|z|d|t)``` function is really handy. It will fetch the data from another curve to avoid having to calculate again.

Here is an example, a plot of normalised residuals for a model fit against bests data, where two other curves are called _Model_ and _Bests_:
```
{

    finalise {
        yy <- curve(Model, y);
        res <- curve(Bests, y) - yy;
        sigma <- stddev(res);
        res <- res / sigma;
        annotate(label, "Standard Deviation", sigma);
    }

    x { yy; }
    y { res; }
}
```

:memo: **Note**: You must make sure the curves data you are retrieving is ordered above this series in the series list to ensure it is computed before this curve.

### Adding annotations to the chart

It is possible to display label texts next to the legend (and they will follow the legend position wherever you choose to place it). 

Within the program you call the function ```annotate``` with as many paramters as you like. It will turn each parameter into a text and then join them together with a space.

We saw an example above where the model fit parameter estimates are displayed at the top of the chart with the code:

```
annotate(label, "CP", round(cp));
annotate(label, "W'", round(W));
annotate(label, "CV=", round(fit[2]*100)/100, "%");
```

The first parameter, ```label``` is just a symbol to say what kind of annotation we are adding. At this point in time we support the following annotation types, others will follow.

```
annotate(label, "CP ", config(cp), " watts"); # add some labels to the top of the chart
annotate(lr, solid, "red"); # add a linear regression for the current series with style solid and color red
annotate(vline, "Average Cadence", solid, mean(xx)) # add a vertical line for mean xx
annotate(hline, "Average Power", solid, mean(yy)) # add a horizontal line for mean yy
annotate(voronoi, kmeans(centers, 50, xx, yy)); # overlay a voronoi diagram (make sure xx and yy have common dimensions/normalise them)
```

For example, the following code will add vertical line markers for start and stop of selected intervals in an Activities chart with Time x-axis:
```
sapply(intervalstrings(name),
       {
           if (intervals(selected)[i]) {
               annotate(vline, x, dot, intervals(start)[i]);
               annotate(vline, x, dash, intervals(stop)[i]);
           }
       });
```
and this one a vertical line for each event in the current season in a Trends chart with a Date x-axis:
```
sapply(events(date), { annotate(vline, events(name)[i], solid, x); });
```

## Example Programs

### Example using XData

For running activities containing Running Dynamics data, STEPLENGTH is available as an EXTRA XData field, this example plots the sample by sample data with an average annotation:
 
```
{
    relevant {
        Data contains "R";
    }

    finalise {
        # we just fetch samples at end
        xx <- xdata("EXTRA", secs);
        yy <- xdata("EXTRA", "STEPLENGTH");
        annotate(label, "AVG", round(mean(yy)));
    }

    x { xx; }
    y { yy; }
}
```

### Example using Intervals in Activities View

The following code plots HR as a percentage of Heart Rate Reserve for the first interval selected in the side bar, or the whole activity when no interval is selected, plus an average line marker:

```
{
    relevant {
        Data contains "H";
    }

    init {
        HRR<-config(maxhr)-config(rhr);
    }

    finalise {
        # we just fetch samples at end
        sel <- nonzero(intervals(selected));
        start <- length(sel)=0 ? 0 : intervals(start)[sel][0];
        stop <- length(sel)=0 ? length(samples(SECS)) : intervals(stop)[sel][0];
        idx <- seq(lowerbound(samples(SECS),start), lowerbound(samples(SECS),stop), 1);
        xx <- samples(SECS)[idx];
        yy <- 100*(samples(HEARTRATE)[idx]-config(rhr))/HRR;
        annotate(label, "Avg", round(mean(yy)));
        annotate(hline, "HRR% Avg", solid,round(mean(yy)));
    }

    x { xx; }
    y { yy; }
}
```

### Example using Intervals in Trends View

Suppose you have test intervals named "My Test Segment" for this example, they may be maximal efforts over the same route or submaximal efforts at a constant heart rate or whatever you want to track, and you want to plot the average power (or speed) over time for them in a Scatter chart in Trends view, the following code filters intervals in the selected date range and plots the data, with the ability to drill-down to the corresponding activity clicking a data point:

```
{
    init {
        idx <- nonzero(sapply(intervalstrings(name), x="My Test Segment"));
    }
    x { intervals(date)[idx]; }
    y { intervals(Average_Power)[idx]; }
    f { intervalstrings(filename)[idx]; }
}
```

### Example using mean maximal power data and configured model parameters

The following code plots 2 series using the same x-axis in seconds, typically using a log scale. The first series is called `Power` and represents the mean maximal power for the selected ride if used in Activities view or the selected date range in Trends view:

```
{
    relevant {
        Data contains "P";
    }

    finalise {
        mmp <- meanmax(POWER);
        secs <- seq(1,length(mmp),1);
        multiuniq(mmp,secs);
    }
    x { secs; }
    y { round(mmp); }
}
```

The second series is the Morton 3 parameters model using Pmax, CP and W' configured athlete's zones:

```
{
    relevant {
        Data contains "P";
    }

    finalise {
        # Morton 3 param model
        secs <- curve(Power, x);
        model <- config(cp) + config(w')/(secs+config(w')/(config(pmax)-config(cp)));
        annotate(label, "Pmax", config(pmax)); 
        annotate(label, "CP", config(cp));
        annotate(label, "W'", config(w'));
    }

    x { secs; }
    y { round(model); }
}
```
### Slope Histogram example chart

This chart plots a Histogram of time at slope % with configurable bin width, it can be displayed as a bar chart:

```
{
    relevant {
        Data contains "L";
    }
    finalise {
        # we just fetch samples at end
        binWidth <- 2;
        slope <- sort(ascend, binWidth*round(samples(SLOPE)/binWidth));
        xx <- uniq(slope);
        yy <- aggregate(slope, slope, count)*RECINTSECS;
    }
    x { xx; }
    y { yy; }
}
```

If you want to accumulate distance instead of time, it is slightly more involved but it can be accomplished in a similar way accumulating speed by slope using multisort to keep vectors in sync:

```
{
    relevant {
        Data contains "L" and Data contains "S";
    }

    finalise {
        # we just fetch samples at end
        binWidth <- 2;
        slope <- binWidth*round(samples(SLOPE)/binWidth);
        speed <- samples(SPEED)*RECINTSECS/3600;
        multisort(ascend, slope, speed);
        xx <- uniq(slope);
        yy <- aggregate(speed, slope, sum);
    }

    x { xx; }
    y { yy; }
}
```
***

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)