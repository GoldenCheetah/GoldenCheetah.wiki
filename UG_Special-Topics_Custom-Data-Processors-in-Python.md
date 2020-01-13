# Custom Data Processors in Python

The ability to create custom data processors in Python, called Python fixes, is a new GoldenCheetah v3.5 feature accessible via Edit > Python fixes menu:

![Python Fixes Menu](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesMenu.png)

This menu item is automatically available when Python embedding is enabled in GoldenCheetah v3.5, see [Working with Python](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-Python) for details.

It allows to run existing custom data processors (Fix Missing Initial Temperature and Add Weather Data, in this example). to manage existing custom data processors (edit and delete) and to create new custom data processors in Python.

## Running Existing Python Fixes

Existing Python fixes can be executed directly from Edit > Python Fixes menu and they behave like builtin Data Processors: they are able to add, modify and delete standard or XData series for the currently selected activity in Activities View.

These changes are subject to Undo/Redo in Editor until they are made permanent via Save or discarded via Revert to Saved Version or Exit without saving.

## Managing Existing Python Fixes

Edit > Python fixes > Manage Python Fixes menu allows to see existing custom data processors, and select one to edit or delete:

![Manage Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesManage.png)

Editing a Python Fix is similar to creating a new one but prefilled with the name and script for the selected Python Fix.

## Creating New Python Fixes

The following dialog window allows to create a new Python Fix (or edit an existing one) editing the name and script on the upper left panel, and test its behaviour on the selected activity, which is shown in the Editor on the right panel. Script output is shown in the lower left panel, which behaves like an standard Python interpreter REPL.

This is handy since it allows to preview the data, both standard and XData, run the data processor using Run button and immediately see the script effects on the selected activity, undo them if needed and run again, until you are satisfied enough to save and close to create a new Python Fix (or edit an existing one) with the provided name and script.

![Create and Edit Python Fixes](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/PythonFixesEdit.png)

To access activity data the Python script uses the [GC activity API](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Working-with-Python#activity), which in the context of a custom data processor is augmented with the ability to modify the objects returned by GC.series  and GC.xdataSeries by assignment to object[index], as shown in the example, since they implement [\_\_setitem__](https://docs.python.org/3/reference/datamodel.html#object.__setitem__).

Additionally the objects returned by xdataSeries support append and remove methods, and the Python-API was extended with the following methods available for custom data processors:

* `GC.deleteActivitySample(index, activity)` to delete standard data rows
* `GC.deleteSeries(type, activity)` to delete standard data columns
* `GC.postProcess(processor)` to execute a data processor (python or builtin)
* `GC.createXDataSeries(xdata, series, unit)` to create a new XData series

All of them return True or False to indicate success or failure.

## Examples

The following examples were motivated by users requests, the first is a simple one: Garmin 800 devices are slow to start to report temperature so at the start there are several samples without the data which messes some charts, this script search for the first valid temperature data and uses it to fill the missing values from the start:

```
# pad temperature (assuming -255 == unset)
activity = GC.activity()
if ('temperature' in activity.keys()):
	temp = activity['temperature']

	# find first Temp
	firstTemp = None
	for i, a in enumerate(temp):
		if a != -255:
			firstTemp = (i, a)
			break
	# pad missing vals
	for i in range(0, firstTemp[0]):
		temp[i] = firstTemp[1]
```

This one is slightly more complex, it creates a WEATHER XData series with TEMPERATURE, HUMIDITY, WINDSPEED and WINDHEADING and it adds a Weather record at 15' intervals, the placeholder function getWeatherData it is assumed to use an external service to fetch weather data from date, time and location, for example using https://openweathermap.org/api.

```
# Get Weather data for date/time and location
def getWeatherData(when, lat, lon):
    print("Getting Weather data for:", when, lat, lon)
    temperature, humidity, windspeed, windheading = 20, 50, 10, 90
    return (temperature, humidity, windspeed, windheading)


# Weather XData series, compatible with FIT Importer
GC.createXDataSeries("WEATHER","TEMPERATURE", "celsius")
GC.createXDataSeries("WEATHER","HUMIDITY", "%")
GC.createXDataSeries("WEATHER","WINDSPEED", "kmh")
GC.createXDataSeries("WEATHER","WINDHEADING", "degrees")

act_date = GC.activityMetrics()["date"]
act_time = GC.activityMetrics()["time"]
from datetime import timedelta
from datetime import datetime

# Standard activity data to get lat/long
seconds = list(GC.series(GC.SERIES_SECS))
lat = GC.series(GC.SERIES_LAT)
lon = GC.series(GC.SERIES_LON)

# Wheater interval update in seconds
W_int = 15*60

for idx in range(int(GC.activityMetrics()["Duration"]/W_int)+1):
    secs = idx * W_int

    # Use service API to get weather data
    std_idx = seconds.index(secs)
    when = datetime.combine(act_date, act_time) + timedelta(seconds=secs)
    te, hu, ws, wh = getWeatherData(when, lat[std_idx], lon[std_idx]) 

    GC.xdataSeries("WEATHER", "secs").append(secs)
    GC.xdataSeries("WEATHER","TEMPERATURE")[idx] = te
    GC.xdataSeries("WEATHER","HUMIDITY")[idx] = hu
    GC.xdataSeries("WEATHER","WINDSPEED")[idx] = ws
    GC.xdataSeries("WEATHER","WINDHEADING")[idx] = wh
```

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)