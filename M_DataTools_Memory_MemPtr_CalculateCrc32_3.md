# MemPtr.CalculateCrc32 Method (IntPtr, Int32)
 

Calculate the CRC 32 for the block of memory represented by this structure.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public uint CalculateCrc32(
	IntPtr length,
	int bufflen
)
```

**VB**<br />
``` VB
Public Function CalculateCrc32 ( 
	length As IntPtr,
	bufflen As Integer
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The length, in bytes, of the buffer to check.</dd><dt>bufflen</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The length, in bytes, of the marshaling buffer.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">UInt32</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="Overload_DataTools_Memory_MemPtr_CalculateCrc32">CalculateCrc32 Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />