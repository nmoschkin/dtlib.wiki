# IconImageEntry Constructor 
 

Initialize a new raw icon image from a standard image with the specified size as either a bitmap or PNG icon.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public IconImageEntry(
	Image Image,
	StandardIcons size,
	bool asBmp = false
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Image As Image,
	size As StandardIcons,
	Optional asBmp As Boolean = false
)
```


#### Parameters
&nbsp;<dl><dt>Image</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.image" target="_blank">System.Drawing.Image</a><br />Image from which to construct the icon.</dd><dt>size</dt><dd>Type: <a href="T_DataTools_Interop_Desktop_StandardIcons">DataTools.Interop.Desktop.StandardIcons</a><br />The standard size of the new icon.</dd><dt>asBmp (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to create a bitmap icon (if false, a PNG icon is created).</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_IconImageEntry">IconImageEntry Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />