# FSMonitor Constructor (String, IntPtr, Int32)
 

Initialize a new instance of the FSMonitor class with the specified String object and parent window handle.

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public FSMonitor(
	string stor,
	IntPtr hwndOwner,
	int buffLen
)
```

**VB**<br />
``` VB
Public Sub New ( 
	stor As String,
	hwndOwner As IntPtr,
	buffLen As Integer
)
```


#### Parameters
&nbsp;<dl><dt>stor</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The String object whose StorageRoot will be the target of the monitor.</dd><dt>hwndOwner</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The handle to the owner window.</dd><dt>buffLen</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Length of the file system changes buffer.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Interop_Disk_FSMonitor">FSMonitor Class</a><br /><a href="Overload_DataTools_Interop_Disk_FSMonitor__ctor">FSMonitor Overload</a><br /><a href="N_DataTools_Interop_Disk">DataTools.Interop.Disk Namespace</a><br />