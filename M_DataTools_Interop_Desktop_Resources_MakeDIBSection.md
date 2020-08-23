# Resources.MakeDIBSection Method 
 

Create a writable device-independent bitmap from the specified image.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static IntPtr MakeDIBSection(
	Bitmap img,
	ref IntPtr bitPtr = null
)
```

**VB**<br />
``` VB
Public Shared Function MakeDIBSection ( 
	img As Bitmap,
	Optional ByRef bitPtr As IntPtr = Nothing
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>img</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.bitmap" target="_blank">System.Drawing.Bitmap</a><br />Image to copy.</dd><dt>bitPtr (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Optional variable to receive a pointer to the bitmap bits.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a><br />A new DIB handle that must be destroyed with DeleteObject().

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />