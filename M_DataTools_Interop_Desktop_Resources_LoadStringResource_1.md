# Resources.LoadStringResource Method (String, Int32, Resources.LoadLibraryExFlags, Boolean, Int32)
 

Loads a string resource from the given library at the specified resource identifier location.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static string LoadStringResource(
	string fileName,
	int resId,
	Resources.LoadLibraryExFlags uFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE|Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE,
	bool parseResName = false,
	int maxBuffer = 4096
)
```

**VB**<br />
``` VB
Public Shared Function LoadStringResource ( 
	fileName As String,
	resId As Integer,
	Optional uFlags As Resources.LoadLibraryExFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE Or Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE,
	Optional parseResName As Boolean = false,
	Optional maxBuffer As Integer = 4096
) As String
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Library from which to load the resource.</dd><dt>resId</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Resource identifier.</dd><dt>uFlags (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_Resources_LoadLibraryExFlags">DataTools.Interop.Desktop.Resources.LoadLibraryExFlags</a><br />Optional flags.</dd><dt>parseResName (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to parse the resource id from the filename.</dd><dt>maxBuffer (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specifies the maximum size of the return value, in bytes.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="Overload_DataTools_Interop_Desktop_Resources_LoadStringResource">LoadStringResource Overload</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />