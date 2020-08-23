# SystemFileType.FromExtension Method 
 

Creates a new <a href="T_DataTools_Interop_Desktop_SystemFileType">SystemFileType</a> object from the given extension with the specified parameters.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static SystemFileType FromExtension(
	string ext,
	AllSystemFileTypes parent = null,
	StandardIcons size = StandardIcons.Icon48
)
```

**VB**<br />
``` VB
Public Shared Function FromExtension ( 
	ext As String,
	Optional parent As AllSystemFileTypes = Nothing,
	Optional size As StandardIcons = StandardIcons.Icon48
) As SystemFileType
```


#### Parameters
&nbsp;<dl><dt>ext</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The file extension.</dd><dt>parent (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_AllSystemFileTypes">DataTools.Interop.Desktop.AllSystemFileTypes</a><br />The parent <a href="T_DataTools_Interop_Desktop_AllSystemFileTypes">AllSystemFileTypes</a> object.</dd><dt>size (Optional)</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_StandardIcons">DataTools.Interop.Desktop.StandardIcons</a><br />The default icon size.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Interop_Desktop_SystemFileType">SystemFileType</a><br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_SystemFileType">SystemFileType Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />