<img src="https://github.com/SAP/power-monitoring-tool-for-macos/blob/main/readme_images/powermonitor_banner_github.png" width="879"><br/>

<br/>

## Configuration profile keys

**Here you can find information about all app settings that can be configured using a configuration profile:**

[AltElectricityPrice](#AltElectricityPrice)    
[CarbonRegions](#CarbonRegions)   
[ElectricityPrice](#ElectricityPrice)    
[GraphAverageLineColor](#GraphAverageLineColor)   
[GraphDayMarkerColor](#GraphDayMarkerColor)   
[GraphFillColor](#GraphFillColor)   
[GraphPositionLineColor](#GraphPositionLineColor)   
[GraphPowerNapFillColor](#GraphPowerNapFillColor)   
[MarkPowerNaps](#MarkPowerNaps)   
[ShowAverage](#ShowAverage)   
[ShowCarbon](#ShowCarbon)   
[ShowDayMarkers](#ShowDayMarkers)   
[ShowPrice](#ShowPrice)

**Here you can find information about settings for the _PowerMonitorDaemon_ that can be configured using a configuration profile:**

[AltPriceSchedule](#AltPriceSchedule)    
[EnableJournal](#EnableJournal)   
[IgnorePowerNaps](#IgnorePowerNaps)   
[JournalEntriesAutoDelete](#JournalEntriesAutoDelete)   
[UseAltPrice](#UseAltPrice)
<br/>
<a name="ShowCarbon"/>

An example configuration profile is available inside the app's `Resources` folder, with a similar profile available [here](https://github.com/SAP/power-monitoring-tool-for-macos/blob/main/example_profile/Power_Monitor.mobileconfig). The one stored inside the app will always be the current version.

---------------------------------------------------------------------------
```
key:    ShowCarbon
value:  boolean
```

Forces the display of the carbon footprint if the option is set to true. If this option is set to false, the display of the carbon footprint is disabled. Once this setting has been configured, the setting cannot be changed by the user.

<a name="CarbonRegions"/>

---------------------------------------------------------------------------
```
key:    CarbonRegions
value:  dictionary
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

<a name="ShowAverage"/>

---------------------------------------------------------------------------
```
key:    ShowAverage
value:  boolean
```

Forces the display of the average line of the power graph if set to true, otherwise the display of the average line is disabled. Once this setting has been configured, the setting cannot be changed
by the user.

<a name="ShowDayMarkers"/>

---------------------------------------------------------------------------
```
key:    ShowDayMarkers
value:  boolean
```

Forces the display of the day markers of the power graph if set to true, otherwise the display of the day markers is disabled. Once this setting has been configured, the setting cannot be changed by the user.

<a name="MarkPowerNaps"/>

---------------------------------------------------------------------------
```
key:    MarkPowerNaps
value:  boolean
```

Forces the display of the Power Nap intervals in the power graph if set to true, otherwise the display of the Power Nap intervals is disabled. Once this setting has been configured, the setting cannot be changed by the user.

<a name="GraphFillColor"/>

---------------------------------------------------------------------------
```
key:    GraphFillColor
value:  data
```

Forces the fill color of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<a name="GraphAverageLineColor"/>

---------------------------------------------------------------------------
```
key:    GraphAverageLineColor
value:  data
```

Forces the color of the average line of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<a name="GraphDayMarkerColor"/>

---------------------------------------------------------------------------
```
key:    GraphDayMarkerColor
value:  data
```

Forces the color of the day markers of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<a name="GraphPowerNapFillColor"/>

---------------------------------------------------------------------------
```
key:    GraphPowerNapFillColor
value:  data
```

Forces the color of the Power Nap intervals of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<a name="GraphPositionLineColor"/>

---------------------------------------------------------------------------
```
key:    GraphPositionLineColor
value:  data
```

Forces the color of the position line of the power graph. Once this setting has been configured, the setting cannot be changed by the user.

<a name="ShowPrice"/>

---------------------------------------------------------------------------
```
key:    ShowPrice
value:  boolean
```

Forces _Power Monitor_ to display the electricity price instead of the power consumption. Once this setting has been configured, the setting cannot be changed by the user.

<a name="ElectricityPrice"/>

---------------------------------------------------------------------------
```
key:    ElectricityPrice
value:  floating point number
```

Forces the electricity price per kWh. Once this setting has been configured, the setting cannot be changed by the user.

<a name="AltElectricityPrice"/>

---------------------------------------------------------------------------
```
key:    AltElectricityPrice
value:  floating point number
```

Forces the alternative electricity price per kWh. Once this setting has been configured, the setting cannot be changed by the user.

---------------------------------------------------------------------------

<br>

The following keys can be used to manage the _PowerMonitorDaemon_:

<a name="EnableJournal"/>

---------------------------------------------------------------------------
```
key:    EnableJournal
value:  boolean
```

Force enables the journal function if the option is set to true. If this option is set to false, the journal function is disabled. Once this setting has been configured, the setting cannot be changed by the user.

<a name="JournalEntriesAutoDelete"/>

---------------------------------------------------------------------------
```
key:    JournalEntriesAutoDelete
value:  integer
```

Forces the interval for automatic deletion of journal entries. Once this setting has been configured, the setting cannot be changed by the user. Possible values and their meanings:

```                                    
0: disables automatic deletion of journal entries
1: automatically delete journal entries older than one month
2: automatically delete journal entries older than six months
3: automatically delete journal entries older than one year
```

<a name="IgnorePowerNaps"/>

---------------------------------------------------------------------------
```
key:    IgnorePowerNaps
value:  boolean
```

If set to true, _PowerMonitorDaemon_ will not capture power data during Power Naps. So times where the Mac takes a Power Nap are treated like times the Mac is in sleep mode. Once this setting has been configured, the setting cannot be changed by the user.

<a name="UseAltPrice"/>

---------------------------------------------------------------------------
```
key:    UseAltPrice
value:  boolean
```

When set to true, the times specified in `AltPriceSchedule` are given special treatment by _PowerMonitorDaemon_. This affects the current electricity price displayed in _PowerMonitor_ and in the journal. If this value is set, it can no longer be changed by the user. Neither can the `AltPriceSchedule` value.

<a name="AltPriceSchedule"/>

---------------------------------------------------------------------------
```
key:    AltPriceSchedule
value:  dictionary
```

The dictionary contains a key for each day of the week, where the number 0 stands for Sunday, 1 for Monday, and so on. The corresponding value is of type array and contains integers for each hour of the day during which the alternative electricity tariff is to apply (0-23).

```
<key>AltPriceSchedule</key>
<dict>
   <key>0</key>
   <array/>
   <key>1</key>
   <array>
      <integer>9</integer>
      <integer>10</integer>
      <integer>11</integer>
      <integer>12</integer>
      <integer>13</integer>
      <integer>14</integer>
      <integer>15</integer>
      <integer>16</integer>
      <integer>17</integer>
   </array>
   <key>2</key>
   <array>
      <integer>0</integer>
      <integer>1</integer>
      <integer>2</integer>
      <integer>3</integer>
      <integer>4</integer>
      <integer>5</integer>
      <integer>6</integer>
      <integer>7</integer>
   </array>
   <key>3</key>
   <array>
      <integer>18</integer>
      <integer>19</integer>
      <integer>20</integer>
      <integer>21</integer>
      <integer>22</integer>
      <integer>23</integer>
   </array>
   <key>4</key>
   <array/>
   <key>5</key>
   <array/>
   <key>6</key>
   <array/>
</dict>
```
