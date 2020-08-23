# NetInfoApi.GetServerInfo Method 
 

Gets network information for the specified computer.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static void GetServerInfo(
	string computer,
	ref NetInfoApi.ServerInfo101 info
)
```

**VB**<br />
``` VB
Public Shared Sub GetServerInfo ( 
	computer As String,
	ByRef info As NetInfoApi.ServerInfo101
)
```


#### Parameters
&nbsp;<dl><dt>computer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Computer for which to retrieve the information.</dd><dt>info</dt><dd>Type: <a href="T_DataTools_Interop_Network_NetInfoApi_ServerInfo101">DataTools.Interop.Network.NetInfoApi.ServerInfo101</a><br />A ServerInfo101 structure that receives the information.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />