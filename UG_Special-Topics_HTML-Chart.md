# Working with HTML Charts

## Overview

This chart can embed small HTML/CSS/JS panels inside the **Train** view. The widget runs in an embedded Chromium instance (QtWebEngine) and communicate with GoldenCheetah over a **Qt WebChannel** bridge, not over HTTP.

There is no server, no build step, and no external network requests - everything lives in a single self-contained `html` code that is store in the chart data.

## Quick Reference

| What | How |
|---|---|
| Bootstrapping the bridge | Load `qrc:///qtwebchannel/qwebchannel.js`, then `new QWebChannel(qt.webChannelTransport, cb)` |
| Static config (zones, CP/FTP, theme, etc) | `window.gc.getConfig()` → Promise resolving to a JSON object |
| Live per-tick data (power, HR, position, ERG data, etc) | `window.gc.telemetry.connect(function(payload){...})`, throttled to 1 Hz |
| Recording state changes (start/pause/stop) | `window.gc.stateChanged.connect(function(state){...})` |
| Selected workout's route and profile | `window.gc.getPlannedRoute()` and `window.gc.plannedRouteChanged.connect(function(payload){...})` |
| Custom chart configuration | `window.chart.getChartConfig()` |

---

## Boilerplate

Every widget needs the same connection scaffolding. Notice how both `getPlannedRoute()` (to fetch the current workout on load) and `plannedRouteChanged` (to receive updates when the user switches workouts) are handled through the same update function:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="qrc:///qtwebchannel/qwebchannel.js"></script>
<style>/* ... */</style>
</head>
<body>
  <!-- widget markup -->
<script>
(function(){

  if (typeof QWebChannel !== "undefined"){
    new QWebChannel(qt.webChannelTransport, function(channel){
      // 1. Bind the objects exposed by the bridge
      window.gc = channel.objects.gc;
      window.chart = channel.objects.chart;

      // 2. Request static configuration
      if (window.gc.getConfig){
        window.gc.getConfig().then(function(payload){
          var cfg = typeof payload === "string" ? JSON.parse(payload) : payload;
          // ... apply cfg (e.g. max_power, zone limits, UI theme)
        }).catch(function(){ /* fall back to sane defaults */ });
      }

      // 3. Handler for workout and route initialization/changes
      var applyRoute = function(payload) {
          if (!payload) return;
          var route = typeof payload === "string" ? JSON.parse(payload) : payload;
          // ... process route.workout, route.geojson, route.elevProfile
      };

      // Get current route if already loaded
      if (window.gc.getPlannedRoute){
        window.gc.getPlannedRoute().then(applyRoute).catch(function(){});
      }

      // Subscribe to route changes during the session
      if (window.gc.plannedRouteChanged){
        window.gc.plannedRouteChanged.connect(applyRoute);
      }

      // 4. Listen to real-time telemetry
      if (window.gc.telemetry){
        window.gc.telemetry.connect(function(payload){
          var d = typeof payload === "string" ? JSON.parse(payload) : payload;
          // ... render standard telemetry (d["Power"], d["Cadence"], d["Heart Rate"])
          // ... render ERG telemetry (d.target_power_w, d.sec_msecs_remaining)
        });
      }

      // 5. Listen to state changes
      if (window.gc.stateChanged){
        window.gc.stateChanged.connect(function(state){
          // ... state is one of "start", "pause", "resume", "stop"
        });
      }
    });
  }

})();
</script>
</body>
</html>
```

**Rules of thumb:**

- Guard every `window.gc.*` access (e.g. `if (window.gc.telemetry)`). A widget should degrade gracefully to defaults rather than fail if a signal is missing.
- Render sane placeholder values **before** the channel connects, since `getConfig()` resolves asynchronously and the first paint happens before that resolution (see [Never Start Blank](#never-start-blank)).
- The payload may arrive as a parsed object or as a JSON string. Widgets should handle both dynamically (`typeof payload === "string" ? JSON.parse(payload) : payload`).
- `getConfig()` and `getPlannedRoute()` resolve asynchronously, and the first browser paint happens before they resolve. A robust widget should:

    1. Render the UI immediately with sane built-in defaults (e.g. placeholder `"0"` values, a plausible 7-zone power model) before the WebChannel even connects.
    2. Re-render once real config arrives.
    3. Wrap the promise calls in `.catch()` so a failure doesn't leave the UI in a broken or stuck-loading state.

```js
        updateUI(0); // Set defaults and display UI immediately
        if (typeof QWebChannel !== "undefined"){
          new QWebChannel(qt.webChannelTransport, function(channel){
            window.gc = channel.objects.gc;
   
            if (window.gc.getConfig){
                window.gc.getConfig().then(applyRealConfig).catch(function(){ /* keep defaults */ });
            }
          });
        }
```
---

## Data Structures

### _gc_ and _chart_ bridge objects

The objects exposed by the WebChannel.

| Member | Type | Description |
|---|---|---|
| `window.gc.getConfig` | `function() → Promise<Config>` | Returns the rider's static configuration (zones, thresholds, maxima, theme info). Called once. |
| `window.gc.getPlannedRoute` | `function() → Promise<PlannedRoute>` | Returns the currently selected workout/route (metadata, profile, GeoJSON, elevation). |
| `window.gc.telemetry` | `Signal<Telemetry>` | Connect via `.connect(callback)`. Fires on each live data tick (power, ERG state, HR, cadence, position...), throttled to 1 Hz. |
| `window.gc.stateChanged` | `Signal<string>` | Connect via `.connect(callback)`. Fires when the recording state changes. |
| `window.gc.plannedRouteChanged` | `Signal<PlannedRoute>` | Connect via `.connect(callback)`. Fires when a new workout file is selected. |
| `window.chart.getChartConfig` | `function() → Promise<string>` | Returns a JSON string of custom key-value settings defined by the user in the HTML Chart editor. |

### _Config_ object (resolved by _getConfig()_)

Obtained when the `getConfig()` promise resolves. It provides the static setup.

| Field | Type | Description |
|---|---|---|
| `is_dark_background` | boolean | Indicates if the current GoldenCheetah UI theme uses a dark background (useful for adjusting CSS dynamically). |
| `max_power_w` | number | Rider's max power. Computes fallback if unset. Treat as a reasonable UI display ceiling, not an absolute maximum. |
| `max_hr_bpm` | number | Rider's max HR. Computes fallback if unset. Treat as a reasonable UI display ceiling. |
| `power` | `PowerConfig` | Power zones configuration. Omitted if no power zones are defined. |
| `hr` | `HrConfig` | HR zones configuration. Omitted if no HR zones are defined. |

#### `PowerConfig`

| Field | Type | Description |
|---|---|---|
| `aetp`, `cp`, `ftp`, `pmax` | number | Threshold values in watts. |
| `wprime` | number | Anaerobic work capacity, in Joules. |
| `zoneLows` | number[] | Lower bounds (watts) of each power zone. The highest zone has no upper bound. |
| `zoneNames` | string[] | Short display names (e.g., "Z1", "Z2"). |
| `zoneDescriptions` | string[] | Full descriptions (e.g., "Active Recovery", "Endurance"). |
| `zoneColors` | string[] | Assigned Hex colors for each zone (e.g., "#00ff00"). |

#### `HrConfig`

| Field | Type | Description |
|---|---|---|
| `aethr`, `lthr`, `maxHr`, `restHr` | number | Threshold values in bpm. |
| `zoneLows` | number[] | Lower bounds (bpm) of each HR zone. |
| `zoneNames` | string[] | Short display names. |
| `zoneDescriptions` | string[] | Full descriptions. |
| `zoneColors` | string[] | Assigned Hex colors for each zone. |
| `zoneTrimps` | number[] | TRIMP weighting factor for each zone. |

**Example JSON Payload (`getConfig`):**

```json
{
  "max_power_w": 250,
  "max_hr_bpm": 200,
  "is_dark_background": true,
  "power": {
    "cp": 290,
    "ftp": 285,
    "wprime": 20000,
    "pmax": 900,
    "aetp": 220,
    "zoneLows": [0, 160, 200, 240, 280, 320, 360],
    "zoneNames": ["Z1", "Z2", "Z3", "Z4", "Z5", "Z6", "Z7"],
    "zoneDescriptions": ["Active Recovery", "Endurance", "Tempo", "Threshold", "VO2 Max", "Anaerobic Capacity", "Neuromuscular Power"],
    "zoneColors": ["#ffffff", "#00ff00", "#ffff00", "#ffaa00", "#ff0000", "#aa0000", "#ff00ff"]
  },
  "hr": {
    "lthr": 170,
    "aethr": 150,
    "restHr": 50,
    "maxHr": 190,
    "zoneLows": [0, 115, 140, 155, 170, 180],
    "zoneNames": ["Z1", "Z2", "Z3", "Z4", "Z5"],
    "zoneTrimps": [0.9, 1.1, 1.2, 2.0, 5.0],
    "zoneDescriptions": ["Recovery", "Endurance", "Tempo", "Threshold", "VO2 Max"],
    "zoneColors": ["#ffffff", "#00ff00", "#ffff00", "#ffaa00", "#ff0000"]
  }
}
```

### _Telemetry_ object (delivered by _telemetry.connect()_)

Fired at approximately **1 Hz** representing the instantaneous state of the workout.

_Keys_ are those exposed by telemetry, in its english naming.

There are also two extra fields, specific for HTML charts:

| Field | Type | Description |
|---|---|---|
| `Current Position` | number | Seconds in ERG workout, or Distance in Slope workout |
| `notification_text` | string | Alerts/Information string to display to the user. |

[This example chart](https://github.com/GoldenCheetah/GoldenCheetah/blob/master/test/charts/Train%20HTMLTestTelemetry.gchartset) can be used to see all the _keys_ that are exposed.

### _stateChanged_ payload

| Value | Description |
|---|---|
| `"start"` | Recording has started. |
| `"pause"` | Recording has been paused. |
| `"resume"` | Recording has resumed after a pause. |
| `"stop"` | Recording has stopped. |

### _PlannedRoute_ object (_getPlannedRoute()_ & _plannedRouteChanged_)

This structure is heavily populated when a structured workout or GPS route is selected. If no file is selected, the collections are empty.

| Field | Type | Description |
|---|---|---|
| `workout` | Object | Enriched metadata and data about the workout file itself. |
| `geojson` | GeoJSON `FeatureCollection` | The route geometry, broken down into line segments and distance markers. |
| `elevProfile` | Array of `ElevPoint` Arrays | Elevation profile points sampled along the route. |

#### `workout`

Contains metadata regarding the selected workout file:

| Field | Type | Description |
|---|---|---|
| `type` | string | E.g., `"ERG"` or `"SLP"`. |
| `filename` | string | Full path to the loaded workout file. |
| `name` | string | Display name of the workout. |
| `description` | string | Extra information describing the workout. |
| `duration_msecs` | number | Expected overall time duration (only if ERG-based). |
| `profile` | Array of `[time, load]` | The power profile structure (only if ERG). Time in ms, load in watts. |
| `tags` | string[] | Associated workout tags. |

#### _elevProfile_ (entries)

Each entry is a 5-element array (not an object!):
`[distance_km, elevation_m, gradient_percent, longitude, latitude]`

**Example JSON Payload (`plannedRoute`):**

```json
{
  "geojson": {
    "type": "FeatureCollection",
    "features": [
      {
        "type": "Feature",
        "properties": { "slope": 2.5 },
        "geometry": { "type": "LineString", "coordinates": [[-3.7038, 40.4168], [-3.7040, 40.4170]] }
      },
      {
        "type": "Feature",
        "properties": { "km": 5, "is_marker": true },
        "geometry": { "type": "Point", "coordinates": [-3.7050, 40.4180] }
      }
    ]
  },
  "elevProfile": [
    [0.0, 650.0, 0.0, -3.7038, 40.4168],
    [0.005, 650.5, 2.5, -3.7040, 40.4170]
  ],
  "workout": {
    "type": "ERG",
    "filename": "/path/to/workout.erg",
    "duration_msecs": 3600000,
    "name": "Tempo Ride",
    "description": "3x10min Tempo intervals",
    "profile": [
      [0, 150],
      [60000, 150],
      [60000, 250],
      [300000, 250]
    ],
    "tags": ["Tempo", "Intervals"]
  }
}
```

## Example of working Chart

<details>
<summary>chart.html (click to expand)</summary>


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>ERG Workout</title>
    <style>
        :root {
            --bg-color: #09090b;
            --panel-bg: rgba(255, 255, 255, 0.05);
            --panel-border: rgba(255, 255, 255, 0.08);
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --font-main: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: var(--font-main);
            margin: 0;
            padding: 1.5rem;
            height: 100vh;
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            user-select: none;
            /* Added slight darkening to the background to make the profile pop */
            background-image: radial-gradient(circle at 50% 100%, rgba(15, 23, 42, 1) 0%, transparent 80%);
        }

        /* Profile Background Canvas */
        .profile-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            pointer-events: none;
        }

        /* Top Bar */
        .top-bar {
            display: flex;
            align-items: center;
            background: rgba(15, 23, 42, 0.75);
            border: 1px solid var(--panel-border);
            padding: 1rem 2rem;
            border-radius: 1rem;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            margin-bottom: 1.5rem;
            min-height: 70px;
            gap: 2rem;
        }

        .time-block {
            display: flex;
            flex-direction: column;
            justify-content: center;
            min-width: 120px;
        }

        .time-block.right {
            align-items: flex-end;
            text-align: right;
        }

        .time-label {
            font-size: 0.8rem;
            text-transform: uppercase;
            color: var(--text-muted);
            font-weight: 600;
            letter-spacing: 1px;
            margin-bottom: 0.2rem;
        }

        .time-value {
            font-size: 2.2rem;
            font-weight: 700;
            font-variant-numeric: tabular-nums;
            text-shadow: 0 0 15px rgba(255, 255, 255, 0.15);
        }

        .time-value.accent {
            color: var(--accent);
        }

        .info-block {
            flex-grow: 1;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .workout-title {
            font-size: 1.5rem;
            font-weight: 600;
            color: #e2e8f0;
            white-space: normal;
            word-wrap: break-word;
            text-align: center;
            max-width: 100%;
        }

        .notification {
            font-size: 1.4rem;
            font-weight: 700;
            color: #fca5a5;
            text-shadow: 0 0 15px rgba(252, 165, 165, 0.4);
            display: none;
            animation: pulse 2s infinite;
            white-space: normal;
            word-wrap: break-word;
            text-align: center;
            max-width: 100%;
        }

        @keyframes pulse {
            0% { opacity: 1; }
            50% { opacity: 0.7; }
            100% { opacity: 1; }
        }

        .gauges-container {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-grow: 1;
            gap: 2vw;
            margin-bottom: 1.5rem;
            min-height: 0;
            width: 100%;
            position: relative;
            z-index: 20;
        }

        .gauge-wrapper {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: radial-gradient(circle at center, rgba(0,0,0,0.4) 0%, rgba(255,255,255,0.02) 65%, transparent 70%);
            border-radius: 50%;
            aspect-ratio: 1 / 1;
            flex: 1 1 0;
            max-width: 300px;
            max-height: 300px;
            container-type: inline-size;
        }

        .gauge-canvas {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
        }

        .gauge-wrapper.center {
            max-width: 440px;
            max-height: 440px;
            flex: 1.47 1 0;
        }

        #speed-wrapper {
            display: none;
        }

        .gauge-data {
            position: absolute;
            top: 60%;
            transform: translateY(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            pointer-events: none;
        }

        .gauge-value {
            font-size: 18cqw;
            font-weight: 800;
            font-variant-numeric: tabular-nums;
            line-height: 1;
            text-shadow: 0 0 20px rgba(255, 255, 255, 0.2);
        }

        .gauge-wrapper.center .gauge-value {
            font-size: 19cqw;
            color: #fff;
            text-shadow: 0 0 30px rgba(255, 255, 255, 0.4);
        }

        .gauge-label {
            font-size: 5cqw;
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 0.5rem;
            text-align: center;
            line-height: 1.2;
        }

        .gauge-wrapper.center .gauge-label {
            font-size: 4.5cqw;
        }

        .targets-container {
            position: absolute;
            bottom: 6%;
            z-index: 10;
            display: none;
            flex-direction: column;
            align-items: center;
            gap: 1cqw;
        }

        .gauge-wrapper.center .targets-container {
            display: flex;
        }

        .target-box {
            background: rgba(56, 189, 248, 0.15);
            border: 1px solid rgba(56, 189, 248, 0.3);
            padding: 1cqw 3cqw;
            border-radius: 5cqw;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 0 15px rgba(56, 189, 248, 0.2);
        }

        .target-box.next-target {
            padding: 0.5cqw 2cqw;
            opacity: 1;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
            background: rgba(15, 23, 42, 0.9);
            border: 1px solid rgba(56, 189, 248, 0.5);
        }
        
        .target-box.next-target .target-label {
            font-size: 2.5cqw;
        }
        
        .target-box.next-target .target-value {
            font-size: 5cqw;
        }

        .target-label {
            font-size: 3cqw;
            color: var(--accent);
            text-transform: uppercase;
            font-weight: 700;
            letter-spacing: 1px;
        }

        .target-value {
            font-size: 6.5cqw;
            font-weight: 800;
            color: #fff;
            font-variant-numeric: tabular-nums;
        }

        .avg-container {
            position: absolute;
            top: 18%;
            display: flex;
            flex-direction: column;
            align-items: center;
            background: rgba(0, 0, 0, 0.4);
            border: 1px solid rgba(255, 255, 255, 0.2);
            padding: 2cqw 5cqw;
            border-radius: 4cqw;
            pointer-events: none;
            z-index: 2;
        }
        .avg-label {
            font-size: 5cqw;
            color: var(--text-muted);
            text-transform: uppercase;
            font-weight: 700;
            margin-bottom: 0.5cqw;
        }
        .avg-value {
            font-size: 9cqw;
            font-weight: 700;
            color: #fff;
            font-variant-numeric: tabular-nums;
        }

        /* Charts Container */
        .charts-container {
            display: flex;
            justify-content: space-between;
            height: 160px;
            gap: 1.5rem;
        }

        .chart-wrapper {
            flex: 1;
            background: rgba(15, 23, 42, 0.75);
            border: 1px solid var(--panel-border);
            border-radius: 1rem;
            position: relative;
            padding: 1rem;
            display: flex;
            flex-direction: column;
            box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
        }

        .chart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.5rem;
            z-index: 1;
        }

        .chart-title {
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .chart-canvas-container {
            flex-grow: 1;
            position: relative;
            width: 100%;
        }

        .chart-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body>
    <canvas id="profile-bg" class="profile-bg"></canvas>

    <div class="top-bar">
        <div class="time-block">
            <div class="time-label">Total Time</div>
            <div class="time-value" id="total-time">00:00:00</div>
        </div>
        
        <div class="info-block">
            <div id="workout-title" class="workout-title">Free Ride</div>
            <div id="notification" class="notification"></div>
        </div>
        
        <div class="time-block right">
            <div class="time-label" id="interval-label">Interval</div>
            <div class="time-value accent" id="interval-time">00:00:00</div>
        </div>
        
        <div class="time-block right">
            <div class="time-label" id="remaining-label">Remaining</div>
            <div class="time-value" id="workout-remaining">00:00:00</div>
        </div>
    </div>

    <div class="gauges-container">
        <!-- Cadence -->
        <div class="gauge-wrapper">
            <canvas id="gauge-cadence" class="gauge-canvas"></canvas>
            <div class="avg-container">
                <div class="avg-label">Avg</div>
                <div class="avg-value" id="avg-cadence">0</div>
            </div>
            <div class="gauge-data">
                <div class="gauge-label">Cadence<br>RPM</div>
                <div class="gauge-value" id="val-cadence">0</div>
            </div>
        </div>

        <!-- Speed (SLP mode only) -->
        <div class="gauge-wrapper center" id="speed-wrapper">
            <canvas id="gauge-speed" class="gauge-canvas"></canvas>
            <div class="avg-container">
                <div class="avg-label">Avg</div>
                <div class="avg-value" id="avg-speed">0.0</div>
            </div>
            <div class="gauge-data">
                <div class="gauge-label">Speed<br>km/h</div>
                <div class="gauge-value" id="val-speed">0.0</div>
            </div>
        </div>

        <!-- Power -->
        <div class="gauge-wrapper center">
            <canvas id="gauge-power" class="gauge-canvas"></canvas>
            <div class="avg-container">
                <div class="avg-label">Avg</div>
                <div class="avg-value" id="avg-power">0</div>
            </div>
            <div class="gauge-data">
                <div class="gauge-label">Power<br>Watts</div>
                <div class="gauge-value" id="val-power">0</div>
            </div>
            <div class="targets-container" id="power-targets-container">
                <div class="target-box">
                    <div class="target-label">Target</div>
                    <div class="target-value" id="val-target">0</div>
                </div>
                <div class="target-box next-target" id="power-next-box" style="display: none;">
                    <div class="target-label">Next</div>
                    <div class="target-value" id="val-next">---</div>
                </div>
            </div>
        </div>

        <!-- Heart Rate -->
        <div class="gauge-wrapper">
            <canvas id="gauge-hr" class="gauge-canvas"></canvas>
            <div class="avg-container">
                <div class="avg-label">Avg</div>
                <div class="avg-value" id="avg-hr">0</div>
            </div>
            <div class="gauge-data">
                <div class="gauge-label">Heart Rate<br>BPM</div>
                <div class="gauge-value" id="val-hr">0</div>
            </div>
        </div>
    </div>

    <div class="charts-container">
        <div class="chart-wrapper">
            <div class="chart-header">
                <div class="chart-title">Cadence</div>
            </div>
            <div class="chart-canvas-container">
                <canvas id="chart-cadence" class="chart-canvas"></canvas>
            </div>
        </div>
        <div class="chart-wrapper">
            <div class="chart-header">
                <div class="chart-title">Power</div>
            </div>
            <div class="chart-canvas-container">
                <canvas id="chart-power" class="chart-canvas"></canvas>
            </div>
        </div>
        <div class="chart-wrapper">
            <div class="chart-header">
                <div class="chart-title">Heart Rate</div>
            </div>
            <div class="chart-canvas-container">
                <canvas id="chart-hr" class="chart-canvas"></canvas>
            </div>
        </div>
    </div>

    <script src="qrc:///qtwebchannel/qwebchannel.js"></script>
    <script>
        let currentTolerance = 0.05;
        let workoutMode = "TIME"; // "TIME" or "DISTANCE"
        let workoutProfile = [];
        let elevProfile = [];
        let workoutDurationMsecs = 0;
        let totalDistanceKm = 0;
        let profileCanvas, profileCtx;

        // Utilities
        function formatTime(msecs) {
            if (!msecs || msecs < 0) return "00:00:00";
            const totalSeconds = Math.floor(msecs / 1000);
            const h = Math.floor(totalSeconds / 3600).toString().padStart(2, '0');
            const m = Math.floor((totalSeconds % 3600) / 60).toString().padStart(2, '0');
            const s = (totalSeconds % 60).toString().padStart(2, '0');
            return `${h}:${m}:${s}`;
        }

        // Profile Background Drawer
        function initProfileCanvas() {
            profileCanvas = document.getElementById('profile-bg');
            profileCtx = profileCanvas.getContext('2d');
            
            const resizeProfile = () => {
                const dpr = window.devicePixelRatio || 1;
                profileCanvas.width = window.innerWidth * dpr;
                profileCanvas.height = window.innerHeight * dpr;
                profileCtx.scale(dpr, dpr);
                if (window.lastProgress !== undefined) {
                    drawProfileBackground(window.lastProgress);
                }
            };
            window.addEventListener('resize', resizeProfile);
            resizeProfile();
        }

        function drawProfileBackground(currentProgress) {
            window.lastProgress = currentProgress;
            if (!profileCanvas) return;
            
            const w = profileCanvas.clientWidth;
            const h = profileCanvas.clientHeight;
            profileCtx.clearRect(0, 0, w, h);
            
            if (workoutMode === "DISTANCE") {
                if (elevProfile.length < 2 || totalDistanceKm <= 0) return;
                
                let minElev = 99999;
                let maxElev = -99999;
                for (let i=0; i<elevProfile.length; i++) {
                    if (elevProfile[i][1] < minElev) minElev = elevProfile[i][1];
                    if (elevProfile[i][1] > maxElev) maxElev = elevProfile[i][1];
                }
                
                const diff = Math.max(10, maxElev - minElev);
                minElev -= diff * 0.1;
                maxElev += diff * 0.1;
                
                const getX = (dist) => (dist / totalDistanceKm) * w;
                const getY = (elev) => h - (((elev - minElev) / (maxElev - minElev)) * (h * 0.7)); 
                
                profileCtx.beginPath();
                profileCtx.moveTo(0, h);
                for (let i = 0; i < elevProfile.length; i++) {
                    profileCtx.lineTo(getX(elevProfile[i][0]), getY(elevProfile[i][1]));
                }
                profileCtx.lineTo(w, h);
                profileCtx.closePath();
                
                let grad = profileCtx.createLinearGradient(0, h * 0.3, 0, h);
                grad.addColorStop(0, 'rgba(34, 197, 94, 0.25)'); // subtle green for elevation
                grad.addColorStop(1, 'rgba(34, 197, 94, 0.02)');
                profileCtx.fillStyle = grad;
                profileCtx.fill();
                
                profileCtx.beginPath();
                profileCtx.moveTo(getX(elevProfile[0][0]), getY(elevProfile[0][1]));
                for (let i = 1; i < elevProfile.length; i++) {
                    profileCtx.lineTo(getX(elevProfile[i][0]), getY(elevProfile[i][1]));
                }
                profileCtx.lineWidth = 2;
                profileCtx.strokeStyle = 'rgba(34, 197, 94, 0.5)';
                profileCtx.stroke();
                
                const currentX = getX(currentProgress);
                profileCtx.beginPath();
                profileCtx.moveTo(currentX, 0);
                profileCtx.lineTo(currentX, h);
                profileCtx.lineWidth = 2;
                profileCtx.strokeStyle = 'rgba(239, 68, 68, 0.7)';
                profileCtx.stroke();
                
                profileCtx.fillStyle = 'rgba(0, 0, 0, 0.5)';
                profileCtx.fillRect(0, 0, currentX, h);

            } else {
                if (workoutProfile.length < 2) return;
                
                let maxLoad = 100;
                for (let i=0; i<workoutProfile.length; i++) {
                    if (workoutProfile[i][1] > maxLoad) maxLoad = workoutProfile[i][1];
                }
                maxLoad *= 1.1;
                
                const dur = workoutDurationMsecs > 0 ? workoutDurationMsecs : workoutProfile[workoutProfile.length-1][0];
                if (dur <= 0) return;

                const getX = (t) => (t / dur) * w;
                const getY = (load) => h - ((load / maxLoad) * (h * 0.7));
                
                profileCtx.beginPath();
                profileCtx.moveTo(0, h);
                for (let i = 0; i < workoutProfile.length; i++) {
                    profileCtx.lineTo(getX(workoutProfile[i][0]), getY(workoutProfile[i][1]));
                }
                profileCtx.lineTo(getX(workoutProfile[workoutProfile.length-1][0]), h);
                profileCtx.closePath();
                
                let grad = profileCtx.createLinearGradient(0, h * 0.3, 0, h);
                grad.addColorStop(0, 'rgba(56, 189, 248, 0.3)');
                grad.addColorStop(1, 'rgba(56, 189, 248, 0.02)');
                profileCtx.fillStyle = grad;
                profileCtx.fill();
                
                profileCtx.beginPath();
                profileCtx.moveTo(getX(workoutProfile[0][0]), getY(workoutProfile[0][1]));
                for (let i = 1; i < workoutProfile.length; i++) {
                    profileCtx.lineTo(getX(workoutProfile[i][0]), getY(workoutProfile[i][1]));
                }
                profileCtx.lineWidth = 2;
                profileCtx.strokeStyle = 'rgba(56, 189, 248, 0.6)';
                profileCtx.stroke();
                
                const currentX = getX(currentProgress);
                profileCtx.beginPath();
                profileCtx.moveTo(currentX, 0);
                profileCtx.lineTo(currentX, h);
                profileCtx.lineWidth = 2;
                profileCtx.strokeStyle = 'rgba(239, 68, 68, 0.7)';
                profileCtx.stroke();
                
                profileCtx.fillStyle = 'rgba(0, 0, 0, 0.5)';
                profileCtx.fillRect(0, 0, currentX, h);
            }
        }

        // Gauge Renderer
        class AnalogGauge {
            constructor(canvasId, options) {
                this.canvas = document.getElementById(canvasId);
                this.ctx = this.canvas.getContext('2d');
                this.options = Object.assign({
                    min: 0,
                    max: 200,
                    value: 0,
                    target: null,
                    zones: [], 
                    size: 300,
                    needleColor: '#ef4444',
                    dynamicNeedleColor: null
                }, options);
                
                this.currentValue = this.options.value;
                this.resize();
                window.addEventListener('resize', () => this.resize());
            }

            resize() {
                const rect = this.canvas.parentElement.getBoundingClientRect();
                const size = Math.min(rect.width, rect.height) || this.options.size;
                this.options.size = size;
                const dpr = window.devicePixelRatio || 1;
                this.canvas.width = size * dpr;
                this.canvas.height = size * dpr;
                this.ctx.scale(dpr, dpr);
            }

            setZones(zones) { this.options.zones = zones; }
            setMax(max) { this.options.max = max; }

            update(val, target) {
                this.options.value = val;
                if (target !== undefined) this.options.target = target;
                
                let neededMax = this.options.max;
                if (val > neededMax) neededMax = val * 1.1;
                if (this.options.target && this.options.target > neededMax) neededMax = this.options.target * 1.1;
                if (neededMax > this.options.max) {
                    this.options.max = neededMax;
                }
            }

            render() {
                this.currentValue += (this.options.value - this.currentValue) * 0.15;
                
                const ctx = this.ctx;
                const size = this.options.size;
                const cx = size / 2;
                const cy = size / 2;
                const radius = size * 0.42;
                
                ctx.clearRect(0, 0, size, size);
                
                const startAngle = Math.PI * 0.75;
                const endAngle = Math.PI * 2.25;
                const rangeAngle = endAngle - startAngle;
                
                const valToAngle = (v) => {
                    const clamped = Math.max(this.options.min, Math.min(this.options.max, v));
                    return startAngle + ((clamped - this.options.min) / (this.options.max - this.options.min)) * rangeAngle;
                };

                ctx.beginPath();
                ctx.arc(cx, cy, radius, startAngle, endAngle);
                ctx.lineWidth = size * 0.025;
                ctx.strokeStyle = 'rgba(255, 255, 255, 0.05)';
                ctx.lineCap = 'round';
                ctx.stroke();

                if (this.options.zones && this.options.zones.length > 0) {
                    ctx.lineWidth = size * 0.025;
                    ctx.lineCap = 'butt';
                    this.options.zones.forEach(z => {
                        const zStart = valToAngle(z.low);
                        const zEnd = valToAngle(z.high);
                        if (zEnd > zStart) {
                            ctx.beginPath();
                            ctx.arc(cx, cy, radius, zStart, zEnd);
                            ctx.strokeStyle = z.color;
                            ctx.stroke();
                        }
                    });
                }

                ctx.lineWidth = Math.max(1, size * 0.005);
                ctx.strokeStyle = 'rgba(255, 255, 255, 0.4)';
                ctx.fillStyle = 'rgba(255, 255, 255, 0.7)';
                ctx.font = `600 ${size * 0.045}px sans-serif`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                
                const tickCount = 10;
                for (let i = 0; i <= tickCount; i++) {
                    const v = this.options.min + (this.options.max - this.options.min) * (i / tickCount);
                    const a = valToAngle(v);
                    const isMajor = i % 2 === 0;
                    
                    const rStart = isMajor ? radius - size * 0.06 : radius - size * 0.04;
                    const rEnd = radius - size * 0.015;
                    
                    ctx.beginPath();
                    ctx.moveTo(cx + Math.cos(a) * rStart, cy + Math.sin(a) * rStart);
                    ctx.lineTo(cx + Math.cos(a) * rEnd, cy + Math.sin(a) * rEnd);
                    ctx.stroke();
                    
                    if (isMajor) {
                        const rText = radius - size * 0.11;
                        ctx.fillText(Math.round(v), cx + Math.cos(a) * rText, cy + Math.sin(a) * rText);
                    }
                }

                if (this.options.target !== null && this.options.target > 0) {
                    const tAngle = valToAngle(this.options.target);
                    ctx.save();
                    ctx.translate(cx, cy);
                    ctx.rotate(tAngle);
                    
                    ctx.beginPath();
                    const arrowDist = radius + size * 0.03;
                    ctx.moveTo(arrowDist, 0);
                    ctx.lineTo(arrowDist + size * 0.03, -size * 0.02);
                    ctx.lineTo(arrowDist + size * 0.03, size * 0.02);
                    ctx.closePath();
                    
                    ctx.fillStyle = '#38bdf8';
                    ctx.fill();
                    ctx.shadowColor = '#38bdf8';
                    ctx.shadowBlur = 12;
                    ctx.fill();
                    
                    ctx.restore();
                }

                const nAngle = valToAngle(this.currentValue);
                ctx.save();
                ctx.translate(cx, cy);
                ctx.rotate(nAngle);
                
                let nColor = this.options.needleColor;
                if (this.options.dynamicNeedleColor) {
                    nColor = this.options.dynamicNeedleColor(this.options.value, this.options.target);
                }

                ctx.beginPath();
                ctx.moveTo(0, -size * 0.015);
                ctx.lineTo(radius - size * 0.04, 0);
                ctx.lineTo(0, size * 0.015);
                
                ctx.fillStyle = nColor;
                ctx.shadowColor = nColor;
                ctx.shadowBlur = 15;
                ctx.fill();
                
                ctx.beginPath();
                ctx.arc(0, 0, size * 0.035, 0, Math.PI * 2);
                ctx.fillStyle = '#1e293b';
                ctx.fill();
                ctx.lineWidth = 2;
                ctx.strokeStyle = nColor;
                ctx.stroke();
                
                ctx.restore();
            }
        }

        // Chart Renderer
        class SparklineChart {
            constructor(canvasId, options) {
                this.canvas = document.getElementById(canvasId);
                this.ctx = this.canvas.getContext('2d');
                this.options = Object.assign({
                    color: '#38bdf8',
                    fillColor: 'rgba(56, 189, 248, 0.1)',
                    maxPoints: 300,
                    minY: 0,
                    maxY: 200
                }, options);
                
                this.data = [];
                this.targetData = [];
                
                this.resize();
                window.addEventListener('resize', () => this.resize());
            }
            
            resize() {
                const rect = this.canvas.parentElement.getBoundingClientRect();
                const dpr = window.devicePixelRatio || 1;
                this.canvas.width = rect.width * dpr;
                this.canvas.height = rect.height * dpr;
                this.canvas.style.width = rect.width + 'px';
                this.canvas.style.height = rect.height + 'px';
                this.ctx.scale(dpr, dpr);
                this.width = rect.width;
                this.height = rect.height;
            }

            addPoint(val, targetVal) {
                this.data.push(val);
                this.targetData.push(targetVal !== undefined ? targetVal : null);
                if (this.data.length > this.options.maxPoints) {
                    this.data.shift();
                    this.targetData.shift();
                }
            }

            setMax(max) { this.options.maxY = max; }
            setMin(min) { this.options.minY = min; }

            render() {
                const ctx = this.ctx;
                ctx.clearRect(0, 0, this.width, this.height);
                
                if (this.data.length < 2) return;

                let localMax = this.options.maxY;
                for (let v of this.data) if (v > localMax) localMax = v;
                for (let v of this.targetData) if (v !== null && v > localMax) localMax = v;
                localMax *= 1.1;

                const dx = this.width / (this.options.maxPoints - 1);
                const getY = (val) => this.height - ((val - this.options.minY) / (localMax - this.options.minY)) * this.height;

                ctx.beginPath();
                ctx.strokeStyle = 'rgba(255,255,255,0.3)';
                ctx.lineWidth = 2;
                ctx.setLineDash([5, 5]);
                let hasTarget = false;
                for (let i = 0; i < this.targetData.length; i++) {
                    if (this.targetData[i] !== null && this.targetData[i] > 0) {
                        const x = i * dx;
                        const y = getY(this.targetData[i]);
                        if (!hasTarget) {
                            ctx.moveTo(x, y);
                            hasTarget = true;
                        } else {
                            ctx.lineTo(x, y);
                        }
                    } else {
                        hasTarget = false;
                    }
                }
                ctx.stroke();
                ctx.setLineDash([]);

                ctx.beginPath();
                ctx.moveTo(0, this.height);
                for (let i = 0; i < this.data.length; i++) {
                    ctx.lineTo(i * dx, getY(this.data[i]));
                }
                ctx.lineTo((this.data.length - 1) * dx, this.height);
                ctx.fillStyle = this.options.fillColor;
                ctx.fill();

                ctx.beginPath();
                ctx.strokeStyle = this.options.color;
                ctx.lineWidth = 3;
                ctx.lineJoin = 'round';
                ctx.moveTo(0, getY(this.data[0]));
                for (let i = 1; i < this.data.length; i++) {
                    ctx.lineTo(i * dx, getY(this.data[i]));
                }
                ctx.stroke();
            }
        }

        // Initialization
        let cadenceGauge, powerGauge, hrGauge, speedGauge;
        let cadenceChart, powerChart, hrChart;

        let metricsAvg = {
            power: { sum: 0, count: 0 },
            cadence: { sum: 0, count: 0 },
            hr: { sum: 0, count: 0 },
            speed: { sum: 0, count: 0 }
        };

        function init() {
            initProfileCanvas();

            const cadenceZones = [
                { min: 30, max: 70, color: '#3b82f6' },
                { min: 70, max: 90, color: '#22c55e' },
                { min: 90, max: 110, color: '#eab308' },
                { min: 110, max: 120, color: '#ef4444' }
            ];

            cadenceGauge = new AnalogGauge('gauge-cadence', { 
                min: 30, max: 120, 
                zones: cadenceZones.map(z => ({low: z.min, high: z.max, color: z.color})), 
                needleColor: '#38bdf8' 
            });
            
            powerGauge = new AnalogGauge('gauge-power', { 
                min: 0, max: 500, 
                needleColor: '#fbbf24',
                dynamicNeedleColor: (val, target) => {
                    if (!target || target <= 0) return '#fbbf24';
                    if (val > target * (1 + currentTolerance)) return '#ef4444';
                    if (val < target * (1 - currentTolerance)) return '#38bdf8';
                    return '#22c55e';
                }
            });
            
            hrGauge = new AnalogGauge('gauge-hr', { min: 40, max: 220, needleColor: '#ef4444' });

            speedGauge = new AnalogGauge('gauge-speed', { min: 0, max: 60, needleColor: '#22c55e' });

            cadenceChart = new SparklineChart('chart-cadence', { color: '#38bdf8', fillColor: 'rgba(56, 189, 248, 0.1)', minY: 30, maxY: 120 });
            powerChart = new SparklineChart('chart-power', { color: '#fbbf24', fillColor: 'rgba(251, 191, 36, 0.1)', maxY: 400 });
            hrChart = new SparklineChart('chart-hr', { color: '#ef4444', fillColor: 'rgba(239, 68, 68, 0.1)', minY: 40, maxY: 200 });

            function animate() {
                cadenceGauge.render();
                powerGauge.render();
                hrGauge.render();
                speedGauge.render();
                cadenceChart.render();
                powerChart.render();
                hrChart.render();
                requestAnimationFrame(animate);
            }
            animate();
        }

        function applyConfig(cfgStr) {
            try {
                if (!cfgStr) return;
                const config = typeof cfgStr === 'string' ? JSON.parse(cfgStr) : cfgStr;
                
                if (config.target_power_tolerance !== undefined) {
                    currentTolerance = parseFloat(config.target_power_tolerance);
                    if (isNaN(currentTolerance)) currentTolerance = 0.05;
                }

                if (config.power && config.power.zoneLows && config.power.zoneColors) {
                    let pZones = [];
                    let lows = config.power.zoneLows;
                    let colors = config.power.zoneColors;
                    
                    let maxLow = 0;
                    for(let i=0; i<lows.length; i++) {
                        if (lows[i] > maxLow) maxLow = lows[i];
                    }
                    
                    let sensibleMaxP = Math.max(200, maxLow * 1.3);
                    powerGauge.setMax(sensibleMaxP);
                    powerChart.setMax(sensibleMaxP);

                    for(let i=0; i<lows.length; i++) {
                        let high = (i+1 < lows.length) ? lows[i+1] : Math.max(sensibleMaxP, lows[i]*1.15);
                        pZones.push({low: lows[i], high: high, color: colors[i]});
                    }
                    powerGauge.setZones(pZones);
                }

                if (config.hr && config.hr.zoneLows && config.hr.zoneColors) {
                    let hZones = [];
                    let lows = config.hr.zoneLows;
                    let colors = config.hr.zoneColors;
                    
                    let maxLowHr = 0;
                    for(let i=0; i<lows.length; i++) {
                        if (lows[i] > maxLowHr) maxLowHr = lows[i];
                    }
                    let configuredMaxHr = config.max_hr_bpm || config.hr.maxHr || 0;
                    let sensibleMaxHr = Math.max(160, configuredMaxHr, maxLowHr * 1.15);
                    
                    hrGauge.setMax(sensibleMaxHr);
                    hrChart.setMax(sensibleMaxHr);

                    for(let i=0; i<lows.length; i++) {
                        let high = (i+1 < lows.length) ? lows[i+1] : Math.max(sensibleMaxHr, lows[i]*1.10);
                        hZones.push({low: lows[i], high: high, color: colors[i]});
                    }
                    hrGauge.setZones(hZones);
                }
            } catch(e) { console.error("Config parse error", e); }
        }

        function applyRoute(routeStr) {
            try {
                if (!routeStr) return;
                const route = typeof routeStr === 'string' ? JSON.parse(routeStr) : routeStr;
                if (route && route.workout && route.workout.name) {
                    document.getElementById('workout-title').innerText = route.workout.name;
                }
                
                if (route && route.elevProfile && route.elevProfile.length > 0) {
                    workoutMode = "DISTANCE";
                    elevProfile = route.elevProfile;
                    totalDistanceKm = elevProfile[elevProfile.length - 1][0];
                    document.getElementById('interval-label').innerText = "DISTANCE";
                    document.getElementById('remaining-label').innerText = "REMAINING (KM)";
                    const tgtContainer = document.getElementById('power-targets-container');
                    if (tgtContainer) tgtContainer.style.display = 'none';
                    document.getElementById('speed-wrapper').style.display = 'flex';
                    drawProfileBackground(0);
                } else if (route && route.workout && route.workout.profile && route.workout.profile.length > 0) {
                    workoutMode = "TIME";
                    workoutProfile = route.workout.profile;
                    workoutDurationMsecs = route.workout.duration_msecs || 0;
                    document.getElementById('interval-label').innerText = "INTERVAL";
                    document.getElementById('remaining-label').innerText = "REMAINING";
                    const tgtContainer = document.getElementById('power-targets-container');
                    if (tgtContainer) tgtContainer.style.display = 'flex';
                    document.getElementById('speed-wrapper').style.display = 'none';
                    drawProfileBackground(0);
                }
            } catch(e) { console.error("Route parse error", e); }
        }

        document.addEventListener('DOMContentLoaded', () => {
            init();

            if (typeof QWebChannel !== 'undefined') {
                new QWebChannel(qt.webChannelTransport, function(channel) {
                    window.gc = channel.objects.gc;
                    
                    if (window.gc.getConfig) {
                        let res = window.gc.getConfig(applyConfig);
                        if (res && typeof res.then === 'function') res.then(applyConfig).catch(e => console.error(e));
                    }

                    if (window.gc.getPlannedRoute) {
                        let res = window.gc.getPlannedRoute(applyRoute);
                        if (res && typeof res.then === 'function') res.then(applyRoute).catch(e => console.error(e));
                    }

                    if (window.gc.plannedRouteChanged) {
                        window.gc.plannedRouteChanged.connect(applyRoute);
                    }

                    if (window.gc.telemetry) {
                        window.gc.telemetry.connect(function(payload) {
                            const d = typeof payload === 'string' ? JSON.parse(payload) : payload;
                            
                            const pwr = Math.round(d["Power"] || 0);
                            const cad = Math.round(d["Cadence"] || 0);
                            const hr = Math.round(d["Heart Rate"] || 0);
                            const spd = d["Speed"] || 0;
                            const target = Math.round(d["Target Power"] || 0);
                            
                            let nextPower = null;
                            if (workoutMode === "TIME" && workoutProfile && workoutProfile.length > 0) {
                                const currentProgress = d["Current Position"] !== undefined ? d["Current Position"] : d["Time"];
                                for (let i = 0; i < workoutProfile.length; i++) {
                                    if (workoutProfile[i][0] > currentProgress) {
                                        if (i === workoutProfile.length - 1) {
                                            nextPower = null;
                                        } else if (i + 1 < workoutProfile.length && workoutProfile[i+1][0] === workoutProfile[i][0]) {
                                            nextPower = workoutProfile[i+1][1];
                                        } else {
                                            nextPower = workoutProfile[i][1];
                                        }
                                        break;
                                    }
                                }
                            }
                            
                            const nextBox = document.getElementById('power-next-box');
                            if (nextPower !== null) {
                                document.getElementById('val-next').innerText = Math.round(nextPower);
                                if (nextBox) nextBox.style.display = 'flex';
                            } else {
                                if (nextBox) nextBox.style.display = 'none';
                            }
                            
                            if (pwr > 0 || cad > 0 || spd > 0) {
                                metricsAvg.power.sum += pwr; metricsAvg.power.count++;
                                metricsAvg.cadence.sum += cad; metricsAvg.cadence.count++;
                                metricsAvg.hr.sum += hr; metricsAvg.hr.count++;
                                metricsAvg.speed.sum += spd; metricsAvg.speed.count++;
                            }
                            
                            const avgPwr = d["Average Power"] !== undefined ? d["Average Power"] : (metricsAvg.power.count ? (metricsAvg.power.sum / metricsAvg.power.count) : 0);
                            const avgCad = d.average_cadence_rpm !== undefined ? d.average_cadence_rpm : (metricsAvg.cadence.count ? (metricsAvg.cadence.sum / metricsAvg.cadence.count) : 0);
                            const avgHr = d.average_hr_bpm !== undefined ? d.average_hr_bpm : (metricsAvg.hr.count ? (metricsAvg.hr.sum / metricsAvg.hr.count) : 0);
                            const avgSpd = d["Average Speed"] !== undefined ? d["Average Speed"] : (metricsAvg.speed.count ? (metricsAvg.speed.sum / metricsAvg.speed.count) : 0);

                            // Update values
                            document.getElementById('val-power').innerText = Math.round(pwr);
                            document.getElementById('val-target').innerText = target;
                            document.getElementById('val-cadence').innerText = cad;
                            document.getElementById('val-hr').innerText = hr;
                            document.getElementById('val-speed').innerText = spd.toFixed(1);

                            document.getElementById('avg-power').innerText = Math.round(avgPwr);
                            document.getElementById('avg-cadence').innerText = Math.round(avgCad);
                            document.getElementById('avg-hr').innerText = Math.round(avgHr);
                            document.getElementById('avg-speed').innerText = avgSpd.toFixed(1);
                            
                            if (d["Time"] !== undefined) {
                                document.getElementById('total-time').innerText = formatTime(d["Time"]);
                            }
                            
                            if (workoutMode === "DISTANCE") {
                                const physicalDist = d["Distance"] || 0;
                                const logicalDistKm = d["Route Distance"] !== undefined ? d["Route Distance"] : (d["Current Position"] !== undefined ? (d["Current Position"] / 1000) : physicalDist);

                                document.getElementById('interval-time').innerText = physicalDist.toFixed(2) + " km";
                                
                                const rem = d["Distance Remaining"] !== undefined ? d["Distance Remaining"] : Math.max(0, totalDistanceKm - logicalDistKm);
                                document.getElementById('workout-remaining').innerText = rem.toFixed(2) + " km";
                                drawProfileBackground(logicalDistKm);
                            } else {
                                const profileCurrentTime = d["Current Position"] !== undefined ? d["Current Position"] : d["Time"];
                                if (profileCurrentTime !== undefined && workoutProfile && workoutProfile.length > 0) {
                                    drawProfileBackground(profileCurrentTime);
                                }
                                
                                if (d["Section Time Remaining"] !== undefined) {
                                    document.getElementById('interval-time').innerText = formatTime(d["Section Time Remaining"]);
                                }
                                
                                if (d["Lap Time Remaining"] !== undefined) {
                                    document.getElementById('workout-remaining').innerText = formatTime(d["Lap Time Remaining"]);
                                }
                            }

                            const notifEl = document.getElementById('notification');
                            const titleEl = document.getElementById('workout-title');
                            
                            if (d.notification_text && d.notification_text.trim() !== '') {
                                notifEl.innerText = d.notification_text;
                                notifEl.style.display = 'block';
                                titleEl.style.display = 'none';
                            } else {
                                notifEl.style.display = 'none';
                                titleEl.style.display = 'block';
                            }

                            cadenceGauge.update(cad);
                            powerGauge.update(pwr, workoutMode === "DISTANCE" ? 0 : target);
                            hrGauge.update(hr);
                            speedGauge.update(spd);

                            cadenceChart.addPoint(cad);
                            powerChart.addPoint(pwr, workoutMode === "DISTANCE" ? 0 : target);
                            hrChart.addPoint(hr);
                        });
                    }
                });
            } else {
                // Preview mode
                applyConfig({
                    target_power_tolerance: 0.05,
                    max_hr_bpm: 195,
                    power: {
                        zoneLows: [0, 150, 200, 250, 300, 350],
                        zoneColors: ['#a1a1aa', '#38bdf8', '#4ade80', '#facc15', '#fb923c', '#ef4444']
                    },
                    hr: {
                        zoneLows: [0, 110, 130, 150, 170],
                        zoneColors: ['#a1a1aa', '#38bdf8', '#4ade80', '#facc15', '#ef4444']
                    }
                });

                applyRoute({
                    workout: {
                        name: "Tempo Intervals - 3x10min. A very long name to test wrapping logic in the title container.",
                        duration_msecs: 3600000,
                        profile: [
                            [0, 100], [600000, 100], 
                            [600000, 220], [1200000, 220], 
                            [1200000, 120], [1500000, 120],
                            [1500000, 250], [2100000, 250],
                            [2100000, 120], [2400000, 120],
                            [2400000, 280], [3000000, 280],
                            [3000000, 100], [3600000, 100]
                        ]
                    }
                });

                setInterval(() => {
                    const target = 220;
                    const pwr = target + Math.sin(Date.now()/2000) * 30; 
                    const cad = 90 + (Math.random() * 5 - 2.5);
                    const hr = 150 + Math.sin(Date.now()/20000) * 15;
                    const spd = 30 + Math.sin(Date.now()/5000) * 5;
                    const elapsed = Date.now() % 3600000;

                    if (pwr > 0 || cad > 0 || spd > 0) {
                        metricsAvg.power.sum += pwr; metricsAvg.power.count++;
                        metricsAvg.cadence.sum += cad; metricsAvg.cadence.count++;
                        metricsAvg.hr.sum += hr; metricsAvg.hr.count++;
                        metricsAvg.speed.sum += spd; metricsAvg.speed.count++;
                    }
                    
                    document.getElementById('val-power').innerText = Math.round(pwr);
                    document.getElementById('val-target').innerText = Math.round(target);
                    document.getElementById('val-cadence').innerText = Math.round(cad);
                    document.getElementById('val-hr').innerText = Math.round(hr);
                    document.getElementById('val-speed').innerText = spd.toFixed(1);
                    
                    document.getElementById('avg-power').innerText = Math.round(metricsAvg.power.sum / metricsAvg.power.count);
                    document.getElementById('avg-cadence').innerText = Math.round(metricsAvg.cadence.sum / metricsAvg.cadence.count);
                    document.getElementById('avg-hr').innerText = Math.round(metricsAvg.hr.sum / metricsAvg.hr.count);
                    document.getElementById('avg-speed').innerText = (metricsAvg.speed.sum / metricsAvg.speed.count).toFixed(1);
                    
                    document.getElementById('total-time').innerText = formatTime(elapsed);
                    document.getElementById('interval-time').innerText = formatTime(180000 - (Date.now() % 180000));
                    document.getElementById('workout-remaining').innerText = formatTime(3600000 - elapsed);
                    
                    drawProfileBackground(elapsed);

                    cadenceGauge.update(cad);
                    powerGauge.update(pwr, workoutMode === "DISTANCE" ? 0 : target);
                    hrGauge.update(hr);
                    speedGauge.update(spd);

                    cadenceChart.addPoint(cad);
                    powerChart.addPoint(pwr, workoutMode === "DISTANCE" ? 0 : target);
                    hrChart.addPoint(hr);
                }, 1000);
            }
        });
    </script>
</body>
</html>

```
</details>
<img width="640" height="349" alt="HTMLChart" src="https://github.com/user-attachments/assets/68b54ecd-2bc8-4894-a27f-70500d80b7f9" />

## SKill for AI's
Proposed by Joachim Kohlhammer:

<details>
<summary>SKILL.md (click to expand)</summary>

````md
---
name: goldencheetah-train-widgets
description: Use this skill whenever building, editing, or debugging an HTML/JS widget for GoldenCheetah's "Train" mode (the in-app cycling/running trainer view). Trigger on any mention of GoldenCheetah, GC train mode widgets, gc.getConfig(), gc.telemetry, gc.stateChanged, QWebChannel widgets for a trainer/cockpit display, or requests to show live power/HR/cadence/zone/speed/distance data in a small embedded HTML panel during a training session. Also use this for styling such widgets (responsive sizing for small panels, light/dark themes) even if GoldenCheetah isn't named explicitly but the described context (trainer, cockpit, "train mode", embedded panel reading live ride telemetry) matches.
---

# GoldenCheetah Train-Mode HTML Widgets

GoldenCheetah (GC) can embed small HTML/CSS/JS panels inside its **Train** view — the
live screen shown while riding on a trainer. These widgets run in an embedded
Chromium (QtWebEngine) and talk to GC over a **Qt WebChannel** bridge, not over
HTTP. There is no server, no build step, and no external requests: everything
lives in one self-contained `.html` file the user loads into GC.

This is a fairly new and still-evolving feature, so treat the API shapes
described here as the **confirmed-working baseline observed in practice**, not
an exhaustively documented spec. When a project's actual `getConfig()` payload
or telemetry fields differ from what's below, trust the live data over this
document and adapt.

## Quick reference

| What | How |
|---|---|
| Bootstrapping the bridge | Load `qrc:///qtwebchannel/qwebchannel.js`, then `new QWebChannel(qt.webChannelTransport, cb)` |
| Static config (zones, CP/FTP, HR zones, maxima) | `window.gc.getConfig()` → Promise resolving to a JSON object |
| Live per-tick data (power, HR, cadence, speed, distance, position), throttled to 1Hz | `window.gc.telemetry.connect(function(payload){...})` |
| Recording state changes (start/pause/resume/stop) | `window.gc.stateChanged.connect(function(state){...})` |
| Selected workout's route (GeoJSON + elevation profile) | `window.gc.getPlannedRoute()` and/or `window.gc.plannedRouteChanged.connect(function(payload){...})` |
| Responsive text that fits an unpredictable panel size | Measure a hidden worst-case clone, scale a root `em` basis — see [Responsive Sizing](#responsive-sizing-fitting-text-to-an-unknown-panel) |
| Light/dark themes | CSS custom properties + a `data-theme` attribute on `<html>`, switched by one constant in the script — see [Theming](#theming-light--dark) |

---

## The boilerplate every widget needs

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<script src="qrc:///qtwebchannel/qwebchannel.js"></script>
<style>/* ... */</style>
</head>
<body>
  <!-- widget markup -->
<script>
(function(){

  if (typeof QWebChannel !== "undefined"){
    new QWebChannel(qt.webChannelTransport, function(channel){
      window.gc = channel.objects.gc;

      if (window.gc.getConfig){
        window.gc.getConfig().then(function(payload){
          // payload may already be an object, or a JSON string -- handle both
          var cfg = typeof payload === "string" ? JSON.parse(payload) : payload;
          // ... apply cfg
        }).catch(function(){ /* fall back to sane defaults, never leave the UI blank */ });
      }

      if (window.gc.telemetry){
        window.gc.telemetry.connect(function(payload){
          var d = typeof payload === "string" ? JSON.parse(payload) : payload;
          // ... render d.power_w, d.hr_bpm, d.cadence_rpm, d.speed_kmh, d.distance_km,
          //     d.timestamp, d.lat, d.lon, d.alt, d.slope
        });
      }

      if (window.gc.stateChanged){
        window.gc.stateChanged.connect(function(state){
          // ... state is one of "start", "pause", "resume", "stop"
        });
      }
    });
  }

})();
</script>
</body>
</html>
```

**Always guard every `window.gc.*` access** (`if (window.gc.telemetry)`, etc.) —
not every build/version of the bridge exposes every signal, and the file
should degrade gracefully (showing defaults) rather than throwing if a signal
is missing. Also render sane placeholder values *before* the channel connects
(see [Never start blank](#never-start-blank)), since `getConfig()` resolves
asynchronously and the first paint happens before that.

---

## `getConfig()` — static rider configuration

Resolves to a JSON object (or a JSON string — handle both) shaped like this
confirmed example:

```json
{
  "hr": {
    "aethr": 149,
    "lthr": 165,
    "maxHr": 190,
    "restHr": 60,
    "zoneLows": [0, 112, 136, 155, 173],
    "zoneNames": ["Z1", "Z2", "Z3", "Z4", "Z5"],
    "zoneTrimps": [0.9, 1.1, 1.2, 2, 5]
  },
  "max_hr_bpm": 190,
  "max_power_w": 1000,
  "power": {
    "aetp": 213,
    "cp": 220,
    "ftp": 220,
    "pmax": 1000,
    "wprime": 20000,
    "zoneLows": [0, 121, 165, 198, 231, 264, 330],
    "zoneNames": ["Z1", "Z2", "Z3", "Z4", "Z5", "Z6", "Z7"]
  }
}
```

Key points:

- **`power.zoneLows` / `power.zoneNames` length varies per athlete.** GC
  supports up to **10 power zones**. **Never hardcode a count of 7** —
  always derive the zone count from `zoneLows.length` so the widget works
  for any athlete's configuration. The same applies to `hr.zoneLows`/
  `hr.zoneNames` for HR-based zones.
- **The last zone has no upper bound.** `zoneLows` gives only the *lower*
  bound of each zone; the top zone's effective ceiling is unbounded in
  reality. For display purposes (e.g. a fill-bar that needs *some* finite top
  to compute a percentage), use `max_power_w` (or `power.pmax`) as a
  reasonable stand-in ceiling for the last zone only.
- **`power.cp` and `power.ftp` are independent fields** — read them as-is;
  don't assume one falls back to the other or that they're always equal
  (whether they match depends on the athlete's own zone configuration).
- **`max_power_w` and `max_hr_bpm` are not always rider-entered values.**
  They're derived with a fallback chain: the configured maximum if set,
  otherwise the top of the highest zone, otherwise the highest zone's lower
  bound scaled up. If no athlete/zones are configured at all they fall back
  to fixed defaults. Treat them as a reasonable display ceiling, not a
  precise physiological maximum.
- **`power` and `hr` may be absent entirely** if the athlete has no zones
  defined for the current date — don't assume the keys are always present
  just because `max_power_w`/`max_hr_bpm` are.
- **Treat config as a one-time snapshot, not a stream.** `getConfig()` is
  called once; if the user edits their zones in GC mid-session, the widget
  won't see it update automatically. That's expected — don't build polling
  logic around it.

### Zone math pattern

```js
function zoneRange(cfg, i){
  var lo = cfg.zoneLows[i];
  var n = cfg.zoneLows.length;
  var hi = (i + 1 < n) ? cfg.zoneLows[i + 1] : Math.max(cfg.pmax, lo + 1);
  return { lo: lo, hi: hi, isLast: (i + 1 === n) };
}

function findZoneIndex(cfg, power){
  var idx = 0;
  for (var i = 0; i < cfg.zoneLows.length; i++){
    if (power >= cfg.zoneLows[i]) idx = i;
    else break;
  }
  return idx;
}
```

### Zone color ramp (scales to any zone count)

Don't hand-pick 7 colors — generate a ramp sized to whatever `zoneLows.length`
actually is, so it still looks right for an athlete with 3, 5, or 10 zones:

```js
function zoneColor(i, n){
  n = Math.max(n, 1);
  var t = n > 1 ? i / (n - 1) : 0; // 0 (coolest) -> 1 (hottest)
  var hue = 205 - t * 205;         // 205 (blue) down to 0 (red)
  var sat = 55 + t * 15;
  var light = 48 - t * 8;
  return "hsl(" + Math.round(hue) + ", " + Math.round(sat) + "%, " + Math.round(light) + "%)";
}
```

---

## `telemetry` — live per-tick data

```js
window.gc.telemetry.connect(function(payload){
  var d = typeof payload === "string" ? JSON.parse(payload) : payload;
  // d.power_w, d.hr_bpm, d.cadence_rpm, d.speed_kmh, d.distance_km,
  // d.timestamp, d.lat, d.lon, d.alt, d.slope
});
```

Confirmed fields seen in practice: `power_w`, `hr_bpm`, `cadence_rpm`,
`speed_kmh`, `distance_km`, plus `timestamp` (ISO 8601 UTC), `lat`, `lon`,
`alt`, and `slope` (current gradient). Always guard against missing/zero
values (`d.power_w || 0`) — fields can be `0` or unset depending on what
sensors are paired.

**Telemetry is throttled to a fixed 1Hz rate** — only the most recent sample
within each one-second window is emitted, and no signal fires for a window
with no update. A widget can rely on at most one tick per second, but
shouldn't assume every second necessarily produces one — still use real
elapsed wall-clock time (`performance.now()` deltas) rather than a hardcoded
1000ms step for any time-integrated calculation, and clamp the elapsed delta
to something small (e.g. 5s) so a tab-backgrounding or debugger pause doesn't
inject a huge bogus step.

## `stateChanged` — recording state

```js
window.gc.stateChanged.connect(function(state){
  switch (state){
    case "start":  /* actively recording */ break;
    case "pause":  /* paused */ break;
    case "resume": /* actively recording again */ break;
    case "stop":   /* idle / stopped */ break;
  }
});
```

Confirmed vocabulary: exactly `"start"`, `"pause"`, `"resume"`, `"stop"` —
match on these values directly rather than guessing at substrings.

## `getPlannedRoute()` / `plannedRouteChanged` — selected workout's route

```js
window.gc.getPlannedRoute().then(function(payload){
  var route = typeof payload === "string" ? JSON.parse(payload) : payload;
  // route.geojson (FeatureCollection), route.elevProfile (array of [km, ele, slope, lon, lat])
});

window.gc.plannedRouteChanged.connect(function(payload){
  // fires whenever a new workout/ERG file is selected
});
```

Populated when the selected workout (ERG file) has embedded GPS data. If no
workout is selected, or it has no GPS data, both fields are still present but
empty (`features: []`, `elevProfile: []`) rather than the whole payload being
missing.

- **`geojson.features[]`** mixes two kinds of features: `"LineString"`
  segments (each with a `properties.slope` for that segment's gradient) and
  `"Point"` distance markers emitted every 5km (`properties.km`,
  `properties.is_marker: true`). Check `properties.is_marker` to tell them
  apart rather than assuming feature order.
- **`elevProfile` entries are plain 5-element arrays, not objects** —
  `[distance_km, elevation_m, slope_pct, lon, lat]`. Index into them
  positionally; don't expect named fields.
- Line segments are built by aggregating consecutive route points until at
  least 5 meters of accumulated distance, to avoid spurious slope spikes from
  near-zero-distance point pairs — so segment length isn't uniform.

---

## Theming: light + dark

Drive every color through CSS custom properties, split into theme blocks
selected by a `data-theme` attribute on `<html>`:

```css
:root{
  /* theme-independent tokens: fonts, accent colors that don't flip */
  --mono: "SF Mono", "JetBrains Mono", "Consolas", monospace;
}

:root, :root[data-theme="dark"]{
  --bg-0:#0b0d10; --bg-1:#13161b; --panel:#181b21; --line:#262a31;
  --text-hi:#f4f6f8; --text-lo:#9aa1ad;
}

:root[data-theme="light"]{
  --bg-0:#eef0f3; --bg-1:#ffffff; --panel:#e4e7eb; --line:#d2d6dc;
  --text-hi:#15181d; --text-lo:#5b6270;
}
```

```js
var THEME = "dark"; // edit this constant to switch the default

function setTheme(theme){
  THEME = (theme === "light") ? "light" : "dark";
  document.documentElement.setAttribute("data-theme", THEME);
}
setTheme(THEME);
```

This is a **code-level** switch (no settings UI, no persistence layer needed
— GC widgets are static files, there's nowhere to save a preference anyway).
If the user wants a quick way to preview both without editing code, wire a
small UI element (e.g. a corner dot) to call a `toggleTheme()` that flips
between the two — but the actual switch a developer flips is the constant.

Anything that can't be a flat color (e.g. a `box-shadow` whose color needs to
invert, or a zone-ramp color computed in JS) should still be themed via a CSS
variable that JS writes into, e.g.
`document.documentElement.style.setProperty("--zone-color", color)` — don't
hardcode a dark-mode-only shadow/text color directly in a CSS rule.

---

## Responsive sizing: fitting text to an unknown panel

GC train widgets get embedded at **arbitrary, unpredictable sizes** — a
narrow sidebar strip, a small square tile, a wide short banner. If the user
asks for fonts as big as possible (e.g. "readable from a few meters away
during training"), that means: maximize size, but **never overflow, in
either dimension.**

### Why naive `vw`/`vh` clamps fail

`font-size: clamp(40px, 20vh, 120px)` only tracks *height* — on a narrow tall
panel the text sizes itself correctly for the height but overflows
sideways. The reverse clamp using `vw` overflows vertically on a short wide
panel. Neither single-axis approach is safe; the widget must size against
*whichever dimension is tighter*, not whichever the CSS unit happens to
track.

### Why measuring live content isn't enough either

A more sophisticated approach — measure the current text's `scrollWidth` and
`scrollHeight`, then compute a fit scale — has its own trap: it measures
*whatever's currently on screen*. A power readout sitting at "150" or a zone
name reading "Z3" fits fine, but the instant power crosses into 4 digits or
the zone rotates to "Z10" / "Neuromuscular", the box suddenly needs more room
than what was fitted for, and it overflows.

### The working approach: measure a hidden worst-case clone

1. Express every font-size in the stylesheet as `em`, all relative to a
   single root value set on the main container's `font-size`.
2. In JS, build a **hidden, detached clone** of that container, filled with
   **worst-case placeholder content** — the longest string each field could
   ever realistically show (4-digit watts, the widest zone code given however
   many zones this athlete has, the longest zone-description string, etc.) —
   rather than whatever's currently live.
3. Measure that clone's natural, unconstrained footprint
   (`scrollWidth`/`scrollHeight`) at a fixed reference font-size.
4. Compute `scale = min(availableWidth / neededWidth, availableHeight / neededHeight)`
   and apply it as the real container's font-size.
5. Re-run this on resize (`ResizeObserver`) and whenever something that
   changes the worst case changes (e.g. the zone *count* from a new
   `getConfig()` — more zones can mean a wider zone-code label like "Z10").
   It does **not** need to re-run on every live telemetry tick, since the fit
   no longer depends on the live values — which is also a nice performance
   win over re-measuring on every update.

Two implementation details that matter:

- **Flex-grow children defeat the measurement if you're not careful.** If
  part of the layout uses `flex: 1 1 auto` to fill remaining space (e.g. a
  fill-bar), it will stretch to fill the *current* container during
  measurement, making "needed height" collapse to "whatever's available" —
  defeating the whole calculation. Give such elements a sane `min-height`/
  fixed size and pin them to `flex: 0 0 auto` *on the measurement clone only*
  before reading `scrollHeight`.
- **Don't constrain the clone's own box size.** Let it size as `width: auto;
  height: auto` (plus `white-space: nowrap` as a belt-and-suspenders measure)
  so its natural footprint is genuinely unconstrained — constraining it to
  the current container's size just measures "what fits already," which is
  circular.
- Clamp the resulting font-size to a sane `[MIN_PX, MAX_PX]` range so extreme
  aspect ratios don't produce illegible-tiny or absurdly-huge text; in
  practice a floor in the low teens of pixels and a ceiling somewhere around
  70-ish px works well for a multi-element stacked widget like this.

---

## Never start blank

`getConfig()` is async; the first paint happens before it resolves. Always:

1. Render the UI immediately with sane built-in defaults (a plausible 7-zone
   power model, etc.) before the WebChannel even connects.
2. Re-render once real config arrives.
3. Wrap the `getConfig()` call in `.catch()` so a failure doesn't leave the
   UI in a broken or stuck-loading state — fall through to the defaults that
   are already showing.

```js
updateUI(0); // defaults, shown immediately

if (typeof QWebChannel !== "undefined"){
  new QWebChannel(qt.webChannelTransport, function(channel){
    window.gc = channel.objects.gc;
    if (window.gc.getConfig){
      window.gc.getConfig().then(applyRealConfig).catch(function(){ /* keep defaults */ });
    }
  });
}
```

---

## Design conventions for this kind of widget

- **Group related elements tightly, separate unrelated groups generously.**
  E.g. a zone badge and its descriptive name belong in one tight sub-group;
  the gap between that group and the power readout above it should be
  noticeably larger.
- **Color-code by meaning, not decoration** — a zone fill-bar colored by a
  cool→hot ramp, or a depletion gauge colored green→red, carries information
  at a glance; an arbitrary accent color doesn't.
- **Big, monospaced, tabular-nums for any numeric readout** that updates
  live (`font-variant-numeric: tabular-nums`) — prevents digit-width jitter
  as the value changes.
- **One clear visual hierarchy**: the single most important live number
  (usually power) should be unmistakably the largest element on screen.
- This is read from a few feet away mid-workout, often peripherally — prefer
  fewer, larger elements over a dense readout of many small stats.

---

## Validation checklist before delivering a widget

Since there's no live GoldenCheetah instance or browser available in most
sandboxed environments to truly render-test against, validate what you can:

1. **HTML tag balance** — parse with `html.parser.HTMLParser` and confirm no
   unclosed/mismatched tags.
2. **JS syntax** — extract the inline `<script>` body and run `node --check`
   on it.
3. **ID cross-references** — every `getElementById("x")` / `querySelector("#x")`
   in the script must have a matching `id="x"` in the markup, and vice versa
   (orphaned IDs aren't bugs, but a missing one is silently broken at
   runtime with no error shown anywhere in GC).
4. **CSS variable completeness** — every `var(--x)` used must have a
   corresponding `--x:` definition in *every* theme block, or that theme will
   silently fall back to an unstyled default for that property.
5. **Hand-trace the domain math** — for zone boundaries, percentages, color
   ramps, etc., compute a few values by hand (or in a quick `node -e`
   one-liner) for known inputs and confirm the JS produces the same numbers.
   This is the most reliable way to catch logic bugs since you can't watch it
   run live.

```bash
node --check extracted-script.js
```
````
</details>


## 

BACK: [Special Topics: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Special-Topics_Overview)  
BACK: [Table of contents](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Main-Page_Table-of-contents)