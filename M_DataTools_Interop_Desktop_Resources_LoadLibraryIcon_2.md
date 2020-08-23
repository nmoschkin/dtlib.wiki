# Resources.LoadLibraryIcon Method (String, String, StandardIcons, Resources.LoadLibraryExFlags, Resources.ResCol)
 

Loads an icon resource from a file.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static Icon LoadLibraryIcon(
	string fileName,
	string resIcon,
	StandardIcons desiredSize,
	Resources.LoadLibraryExFlags uFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE|Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE,
	Resources.ResCol enumRes = null
)
```

**VB**<br />
``` VB
Public Shared Function LoadLibraryIcon ( 
	fileName As String,
	resIcon As String,
	desiredSize As StandardIcons,
	Optional uFlags As Resources.LoadLibraryExFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE Or Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE,
	Optional enumRes As Resources.ResCol = Nothing
) As Icon
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Library, executable or icon file.</dd><dt>resIcon</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The icon index string identifier.</dd><dt>desiredSize</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_StandardIcons">DataTools.Interop.Desktop.StandardIcons</a><br />The desired size of the icon in one of the standard icon sizes.</dd><dt>uFlags (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_Resources_LoadLibraryExFlags">DataTools.Interop.Desktop.Resources.LoadLibraryExFlags</a><br />Optional flags.</dd><dt>enumRes (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_Resources_ResCol">DataTools.Interop.Desktop.Resources.ResCol</a><br />Optional pre-enumerated resource directory.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.icon" target="_blank">Icon</a><br />A managed-code .NET Framework Icon object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="Overload_DataTools_Interop_Desktop_Resources_LoadLibraryIcon">LoadLibraryIcon Overload</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />