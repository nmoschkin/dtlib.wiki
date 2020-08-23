# PInvoke.DeviceBroadcastType Enumeration
 

\[Missing <summary> documentation for "T:DataTools.Interop.Native.PInvoke.DeviceBroadcastType"\]

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public enum DeviceBroadcastType
```

**VB**<br />
``` VB
Public Enumeration DeviceBroadcastType
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_CONFIGCHANGECANCELED">**DBT_CONFIGCHANGECANCELED**</td><td>25</td><td>A request to change the current configuration (dock or undock) has been canceled.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_CONFIGCHANGED">**DBT_CONFIGCHANGED**</td><td>24</td><td>The current configuration has changed, due to a dock or undock.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_CUSTOMEVENT">**DBT_CUSTOMEVENT**</td><td>32774</td><td>A custom event has occurred.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICEARRIVAL">**DBT_DEVICEARRIVAL**</td><td>32768</td><td>A device or piece of media has been inserted and is now available.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICEQUERYREMOVE">**DBT_DEVICEQUERYREMOVE**</td><td>32769</td><td>Permission is requested to remove a device or piece of media. Any application can deny this request and cancel the removal.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICEQUERYREMOVEFAILED">**DBT_DEVICEQUERYREMOVEFAILED**</td><td>32770</td><td>A request to remove a device or piece of media has been canceled.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICEREMOVECOMPLETE">**DBT_DEVICEREMOVECOMPLETE**</td><td>32772</td><td>A device or piece of media has been removed.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICEREMOVEPENDING">**DBT_DEVICEREMOVEPENDING**</td><td>32771</td><td>A device or piece of media is about to be removed. Cannot be denied.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVICETYPESPECIFIC">**DBT_DEVICETYPESPECIFIC**</td><td>32773</td><td>A device-specific event has occurred.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_DEVNODES_CHANGED">**DBT_DEVNODES_CHANGED**</td><td>7</td><td>A device has been added to or removed from the system.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_QUERYCHANGECONFIG">**DBT_QUERYCHANGECONFIG**</td><td>23</td><td>Permission is requested to change the current configuration (dock or undock).</td></tr><tr><td /><td target="F:DataTools.Interop.Native.PInvoke.DeviceBroadcastType.DBT_USERDEFINED">**DBT_USERDEFINED**</td><td>65535</td><td>The meaning of this message is user-defined.</td></tr></table>

## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />