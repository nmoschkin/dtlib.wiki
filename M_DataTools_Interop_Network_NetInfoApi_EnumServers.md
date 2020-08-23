# NetInfoApi.EnumServers Method 
 

Enumerates all computers visible to the specified computer on the specified domain.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static NetInfoApi.ServerInfo101[] EnumServers(
	string computer = null,
	string domain = null
)
```

**VB**<br />
``` VB
Public Shared Function EnumServers ( 
	Optional computer As String = Nothing,
	Optional domain As String = Nothing
) As NetInfoApi.ServerInfo101()
```


#### Parameters
&nbsp;<dl><dt>computer (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Optional computer name. The local computer is assumed if this parameter is null.</dd><dt>domain (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Optional domain name. The primary domain of the specified computer is assumed if this parameter is null.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Network_NetInfoApi_ServerInfo101">NetInfoApi.ServerInfo101</a>[]<br />An array of ServerInfo1 objects.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />