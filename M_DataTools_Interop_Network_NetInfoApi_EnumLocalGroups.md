# NetInfoApi.EnumLocalGroups Method 
 

Enumerates local groups for the specified computer.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static NetInfoApi.LocalGroupInfo1[] EnumLocalGroups(
	string computer
)
```

**VB**<br />
``` VB
Public Shared Function EnumLocalGroups ( 
	computer As String
) As NetInfoApi.LocalGroupInfo1()
```


#### Parameters
&nbsp;<dl><dt>computer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The computer to enumerate.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Network_NetInfoApi_LocalGroupInfo1">NetInfoApi.LocalGroupInfo1</a>[]<br />An array of LocalGroupInfo1 structures.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />