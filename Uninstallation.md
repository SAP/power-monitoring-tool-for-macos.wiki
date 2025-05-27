![PowerMonitorBanner](https://github.com/SAP/power-monitoring-tool-for-macos/blob/main/readme_images/banner.png)

<br/>

**The following files and folders must be deleted to completely uninstall _Power Monitor_**:

```
/Applications/Power Monitor.app
/Users/Shared/Power Monitor
/Library/LaunchDaemons/corp.sap.PowerMonitorDaemon.plist
~/Library/Containers/corp.sap.PowerMonitor
~/Library/Group Containers/7R5ZEU67FQ.corp.sap.PowerMonitor
```

If an API-key has been set, also delete the following application password from a user's login Keychain:

`corp.sap.PowerMonitor`