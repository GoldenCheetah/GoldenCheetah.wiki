## Getting started

For general guidance on getting the sources, working with dependencies and working with git then you should read [[Sean's original developers guide]]. On this page we want to give some clues about the codebase and the more important classes.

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
* RideMetadata - ride metadata handling and definitions

__DataFilters and Analytics__
* DataFilter - runtime execution of data filters (see also DataFilter.l, DataFilter.y for the grammar)
* PythonEmbed - embedded python (see also Python/sip/goldencheetah.sip for wrapper functions)
* REmbed - embedded R language (see also RTool.cpp for wrapper functions)

__Modelling__
* Estimator - runs in background to generate model estimates & identify peak performances
* PMCData - generates PMC from supplied data
* Banister - generates Banister Performance model from supplied data
* PDModel - base class for all power duration models
* CP2Model2, CP3Model - Monod and Scherer, Morton Criticial Power Models
* ExtendedModel - GoldenCheetah Multifactoral Model based upon Margaria Hydraulic Bioenergetic model
* See also: lmmin.c lmmin.h for contributed Levenberg-Marquardt curve fitting

__Charts__
* GcWindow - base class for all charts
* ChartSpace - base class for user managed dashboards
* Overview and OverviewItem - base classes for overview items
* AllPlot and AllPlotWindow - example chart (the performance chart)
* UserChart and GenericPlot - user definable charts
* LTMPlot and LTMWindow - the trends chart

__Cloud__
* See [[Using the Cloud Services API]]
* CloudService - the base class for all cloud services
* See also: Strava.cpp Strava.h for an exemplar of integrating cloud services

__Configuration and Preferences__
* ConfigDialog - for configuring application settings
* AthleteConfigDialog - for configuring athlete specific settings (e.g. zones)
* GSettings - wrapper for saving/loading all settings
* See also: Settings.h and Secrets.h for definitions of all settings/defaults
* See also: Context.h for types of settings and configChanged() signal to notify when they changed