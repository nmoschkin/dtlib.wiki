# Resources.GetFileIcon Method 
 

Retrieves the icon for the file from the shell system image list.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static Icon GetFileIcon(
	string lpFilename,
	SystemIconSizes shil = SystemIconSizes.ExtraLarge,
	ref Nullable<int> iIndex = null
)
```

**VB**<br />
``` VB
Public Shared Function GetFileIcon ( 
	lpFilename As String,
	Optional shil As SystemIconSizes = SystemIconSizes.ExtraLarge,
	Optional ByRef iIndex As Nullable(Of Integer) = Nothing
) As Icon
```


#### Parameters
&nbsp;<dl><dt>lpFilename</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Filename for which to retrieve the file icon.</dd><dt>shil (Optional)</dt><dd>Type: SystemIconSizes<br />The desired size of the icon.</dd><dt>iIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a>)<br />Receives the index of the image in the system image list.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.icon" target="_blank">Icon</a><br />A System.Drawing.Icon image.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />