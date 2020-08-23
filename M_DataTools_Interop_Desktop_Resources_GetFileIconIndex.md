# Resources.GetFileIconIndex Method 
 

Gets the system imagelist cache index for the icon for the shell item pointed to by lpFilename

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static int GetFileIconIndex(
	string lpFilename,
	SystemIconSizes shil = SystemIconSizes.ExtraLarge
)
```

**VB**<br />
``` VB
Public Shared Function GetFileIconIndex ( 
	lpFilename As String,
	Optional shil As SystemIconSizes = SystemIconSizes.ExtraLarge
) As Integer
```


#### Parameters
&nbsp;<dl><dt>lpFilename</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Filename for which to retrieve the icon index.</dd><dt>shil (Optional)</dt><dd>Type: SystemIconSizes<br />Size of the icon for which to retrieve the index.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a><br />The shell image list index for the file icon.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />