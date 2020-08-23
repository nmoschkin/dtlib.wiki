# Resources.GetItemIcon Method 
 

Retrieves the icon for the specified shell item handle.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static Icon GetItemIcon(
	IntPtr lpItemID,
	SystemIconSizes shil = SystemIconSizes.ExtraLarge
)
```

**VB**<br />
``` VB
Public Shared Function GetItemIcon ( 
	lpItemID As IntPtr,
	Optional shil As SystemIconSizes = SystemIconSizes.ExtraLarge
) As Icon
```


#### Parameters
&nbsp;<dl><dt>lpItemID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />A pointer to a SHITEMID structure.</dd><dt>shil (Optional)</dt><dd>Type: SystemIconSizes<br />The size of the icon to retrieve.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.drawing.icon" target="_blank">Icon</a><br />A System.Drawing.Icon object.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />