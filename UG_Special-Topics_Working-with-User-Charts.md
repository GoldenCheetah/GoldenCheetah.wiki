### Table of Contents
[Introduction](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#introduction)

[Chart Settings](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#chart-settings)

[Data Series Program](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#the-series-program)

[Working with Vectors](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#working-with-vectors)

[Working with Dates and Times](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#working-with-dates-and-times)

[Working with Sports Data and Models](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#working-with-sports-data-and-models)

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

Separate plots are created for each X-axis, so if you use the same x-axis for all data series they will be plotted together. You can force each onto its own plot by checking the 'single series per plot' checkbox.

Note that each series can also be placed in a ```group``` to control this in a more detailed way (series being grouped together with a common ```group```, this is not supported yet but will be developed to support more flexible faceting in the future.

## Series Settings
![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartserieslist.png)

The series tab lists all the series available, they can be created, edited and removed. Additionally the sequence they appear can also be controlled by moving them up and down in the list. Series at the top of the list will be painted before series at the bottom.

![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartseriessettings.png)

When editing a series you write a small program that fetches and formats the data to plot. This program is described below.

Additionally need to specify the units for the x and y axes along with the main aesthetic options, most of which should be self explanatory.

Note that ```fast graphics``` means opengl will be used for rendering. This is very fast and highly recommended for plotting sample by sample data. One of the drawbacks of this is the opengl functions used tend to ignore most of the aesthetic options like transparency and datalabels. 

## Axis Settings
![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartaxislist.png)

Axes are generated from the series settings; the names you use there will be remembered and listed in the axis list. Each axis will automatically be set to continuous and max/min values will adjust to reflect the data you are plotting. You can ovverride these and maintain them directly.

![](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/userchartaxissettings.png)

The axis type can be ```continuous``` for normal y data such as power, cadence etc. The ```date``` axis will format in dates, and is useful for the trends view. Lastly, the ```time``` view will expect data to be recorded in seconds and will be displayed with a time format eg. 01:23:45.

You can use a ```log scale``` and also define the max and minimum values to use for the scale, if you would like to override the automatically generated settings.

__NOTE__:
* At this point it is not possible to customise major and minor ticks, but this may be added in the future.
* Mixing log scale and date/time axes is not possible at present due to a qt bug.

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
* ```z, d, t``` - augmenting x,y data with additional info

### Functions: x,y,z,d and t
In order to retrieve, wrangle and prepare data for a series the user writes a small program. Like the user metrics program there are a number of functions available, and are all optional. If you do not provide an ```x``` or ```y``` function nothing will be plotted.

There are four functions that are expected to return data, they are called last:
* ```x``` returns the x-axis data for all points to plot as a ```vector```
* ```y``` returns the y-axis data for all points to plot as a ```vector```
* ```z``` returns an optional set of data to augment the points when hovering over a data point.
* ```d``` returns an optional date to augment the points when hovering over a data point.
* ```t``` returns an optional time (in seconds) to augment the points when hovering over a data point.

__NOTE__: 
```z```,```d``` and ```t``` are not currently used, but will be added as an enhancement as development completes.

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

The ```relevant``` function returns a zero or non-zero value to indicate if this data series is relevant to the plot. For example, if you are plotting power related data and the power series is not present in the activity you might return a zero value. This means that no further processing will take place (and make your plotting a little faster.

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

When the user chart is present on the ```Trends``` view, it will call ```activity``` to iterate over each activity in date range selected. 

These iteration functions may be useful for collecting data and computing across the activity. In practice this is less likely, since the ```sapply``` function also allows you to iterate over activities and sample.

So for example, these two programs are equivalent (put aside the ```c()``` and ```append()``` functions we will explain them later).

__Iterating with sample()__

Plotting power above CP as a data series, collecting the series by iterating.

```
{
    # xx is an empty vector using
    init { xx <- c(); yy<- c(); }

    sample {
        append(xx, max(0,POWER-config(cp)));
        append(yy, SECS);
    }

    x { return xx; }
    y { return yy; }
```

__Iterating with samples() and sapply()__

Plotting power above CP by using ```sapply``` with a vector of all data samples. When using ```sapply``` the 2nd parameter is an expression to evaluate for each element in the vector. Variables ```x``` refer to the value being evaluated and ```i``` refer to the index in the vector.

```
{
    finalise {
        xx <- samples(SECS);
        yy <- sapply(samples(POWER), { max(0, x - config(cp)); } );
    }

    x { return xx; }
    y { return yy; }
}
```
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

__NOTE:__ You must make sure the curves data you are retrieving is ordered above this series in the series list to ensure it is computed before this curve.

### Adding annotations to the chart

It is possible to display label texts next to the legend (and they will follow the legend position wherever you choose to place it). 

Within the program you call the function ```annotate``` with as many paramters as you like. It will turn each parameter into a text and then join them together with a space.

We saw an example above where the model fit parameter estimates are displayed at the top of the chart with the code:

```
annotate(label, "CP", round(cp));
annotate(label, "W'", round(W));
annotate(label, "CV=", round(fit[2]*100)/100, "%");
```

The first parameter, ```label``` is just a symbol to say what kind of annotation we are adding. At this point in time we only support labels, but will undoubtedly add other kinds of annotations such as text boxes, arrows, lines and rectangles.

### Relationship with R and Python

Many of you will have noticed how much of the syntax we use is closely related to the R programming language. We did this to help experts come to this easily, give new users a gentle introduction to enable them to use R in the future and lastly, embracing a mature and well considered language instead of just inventing yet another one. 

You can, of course, use R and Python charts too, this user chart is intended to be a slightly more accessible way for users to create their own analyses. 

# Working with vectors

A vector is a fancy name for a 1 dimensional array, a list of numbers. It originates from mathematics, which defines a vector as an ordered set of numbers. 

In GoldenCheetah we use vectors to work with time-series data. So for example we might work with a vector that contains the heartrate readings for an entire ride, or the values for CTL for an entire season.

__NOTE:__ We only support vectors of numbers, you cannot create a vector of strings or boolean values. This is to simplify the interpreter. If you need more advance features then you may prefer to use the Python or R charts.

__NOTE:__ Some functions will return a vector of __dates__. In this case the dates are returned as numerical values calculated as the number of days since 1900/01/01. When working with dates you can express them using a string such as ```"1815/06/15"``` which will evaluate as ```-30881```. The [Working with Dates section](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-User-Charts#working-with-dates-and-times) below describes how you can manipulate dates and perform simple arithmetic with them.

### Creating a vector 

The ```c()``` function can be used to create a vector, it takes 1 or more parameters, which are numbers or names of other vectors and creates a vector containing them all.
```
a<-c(1,2,3,4,5);
```

Creates a vector of 5 entries and assigns it to a. A would now contain:
```
[1,2,3,4,5]
```
### Vector arithmetic

All operations are vectorized, this means that you can add, divide, perform trig functions with them. All elements in a vector are processed together. if one vector is smaller than the other (or is just a single value) then it is repeated to match the other. Here are some examples:

```
a<-c(1,2,3,4,5);
b<-a+2;
# b now contains [3,4,5,6,7]
d<-a+c(1,2);
# d now contains [2,4,4,6,6]
b<-10/a;
# b now contains [10,5,3.333,2.25,2]
```

### Creating a sequence or repeated set of numbers

The ```seq()``` function can be used to create a sequence of numbers, and takes three arguments; __start__, __stop__, __step__. Here are some examples:

```
a <- seq (0, 10, 2);
# a now contains [0,2,4,6,8,10]

a <- seq(10, 0, -2);
# a now contains [10,8,6,4,2,0]
```

The ```rep()``` function can be used to create a repeated set of numbers and takes two arguments; __value__, __count__. Here is an example:

```
a<-rep(1,10);
# a now contains [1,1,1,1,1,1,1,1,1,1]
```

### Indexing into a vector

You can use the ```[``` and ```]``` operators to index into a vector, where the argument in the brackets lists the members of the vector by position that you want. Here are some examples:

```
a <- c(1,2,3,4,5);
b <- a[0];
# b will now contain the value 1, since indexes start from 0

d <- a[c(1,2,3)];
# d will now contain the values [2,3,4]

e <- c(3,4);
f <- a[e];
# f will now contain the values [4,5]
```

### Selecting and filtering a vector

It is also possible to use the ```[``` and ```]``` operators with a logical expression that returns true or false, in order to select entries from a vector. Within the logical expression the values ```x``` and ```i``` are available and contain the element being evaluated and their position in the vector. Here are some examples:

```
a<-c(1,2,3,4,5,6,7,8,9,10);
b<-a[x<5];
# b now contains [0,1,2,3,4]

c<-a[i>4]
# c now contains [6,7,8,9,10] remember index starts at 0
```

### Chopping vectors with mid(), head() and tail()

To get a section of a vector you can use ```mid(v, pos, count)```, ```head(v, count)``` and ```tail(v, count)```, where v is a vector. Of course these could easily be replaced with a selection above, but for more readable code, and ultimately convenience, these functions help you get sections of a vector. Here are some examples:

```
a<-c(1,2,3,4,5,6,7,8,9,10);
b<-head(a,5);
# b now contains [1,2,3,4,5]

d<-tail(a,5);
# d now contains [6,7,8,9,10]

e<-mid(a,2,3);
# e now contains [3,4,5]
```

### Simple vectorised functions

There are a few functions that will be useful when working with vectors and they do as you would expect; these include ```sum(v)```, ```mean(v)```, ```max(v)```, ```min(v)```, ```count(v)``` and ```length(v)``` which respectively do pretty much what you would expect. Here are some examples:

```
a<-c(1,2,3,4,5);
b<-length(a);
# b now contains 5
d<-sum(a);
# d now contains 15
e<-max(a);
# e now contains 5
f<-min(a);
# f now contains 1
```

__NOTE__:
For all of these functions except ```length()``` you can pass multiple vectors or numbers and it will operate on them all. e.g.

```
a<-c(1,2,3,4,5)
b<-sum(a,6,c(7,8,9));
# b now contains 45
```

The ```length()``` function will return 0 if the variable is not a vector of values. e.g.

```
a<-10
b<-length(a);
# b contains 0
a<-c(10)
b<-length(a)
# b contains 1
```

### Append and Remove elements in-situ

By now you will no doubt have noticed that these operations generally return copies of the data. From a functional programming perspective this is very useful, but from a performance perspective it can be rather expensive. Especially if we are performing operations over and over.

For this reason, we have implemented ```append(v, expr [, pos])``` and ```remove(v, pos, count)``` functions. In both cases ```v``` __must__ reference a variable, since we are applying directly rather than working on copies.

Here are some examples:
```
a<-c(1,2,3,4,5)
append(a, c(6,7));
# a now contains [1,2,3,4,5,6,7]
append(a, 3.5, 3);
# a now contains [1,2,3,3.5,4,5,6,7]
remove(a, 3, 1);
# a now contains [1,2,3,4,5,6,7]
remove(a, 3, 3);
# a now contains [1,2,3,7]
```

### Iterating using sapply

The ```sapply()``` function allows us to iterate over a vector applying an expression as we go, the results of which are returned as a vector. The expression can refer to the variables ```x``` and ```i``` for the element value and position respectively. Additionally, the expression can refer to other variables. E.g:

```
a<- c(1,2,3,4,5);
b<- c(10,20,30,40,50);
d<- sapply(a, { b[i] / x; });
# d contains [10, 10, 10, 10, 10]
e <- sapply(a, { x<3 ? i : -1; });
# e contains [ 0, 1, -1, -1, -1 ]
```

### Sorting using sort and argsort

You can sort a vector using the ```sort()``` function, it will be sorted in __situ__. ```sort``` does NOT return a vector of sorted values, it sorts the items in the vector supplied, returning a count of items sorted. e.g.

```
a<-c(3,6,2,6,1,99,-2);
b<-sort(ascend, a);
# a contains [-2, 1, 2, 3, 6, 6, 99]
# b is 7
```

But when we are working with x,y data we need to sort the x and y values together, so ```sort()``` will also accept a list of vectors to sort. Each entry will be resorted in the same way as the first list. E.g.

```
a<-c(5,4,3,2,1);
b<-c(9,8,6,7,2);
sort(ascend, a, b);
# a is now [1,2,3,4,5]
# b is now [2,7,6,8,9]
```

There is no limit to the number of vectors you can pass to ```sort```, so that helps if we want to work with lots of aligned vectors for say returning x,y,z,d and t.

One other use case might be for getting the top n values, and sorting the x,y pair for those together. For this we also have ```argsort()```. It will return an order index into the vector, with each entry being a reference into the original vector. Lets look at an example;

```
a<-c(5,7,2,-2,100,0);
b<-argsort(ascending, a);
# b now contains [3,5,0,1,4] 
```

So position 0 in b refers to position 3 in a, position 1 in b refers to position 5 in a and so on. We could dereference using this index to get a sorted list:

```
d<-a[b]; # remember we can index into a vector with another vector
# d now contains [-2,0,2,5,7,100]
```

So, if we wanted to be efficient, we could use this to get the top n values from two aligned vectors:

```
a <- c(9, -2, 100, 3, 6);
b <- c(1,  2,   3, 4, 5);
top2 <- head(argsort(ascend, a),2); # only want the 2 smallest values
e <- a[top2];
f <- b[top2];
# e contains [-2, 3]
# f contains [ 2, 4]
```

We could obviously achieve the same with ```sort``` and multiple lists (and internally the ```sort``` code uses an ```argsort``` to do this anyway), but when working with large numbers of data points this can be more efficient and we may also want to do other things besides working out the top n.

__SIDE NOTE__:
From a purist, functional programming perspective, that ```sort``` updates the vector passed rather than returning a vector is considered very bad practice (the same can also be said for ```append``` and ```remove``` above). All vectors should be immutable. If you are an 'fp purist' feel free to combine ```argsort``` and dereferencing to sort multiple lists in a pure manner, the rest of us will cheat and write code that confuses others. Lastly, the ```argsort``` function is modelled on the Python numpy function with the same name, there are a lot of tutorials on-line explaining how it might be used, if you are struggling to follow they may be of use.

### Binary search with lowerbound

Occasionally you will want to find a value in a vector. The ```lowerbound(list, lower)``` function will search the list (it MUST be sorted ascending) for the first value that is higher than lower. Under the covers this uses a binary search so is very fast.

One use-case for this might be looking at PD data to find how long you can last at a particular wattage:

```
## time to exhaustion at 300w, where model prediction is in yy
## and time is in secs. we copy and sort then use lowerbound
## to find TTE point at 300 watts
lbyy <-yy; lbsecs<-secs; sort(ascend, lbyy,lbsecs);
annotate(label, "300W TTE=", lbsecs[lowerbound(lbyy,300)]);
```

__ASIDE:__ lowerbound is modelled after the standard C function std::lower_bound. Internally it uses this function to perform the search.

### De-duplicating with uniq and arguniq

In a similar vein to the sort and argsort functions above, ```arguniq``` will return an index into the unique entries for a vector, it does not require the list to be sorted and is stable; the returned index will always reference the first element by position when there are duplicates. ```uniq``` will de-duplicate a vector by removing duplicates, you can synchronise lists by passing more than one as parameters, in which case the same element by index will be removed in accordance with the first list.

Here are some examples:
```
a<-c(1,3,5,3,6,7,4,5,7);
b<-arguniq(a);
# b now contains [0,1,2,4,5,6]
uniq(a);
# a now contains [1,3,5,6,7,4,5]
a<-c(3,4,3,6,7,6,2);
b<-c(1,2,3,4,5,6,7);
uniq(a,b);
# a now contains [3,4,6,7,2]
# b now contains [1,2,4,5,7]
```
__ASIDE:__
When fitting models to full MMP data it is highly recommended to run ```uniq()``` on the input. There are large numbers of duplicated y values at longer durations that can be removed to avoid bias at longer durations and also to improve performance when fitting the model. This is less of a problem if you choose to truncate to the first 20 minutes of data. For example:
```
mmp <- meanmax(POWER);
secs <- seq(1,length(mmp),1);
uniq(mmp,secs); # remove duplicate y values
```

### Smoothing noisy data

The ```smooth()``` function will return a vector of data with a smoothing algorithm applied. At present there are two types:

* ``sma`` is the simple moving average algorithm and takes two parameters, the first defines the windowing policy: forward, backward or centered, and the second is the window size. We recommend always using an odd number for the window size when centered.

* ``ewma`` is the exponentially weighted moving average algorithm and takes a single pararameter ``alpha`` which is the weighting to use, and must be between 0 and 1. The default is 0.3 if the value supplied is out of bounds.

Some examples:
```
power <- smooth(samples(POWER), sma, centered, 15);
# power contains sample data smoothed
bikestress <- smooth(metrics(BikeStress), ewma, 0.01);
# bikestress contains a smoothed trend of bikestress for the date range
```

Trend lines can also be created using the ```lr()``` function, which is described below (or by just selecting the area on a chart, since a linear trend line is always added for the selection).

# Working with dates and times

### Date arithmetic

All dates are stored as numbers, where the value is days since 1900/01/01. These values can be negative (and  this is supported), but is generally not likely since most activity data tends to be recent and certainly since the advent of portable sensors and bike computers which is well after 1st January 1900.

This scheme has been adopted to make it easy to perform arithmetic, dates can be subtracted from and added to in order to calculate ranges and day counts. Additionally, you can represent a date using a string based format ```"yyyy/mm/dd"```.

It is perfectly valid to perform arithmetic on dates:

```
a<- "2020/01/01";
# a now contains 43830
b<- a-365;
# b now contains 43465
```

### Days since, Weeks since, Months since

Dates are stored internally as days since 1900/01/01. We can use ```week(date)``` to convert a date from days since 1900/01/01 to weeks since 1900/01/01. This is useful for grouping by weeks. To convert back to a date we can use ```weekdate(week)``` to get the date for the start of that week.

Similarly ```month(date)``` will convert a date to the number of months since 1900/01/01 and ```monthdate(month)``` will revert back to a date for the first day of the month. Here are some examples;

```
a<-"2020/04/20";
# a now contains 43939, the number of days since 1900/01/01
b<-month(a);
# b now contains 1443, the number of months since 1900/01/01
d<-monthdate(b);
# d now contains 43920, which is "2020/04/01" as days since 1900/01/01
```

### Getting the current daterange and today

When plotting data for a season we typically use dates on the x-axis. If you want to get access to the current date selection (managed outside the chart on the sidebar) you can use the function ```daterange(start|stop)```. It will return a single value as days since 1900/01/01.

Additionally, if you want to know what today's date is (perhaps to plot date up to and including today) you can retrieve it via the ```today``` symbol.

```
a<- today;
# on the 5th April 2020 a would contain 43924
b<- daterange(start);
# for a date range starting 1st January 2020 b now contains 43829
```

### Date selection and comparison

When working with vectors of dates you can select using the same indexing schemes you would for numbers. It is perfectly valid to compare values with dates. For example:

```
bs<-metrics(BikeStress, "1900/01/01", today);
date<-metrics(date, "1900/01/01", today);
# bs and date contains a value for every activity ever imported
c <- bs[sapply(date, { x > "2020/01/01" ? i : -1 })];
# c now contains only values from 1st January 2020
```

### Activity samples, seconds and time

When working with samples data the ```SECS``` value starts from ```0```, and represents the time in seconds since  the start of the activity.

The recording interval for the activity can be retrieved via ```recIntSecs``` which is typically 1 but can be lower for high resolution devices e.g. 0.25s for a track SRM power meter, or longer for lower resolution devices e.g. 5 or 15s for old Heartrate devices.


# Working with sports data and models

### Accessing Activity samples

The ```samples()``` function will return a vector of the channel or data series from all of the activity data points. It has a single parameter, the data series name. There are a wide range of data series that can be present in each sample, these are:

__General Data Series__
* ```SECS``` - time of data point in ride
* ```CADENCE``` - in rpm 
* ```HEARTRATE``` - in bpm 
* ```DISTANCE``` - in km
* ```SPEED``` - in kph 
* ```TORQUE``` - in nm
* ```POWER``` - in watts
* ```ALTITUDE``` - in meters
* ```LON``` - gps longitude
* ```LAT``` - gps latitidue
* ```HEADWIND``` - in meter per second
* ```SLOPE``` - in degrees
* ```TEMPERATURE``` - in centigrade
* ```BALANCE``` - as a percentage

__Garmin specific series__
* ```LEFTEFFECTIVENESS``` ```RIGHTEFFECTIVENESS``` ```LEFTSMOOTHNESS``` ```RIGHTSMOOTHNESS``` ```SMO2``` ```THB``` 
* ```RUNVERT``` ```RUNCADENCE``` ```RUNCONTACT``` ```LEFTPCO``` ```RIGHTPCO``` ```LEFTPPB``` ```RIGHTPPB``` ```LEFTPPE```
* ```RIGHTPPE``` ```LEFTPPPB``` ```RIGHTPPPB``` ```LEFTPPPE``` ```RIGHTPPPE```

As well as the ```samples()``` function these symbols will also resolve to the current data point value when iterating using the ```sample``` function in the series program. In the example below, the ```xx``` and ```exex``` vector will be identical.

```
{
    init { xx <- c(); }

    sample {
       append(xx, TEMPERATURE);
    }

    finalise {
       exex <- samples(TEMPERATURE);
    }
}
```
__NOTE:__
The ```samples()``` function will only return samples for the currently selected activity (or more specifically, only for activities that have been opened). This is to avoid accidentally opening every activity if it is used when processing a date range on the trends view.

### Accessing Activity metrics

The ```metrics()``` function will return a vector containing the metric value for every activity in the currently selected date range, or you can also (optionally) pass a start and a stop date range. 

When working with your own date range you will use the form: ```metrics(BikeStress, "2020/07/01", "2020/07/31")```. This will return a vector of BikeStress for July 2020. Both the start and stop dates are optional, if only one date is provided it will return a vector from that day through to the current date.

There are over 300 metrics in version 3.5 of GoldenCheetah, so rather than list them all here, we will just point out that there is an autocompleter in the program editor. Some of the more popular metrics include;

* ```BikeScore``` - Skiba's stress metric for cycling
* ```BikeStress``` - Coggan's training stress score metric for cycling
* ```Relative_Intensity``` - Skiba's intensity metric for cycling
* ```BikeIntensity``` - Coggan's intensity factor for cycling
* ```xPower``` - Skiba's normalised power for cycling
* ```IsoPower``` - Coggan's normalised power for cycling
* ```TriScore``` - All sport training score for triathlon
* ```TRIMP``` - Banister stress score using HR

As well as the ```metrics()``` function these symbols will also resolve to the current data point value when iterating using the ```activity``` function in the series program. In the example below, the ```xx``` and ```exex``` vector will be identical (like in the samples example above).

```
{
    init { xx <- c(); }

    activity {
       append(xx, BikeScore);
    }

    finalise {
       exex <- samples(BikeScore);
    }
}
```
### Aggregating, Averages and Totals

When working with metrics you will need to take care that you recognise how to aggregate their values. For example ```BikeStress``` is cumulative (it is accumulated over the course of a ride), so it makes sense to aggregate over a season through summation; equally the average ```BikeStress``` per ride might be interesting, and does not need to take into account the duration of the ride so can be calculated as a ```mean```.

On the other hand, a metric like ```Average Power``` should be aggregated taking into account the length of each ride. For example, a ride of 1 hour at an average power of 200 watts, followed by a ride of 5 minutes with an average power of 400 watts should not be calculated as a ```mean``` value of 300 watts. Instead, the duration needs to be taken into account (in this case the Average Power is ```((200 * 60) + (300 * 5)) / 65```, which is ```207.7```).

Here is an example, calculating an season average for ```Average Power``` and a total for ```BikeStress``` over the course of a season:
```
finalise {
    # everage BikeStress for date range
    bs <- metrics(BikeStress);
    ap <- metrics(Average_Power);
    time <- metrics(Duration);
    avg <- sum(ap * time) / sum(time);
    annotate(label, "Power", round(avg));
    annotate(label, "BikeStress", round(sum(bs)));
}
```

### Aggregating

The ```aggregate(v, by, sum|mean|max|min|count)``` function will return an aggregated vector for ```v``` grouped by values in vector ```by```, the values in each group will be aggregated by applying the function supplied as the third parameter (sum, mean, max, min or count). It is not possible to supply your own aggregating function at this point (this may be added later).

Here is an example:
```
by<-c(1,1,1,2,2,3,4); 
vals<-c(1,2,3,4,5,6,7); 
agg<-aggregate(vals,by,mean);
# agg now contains 2, 4.5, 6, 7
```

Here is a user chart program for a series that plots the ```mean``` monthly ```PeakPowerIndex```:
```
{

    finalise {

        # all dates as month numbers
        by <- month(metrics(date));

        # get daily metrics and aggregate to monthly average
        yy <- aggregate(metrics(PeakPowerIndex)*2.61, by, mean);

        # aggregate dates to 1 per month (max/min return the same thing)
        xx <- monthdate(aggregate(by,by,max));

    }

    x { xx; }
    y { yy; }
}
```

### Cumulative Summation

The ```cumsum(vector)``` function will return a cumulative sum for the vector. This is useful to keep running totals for series. This is particularly useful for watching how stress, load, work or distance type metrics are building over time.

Here is an example of accumulating ```BikeStress```:
```
bs <- metrics(BikeStress);
# bs contains a vector of daily bikestress scores for the season
agg <- cumsum(bs);
# agg now contains a running total of bikestress accumulated for the season
```

### Working with Mean-maximal data and efforts

The ```meanmax()``` function will return a vector of mean maximal data for every second, from 1s to the longest available. On the trends view it will return bests for the date range selected and on the analysis view it will return for the currently selected activity.

The returned vector starts at 1s, not 0s, so the very first element in the vector is the peak 1s value.

It accepts one parameter, naming the series you want to retrieve:
* ```CADENCE``` - in rpm 
* ```HEARTRATE``` - in bpm 
* ```SPEED``` - in kph 
* ```TORQUE``` - in nm
* ```POWER``` - in watts
* ```WPK``` - in w/kg
* ```APOWER``` - in watts
* ```ISOPOWER``` - in watts

Additionally, if you are on the trends view
* efforts - indexes into the POWER vector for the peak efforts, using the same approach for filtering that is currently used on the CP chart; a mixture of filtering averaging tails by date, removing submax from a linear regression and identifying true peak efforts using the PowerIndex for each point.

Here are some examples:

```
mmp <- meanmax(POWER);
# mmp now contains the peaks from 1s to longest
secs <- seq(1, length(mmp), 1);
# secs now contains the x value for plotting a mmp curve
efforts <- meanmax(efforts);
peakmmp <- mmp[efforts];
peaksecs <- secs[efforts];
# peakmmp and peaksecs now contain the x,y values for plotting peak efforts
```
### Accessing HRV and Body Measurements

Access to body measurements and HRV data is performed via the ```measure``` and ```measures``` functions.
* ```measure("group",date, "field")``` access a measurement on the date of a specific activity
* ```measures("group", "field" | "date")``` get a vector of measures for the current date selection

Typically the ```measure``` function is called in a user metric to get the value for the date of an activity, or in the ```activity``` function of a user chart series program. It just retrieves the value for the date of an activity.

In contrast, the ```measures``` function can be called to get measurements independent of any activities. This is useful to plot measurements alongside other data.

The group field will be one of ```"Hrv"``` or ```"Body"``` to access HRV or Body measurements, and the field value will include ```"RMSSD"``` for HRV measurements and ```"Weight"``` for Body measurements respectively.

As new groups and fields are likely to be added over time you can use the autocompleter in the editor to get a list of the current values that are supported.

Here is an example user series program to plot weight over time:
```
{
    x { measures("Body", "date"); }
    y { measures("Body", "Weight"); }
}
```

### Working with the PMC

You can generate Coggan PMC data series using the ```pmc()``` function. It takes two parameters, the first is an expression to evaluate as the impulse metric, the second is the PMC curve you want returned.

Classically, the metric to use for the PMC is ```BikeStress``` (our name for the proprietary TSS metric). But you can use any metric. You could even calculate something by using an expression.

The curves supported are:
```stress``` - the daily impulse 
```lts``` - long term stress (aka CTL)
```sts``` - short term stress (aka ATL)
```sb``` - stress balance (aka TSB)
```rr``` - ramp rate
```date``` - date of the data point.

Some examples:
```
ctl <- pmc(BikeStress, lts);
# classic pmc little blue line
tsb <- pmc((Work^2)/Relative_Intensity, tsb);
# homebrew stress metric based on work and intensity
```

### Working with the Banister model

You can generate Banister curves using any impulse metric and any performance metric. Traditionally the impulse metric might be ```TRIMP``` and the performance metric might be ```8_min_Peak_Power``` but recently we have also added ```Power_Index``` as a performance metric, which works well.

The ```banister()``` function takes 3 parameters, the __impulse__ metric, __performance__ metric and curve that you want generated and returned, one of:
* ```nte``` - negative training effect
* ```pte``` - positive training effect
* ```perf``` - performance curve (fit to performance)
* ```cp``` - critical power estimate (esp. useful when working with ```Power_Index```)
* ```date``` - data of the data point.

Some examples:
```
yy <- smooth(banister(BikeStress, Power_Index, cp), sma, centered, 28);
# yy has a smoothed estimate of CP over time using Coggan's 
# stress score and fitting the performance curve to PowerIndex 
```

### Linear Regression with lr()

The ```lr(xdata, ydata)``` function performs a linear regression on the x and y data vectors passed. it will return a vector of 4 elements:
* ```[0]``` - the slope of the fit
* ```[1]``` - the intercept of the fit
* ```[2]``` - the coefficient of determination (R2)
* ```[3]``` - standard error of estimates (SEE)

Here is an example:
```
# get work
work <- sapply(meanmax(POWER), { x * (i+1); });
time <- seq(1, length(work), 1);
fit<- lr(time, work);
# fit[0] is now a rough estimate of Critical Power, fit[1] is an estimate of W'
```

### OLS Model Fitting with lm()

The ```lm(formula, xdata, ydata)``` function can be used to perform an ordinary least squares fit for any non-linear model using the Levenberg-Marqaurdt algorithm. It takes three parameters; 
* ```formula``` - an expression that calculates the y-value, within the expression ```x``` will be replaced with the x value. Unlike in R you can fore-go the "y~" part of the formula, it is just a normal expression.
* ```x data``` - fitting data points x values
* ```y data``` - fitting data points y values

The formula expression must reference __existing__ variables and their values will be used as the starting values for the fit. Once the fit is completed they will contain estimates from the fit.

The ```lm()``` function returns a vector of 3 elements:
* ```[0]``` - Success/Fail non-zero indicates success, zero indicates failure to converge.
* ```[1]``` - root mean square of errors for the fit (RMSE)
* ```[2]``` - coefficient of variation % (CV)

Example, fitting the __Morton 3 parameter critical power model__ in a chart:
```
{
    finalise {
        # raw data to fit with, de-duped
        mmp <- meanmax(POWER);
        secs <- seq(1,length(mmp),1);
        uniq(mmp,secs);

        # set the fit starting values
        cp <- 200; W<-11000; pmax <- 1000;

        # LM fit the Morton 3p model to first 20 min data
        fit <- lm((W / (x - (W/(cp-pmax)))) + cp, secs[x<1200], mmp[secs[i]<1200]);

        # success, show user the parameter estimates, but to the right precision
        if (fit[0] <> 0) { 
            annotate(label, "CP", round(cp));
            annotate(label, "W'", round(W));
            annotate(label, "CV=", round(fit[2]*100)/100, "%");

            # generate prediction curve based on estimates
            yy <- sapply(secs, (W / (x - (W/(cp-pmax)))) + cp); 
        }
    }

    x { secs; }
    y { yy; }
}
```


__ASIDE:__

One last tip on working with model fitting; more recently with multi-domain power duration models it has become common to have cut-offs where a continuous function applies; e.g a different formulation might be used at durations over 30 minutes. 

In this case you may want to include a logical expression into what is essentially a mathematical formula. To do this the function ```bool()``` allows you to embed a logical expression, it converts the result into 0 or 1.

For example the __Omni-domain power duration model__ fit looks like this, note the use of the ```bool()``` function:
```
{

    finalise {
        # raw data to fit with, just first 2 hours maximum
        mmp <- head(meanmax(POWER),7200);
        secs <- seq(1,length(mmp),1);
        uniq(mmp,secs);

        # fit starting values
        cp <- 200; W<-11000; pmax <- 1000; a<-40;

        # Fit the ODPM model 
        fit <- lm(W/x*(1-exp(-x/(W/(pmax-cp)))) + cp - a*(log(x/1800))*(bool(x>1800)), 
                  secs, mmp);

        # success, generate prediction data
        if (fit[0] <> 0) { 
            annotate(label, "CP", round(cp));
            annotate(label, "W'", round(W));
            annotate(label, "CV=", round(fit[2]*100)/100, "%");
            yy <- sapply(secs, W/x*(1-exp(-x/(W/(pmax-cp)))) + cp - 
                               a*(log(x/1800))*(bool(x>1800))); 
        }

    }

    x { secs; }
    y { yy; }
}
```
