# Overview
Fuel overview allows the user to monitor fuel levels, consumption and predicted endurance. The amount of information presented is dependant on the session currently ran. The fuel overview control is automatically reset between sessions, so the information shown are based on the current session only.

## Information available in all sessions

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/FuelMonitor_basic.png]]

This information is available in all sessions:

* Fuel Level - Shows the current fuel level
* Time - Shows the estimated endurance in minutes:seconds
* Laps - Shows the estimated endurance in Laps
* Last Lap - Shows the fuel consumed in the last lap
* Last Minute - Shows the fuel consumed in the last minute
* Avg Lap - Shows the average consumption per laps
* Avg Minute - Shows the average consumption per minute

These buttons are avaialbe in all sessions:

* Fuel Calculator - Opens the fuel calculator
* Reset - Resets the fuel overview.

## Information available in races

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/FuelMonitor_expanded.png]]

The fuel overview presents additional information during races to better estimate the difference between fuel required to finish the session and the fuel currently in tank.

* ΔTime - Shown after the **Time** information. Shows the difference between the time remaining in the session and the estimated endurance. Negative number means that the endurence is less then the remaining time (not enough fuel).
* ΔLaps - Shown after the **Laps** information. Shows the difference between laps remaining in the session and the estimated endurance. Negative numbers that the fuel onboard is not sufficient to run all the required laps (not enough fuel).
* ΔFuel - Shown bellow the **Laps** and **Time** information. Shows the fuel difference between the estimated endurance and the fuel required to complete the session. If negative, then there is not enough fuel onboard to finish the session. Use this number as a guide how much fuel to refuel during pit-stop.

## Colors
The _remaining fuel_, _remaining laps_, _remaining time_ and _ΔFuel_ are colored based on the general fuel situation. The coloring rules are session type specific.

### Colors for Practice
In practice the color is based on the amount of laps of fuel remaining.

* Green - More than 8 laps of fuel remaining.
* Orange - Less than 8 laps, but more than 4 laps of fuel remaining.
* Red - Less than 8 laps, but more than 2 laps of fuel remaining.
* Blinking Red - Less than 2 laps of fuel remaining.

### Colors for Qualification
As qualification is usually run with as least fuel as possible, it doesn't make much sense to monitor the fuel situation. As such, coloring is disabled in qualification.

### Colors for Race
The color in race is based on the remaining Laps/Time and the fuel remaining. The colors in races are enabled after the first lap, this is to assure that the color is based on meaningfull data.

* Green - There should be definitely enough fuel to finish the race. For Lapped session that means there is enough fuel for the session + 1.5 laps. For timed session it means there is enough time for the session to finish + 3 minutes.
* Orange - There is enough fuel to fininsh the session (based on current consumption), but without a safety buffer. It is a good idea to keep checking the deltas to see if fuel saving will be required.
* Red - There is not enough fuel to fininsh the session. Refueling will most likely be required.
* Blinking Red - Less than 2 laps of fuel remaining. You should most likely pit ;)


