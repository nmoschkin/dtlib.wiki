# NativeMenuConversion.ContextMenuCopyToManaged Method 
 

Copy a native hMenu and all its contents into a managed Menu object

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static bool ContextMenuCopyToManaged(
	IntPtr hMenu,
	ref ContextMenuStrip destMenu,
	bool destroyOrig = true
)
```

**VB**<br />
``` VB
Public Shared Function ContextMenuCopyToManaged ( 
	hMenu As IntPtr,
	ByRef destMenu As ContextMenuStrip,
	Optional destroyOrig As Boolean = true
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>hMenu</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="hMenu"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.ContextMenuCopyToManaged(System.IntPtr,System.Windows.Forms.ContextMenuStrip@,System.Boolean)"\]</dd><dt>destMenu</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.contextmenustrip" target="_blank">System.Windows.Forms.ContextMenuStrip</a><br />\[Missing <param name="destMenu"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.ContextMenuCopyToManaged(System.IntPtr,System.Windows.Forms.ContextMenuStrip@,System.Boolean)"\]</dd><dt>destroyOrig (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />\[Missing <param name="destroyOrig"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.ContextMenuCopyToManaged(System.IntPtr,System.Windows.Forms.ContextMenuStrip@,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Menu_NativeMenuConversion">NativeMenuConversion Class</a><br /><a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu Namespace</a><br />