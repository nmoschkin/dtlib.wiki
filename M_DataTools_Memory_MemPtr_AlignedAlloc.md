# MemPtr.AlignedAlloc Method 
 

Allocates memory aligned to a particular byte boundary. Memory allocated in this way must be freed with AlignedFree()

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool AlignedAlloc(
	long size,
	long alignment = 512,
	bool addPressure = false,
	Nullable<IntPtr> hHeap = null
)
```

**VB**<br />
``` VB
Public Function AlignedAlloc ( 
	size As Long,
	Optional alignment As Long = 512,
	Optional addPressure As Boolean = false,
	Optional hHeap As Nullable(Of IntPtr) = Nothing
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Size of the memory to allocate.</dd><dt>alignment (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The byte alignment of the memory.</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether or not to add memory pressure to the garbage collector.</dd><dt>hHeap (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>)<br />Optional handle to an alternate heap. The process heap is used if this is set to null. If you use an alternate heap handle, you will need to free the memory using the same heap handle or an error will occur.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />