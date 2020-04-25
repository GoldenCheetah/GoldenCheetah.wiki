### Introduction

Around version 3.3 in 2015 the old filtering code was extended to allow full blown programs and analyses to be written. Largely focused on preparing data to plot, the expressions became more sophisticated over time. Now with version 3.6 development, the expressions have been extended to support a new user chart with syntax and functions heavily borrowed from the R Programming Language.

These expressions are still intended to be a gentle introduction into more sophisticated analytics, they allow you to wrange data, work with vectors, work with sports models and data managed in GC. For richer analytics, perhaps involving machine learning, matrices and statistics we would recommend using either the R Chart or the Python Chart.

### Where can these expressions be used ?

Expressions can be used in the search/filter box at the top right of the screen using very simple logical expressions e.g. ```Average_Power > 200``` will filter activities with an average power of the entire activity that is over 200 watts.

Many charts also have a filter box that can be used to limit what data is shown on the chart. For example a trends chart might only show run type activities with ```isRun```.

User Metrics are written using expressions, a small program consisting of a number of functions that control when a metric is computed and a small piece of code to calculate the metric for an interval or activity.

User Charts are comprosed of curves which each have a small program which again has a number of functions that return different aspects such as the x-values, y-values.

### Why should I learn about this ?

In some respects you don't need to. Our users are developing charts all the time and uploading them to the cloud DB so you can download and use them. There are a number of builtin charts that can be configured without the need to write code.

But if you are interested in exploring your data and generating new insights, or metrics, then you will find these expressions very useful. Additionally, they are very close to the R programming language, so time spent to understand and learn this will help as a stepping stone to a more mature and sophisticated programming language.

# The Basics

You can mix a functional style of programming where functions are the only building blocks alongside imperative programming styles where logical conditions control the execution of code blocks. As always, its easier to show by example:

__Imperative Style__
```
# an imperative style with logic and code blocks
if (a = 10) {
   # code goes here
} else {
   # other code goes here
}
```

__Functional Style__
```
# inside-out cascade of functions to compute work from meanmax data
work <- sapply(head(meanmax(POWER),3600),(x*i)/1000)[seq(0,3600,30)]
```

Don't worry if at this point you don't fully follow these examples, they are to highlight the fundamental compromise we have made (following R): both styles are valid. We want the expression language to be useful and also usable.

As a result it is really comprised of three things;
1. Imperative style constructs: loops, conditions, code blocks
2. Functional style constructs: built-in functions, user-defined functions and lambda functions
3. Built-in metrics and models: access to pre-computed metrics and mmp alongside banister, pmc, CP models 

In this tutorial we are going to work through the language in that order.

## Conditional and Logical expressions

You can control execution of code based upon a conditional expression. A conditional expression evaluates to zero or non-zero, where zero indicates ```False``` and non-zero indicates ```True```. Some examples;

```
x > 5
```

This expression evaluates to ```True``` if the variable ```x``` has any value greater than 5. There are a wide range of conditional operators you can use:

* ```<``` and ```<=``` less than and less than or equal to
* ```>``` and ```>=``` greater than and greater than or equal to
* ```=``` equal to (not this is __not__ and assignment operator)
* ```<>``` not equal to (we do not support ```!=``` as an operator)

As well as operators used to compare numbers there are a number of other operators for comparing strings:
* ```matches``` performs a regular expression match on strings
* ```endsWith``` if a string ends with another string
* ```beginsWith``` if a string begins with another string
* ```contains``` if a string contains another string

It is also possible to combine conditions using logical operators ```&&``` and ```||``` for logical ```AND``` and ```OR```. Here are some examples:

```
if (x > 5 && x < 10) {
    # do this if x is between 5 and 10
}

if (x > 5 || y > 10) {
   # do this if either x is greater than 5 or y is greater than 10
}
```

In some instances you may want to combine logical operators in which case expressions can be enclosed by ```(``` and ```)``` to indicate grouping and order of expression evaluation, e.g.:

```
if ((x > 5 && x <10) || y > 0) {
   # do this if x between 5 and 10 -or- if y is greater than zero
}
```

## Conditionals and Looping

We limited the conditional constructs to just ```while```, ```if-then-else``` and declaring a ```function```. In the future we might add ```for``` loops, but for now we believe most use-cases are covered.

### while

The ```while``` statement will execute a block of code while a condition is evaluated to true. For example:

```
while (xx < 5) {
    # do something, but only whilst xx is less than 5
}
```

Obviously the block of code will need to modify the variable ```xx``` otherwise the loop will run forever and the code will never complete (actually we limit while loops to 1 million iterations as a fail-safe).

### if-else

As you have seen already ```if``` clauses support ```if``` and also ```else``` and ```else if``` blocks. These can be combined to select code-blocks to execute according to any condition:

```
if (xx >= 5) {
    # do this when xx >= 5
} else if (xx<0) {
   # do this when xx < 0
} else {
   # only get here if xx>0 and xx< 5
}
```

### User functions

User defined functions can be declared, but not called. This is because we only use functions to interact with user metrics and user chart programs. We may add this ability in future releases.

To declare a function:

```
fname {
   # code here
}
```

The function ```fname``` above will execute the code block when it is called by user metrics, charts etc.
A function can only be declared at global scope, and cannot be declared within any other code block.
it is possible to encapsulate functionality as a lambda (unnamed) function, see ```sapply``` below.

### Tertiary operator ?, : and Elvis 

Often we want to assign a value based upon a binary condition, the ```?``` operator can be used as a shorthand. It evaluates a conditional expression to decide which of two possible expressions to evaluate next. As ever, an example helps:

```
# set val to xx if xx is greater than 5, otherwise set to 0
val <- xx > 5 ? xx : 0;
```  

There is a shorthand version of the above, the so-called Elvis operator. It is a shorthand of the tertiary operator above. For example it is very common to do the following:

```
# set val to x if it is non-zero otherwise set to zz
val <- xx ? xx : zz;
```

The ```?:``` elvis operator allows us to do this with a shorthand. Every place where you would use ```A ? A : B``` you can use ```A ?: B```, so the example above can be re-written as:

```
val <- xx ?: zz
```

## Variables and Assignment 

No doubt you will have noticed that to assign a value to a variable we use the ```<-``` operator. This is borrowed from R, where the ```=``` operator is used for other purposes (named function parameters). We have retained it for readability to those familiar with R.

You do not need to declare variables before you assign a value to them, the simple act of performing an assignment will ensure the variable enters scope. But you must do this before you attempt to use a variable in an expression.

This is correct:
```
xx <- 1;
if (xx > 0) {
  # do something
}
```

This is incorrect, xx is not known when checking if greater that 0:
```
if (xx > 0) {
   # do something, but the line above is a syntax error
}
xx <- 1;
```

## Data types

There are four basic data types;
* a string such as "this is a string"
* a numeric value such as 55
* a date (expressed as a string "yyyy/mm/dd") such as "2020/04/25"
* a vector returned by built-in functions or created with the c() function

In general only dates, vectors and numeric values can be assigned to variables - we do not support string variables. Preferring to use constants.

Dates are stored as number of days since 1900/01/01 allowing for lots of possible date arithmetic (see working with dates below).

Vectors and numeric values are the main use of variables in code and can be used interchangeably; wherever a number can be used a vector can be used; however note that when performing a comparative operation with a vector the sum of the vectors elements are used.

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


# OLD PAGE BELOW (will transfer content as we go)

## MATHS FUNCTIONS

Each of the maths functions returns a high precision value (double), where acos, atan et al return the arc cosine, tan etc and the acosh, atanh return the arc cosine of the hypoteneuse etc.

The exp() functions returns e raised to the power of p1. Lastly, isinf returns true if the expression evaluates to an infinite value and isnan if the expression evaluates to an undefined value (not a number).

* cos(p1)
* tan(p1)
* sin(p1)
* acos(p1)
* atan(p1)
* asin(p1)
* cosh(p1)
* tanh(p1)
* sinh(p1)
* acosh(p1)
* atanh(p1)
* asinh(p1)
* exp(p1)
* log(p1)
* log10(p1)
* ceil(p1)
* floor(p1)
* round(p1)
* fabs(p1)
* isinf(p1)
* isnan(p1)

## LIST / VECTOR REDUCE FUNCTIONS

Each of the reduce functions operate on a variable list of inputs; sum(1,2,3) would return 6. You can also supply a vector or list of vectors to reduce them.

* sum(...) - evaluate a sum of all supplied values
* mean(...) - evaluate the mean average of all supplied values
* max(...) - return the maximal value in the supplied values
* min(...) - return the minimal value in the supplied values
* count(...) - return a count of values supplied
* which(cond, ...) - filter the values returning a vector containing values that meet the condition cond. The condition references 'x' to evaluate for each supplied value e.g. which(x>0, 1,2,-1) would return a vector containing the values 1 and 2, but not -1 since it is not greater than zero.

## MODEL FUNCTIONS
* estimate(model, (cp|ftp|w'|pmax|x))  
Supported models in v3.5 are 2p, 3p and ext
* vdottime(VDOT, distance)

## MEAN MAX and ZONE FUNCTIONS
* best(apower|power|hr|cadence|speed|torque|vam|xpower|isopower|wpk, duration)
* tiz(power|hr, zone-number)
* besttime(distance[km]) - result is seconds

## PMC FUNCTIONS
* lts(p1)
* sts(p1)
* sb(p1)
* rr(p1)
* ctl
* tsb
* atl

## SET/UNSET FUNCTIONS
* set(symbol, value, filter) - set 'symbol' to 'value' for activities that match 'filter', e.g. set(Sport, "Bike", "Data contains 'P'")
* unset(symbol, filter) - clear 'symbol' for activities that match 'filter'
* isset(symbol) - if 'symbol' is set to nonzero or non-blank returns true

## DATA PROCESSOR FUNCTIONS
* autoprocess(filter) - run filters configured as automatic/import on activities selected by the filter parameter.
* postprocess(processor, filter) - run the specified processor on activities selected by the filter parameter,  the processor parameter is the data processor name in English as an string constant.

## CONFIGURED PARAMETERS
* config(cranklength)
* config(cp)
* config(w)
* config(pmax)
* config(cv)
* config(scv)
* config(height)
* config(weight)
* config(lthr)
* config(maxhr)
* config(rhr)
* config(units)

## DAILY MEASURES ACCESS
* measure(date, "group", "field") - group can be Body or Hrv in v3.5 and field depends on group, for example WeightKg for Body and RMSSD for Hrv, all valid combinations are offered by the auto-completer.

## PERFORMANCE TESTS
* tests() - returns the number of intervals in the activity that are marked as performance tests.

## HIGH PRECISION CONSTANTS
* const(e)
* const(pi)

## DATE RANGE SELECTION

* daterange(start)
* daterange(stop)

## RIDE SAMPLE DATA

For User Data in Activity chart and Custom Metrics only, don’t use in filters or formulas in Metric Trends charts.

* SECS
* CADENCE
* CADENCED
* HEARTRATE
* HEARTRATED
* DISTANCE
* SPEED
* SPEEDD
* TORQUE
* TORQUED
* POWER
* POWERD
* NP
* ALTITUDE
* LON
* LAT
* HEADWIND
* SLOPE
* TEMPERATURE
* BALANCE
* LEFTEFFECTIVENESS
* RIGHTEFFECTIVENESS
* LEFTSMOOTHNESS
* RIGHTSMOOTHNESS
* SMO2
* THB
* RUNVERT
* RUNCADENCE
* RUNCONTACT
* LEFTPCO
* RIGHTPCO
* LEFTPPB
* RIGHTPPB
* LEFTPPE
* RIGHTPPE
* LEFTPPPB
* RIGHTPPPB
* LEFTPPPE
* RIGHTPPPE

## BUILT-IN METRICS

* __1_min_Peak_Pace__ -	1 min Peak Pace
* __1_min_Peak_Pace_Swim__ -	1 min Peak Pace Swim
* __1_min_Peak_Power__ -	1 min Peak Power
* __1_min_Peak_Power_HR__ -	Average Heart Rate for 1 min Peak Power interval
* __1_min_Peak_WPK__ -	1 min Peak Power relative to Athlete Weight.
* __1_sec_Peak_Power__ -	1 sec Peak Power
* __1_sec_Peak_WPK__ -	1 sec Peak Power relative to Athlete Weight.
* __10_min_Peak_Pace__ -	10 min Peak Pace
* __10_min_Peak_Pace_Swim__ -	10 min Peak Pace Swim
* __10_min_Peak_Power__ -	10 min Peak Power
* __10_min_Peak_Power_HR__ -	Average Heart Rate for 10 min Peak Power interval
* __10_min_Peak_WPK__ -	10 min Peak Power relative to Athlete Weight.
* __10_sec_Peak_Pace__ -	10 sec Peak Pace
* __10_sec_Peak_Pace_Swim__ -	10 sec Peak Pace Swim
* __10_sec_Peak_Power__ -	10 sec Peak Power
* __10_sec_Peak_WPK__ -	10 sec Peak Power relative to Athlete Weight.
* __15_sec_Peak_Pace__ -	15 sec Peak Pace
* __15_sec_Peak_Pace_Swim__ -	15 sec Peak Pace Swim
* __15_sec_Peak_Power__ -	15 sec Peak Power
* __15_sec_Peak_WPK__ -	15 sec Peak Power relative to Athlete Weight.
* __2_min_Peak_Pace__ -	2 min Peak Pace
* __2_min_Peak_Pace_Swim__ -	2 min Peak Pace Swim
* __2_min_Peak_Power__ -	2 min Peak Power
* __20_min_Peak_Pace__ -	20 min Peak Pace
* __20_min_Peak_Pace_Swim__ -	20 min Peak Pace Swim
* __20_min_Peak_Power__ -	20 min Peak Power
* __20_min_Peak_Power_HR__ -	Average Heart Rate for 20 min Peak Power interval
* __20_min_Peak_WPK__ -	20 min Peak Power relative to Athlete Weight.
* __20_sec_Peak_Pace__ -	20 sec Peak Pace
* __20_sec_Peak_Pace_Swim__ -	20 sec Peak Pace Swim
* __20_sec_Peak_Power__ -	20 sec Peak Power
* __20_sec_Peak_WPK__ -	20 sec Peak Power relative to Athlete Weight.
* __3_min_Peak_Pace__ -	3 min Peak Pace
* __3_min_Peak_Pace_Swim__ -	3 min Peak Pace Swim
* __3_min_Peak_Power__ -	3 min Peak Power
* __30_min_Peak_Pace__ -	30 min Peak Pace
* __30_min_Peak_Pace_Swim__ -	30 min Peak Pace Swim
* __30_min_Peak_Power__ -	30 min Peak Power
* __30_min_Peak_Power_HR__ -	Average Heart Rate for 30 min Peak Power interval
* __30_min_Peak_WPK__ -	30 min Peak Power relative to Athlete Weight.
* __30_sec_Peak_Pace__ -	30 sec Peak Pace
* __30_sec_Peak_Pace_Swim__ -	30 sec Peak Pace Swim
* __30_sec_Peak_Power__ -	30 sec Peak Power
* __30_sec_Peak_WPK__ -	30 sec Peak Power relative to Athlete Weight.
* __5_min_Peak_Pace__ -	5 min Peak Pace
* __5_min_Peak_Pace_Swim__ -	5 min Peak Pace Swim
* __5_min_Peak_Power__ -	5 min Peak Power
* __5_min_Peak_Power_HR__ -	Average Heart Rate for 5 min Peak Power interval
* __5_min_Peak_WPK__ -	5 min Peak Power relative to Athlete Weight.
* __5_sec_Peak_Power__ -	5 sec Peak Power
* __5_sec_Peak_WPK__ -	5 sec Peak Power relative to Athlete Weight.
* __60_min_Peak_Pace__ -	60 min Peak Pace
* __60_min_Peak_Pace_Swim__ -	60 min Peak Pace Swim
* __60_min_Peak_Power__ -	60 min Peak Power
* __60_min_Peak_Power_HR__ -	Average Heart Rate for 60 min Peak Power interval
* __60_min_Peak_WPK__ -	60 min Peak Power relative to Athlete Weight.
* __8_min_Peak_Pace__ -	8 min Peak Pace
* __8_min_Peak_Pace_Swim__ -	8 min Peak Pace Swim
* __8_min_Peak_Power__ -	8 min Peak Power
* __90_min_Peak_Pace__ -	90 min Peak Pace
* __90_min_Peak_Pace_Swim__ -	90 min Peak Pace Swim
* __90_min_Peak_Power__ -	90 min Peak Power
* __95%\_Heartrate__ -	Heart Rate for which 95% of activity samples has lower HR values
* __aBikeScore__ -	Skiba's altitude adjusted stress score taking into account both the intensity and the duration of the training session plus the altitude effect, similar to aTSS it can be computed as 100 * hours * (aPower Relative Intensity)^2
* __Activities__ -	Activity Count
* __Aerobic_Decoupling__ -	Aerobic decoupling is a measure of how much heart rate rises or how much power/pace falls off during the course of a long ride/run.
* __Aerobic_TISS__ -	Aerobic Training Impact Scoring System. It's a metric to quantify the training strain or response on the aerobic system
* __aIF__ -	Altitude Adjusted Intensity Factor is the ratio between aNP and the Critical Power (CP) configured in Power Zones.
* __Anaerobic_TISS__ -	Anaerobic Training Impact Scoring System. It's a metric to quantify the training strain or response on the anaerobic system
* __aNP__ -	Altitude Adjusted Normalized Power is an estimate of the power that you could have maintained for the same physiological 'cost' if your power output had been perfectly constant accounting for altitude.
* __aPower_Efficiency_Factor__ -	The ratio between aNP and Average HR
* __aPower_Relative_Intensity__ -	Altitude Adjusted Relative Intensity is the ratio between axPower and the Critical Power (CP) configured in Power Zones, similar to aIF.
* __aPower_Response_Index__ -	The ratio between axPower and Average HR, similar to aPower Efficiency Factor
* __Athlete_Bodyfat__ -	Bodyfat in kg or lbs from Withings data
* __Athlete_Bodyfat_Percent__ -	Bodyfat Percent from Withings data
* __Athlete_Lean_Weight__ -	Lean Weight in kg or lbs from Withings data
* __Athlete_Weight__ -	Weight in kg or lbs: first from Withings data, then from Activity metadaa and last from Athlete configuration with 75kg default
* __aTSS__ -	Altitude Adjusted Training Stress Score takes into account both the intensity and the duration of the training session plus the altitude effect, it can be computed as 100 * hours * aIF^2
* __aTSS_per_hour__ -	Altitude Adjusted Training Stress Score divided by Duration in hours
* __Average_aPower__ -	Average altitude power. Recorded power ajusted to take into account the effect of altitude on vo2max and thus power output.
* __Average_Cadence__ -	Average Cadence, computed when Cadence > 0
* __Average_Core_Temperature__ -	Average Core Temperature. The core body temperature estimate is based on HR data
* __Average_Ground_Contact_Time__ -	Average Ground Contact Time
* __Average_Heart_Rate__ -	Average Heart Rate computed for samples when hr is greater than zero
* __Average_Left_Peak_Power_Phase_End__ -	It is the left pedal stroke angle where you end producing peak power, on average.
* __Average_Left_Peak_Power_Phase_Length__ -	It is the left pedal stroke region length where you produce peak power, on average.
* __Average_Left_Peak_Power_Phase_Start__ -	It is the left pedal stroke angle where you start producing peak power, on average.
* __Average_Left_Pedal_Center_Offset__ -	Platform center offset is the location on the left pedal platform where you apply force, on average.
* __Average_Left_Pedal_Smoothness__ -	It measures how smoothly power is delivered to the left pedal throughout the revolution, on average.
* __Average_Left_Power_Phase_End__ -	It is the left pedal stroke angle where you end producing positive power, on average.
* __Average_Left_Power_Phase_Length__ -	It is the left pedal stroke region length where you produce positive power, on average.
* __Average_Left_Power_Phase_Start__ -	It is the left pedal stroke angle where you start producing positive power, on average.
* __Average_Left_Torque_Effectiveness__ -	It measures how much of the power delivered to the left pedal is pushing it forward, on average.
* __Average_Power__ -	Average Power from all samples with power greater than or equal to zero
* __Average_Power_Variance__ -	Mean Power Deviation with respect to 30sec Moving Average
* __Average_Right_Peak_Power_Phase_End__ -	It is the right pedal stroke angle where you end producing peak power, on average.
* __Average_Right_Peak_Power_Phase_Length__ -	It is the right pedal stroke region length where you produce peak power, on average.
* __Average_Right_Peak_Power_Phase_Start__ -	It is the right pedal stroke angle where you start producing peak power, on average.
* __Average_Right_Pedal_Center_Offset__ -	Platform center offset is the location on the right pedal platform where you apply force, on average.
* __Average_Right_Pedal_Smoothness__ -	It measures how smoothly power is delivered to the right pedal throughout the revolution, on average.
* __Average_Right_Power_Phase_End__ -	It is the right pedal stroke angle where you end producing positive power, on average.
* __Average_Right_Power_Phase_Length__ -	It is the right pedal stroke region length where you produce positive power, on average.
* __Average_Right_Power_Phase_Start__ -	It is the right pedal stroke angle where you start producing positive power, on average.
* __Average_Right_Torque_Effectiveness__ -	It measures how much of the power delivered to the right pedal is pushing it forward, on average.
* __Average_Running_Cadence__ -	Average Running Cadence, computed when Cadence > 0
* __Average_SmO2__ -	Average Muscle Oxygen Saturation, the percentage of hemoglobin that is carrying oxygen.
* __Average_Speed__ -	Average Speed in kph or mph, computed from distance over time when speed not zero
* __Average_Temp__ -	Average Temp from activity data
* __Average_tHb__ -	Average total hemoglobin concentration. The total grams of hemoglobin per deciliter.
* __Average_Vertical_Oscillation__ -	Average Vertical Oscillation
* __aVI__ -	Altitude Adjusted Variability Index is the ratio between aNP and Average aPower.
* __axPower__ -	Altitude Adjusted xPower is an estimate of the power that you could have maintained for the same physiological 'cost' if your power output had been perfectly constant at altitude, similar to aNP.
* __Below_CP_Work__ -	Below CP Work is the amount of kJ produced while power is below CP.
* __Best_1000m__ -	Best 1000m
* __Best_100m__ -	Best 100m
* __Best_10km__ -	Best 10km
* __Best_1500m__ -	Best 1500m
* __Best_15km__ -	Best 15km
* __Best_2000m__ -	Best 2000m
* __Best_200m__ -	Best 200m
* __Best_20km__ -	Best 20km
* __Best_3000m__ -	Best 3000m
* __Best_30km__ -	Best 30km
* __Best_4000m__ -	Best 4000m
* __Best_400m__ -	Best 400m
* __Best_40km__ -	Best 40km
* __Best_5000m__ -	Best 5000m
* __Best_500m__ -	Best 500m
* __Best_50m__ -	Best 50m
* __Best_800m__ -	Best 800m
* __Best_Half_Marathon__ -	Best Half Marathon
* __Best_Marathon__ -	Best Marathon
* __BikeScore&#8482;__ -	Skiba's stress score taking into account both the intensity and the duration of the training session, similar to TSS it can be computed as 100 * hours * (Relative Intensity)^2
* __Calories_(HR)__ -	Total Calories estimated from Time Moving, Heart Rate, Weight, Sex and Age
* __Checksum__ -	A checksum for the activity, can be used to trigger cache refresh in R scripts.
* __Climb_Rating__ -	According to Dan Conelly: Elevation Gain ^2 / Distance / 1000, 100 is HARD
* __Critical_Power__ -	Critical Power (CP) configured in Power Zones.
* __Daniels_EqP__ -	Daniels EqP is the constant power which would produce equivalent Daniels Points.
* __Daniels_Points__ -	Daniels Points adapted for cycling using power instead of pace and assuming VO2max-power=1.2*CP, normalized to assign 100 points to 1 hour at CP.
* __Distance__ -	Total Distance in km or miles
* __Distance_Swim__ -	Total Distance in meters or yards
* __Duration__ -	Total Duration
* __Effect_of_Altitude__ -	Relationship between altitude adjusted power and recorded power
* __Efficiency_Factor__ -	The ratio between NP and Average HR for Cycling and xPace (in yd/min) and Average HR for Running
* __Efficiency_Index__ -	Efficiency Index : average speed by average power
* __Elevation_Gain__ -	Elevation Gain in meters of feets
* __Elevation_Gain_Carrying_(Est)__ -	Elevation gained at low speed with no power nor cadence
* __Elevation_Loss__ -	Elevation Loss in meters of feets
* __Estimated_VO2MAX__ -	Estimated VO2max from 5 min Peak Power relative to Athlete Weight using new ACSM formula: 10.8 * Watts / KG + 7 (3.5 per leg).
* __Exhaustion_Best_R__ -	Best value for R in differential model for exhaustion point.
* __Fatigue_Index__ -	Fatigue Index is power decay from Max Power to Min Power as a percent of Max Power.
* __GOVSS__ -	Gravity Ordered Velocity Stress Score, the TSS like metric defined by Dr. Skiba for Running, accounts for variations in speed, slope and relative intensity and duration
* __Gradient__ -	Elevation Gain to Total Distance percent ratio
* __H1_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 1.
* __H1_Time_in_Zone__ -	Time in Heart Rate Zone 1.
* __H10_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 10.
* __H10_Time_in_Zone__ -	Time in Heart Rate Zone 10.
* __H2_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 2.
* __H2_Time_in_Zone__ -	Time in Heart Rate Zone 2.
* __H3_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 3.
* __H3_Time_in_Zone__ -	Time in Heart Rate Zone 3.
* __H4_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 4.
* __H4_Time_in_Zone__ -	Time in Heart Rate Zone 4.
* __H5_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 5.
* __H5_Time_in_Zone__ -	Time in Heart Rate Zone 5.
* __H6_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 6.
* __H6_Time_in_Zone__ -	Time in Heart Rate Zone 6.
* __H7_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 7.
* __H7_Time_in_Zone__ -	Time in Heart Rate Zone 7.
* __H8_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 8.
* __H8_Time_in_Zone__ -	Time in Heart Rate Zone 8.
* __H9_Percent_in_Zone__ -	Percent of Time in Heart Rate Zone 9.
* __H9_Time_in_Zone__ -	Time in Heart Rate Zone 9.
* __Heartbeats__ -	Total Heartbeats
* __HrNp_Ratio__ -	Normalized Power to Average Heart Rate ratio in watts/bpm
* __HrPw_Ratio__ -	Power to Heart Rate Ratio in watts/bpm
* __IF__ -	Intensity Factor is the ratio between NP and the Functional Threshold Power (FTP) configured in Power Zones.
* __IWF__ -	Intensity Weigthting Factor, part of GOVSS calculation, defined as LNP/RTP
* __L1_Percent_in_Zone__ -	Percent of Time in Power Zone 1.
* __L1_Sustained_Time__ -	Sustained Time in Power Zone 1, based on (sustained) EFFORT intervals.
* __L1_Time_in_Zone__ -	Time in Power Zone 1.
* __L10_Percent_in_Zone__ -	Percent of Time in Power Zone 10.
* __L10_Sustained_Time__ -	Sustained Time in Power Zone 10, based on (sustained) EFFORT intervals.
* __L10_Time_in_Zone__ -	Time in Power Zone 10.
* __L2_Percent_in_Zone__ -	Percent of Time in Power Zone 2.
* __L2_Sustained_Time__ -	Sustained Time in Power Zone 2, based on (sustained) EFFORT intervals.
* __L2_Time_in_Zone__ -	Time in Power Zone 2.
* __L3_Percent_in_Zone__ -	Percent of Time in Power Zone 3.
* __L3_Sustained_Time__ -	Sustained Time in Power Zone 3, based on (sustained) EFFORT intervals.
* __L3_Time_in_Zone__ -	Time in Power Zone 3.
* __L4_Percent_in_Zone__ -	Percent of Time in Power Zone 4.
* __L4_Sustained_Time__ -	Sustained Time in Power Zone 4, based on (sustained) EFFORT intervals.
* __L4_Time_in_Zone__ -	Time in Power Zone 4.
* __L5_Percent_in_Zone__ -	Percent of Time in Power Zone 5.
* __L5_Sustained_Time__ -	Sustained Time in Power Zone 5, based on (sustained) EFFORT intervals.
* __L5_Time_in_Zone__ -	Time in Power Zone 5.
* __L6_Percent_in_Zone__ -	Percent of Time in Power Zone 6.
* __L6_Sustained_Time__ -	Sustained Time in Power Zone 6, based on (sustained) EFFORT intervals.
* __L6_Time_in_Zone__ -	Time in Power Zone 6.
* __L7_Percent_in_Zone__ -	Percent of Time in Power Zone 7.
* __L7_Sustained_Time__ -	Sustained Time in Power Zone 7, based on (sustained) EFFORT intervals.
* __L7_Time_in_Zone__ -	Time in Power Zone 7.
* __L8_Percent_in_Zone__ -	Percent of Time in Power Zone 8.
* __L8_Sustained_Time__ -	Sustained Time in Power Zone 8, based on (sustained) EFFORT intervals.
* __L8_Time_in_Zone__ -	Time in Power Zone 8.
* __L9_Percent_in_Zone__ -	Percent of Time in Power Zone 9.
* __L9_Sustained_Time__ -	Sustained Time in Power Zone 9, based on (sustained) EFFORT intervals.
* __L9_Time_in_Zone__ -	Time in Power Zone 9.
* __Left/Right_Balance__ -	Left/Right Balance shows the proportion of power coming from each pedal.
* __LNP__ -	Lactate Normalized Power as defined by Dr. Skiba in GOVSS algorithm
* __Max_Cadence__ -	Maximum Cadence
* __Max_Core_Temperature__ -	Maximum Core Temperature. The core body temperature estimate is based on HR data
* __Max_Heartrate__ -	Maximum Heart Rate.
* __Max_Power__ -	Maximum Power
* __Max_Power_Variance__ -	Maximum Power Deviation with respect to 30sec Moving Average
* __Max_Running_Cadence__ -	Maximum Running Cadence
* __Max_SmO2__ -	Maximum Muscle Oxygen Saturation, the percentage of hemoglobin that is carrying oxygen.
* __Max_Speed__ -	Maximum Speed
* __Max_Temp__ -	Maximum Temperature
* __Max_tHb__ -	Maximum total hemoglobin concentration. The total grams of hemoglobin per deciliter.
* __Max_W'\_Expended__ -	Maximum W' bal Expended expressed as percentage of W', W' bal tracks the level of W' according to CP model during intermitent exercise.
* __Maximum_W'bal_Match__ -	Maximum W' bal Match, W' bal tracks the level of W' according to CP model during intermitent exercise.
* __Min_Heartrate__ -	Minimum Heart Rate.
* __Min_SmO2__ -	Minimum Muscle Oxygen Saturation, the percentage of hemoglobin that is carrying oxygen.
* __Min_Temp__ -	Minimum Temperature
* __Min_tHb__ -	Minimum total hemoglobin concentration. The total grams of hemoglobin per deciliter.
* __Minimum_W'\_bal__ -	Minimum W' bal, W' bal tracks the level of W' according to CP model during intermitent exercise.
* __MMP_Percentage__ -	Average Power as Percent of Mean Maximal Power for Duration.
* __Nonzero_Average_Power__ -	Average Power without zero values, it gives inflated values when frecuent coasting is present
* __NP__ -	Normalized Power is an estimate of the power that you could have maintained for the same physiological 'cost' if your power output had been perfectly constant.
* __P1_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 1.
* __P1_Time_in_Pace_Zone__ -	Time in Pace Zone 1.
* __P10_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 10.
* __P10_Time_in_Pace_Zone__ -	Time in Pace Zone 10.
* __P2_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 2.
* __P2_Time_in_Pace_Zone__ -	Time in Pace Zone 2.
* __P3_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 3.
* __P3_Time_in_Pace_Zone__ -	Time in Pace Zone 3.
* __P4_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 4.
* __P4_Time_in_Pace_Zone__ -	Time in Pace Zone 4.
* __P5_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 5.
* __P5_Time_in_Pace_Zone__ -	Time in Pace Zone 5.
* __P6_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 6.
* __P6_Time_in_Pace_Zone__ -	Time in Pace Zone 6.
* __P7_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 7.
* __P7_Time_in_Pace_Zone__ -	Time in Pace Zone 7.
* __P8_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 8.
* __P8_Time_in_Pace_Zone__ -	Time in Pace Zone 8.
* __P9_Percent_in_Pace_Zone__ -	Percent of Time in Pace Zone 9.
* __P9_Time_in_Pace_Zone__ -	Time in Pace Zone 9.
* __Pace__ -	Average Speed expressed in pace units: min/km or min/mile
* __Pace_Swim__ -	Average Speed expressed in swim pace units: min/100m or min/100yd
* __Pacing_Index__ -	Pacing Index is Average Power as a percent of Maximal Power
* __Power_Percent_of_Max__ -	Power as percent of Pmax according to Power Zones
* __Power_Zone__ -	Power Zone fractional number determined from Average Power.
* __Relative_Intensity__ -	Relative Intensity is the ratio between xPower and the Critical Power (CP) configured in Power Zones, similar to IF.
* __Response_Index__ -	The ratio between xPower and Average HR, similar to Efficiency Factor
* __RTP__ -	Run Threshold Power, computed from Critical Velocity using the GOVSS related algorithm
* __Session_RPE__ -	Session RPE is the product of RPE * minutes, where RPE is the rate of perceived exercion (10 point modified borg scale) and minutes is Time Moving if available or Duration otherwise.
* __Skiba_aVI__ -	Skiba Altitude Adjusted Variability Index is the ratio between axPower and Average aPower.
* __Skiba_VI__ -	Skiba Variability Index is the ratio between xPower and Average Power.
* __SRI__ -	Swimming Relative Intensity, used for SwimScore calculation, defined as xPowerSwim/STP
* __STP__ -	Swimming Threshold Power based on Swimming Critical Velocity, used for SwimScore calculation
* __Stroke_Rate__ -	Stroke Rate in strokes/min, counting both arms for freestyle/backstroke, corrected by 3m push-off length for pool swims
* __Strokes_Per_Length__ -	Strokes per length, counting the arm using the watch, Pool Length defaults to 50m for open water swims
* __Swim_Pace__ -	Average Swim Pace, computed only when Cadence > 0 to avoid kick/drill lengths
* __SwimScore__ -	SwimScore swimming stress metric as defined by Dr. Skiba
* __SWolf__ -	Strokes per length, counting the arm using the watch plus time in seconds, Pool Length defaults to 50m for open water swims
* __Time_Carrying\_(Est)__ -	Time with low speed and elevation gain but no power nor cadence
* __Time_Moving__ -	Time with speed or cadence different from zero
* __TISS_Aerobicity__ -	TISS Aerobicity is a percentage of Aerobic TISS of the total TISS
* __To_Exhaustion__ -	Count of exhaustion points marked by the user in an activity
* __TPace__ -	Daniels' TPace, computed as 90%vVDOT from VDOT metric, in min/km or min/mile
* __TRIMP_Points__ -	Training Impulse according to Morton/Banister with Green et al coefficient.
* __TRIMP_Zonal_Points__ -	Training Impulse with time in zones weighted according to coefficients defined in Heart Rate Zones.
* __TRIMP(100)\_Points__ -	TRIMP Points normalized to assign 100 points to 1 hour at threshold heart rate.
* __TriScore__ -	TriScore combined stress metric based on Dr. Skiba stress metrics, defined as BikeScore for cycling, GOVSS for running and SwimScore for swimming
* __TSS__ -	Training Stress Score takes into account both the intensity and the duration of the training session, it can be computed as 100 * hours * IF^2
* __TSS_per_hour__ -	Training Stress Score divided by Duration in hours
* __VAM__ -	Velocita Ascensionale Media, average ascent speed in vertical meters per hour
* __VDOT__ -	Daniels' VDOT computed from best average pace for durations from 4 min 4 hr
* __VI__ -	Variability Index is the ratio between NP and Average Power.
* __W'\_Power__ -	W' Power is the average power produce while power is above CP.
* __W'\_Work__ -	W' Work is the amount of kJ produced while power is above CP.
* __W'bal_Matches__ -	Number of W' balance Matches higher than 2kJ, W' bal tracks the level of W' according to CP model during intermitent exercise.
* __W'bal_TAU__ -	W' bal TAU is the recovery time constant for W' bal, W' bal tracks the level of W' according to CP model during intermitent exercise.
* __W1_Above_CP_W'bal_Low_Fatigue__ -	Time expended when Power is above CP and W' bal is below 25% of W'.
* __W1_W'bal_Low_Fatigue__ -	Time expended when W' bal is below 25% of W'.
* __W1_W'bal_Work_Low_Fatigue__ -	Work produced when W' bal is below 25% of W'.
* __W2_Above_CP_W'bal_Moderate_Fatigue__ -	Time expended when Power is above CP and W' bal is between 25% and 50% of W'.
* __W2_W'bal_Moderate_Fatigue__ -	Time expended when W' bal is between 25% and 50% of W'.
* __W2_W'bal_Work_Moderate_Fatigue__ -	Work produced when W' bal is between 25% and 50% of W'.
* __W3_Above_CP_W'bal_Heavy_Fatigue__ -	Time expended when Power is above CP and W' bal is between 50% and 75% of W'.
* __W3_W'bal_Heavy_Fatigue__ -	Time expended when W' bal is between 50% and 75% of W'.
* __W3_W'bal_Work_Heavy_Fatigue__ -	Work produced when W' bal is between 50% and 75% of W'.
* __W4_W'bal_Severe_Fatigue__ -	Time expended when W' bal is above 75% of W'.
* __W4_W'bal_Severe_Fatigue__ -	Time expended when Power is above CP and W' bal is above 75% of W'.
* __W4_W'bal_Work_Severe_Fatigue__ -	Work produced when Power is above CP and W' bal is above 75% of W'.
* __Watts_Per_Kilogram__ -	Average Power relative to Athlete Weight.
* __Watts:RPE_Ratio__ -	Watts to RPE ratio
* __Work__ -	Total Work in kJ computed from power data
* __Workbeat_stress__ -	Work * Heartbeats / 100000
* __xPace__ -	Normalized pace in min/km or min/mile, defined as the constant pace in flat surface which requires the same LNP
* __xPace_Swim__ -	Normalized Swim Pace in min/100m or min/100yd, defined as the constant pace which requires the same xPowerSwim
* __xPower__ -	xPower is an estimate of the power that you could have maintained for the same physiological 'cost' if your power output had been perfectly constant, similar to NP.
* __xPower_Swim__ -	Swimming power normalized for variations in speed as defined by Dr. Skiba in the SwimScore algorithm

## OPERATORS

Operators are the glue to building meaningful expressions
* + - / * ^ arithmetic operators evaluate to a numeric value
* && || logical operators evaluate to true or false
* < <= > >= <> = comparison operators evaluate to true or false. _Note:_ '=' is used to compare not assign.
* matches contains startsWith endsWith string comparisons evaluate to true or false
* x ? a : b evaluates to a if x is non-zero, otherwise b
* a ?: b evaluates to a if a is non-zero, otherwise b (new in v3.4)

## VERSION 3.4 UPDATES

### User Metrics

We have introduced the ability to define your own metrics, by writing code to perform calculations against a workout. The user defines some named expressions (user functions) that are called on certain conditions:

* init { } is called to initialise any variables before working with the ride
* relevant { } is called to check if  this metric is relevant for the ride
* sample { } is called for every sample in the ride
* value { } is called at the end to get the metric value
* count { } is called at the end to get the count to use when aggregating averages

In 3.5 we also added the following user metric functions, useful when working with intervals:
* before { } is called for every sample before an interval starts
* after { } is called for every sample after an interval starts

All the named functions are optional, but if no value { } function is defined the metric will always be zero.

### New language syntax to access extra and developer series

* XDATA("name","series", sparse|repeat|interpolate|resample) - gets access to any xdata series.
* XDATA(..) will return true/false when filtering rides to indicate if the xdata is present in the activity.
* XDATA(..) will return the sample data value when iterating across activity samples (outer join).
* XDATA(..) repeat - repeat last observed value, sparse - only return observed points, interpolate - smooth values between observations, resample - resample the xdata to the samplerate of the activity.

__NOTE__: XDATA "name" and "series" can be specified using wildcards. such as "\*" or "[Pp][Oo][Ww][Ee][Rr]\*".
This is NOT a regular expression, it is the same format of pattern used to match filenames.

* INDEX when iterating samples (user metrics/data) its the current index
* symbol[x] treats symbol as an array and returns xth item (zero if out of bounds)
* POWER[x] when iterating samples get xth sample value for POWER
* POWER[INDEX-x] example using [] and INDEX to access the datapoint values by index
* symbol[x] <- y update xth sample in symbol with the value y (will not work on ride data like POWER)
* x ?: y evaluates to y if x is zero otherwise x (equivalent to: x ? x : y)
* !expr logical not, evaluates false if expr true, true if expr false
* symbol <- expr user symbols to hold assigned values, evaluate to the value assigned
* { expr; .. expr; } compound statements that evaluate to last expression
* if (cond) stmt; else stmt; if/else logic where statement can also be a compound statement
* name { ... } a named expression that can be called e.g. fn { p <- 1; } called as fn()
* bestime(x) returns the fastest time (seconds) to cover distance x (km)

## VERSION 3.5 UPDATES

### Scripting with Python

From version 3.5 onwards it is possible to embed code using Python. This is done by inserting code between ```%%python``` and ```%%``` .

A couple of things to note:
* the code is passed to the interpreter unchanged, so for Python scripts you should take care with indentation since the python interpreter is sensitive to this.
* the code block is evaluated as an expression, so can be included into one.

The script itself will need to call ```GC.result(x)``` to return the value computed. At present only numeric values are supported.

Here is a simple example for Average Power in Python to demonstrate:
```
%%python
# calculate average power
import numpy as np
data = np.asarray(GC.series(GC.SERIES_WATTS))
GC.result(data.mean())
%%
```

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)