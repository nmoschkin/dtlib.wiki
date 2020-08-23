# NetInfoApi.GrabJoin Method 
 

Grab the join status for the specified computer.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string GrabJoin(
	ref NetworkJoinStatus joinStatus,
	string Computer = null
)
```

**VB**<br />
``` VB
Public Shared Function GrabJoin ( 
	ByRef joinStatus As NetworkJoinStatus,
	Optional Computer As String = Nothing
) As String
```


#### Parameters
&nbsp;<dl><dt>joinStatus</dt><dd>Type: <a href="T_DataTools_Interop_Network_NetworkJoinStatus">DataTools.Interop.Network.NetworkJoinStatus</a><br />Receives the NetworkJoinStatus value.</dd><dt>Computer (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Optional name of a computer for which to retrieve the NetworkJoinStatus information. If this parameter is null, the local computer is assumed.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />The name of the current domain or workgroup for the specified computer.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />