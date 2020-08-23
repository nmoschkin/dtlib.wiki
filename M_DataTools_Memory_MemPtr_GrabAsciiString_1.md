# MemPtr.GrabAsciiString Method (IntPtr, Int32)
 

Grabs a null-terminated ASCII string from a position relative to the memory pointer with the exact specified length. No null-termination checking is performed.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public string GrabAsciiString(
	IntPtr byteIndex,
	int length
)
```

**VB**<br />
``` VB
Public Function GrabAsciiString ( 
	byteIndex As IntPtr,
	length As Integer
) As String
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />A 32 or 64-bit number indicating the starting byte position relative to the pointer.</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />The length of the string, in characters.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="Overload_DataTools_Memory_MemPtr_GrabAsciiString">GrabAsciiString Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />