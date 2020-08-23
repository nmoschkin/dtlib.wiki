# Resources.LoadAllLibraryIcons Method 
 

Loads all icons from a specified file. Returns an observable collection of LibraryIcon.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static ObservableCollection<Resources.LibraryIcon> LoadAllLibraryIcons(
	string fileName,
	StandardIcons desiredSize,
	Resources.LoadLibraryExFlags uFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE|Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE
)
```

**VB**<br />
``` VB
Public Shared Function LoadAllLibraryIcons ( 
	fileName As String,
	desiredSize As StandardIcons,
	Optional uFlags As Resources.LoadLibraryExFlags = Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_DATAFILE Or Resources.LoadLibraryExFlags.LOAD_LIBRARY_AS_IMAGE_RESOURCE
) As ObservableCollection(Of Resources.LibraryIcon)
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The filename from which to load the icons.</dd><dt>desiredSize</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_StandardIcons">DataTools.Interop.Desktop.StandardIcons</a><br />The desired size of the icon.</dd><dt>uFlags (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_Resources_LoadLibraryExFlags">DataTools.Interop.Desktop.Resources.LoadLibraryExFlags</a><br />Optional flags.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.objectmodel.observablecollection-1" target="_blank">ObservableCollection</a>(<a href="T_DataTools_Interop_Desktop_Resources_LibraryIcon">Resources.LibraryIcon</a>)<br />An ObservableCollection(Of LibraryIcon)

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />