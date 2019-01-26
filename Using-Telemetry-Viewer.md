## Application Organization

The application workspace is split into several areas, the function of each is detail below.

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/TelemetryViewer_Parts.png]]

### Session Summary
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/SessionSummary.png]]

Session summary presents a brief summary of the currently opened session. This is includes the date and time the session was run, simulator name, driver name, car name and lap number of the best lap of the sessions. This area also contains the button for opening another session, and a button to open the settings window.

### Lap Selector
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/LapSelector.png]]

Lap selector contains list of the laps that were recorded in that sessions. Here you can select laps you would like analyse together, and also change the color with which the lap will be displayed in the charts and track map. Lap data are loaded into the memory the first time they are selected. This process can take a little bit, depending on the length of the lap, and the frequency of data point. Selecting and deselecting laps that were already loaded is instantaneously.

Next to the list of available laps is the **Reference lap** selector. This allows you to select any of the loaded lap as the _refrence lap_. The data from reference lap are displayed at the _Inputs & Wheel Status_, and also defines which lap the _replay control_ uses for reference. For more details see the Replay Control area.

### Track Map Area
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/MapArea.png]]
Track area shows the map of the track with colored lines of all the loaded laps.

**Map Controls:**
* Mouse Wheel - Zoom in & out
* Right Mouse Button - Pan the map. 
* Ctrl + Right Mouse Button - Drag a rectangle to define the zoom area.
* Ctrl + Left Mouse Click - Zoom in
* Ctrl + Right Mouse Click - Zoom out

**Map Bottom Panel:**
* Return Button - Resets the Pan & Zoom of the map.
* _Throttle_ - Shows colored overlay over the lap line, showing the throttle depression at that point. Bright green denotes 100% throttle. Darker green denotes less than 100%. The lower the throttle, the lower the overlay opacity.
* _Brake_ - Shows colored overlay over the lap line, showing the brake depression at that point. Red denotes 100% brake. Orage denotes less than 100%. The lower the applied brake, the lower the overlay opacity.
* _Clutch_ - Shows colored overlay over the lap line, showing the clutch depression at that point. Clutch is always shown in yellow color with opacity representing the clutch depression.
* _Shift Points_ - Shows overlay which indicates location where shifts happened, by a colored circle.
* _Show All_ - Toggles all the overlays at once.

_NOTE: Track Map is not part of the telemetry data package, but it is loaded from the Second Monitor main application map repository. So, deleting a map, without re-learning the track, will cause the map to also dissapear in the telemetry viewer._

### Charts Area
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/charts.png]]

### Replay Control
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/ReplayControl.png]]

### Inputs & Wheel Status
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/tyreDetails.png]]

