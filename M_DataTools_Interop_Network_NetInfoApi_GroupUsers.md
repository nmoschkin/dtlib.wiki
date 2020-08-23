# NetInfoApi.GroupUsers Method 
 

Enumerates users of a given group.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string[] GroupUsers(
	string computer,
	string group
)
```

**VB**<br />
``` VB
Public Shared Function GroupUsers ( 
	computer As String,
	group As String
) As String()
```


#### Parameters
&nbsp;<dl><dt>computer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Computer for which to retrieve the information.</dd><dt>group</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Group to enumerate.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />An array of user names.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />