# PInvoke.OpenInputDesktop Method 
 

Opens the Input Desktop.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
[DllImportAttribute("user32", CharSet = CharSet.Ansi, ExactSpelling = true, 
	SetLastError = true)]
public static IntPtr OpenInputDesktop(
	int dwFlags,
	bool fInherit,
	PInvoke.DESKTOP_ACCESS_MASK dwDesiredAccess
)
```

**VB**<br />
``` VB
<DllImportAttribute("user32", CharSet := CharSet.Ansi, ExactSpelling := true, 
	SetLastError := true>]
Public Shared Function OpenInputDesktop ( 
	dwFlags As Integer,
	fInherit As Boolean,
	dwDesiredAccess As PInvoke.DESKTOP_ACCESS_MASK
) As IntPtr
```


#### Parameters
&nbsp;<dl><dt>dwFlags</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Optional Flags</dd><dt>fInherit</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />If this is set, all child processes will inherit this handle.</dd><dt>dwDesiredAccess</dt><dd>Type: <a href="T_DataTools_Interop_Native_PInvoke_DESKTOP_ACCESS_MASK">DataTools.Interop.Native.PInvoke.DESKTOP_ACCESS_MASK</a><br />Desktop access mask.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a><br />

## See Also


#### Reference
<a href="T_DataTools_Interop_Native_PInvoke">PInvoke Class</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />