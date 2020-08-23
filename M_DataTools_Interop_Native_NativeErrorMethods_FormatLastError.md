# NativeErrorMethods.FormatLastError Method 
 

Format a given system error, or the last system error by default.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string FormatLastError(
	int syserror = 0
)
```

**VB**<br />
``` VB
Public Shared Function FormatLastError ( 
	Optional syserror As Integer = 0
) As String
```


#### Parameters
&nbsp;<dl><dt>syserror (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Format code to pass. GetLastError is used as by default.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Native_NativeErrorMethods">NativeErrorMethods Class</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />