# Resources.GetItemIconIndex Method 
 

Gets the system imagelist cache index for the icon for the shell item pointed to by lpItemID

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static int GetItemIconIndex(
	IntPtr lpItemID,
	bool fSmall,
	int hIml = 0
)
```

**VB**<br />
``` VB
Public Shared Function GetItemIconIndex ( 
	lpItemID As IntPtr,
	fSmall As Boolean,
	Optional hIml As Integer = 0
) As Integer
```


#### Parameters
&nbsp;<dl><dt>lpItemID</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />A pointer to a SHITEMID structure.</dd><dt>fSmall</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Retrieve a small icon.</dd><dt>hIml (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Unused</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Resources">Resources Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />