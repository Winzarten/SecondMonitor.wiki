# Icon Dashboard

[[https://github.com/Winzarten/SecondMonitor/blob/master/_githubStuff/dashboard.png]]

Icons dashboard is the area next to the pedal inputs, below the car temperatures/pressures. It contains quick-look check lights that show the status of various systems and damage. Icon color status can be accompanied by a number below the icon, providing additional information.

_Note_: Not all simulators provide all necessary information for all icons to function, it is normal for some icons to be not reacting to the state in the simulator. The application can only work with what is exposed via the shared simulator telemetry.

### **Engine Damage Icon** 
Is lit when there is damage to the engine. Orange color means light damage, red colors means high damage. A number below shows the damage, as reported by sim.

### **Transmission Damage Icon**
Is lit when there is damage to the tansmission. Orange color means light damage, red colors means high damage. A number below shows the damage, as reported by sim.

### **Suspension Damage Icon**
Is lit when there is damage to the suspension. Orange color means light damage, red colors means high damage. A number below shows the damage, as reported by sim.

### **Car Chassis Damage Icon**
Is lit when there is damage to the car chassis/aerodynamic parts. Orange color means light damage, red colors means high damage. A number below shows the damage, as reported by sim.

### **Tyre dirt Icon** 
Is lit when there is dirt on any of the tyres. A number below shows the level of dirt accumulated on the most dirty tyre.

### **Speed limiter Icon**
Changes color based on the pit limiter activation and presence in pits.
* Orange - Driver is in pits, but pit limiter is not engaged. (or it is not reported by the simulator).
* Green - Driver is in pits, and the pit limiter is engaged.
* Red - Driver is outside of pits, and the pit limiter is engaged.

### **DRS Icon**
Indicated the state of DRS and the activations currently left. If the icon is not lit, then drs system was not found, or requirements for its engagements are not met.
* Blue - DRS can be activated.
* Green - DRS is active.

### **ERS/PushToPass/Kers Icon**
This icon shows information about two different systems - push to pass system (found on Audi TT in raceroom), or a generic ers/kers system.

**Push To Pass:**
* Blue - Push To Pass system can be activated. Number of activations left is shown below.
* Green - Push to Pass system is active, time left is shown below.
* Orange - Push to Pass system is in timeout perioud, time left before it will be available is show below.

**Kers/ERS:**
In this mode, the charge available is shown below the icon, as percentage.
* Blue - Kers system is available.
* Green - Kers system is in use.

**General Note to Damage:** Various sims reports damage in various ways, and some sims even report damage differently that what is shown in sim. I.e. in R3E the shared telemetry reports damage only when the UI in sim shows over 50% damage. Also the number reported can mean different severity in different sims. So you can see different icon color for the same number, in two differnt sims. If a system is damaged in sim, but not show in app, then it is 99% because the sim does not expose the system damage.