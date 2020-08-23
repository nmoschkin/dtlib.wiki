# MemPtr.VirtualFree Method 
 

Frees a region of memory previously allocated with VirtualAlloc.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool VirtualFree(
	bool removePressure = true
)
```

**VB**<br />
``` VB
Public Function VirtualFree ( 
	Optional removePressure As Boolean = true
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>removePressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Whether to call GC.RemoveMemoryPressure</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />