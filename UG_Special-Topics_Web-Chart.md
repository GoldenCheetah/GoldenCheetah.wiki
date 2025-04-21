# Web Chart

## Configuration

The Web Chart configuration is very simple, just the URL which the chart will load when activated:

![Web Chart Config](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/WebChartConfig.png)

For Garmin Connect once you are logged in, using https://connect.garmin.com/modern/ as URL, avoids to enter your credentials each time. Update: due to Garmin Connect changes, a GoldenCheetah v3.7 Qt6 build is required for this to work.

## Download intercept

The Web Chart intercepts downloads and takes the predefined action according to the file type, this is useful to download activities in Activities View and workouts in Train View.

For example this web chart is configured for Garmin Connect website and when `Export Original` is clicked, the download is intercepted and the Import Files dialog is presented, in this way just 2 clicks allows to import the original FIT file from Garmin Connect without the need to store it in a local file, which is generated anyway and saved in the imports folder for future needs, but this happens automatically.

![Web Chart Download](https://raw.githubusercontent.com/GoldenCheetah/GoldenCheetah/master/doc/wiki/WebChartDownload.png)

Standard browser actions to go back, forward and reload the web page are available on the context menu, typically accessible via mouse right click. 

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)