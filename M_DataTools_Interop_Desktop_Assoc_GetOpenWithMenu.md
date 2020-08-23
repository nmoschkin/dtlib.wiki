# Assoc.GetOpenWithMenu Method 
 

Populates the Open With menu and returns a NativeMenu object.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static NativeMenu GetOpenWithMenu(
	string fileName,
	IntPtr openWithCmd,
	IntPtr hMenu
)
```

**VB**<br />
``` VB
Public Shared Function GetOpenWithMenu ( 
	fileName As String,
	openWithCmd As IntPtr,
	hMenu As IntPtr
) As NativeMenu
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The file name whose menu to retrieve.</dd><dt>openWithCmd</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The menu item id of the Open With menu item of the parent menu.</dd><dt>hMenu</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The handle of the parent menu.</dd></dl>

#### Return Value
Type: NativeMenu<br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Desktop_Assoc">Assoc Class</a><br /><a href="N_DataTools_Interop_Desktop">DataTools.Interop.Desktop Namespace</a><br />