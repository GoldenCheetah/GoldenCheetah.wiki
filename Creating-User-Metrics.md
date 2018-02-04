# Creating User Metrics

From version 3.4 it has been possible for the user to write their own metrics using datafilters, as of version 3.5 it is now possible to use Python and R scripts to perform computations as well.

# How metrics work

When an activity is imported or changed the metrics associated with the activity are recomputed. This is automatically triggered within GC and is performed in parallel in background threads, whilst the user cam continue working within GC uninterrupted.

As a special case, if metadata fields are edited then metrics are also recomputed - this is in case metrics make special reference to metadata fields like ```RPE```, ```ROF```, ```CP``` or ```W'``` that can be edited on the details chart in analysis view.

When metrics are recomputed all the builtin metrics are computed first, this is to ensure they are available to use within the user metric. For example you may want to create a metric for ```TSS``` per hour, this would be much easier if you could reference the ```TSS``` and ```Duration``` metrics rather than compute them from scratch yourself.

For performance reasons we cannot guarantee the order in which user metrics are computed, so it is not possible to re-use them in computations.

## How User metrics are calculated

A metric has a number of functions, which are optional, that are called when the user metric is being computed.