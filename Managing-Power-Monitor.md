
![](https://github.com/SAP/power-monitoring-tool-for-macos/blob/main/readme_images/banner.png)

<br/>

## Configuration profile keys

**Here you can find information about all app settings that can be configured using a configuration profile.**

An example configuration profile is available inside the app's `Resources` folder, with a similar profile available [here](https://github.com/SAP/power-monitoring-tool-for-macos/blob/main/example_profile/Power_Monitor.mobileconfig). The one stored inside the app will always be the most current version.

---------------------------------------------------------------------------
```
key:     ShowCarbon
value:   boolean
```

Forces the display of the carbon footprint if the option is set to true. If this option is set to false, the display of the carbon footprint is disabled. Once this setting has been configured, the setting cannot be changed by the user.

---------------------------------------------------------------------------
```
key: 	CarbonRegions
value: 	dictionary
```

The dictionary must contain ISO country codes (alpha-2 codes like "DE" or alpha-3 codes like "DEU") as the keys along with the respective carbon intensity float values (in gCO2eq/kWh). You may obtain carbon intensity data from [GitHub](https://github.com/owid/co2-data) 
<br>
e.g.:

```
<key>CarbonRegions</key>
<dict>
   <key>ARE</key>
    <real>162</real>
    <key>ARG</key>
    <real>196</real>
    <key>AUS</key>
    …
    <key>ZAF</key>
    <real>315</real>
</dict>
```

---------------------------------------------------------------------------
```
key:    ShowAverage
value:  boolean
```

Forces the display of the average line of the power graph if set to true, otherwise the display of the average line is disabled. Once this setting has been configured, the setting cannot be changed
by the user.

---------------------------------------------------------------------------

key:     **ShowDayMarkers**<br>
value:   boolean

Forces the display of the day markers of the power graph if set to true, otherwise the display of the day markers is disabled. Once this setting has been configured, the setting cannot be changed by the user.


key:     **MarkPowerNaps**<br>
value:   boolean

Forces the display of the Power Nap intervals in the power graph if set to true, otherwise the display of the Power Nap intervals is disabled. Once this setting has been configured, the setting cannot be changed by the user.


key:     **GraphFillColor**<br>
value:   data

Forces the fill color of the power graph. Once this setting has been configured, the setting cannot be changed by the user.


key:     **GraphAverageLineColor**<br>
value:   data

Forces the color of the average line of the power graph. Once this setting has been configured, the setting cannot be changed by the user.


key:     **GraphDayMarkerColor**<br>
value:   data

Forces the color of the day markers of the power graph. Once this setting has been configured, the setting cannot be changed by the user.


key:     **GraphPowerNapFillColor**<br>
value:   data


Forces the color of the Power Nap intervals of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

key:     **GraphPositionLineColor**<br>
value:   data

Forces the color of the position line of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<br>

The following keys can be used to manage the **PowerMonitorDaemon**:

key:     **EnableJournal**<br>
value:   boolean

Force enables the journal function if the option is set to true. If this option is set to false, the journal function is disabled. Once this setting has been configured, the setting cannot be changed by the user.


key:     **JournalEntriesAutoDelete**<br>
value:   integer

Forces the interval for automatic deletion of journal entries. Once this setting has been configured, the setting cannot be changed by the user. Possible values and their meanings:
                                    
0 -> disables automatic deletion of journal entries<br>
1 -> automatically delete journal entries older than one month<br>
2 -> automatically delete journal entries older than six months<br>
3 -> automatically delete journal entries older than one year<br>


key:     **IgnorePowerNaps**<br>
value:   boolean

If set to true, PowerMonitorDaemon will not capture power data during Power Naps. So times where the Mac takes a Power Nap are treated like times the Mac is in sleep mode. Once this setting has been configured, the setting cannot be changed by the user.