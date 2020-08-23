# NetInfoApi.LocalGroupUsers Method 
 

Gets the members of the specified local group on the specified machine.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string[] LocalGroupUsers(
	string computer,
	string group,
	NetInfoApi.SidUsage SidType = NetInfoApi.SidUsage.SidTypeUser
)
```

**VB**<br />
``` VB
Public Shared Function LocalGroupUsers ( 
	computer As String,
	group As String,
	Optional SidType As NetInfoApi.SidUsage = NetInfoApi.SidUsage.SidTypeUser
) As String()
```


#### Parameters
&nbsp;<dl><dt>computer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The computer for which to retrieve the information.</dd><dt>group</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The name of the group to enumerate.</dd><dt>SidType (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Network_NetInfoApi_SidUsage">DataTools.Interop.Network.NetInfoApi.SidUsage</a><br />The type of group members to return.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />A list of group member names.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />