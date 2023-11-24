### What is the purpose of the `--noGUI` command?

The `--noGUI` command is used to run the command-line version of Power Monitor, allowing you to access and utilize its features without launching the graphical user interface (GUI).
You can run this by executing the following command in a Terminal session `/Applications/Power\ Monitor.app/Contents/MacOS/Power\ Monitor --noGUI`

### What are the values that you can get via the command-line?

You can get the following values via the command-line 

`Average system power (in W)` as a number with two decimals places

`Number of measurements` as a number

`Country code` as an ISO country codes (alpha-2 code)

`Precise location` as a boolean

`Carbon footprint (in gCO2eq/h)` as a number with two decimals places or `unavailable` if no CO2 data is calculated

### How do I register the `PowerMonitorDaemon` using the `--registerDaemon` command?

You can register the `PowerMonitorDaemon` with launch services by using the `--registerDaemon` command. This command not only registers the daemon but also starts it, enabling it to perform its tasks.

### What does the `--unregisterDaemon` command do?

The `--unregisterDaemon` command serves a dual purpose. It registers the `PowerMonitorDaemon` with launch services if it's not already registered, and it also terminates the daemon if it is currently running.

### Can I use the command-line version of Power Monitor in conjunction with the GUI version?

Yes, you can use both the command-line and GUI versions of Power Monitor simultaneously. The command-line version provides additional flexibility for automation and scripting, while the GUI version offers a more interactive user experience.

### How can I reset the collected power consumption data?

The data is stored under `/Users/Shared/Power Monitor`. Please unregister the Power Monitor Deamon first before deleting the file

### How can I reset the API key that is used for the carbon footprint collection?

You can delete the stored settings of the app in the User's Library folder `~/Library/Containers/corp.sap.PowerMonitor/Data/Library/Preferences/corp.sap.PowerMonitor.plist`

### Are there any advanced use cases for the command-line version of Power Monitor?

Absolutely! The command-line version allows for advanced scripting and automation, making it useful for tasks like scheduling energy monitoring, integrating with other software, or collecting data for analysis.