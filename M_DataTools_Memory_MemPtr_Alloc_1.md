# MemPtr.Alloc Method (Int64, Boolean)
 

Allocate a block of memory on the process heap.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool Alloc(
	long size,
	bool addPressure
)
```

**VB**<br />
``` VB
Public Function Alloc ( 
	size As Long,
	addPressure As Boolean
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The size to attempt to allocate</dd><dt>addPressure</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether or not to call GC.AddMemoryPressure</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful. If False, call GetLastError or FormatLastError to find out more information.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="Overload_DataTools_Memory_MemPtr_Alloc">Alloc Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />