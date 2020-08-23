# MemPtr.VirtualAlloc Method 
 

Allocates a region of virtual memory.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool VirtualAlloc(
	long size,
	bool addPressure = true
)
```

**VB**<br />
``` VB
Public Function VirtualAlloc ( 
	size As Long,
	Optional addPressure As Boolean = true
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The size of the region of memory to allocate.</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to call GC.AddMemoryPressure</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />