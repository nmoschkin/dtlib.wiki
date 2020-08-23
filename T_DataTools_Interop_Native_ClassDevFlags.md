# ClassDevFlags Enumeration
 

Enumeration flags for the SetupDiGetClassDevs

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum ClassDevFlags
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration ClassDevFlags
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:DataTools.Interop.Native.ClassDevFlags.Default">**Default**</td><td>1</td><td>Return only the device that is associated with the system default device interface, if one is set, for the specified device interface classes.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.ClassDevFlags.Present">**Present**</td><td>2</td><td>Return only devices that are currently present in a system.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.ClassDevFlags.AllClasses">**AllClasses**</td><td>4</td><td>Return a list of installed devices for all device setup classes or all device interface classes.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.ClassDevFlags.Profile">**Profile**</td><td>8</td><td>Return only devices that are a part of the current hardware profile.</td></tr><tr><td /><td target="F:DataTools.Interop.Native.ClassDevFlags.DeviceInterface">**DeviceInterface**</td><td>16</td><td>Return devices that support device interfaces for the specified device interface classes. This flag must be set in the Flags parameter if the Enumerator parameter specifies a device instance ID.</td></tr></table>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />