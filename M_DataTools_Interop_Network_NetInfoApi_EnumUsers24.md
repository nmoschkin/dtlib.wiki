# NetInfoApi.EnumUsers24 Method 
 

For Windows 8, retrieves the user's Microsoft login account information.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Network">DataTools.Interop.Network</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static NetInfoApi.UserInfo24[] EnumUsers24(
	string machine = null
)
```

**VB**<br />
``` VB
Public Shared Function EnumUsers24 ( 
	Optional machine As String = Nothing
) As NetInfoApi.UserInfo24()
```


#### Parameters
&nbsp;<dl><dt>machine (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Computer on which to perform the enumeration. If this parameter is null, the local machine is assumed.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Network_NetInfoApi_UserInfo24">NetInfoApi.UserInfo24</a>[]<br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Network_NetInfoApi">NetInfoApi Class</a><br /><a href="N_DataTools_Interop_Network">DataTools.Interop.Network Namespace</a><br />