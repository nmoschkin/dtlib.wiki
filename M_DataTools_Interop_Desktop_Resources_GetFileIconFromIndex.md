# Resources.GetFileIconFromIndex Method 
 

Retrieves a file icon from its index in the system image list.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static Icon GetFileIconFromIndex(
	int index,
	SystemIconSizes shil = SystemIconSizes.ExtraLarge
)
```

**VB**<br />
``` VB
Public Shared Function GetFileIconFromIndex ( 
	index As Integer,
	Optional shil As SystemIconSizes = SystemIconSizes.ExtraLarge
) As Icon
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Index of icon to retrieve.</dd><dt>shil (Optional)</dt><dd>Type: SystemIconSizes<br />Size of icon to retrieve.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.icon" target="_blank">Icon</a><br />A System.Drawing.Icon object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />