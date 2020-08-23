# NativeMenuConversion.MenuItemCopyToManaged Method 
 

Copy a native hMenu and all its contents into a managed Menu object

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static bool MenuItemCopyToManaged(
	IntPtr hMenu,
	int itemId,
	ref ToolStripMenuItem destItem,
	bool byPos = true
)
```

**VB**<br />
``` VB
Public Shared Function MenuItemCopyToManaged ( 
	hMenu As IntPtr,
	itemId As Integer,
	ByRef destItem As ToolStripMenuItem,
	Optional byPos As Boolean = true
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>hMenu</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />\[Missing <param name="hMenu"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.MenuItemCopyToManaged(System.IntPtr,System.Int32,System.Windows.Forms.ToolStripMenuItem@,System.Boolean)"\]</dd><dt>itemId</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />\[Missing <param name="itemId"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.MenuItemCopyToManaged(System.IntPtr,System.Int32,System.Windows.Forms.ToolStripMenuItem@,System.Boolean)"\]</dd><dt>destItem</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.windows.forms.toolstripmenuitem" target="_blank">System.Windows.Forms.ToolStripMenuItem</a><br />\[Missing <param name="destItem"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.MenuItemCopyToManaged(System.IntPtr,System.Int32,System.Windows.Forms.ToolStripMenuItem@,System.Boolean)"\]</dd><dt>byPos (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />\[Missing <param name="byPos"/> documentation for "M:DataTools.Interop.Native.Menu.NativeMenuConversion.MenuItemCopyToManaged(System.IntPtr,System.Int32,System.Windows.Forms.ToolStripMenuItem@,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Menu_NativeMenuConversion">NativeMenuConversion Class</a><br /><a href="N_DataTools_Interop_Native_Menu">DataTools.Interop.Native.Menu Namespace</a><br />