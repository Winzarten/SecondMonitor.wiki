These are the steps required to get Second Monitor running on a separate computer:
## Server Computer Configuration (Computer Running the Sim)
1. Install the Second Monitor 
1. Start the "ManagePlugins.exe" application
1. Enable "Data Broadcast Server" plugin and disable "Timing UI plugin"
1. Confirm the change by clicking on the checkmark icon
1. Start the Second Monitor Application
1. If you have followed the steps, the a "Second Monitor Broadcast Server" UI should open. (It is normal for the input numbers to be changing)

## Client Computer Configuration (Computer Running the Second Monitor Timing app)
1. Install the Second Monitor 
1. Start the "ManagePlugins.exe" application
1. Enable "Enable Remote Connector"
1. Enter IP Address of the computer the Server is running at.
1. Confirm the change by clicking on the checkmark icon
1. Start the Second Monitor Application

## Checking if the connection works
It is possible to check if the connection is working without any sim running.

### Confirmation on server side
* If the server is running, and no simulator is detected, the server will generate a random "input" package each second. You should see the changing values.
* You can see the list of connected clients on the left side.

### Confirmation on client side
* If the server is running, and no simulator is detected, the server will generate a random "input" package each second. You should see the changing values in the pedal input window on the client app.
* You should also the "Remote" label in simulator name.

## Q&A
**Q:** Is there any quick way to find the IP of the server computer?

**A:** The Server Application shows IPs of all detected network cards on the right side. At least one of them should be usable by the client.

***

**Q:** Can I run both the Data Broadcast server and Timing UI?

**A:** Yes, the UI should run without any issues when the Data Broadcast server is enabled.
