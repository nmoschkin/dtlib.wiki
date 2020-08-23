# Resources.ParseResourceFilename Method 
 

Parses a resource filename and attempts to distill a valid absolute file path and optional resource identifier from the input string.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string ParseResourceFilename(
	string fileName,
	ref int resId = 0
)
```

**VB**<br />
``` VB
Public Shared Function ParseResourceFilename ( 
	fileName As String,
	Optional ByRef resId As Integer = 0
) As String
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Filename to parse.</dd><dt>resId (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Optional variable to receive the resource identifier.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />A cleaned filename.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />