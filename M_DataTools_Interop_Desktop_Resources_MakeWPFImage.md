# Resources.MakeWPFImage Method (Bitmap, IntPtr, Double, Double, Boolean)
 

Creates a WPF BitmapSource from a Bitmap.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static BitmapSource MakeWPFImage(
	Bitmap img,
	ref IntPtr bitPtr = null,
	double dpiX = 96,
	double dpiY = 96,
	bool createOnApplicationThread = true
)
```

**VB**<br />
``` VB
Public Shared Function MakeWPFImage ( 
	img As Bitmap,
	Optional ByRef bitPtr As IntPtr = Nothing,
	Optional dpiX As Double = 96,
	Optional dpiY As Double = 96,
	Optional createOnApplicationThread As Boolean = true
) As BitmapSource
```


#### Parameters
&nbsp;<dl><dt>img</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.bitmap" target="_blank">System.Drawing.Bitmap</a><br />The <a href="https://docs.microsoft.com/dotnet/api/system.drawing.image" target="_blank">Image</a> object to convert.</dd><dt>bitPtr (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Set this to zero.</dd><dt>dpiX (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.double" target="_blank">System.Double</a><br />The X DPI to use to create the new image (default is 96.0)</dd><dt>dpiY (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.double" target="_blank">System.Double</a><br />The Y DPI to use to create the new image (default is 96.0)</dd><dt>createOnApplicationThread (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br /></dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.media.imaging.bitmapsource" target="_blank">BitmapSource</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="Overload_DataTools_Interop_Desktop_Resources_MakeWPFImage">MakeWPFImage Overload</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />