# Resources.GetFileIconWPF Method 
 

Retrieves the icon for the file from the shell system image list as WPF <a href="https://docs.microsoft.com/dotnet/api/system.windows.media.imaging.bitmapsource" target="_blank">BitmapSource</a>.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static BitmapSource GetFileIconWPF(
	string fileName,
	SystemIconSizes shil = SystemIconSizes.Large
)
```

**VB**<br />
``` VB
Public Shared Function GetFileIconWPF ( 
	fileName As String,
	Optional shil As SystemIconSizes = SystemIconSizes.Large
) As BitmapSource
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Filename for which to retrieve the file icon.</dd><dt>shil (Optional)</dt><dd>Type: SystemIconSizes<br />The desired size of the icon.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.media.imaging.bitmapsource" target="_blank">BitmapSource</a><br />A <a href="https://docs.microsoft.com/dotnet/api/system.windows.media.imaging.bitmapsource" target="_blank">BitmapSource</a> object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />