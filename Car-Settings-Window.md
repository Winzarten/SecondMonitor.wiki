## Overview
This window allows the user to set the operating parameters for the car he/she is currently driving. These parameters include optimal brake temeperatures, optimal tyre temperatures and optimal tyre pressures. The window uses the unit of meassurement set by the user. These settings are saved and persist after application closes.

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/SecondMonitor_CarSettingsWindow.png]]

### Window overview
The window is split into 2 main section - brakes and tyres.

**Brakes Section**

In the brakes section it is possible to specify:

* Minimal Ideal Brake Temperature - start of the operating temperature the brakes should be kept at for maximum effectivness.
* Maximum  Ideal Brake Temperature - end of the operating temperature the brakes should be kept at for maximum effectivness.

**Tyres Section**

Below the brakes section you're able to select the tyre compound you would like to edit. The selected compound is editable on the right. There it is possible to specify the optimal working temperature and pressure. The **World** icon indicates a global compound. The difference between global and local compounds are specified below.

In tyres section the user is able to specify

* Minimal Ideal Tyre Temperature - start of the operating temperature the tyres should be kept at for maximum effectivness.
* Maximum Ideal Tyre Temperature - end of the operating temperature the tyres should be kept at for maximum effectivness.
* Minimal Ideal Tyre Pressure- start of the operating pressure the tyres should be kept at for maximum effectivness.
* Maximum Ideal Tyre Pressure- end of the operating pressure the tyres should be kept at for maximum effectivness.

### How tyres work

Single car can have different compounds associated. The application differenties between two groups of compounds **global** and **local**.

* Global compounds - These are available only in certain sims (currently only in Assetto Corsa). In these sims all newly encounterd tyre compounds are inserted into the global compounds pool. Changes to these compounds affect all cars that use this compound, and don't have a local copy created by the user.

* Local compounds - These tyre compounds are saved as part as the car profile. As such, changes only affects this single car. This allows to have multiple cars with the same compound name, but with different compound properties. In sims that work mainly with global compounds it is necessary to manualy create local copies using the appropriate button in the application. In other sims the application automatically inserts newly encourted tyres into the local tyres pool. It is important to note that the application only displays the tyre/car combo it has already seen.

### Settings file
The settings file is, by default, located in \Documents\SecondMonitor\Settings\ where each sim played has each own config file.
