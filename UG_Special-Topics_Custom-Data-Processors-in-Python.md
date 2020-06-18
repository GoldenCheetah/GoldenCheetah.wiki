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

Limitations: in v3.5 is not possible to manage metadata in Python data processors, but this can be accomplished  [using filters](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_SearchFilter#setunset-functions).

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

This one is slightly more complex, it creates a WEATHER XData series with TEMPERATURE, HUMIDITY, WINDSPEED and WINDHEADING and it adds a Weather record at 1h intervals, it uses the Meteostat api so you need to get your own API key from [https://api.meteostat.net/](https://api.meteostat.net/) and insert in the code.

```
import requests
from datetime import timedelta
from datetime import datetime

BASE_URL = "https://api.meteostat.net/"
VERSION = "v1/"
STATION = "stations/"
NEARBY = "nearby/"
HISTORY = "history/"
HOURLY = "hourly/"
QUERY = "?"
API_KEY = "__GET_IT_VIA_https://api.meteostat.net/"
timezone= "Europe/London"

def main():
    # Weather XData series, compatible with FIT Importer
    GC.createXDataSeries("WEATHER", "TEMPERATURE", "celsius")
    GC.createXDataSeries("WEATHER", "HUMIDITY", "%")
    GC.createXDataSeries("WEATHER", "WINDSPEED", "kmh")
    GC.createXDataSeries("WEATHER", "WINDDIRECTION", "degrees")
    GC.createXDataSeries("WEATHER", "DEWPOINT", "celsius")

    act_date = GC.activityMetrics()["date"]
    act_time = GC.activityMetrics()["time"]
    act_duration = GC.activityMetrics()["Duration"]

    # Standard activity data to get lat/long
    seconds = list(GC.series(GC.SERIES_SECS))
    lat = GC.series(GC.SERIES_LAT)
    lon = GC.series(GC.SERIES_LON)

    # Get weather information once on center or your ride
    station, station_name = get_station_id_nearby((sum(lat)/len(lat)), (sum(lon)/len(lon)))
    print("Station found Number: " + str(station) + " Name: " + str(station_name))
    weather = get_weather_info(station, act_date.strftime("%Y-%m-%d"), act_date.strftime("%Y-%m-%d"))

    # Determine if not an whole hour is found get nearest
    act_datetime = datetime.combine(act_date, act_time)
    i = 1
    duration_in_ride=0
    while duration_in_ride <= act_duration:
        next_hour = datetime(act_date.year, act_date.month, act_date.day, act_time.hour + i, 0)
        duration_in_ride = (next_hour - act_datetime).seconds
        if duration_in_ride <= act_duration:
            # find weather record
            when = act_datetime + timedelta(seconds=duration_in_ride)
            found = False
            for weather_record in weather['data']:
                local_time = weather_record['time_local']
                local_time = datetime.strptime(local_time, "%Y-%m-%d %H:%M")
                if local_time == when:
                    found = True
                    print("Weather_record: " + str(weather_record))
                    GC.xdataSeries("WEATHER", "secs").append(duration_in_ride)
                    index = len(GC.xdataSeries("WEATHER", "secs"))-1
                    GC.xdataSeries("WEATHER", "TEMPERATURE")[index] = weather_record['temperature']
                    GC.xdataSeries("WEATHER", "HUMIDITY")[index] = weather_record['humidity']
                    GC.xdataSeries("WEATHER", "WINDSPEED")[index] = weather_record['windspeed']
                    GC.xdataSeries("WEATHER", "WINDDIRECTION")[index] = weather_record['winddirection']
                    GC.xdataSeries("WEATHER", "DEWPOINT")[index] = weather_record['dewpoint']
                    break
            if not found:
                print("NO WEAHTER RECORD FOUND AT TIME: " + str(when))
        else:
            print("Next retrial is outside ride so skip")
        i += 1


def get_station_id_nearby(lat, lon):
    source = {"lat": lat,
              "lon": lon,
              "limit": 1,
              "key": API_KEY,
              }
    resp = requests.get(BASE_URL + VERSION + STATION + NEARBY + QUERY, params=source)
    if resp.status_code != 200:
        raise Exception("GET " + BASE_URL + VERSION + STATION + NEARBY + QUERY + " ret: " + str(resp.status_code))
    return resp.json()['data'][0]['id'], resp.json()['data'][0]['name']


def get_weather_info(station, start, end):
    station_history = {"station": station,
                       "start": start,
                       "end": end,
                       "time_zone": timezone,
                       "time_format": "Y-m-d H:i",
                       "key": API_KEY,
                       }

    resp = requests.get(BASE_URL + VERSION + HISTORY + HOURLY + QUERY, params=station_history)
    if resp.status_code != 200:
        raise Exception("GET " + BASE_URL + VERSION + STATION + NEARBY + QUERY + " ret: " + str(resp.status_code))
    return resp.json()


if __name__ == "__main__":
    main()
```

This is an alternative implementation of the above using dark_sky API, therefore an extra package is need darksky_weather ([https://github.com/Detrous/darksky](https://github.com/Detrous/darksky)), and you need to get your own API key to insert in the code from [https://darksky.net](https://darksky.net) too.

```
from darksky.api import DarkSky
from darksky.types import units, weather
from datetime import timedelta
from datetime import datetime

DARK_SKY_API_KEY = "YOUR_OWN_API_KEY_FROM_https://darksky.net"


def main():
    # Weather XData series, compatible with FIT Importer
    # GC.createXDataSeries("WEATHER", "SUMMERY", "str")
    # GC.createXDataSeries("WEATHER", "ICON", "str")
    GC.createXDataSeries("WEATHER", "TEMPERATURE", "celsius")
    GC.createXDataSeries("WEATHER", "PRESSURE", "hPa")
    GC.createXDataSeries("WEATHER", "HUMIDITY", "pct")
    GC.createXDataSeries("WEATHER", "WINDSPEED", "mps")
    GC.createXDataSeries("WEATHER", "WINDGUST", "mps")
    GC.createXDataSeries("WEATHER", "WINDBEARING", "degrees")
    GC.createXDataSeries("WEATHER", "CLOUDCOVER", "pct")
    GC.createXDataSeries("WEATHER", "UVINDEX", "index")
    GC.createXDataSeries("WEATHER", "VISIBILITY", "km")
    GC.createXDataSeries("WEATHER", "OZONE", "Dobson")
    GC.createXDataSeries("WEATHER", "DEWPOINT", "celsius")

    act_date = GC.activityMetrics()["date"]
    act_time = GC.activityMetrics()["time"]
    act_duration = GC.activityMetrics()["Duration"]
    act_datetime = datetime.combine(act_date, act_time)

    # Standard activity data to get lat/long
    seconds = list(GC.series(GC.SERIES_SECS))
    lat = GC.series(GC.SERIES_LAT)
    lon = GC.series(GC.SERIES_LON)

    dark_sky = DarkSky(DARK_SKY_API_KEY)

    # Get weather information once on center or your ride
    history = dark_sky.get_time_machine_forecast(
        (sum(lat) / len(lat)), (sum(lon) / len(lon)),
        extend=False,  # default `False`
        units=units.SU,
        exclude=[weather.ALERTS, weather.DAILY, weather.CURRENTLY, weather.MINUTELY],  # default `[]`,
        time=act_datetime
    )

    # Determine if not an whole hour is found get nearest
    i = 1
    duration_in_ride = 0
    while duration_in_ride <= act_duration:
        next_hour = datetime(act_date.year, act_date.month, act_date.day, act_time.hour + i, 0)
        duration_in_ride = (next_hour - act_datetime).seconds
        if duration_in_ride <= act_duration:
            # find weather record
            when = act_datetime + timedelta(seconds=duration_in_ride)
            found = False
            for weather_record in history.hourly.data:
                local_time = weather_record.time
                # Take over timezone infor determined by dark_sky
                when = when.replace(tzinfo=weather_record.time.tzinfo)

                # local_time = datetime.strftime(local_time, "%Y-%m-%d %H:%M")
                if local_time == when:
                    found = True
                    print("Weather_record: " + str(weather_record))
                    GC.xdataSeries("WEATHER", "secs").append(duration_in_ride)
                    index = len(GC.xdataSeries("WEATHER", "secs")) - 1
                    # GC.xdataSeries("WEATHER", "SUMMERY")[index] = weather_record.summary
                    # GC.xdataSeries("WEATHER", "ICON")[index] = weather_record.icon
                    GC.xdataSeries("WEATHER", "TEMPERATURE")[index] = weather_record.temperature
                    GC.xdataSeries("WEATHER", "PRESSURE")[index] = weather_record.pressure
                    GC.xdataSeries("WEATHER", "HUMIDITY")[index] = weather_record.humidity
                    GC.xdataSeries("WEATHER", "WINDSPEED")[index] = weather_record.wind_speed
                    GC.xdataSeries("WEATHER", "WINDGUST")[index] = weather_record.wind_gust
                    GC.xdataSeries("WEATHER", "WINDBEARING")[index] = weather_record.wind_bearing
                    GC.xdataSeries("WEATHER", "CLOUDCOVER")[index] = weather_record.cloud_cover
                    GC.xdataSeries("WEATHER", "UVINDEX")[index] = weather_record.uv_index
                    GC.xdataSeries("WEATHER", "VISIBILITY")[index] = weather_record.visibility
                    GC.xdataSeries("WEATHER", "OZONE")[index] = weather_record.ozone
                    GC.xdataSeries("WEATHER", "DEWPOINT")[index] = weather_record.dew_point
                    # Also Possible
                    # precip_intensity: float
                    # precip_probability: float
                    # precip_type: str
                    # precipAccumulation: float
                    # apparent_temperature: float
                    break
            if not found:
                print("NO WEATHER RECORD FOUND AT TIME: " + str(when))
        else:
            print("Next retrieval is outside ride so skip")
        i += 1


if __name__ == "__main__":
    main()
```

Another example for filtering spikes in Power-Data for MTB rides. Downhill segments often produce power spikes when coastin downhill on trails/rough terrain due to impacts. The filter is removing all spikes on downhill slopes that are above a certain threshold.

```
import numpy as np
from scipy.stats import linregress

def movingWindowSlope(altitude,window=5):
    trendMat=[0]*len(altitude)

    for i in range(window,len(altitude)):
        slope, intercept, r_value, p_value,std_err=linregress(range(0,window),altitude[i-window:i])
        trendMat[i]=slope
        return trendMat

## import data
ride = GC.activity()
power=ride["power"]
altitude=ride["altitude"]


slope=np.array(movingWindowSlope(list(altitude)))
powerFiltered=np.array(power)
maxValue=np.quantile(powerFiltered,.97)
powerFiltered[(powerFiltered>maxValue) & (slope<=0)]=0

for i in range(0,len(power)):
    power[i]=powerFiltered[i]
```

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)