## Generating Doxygen pages

You can generate doxygen documentation:
```
cd doc/doxygen
make
open html/classes.html
```

## Interesting and important class files

As you will see from the index, the GoldenCheetah codebase is rather complex and large. This is typical for a mature and sophisticated desktop application.

Some of the class files you may find helpful

__Core Information__
* Athlete - all about the current athlete
* Context - contextual information about the current Athlete/MainWindow/Tab
* MainWindow - the application window (see also main.cpp for the application bootstrap)
* AthleteTab - the tab hosting the athlete 

__RideFile and Metrics__
* RideCache - the cache of rides and metrics
* RideFile and RideItem - representing a ridefile and its attributes, metadata etc
* RideMetric - the base class for all metrics
* UserMetric - user definable metrics

__DataFilters and Analytics__
* DataFilter - runtime execution of data filters (see also DataFilter.l, DataFilter.y for the grammar)
* PythonEmbed - embedded python (see also Python/sip/goldencheetah.sip for wrapper functions)
* REmbed - embedded R language (see also RTool.cpp for wrapper functions)