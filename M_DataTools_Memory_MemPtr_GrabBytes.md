# MemPtr.GrabBytes Method (IntPtr, Int32)
 

Get an array of bytes at the specified position of the specified length.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public byte[] GrabBytes(
	IntPtr byteIndex,
	int length
)
```

**VB**<br />
``` VB
Public Function GrabBytes ( 
	byteIndex As IntPtr,
	length As Integer
) As Byte()
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />A 32 or 64-bit number indicating the starting position relative to the pointer.</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The number of bytes to grab.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">Byte</a>[]<br />A new byte array with the requested data.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="Overload_DataTools_Memory_MemPtr_GrabBytes">GrabBytes Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />