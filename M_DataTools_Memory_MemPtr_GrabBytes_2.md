# MemPtr.GrabBytes Method (IntPtr, Int32, Byte[], Int32)
 

Get an array of bytes at the specified position of the specified length.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void GrabBytes(
	IntPtr byteIndex,
	int length,
	ref byte[] data,
	int arrayIndex
)
```

**VB**<br />
``` VB
Public Sub GrabBytes ( 
	byteIndex As IntPtr,
	length As Integer,
	ByRef data As Byte(),
	arrayIndex As Integer
)
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />A 32 or 64-bit number indicating the starting position relative to the pointer.</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The number of bytes to grab.</dd><dt>data</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />The data buffer into which the memory will be copied. If this value is Nothing or the size of the buffer is too small, then the method will fail.</dd><dt>arrayIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The position in the buffer at which to begin copying.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="Overload_DataTools_Memory_MemPtr_GrabBytes">GrabBytes Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />