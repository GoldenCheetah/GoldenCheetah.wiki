# Introduction

The user chart was introduced in version 3.6 (under development) and can be used on both analysis and trend views. Users can write small, simple formulas and programs to generate data to be plotted.

The user chart provides settings to control how data is visualised (bar, pie, scatter, line) and aesthetics such as size, pen styles and colors.

![Work/Time User Chart](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/worktime.png)

In the chart above (on trends view) the mean max power data has been used to calculate work aggregated over time. The selection rectangle on a scatter plot has been used which calculates a number of statistics, one of which is a linear regression, yielding an estimate of CP and W'.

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

There are three sets of settings, basic _chart_ settings such as type, _series_ settings such as the formula to prepare data and the color of the curves and lastly, _axis_ settings, such as the range or axis style.

## Chart Settings
![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartsettings.png)

The title will be displayed at the top of the chart, whilst the chart type is one of ``bar``, ``pie``, ```line``` and ```scatter```.

The layout direction controls whether separate charts are laid out left to right ```horizontally``` or top to bottom ```vertically```. Multiple charts are created when different x-axes are used or series are put into 'groups'.

Each chart will have a separate legend which can be placed at the top, bottom, left or right of the chart. It can also be set to 'none' which hides the legend from view. 

## Series Settings
![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartserieslist.png)

![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartseriessettings.png)

## Axis Settings
![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartaxislist.png)

![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartaxissettings.png)

# The User Chart Program
TODO

# Getting and Preparing data

## Working with Activities
TODO

## Working with Seasons
TODO

## Working with vectors
TODO

# Worked Examples

## Work/Time Plot
TODO

## Banister and PMC Plot
TODO

## Moxy Data and Smooting
TODO

## W' Fatigue Pie Chart
TODO