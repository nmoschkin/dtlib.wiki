# OSVersionNames.FindVersion Method (Int32, Int32, Boolean)
 

Finds the OSVersionNames object for the operating system data specified.

**Namespace:**&nbsp;<a href="N_DataTools_SystemInformation">DataTools.SystemInformation</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static OSVersionNames FindVersion(
	int verMaj,
	int verMin,
	bool server = false
)
```

**VB**<br />
``` VB
Public Shared Function FindVersion ( 
	verMaj As Integer,
	verMin As Integer,
	Optional server As Boolean = false
) As OSVersionNames
```


#### Parameters
&nbsp;<dl><dt>verMaj</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The major version of the operating system to find.</dd><dt>verMin</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The minor version of the operating system to find.</dd><dt>server (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Indicates that the querent is looking for a server OS.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_SystemInformation_OSVersionNames">OSVersionNames</a><br />An OSVersionNames object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_SystemInformation_OSVersionNames">OSVersionNames Class</a><br /><a href="Overload_DataTools_SystemInformation_OSVersionNames_FindVersion">FindVersion Overload</a><br /><a href="N_DataTools_SystemInformation">DataTools.SystemInformation Namespace</a><br />