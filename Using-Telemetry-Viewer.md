## Application Organization

The application workspace is split into several areas, the function of each is detail below.

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/TelemetryViewer_Parts.png]]

### Session Summary
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/SessionSummary.png]]

Session summary presents a brief summary of the currently opened session. This is includes the date and time the session was run, simulator name, driver name, car name and lap number of the best lap of the sessions. This area also contains the button for opening another session, and a button to open the settings window.

### Lap Selector
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/LapSelector.png]]

Lap selector contains list of the laps that were recorded in that sessions. Here you can select laps you would like analyse together, and also change the color with which the lap will be displayed in the charts and track map. Lap data are loaded into the memory the first time they are selected. This process can take a little bit, depending on the length of the map, and the frequency of data point. Selecting and deselecting of laps that were already loaded is instantaneously.

Next to the list of available laps is the **Reference lap** selector. This allows you to select any of the loaded lap as the _refrence lap_. The data from reference lap are displayed at the _Inputs & Wheel Status_, and also defines which lap the _replay control_ uses for reference. For more details see the Replay Control area.

### Track Map Area
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/MapArea.png]]


### Charts Area
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/charts.png]]

### Replay Control
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/ReplayControl.png]]

### Inputs & Wheel Status
[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/TelemetryViewer/tyreDetails.png]]

