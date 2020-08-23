# MemPtr.ReAlloc Method 
 

Reallocate a block of memory to a different size on the task heap.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool ReAlloc(
	long size,
	bool modifyPressure = false,
	Nullable<IntPtr> hHeap = null
)
```

**VB**<br />
``` VB
Public Function ReAlloc ( 
	size As Long,
	Optional modifyPressure As Boolean = false,
	Optional hHeap As Nullable(Of IntPtr) = Nothing
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The size to attempt to allocate</dd><dt>modifyPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether or not to call GC.AddMemoryPressure or GC.RemoveMemoryPressure.</dd><dt>hHeap (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>)<br />Optional handle to an alternate heap. The process heap is used if this is set to null.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful. If False, call GetLastError or FormatLastError to find out more information.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />