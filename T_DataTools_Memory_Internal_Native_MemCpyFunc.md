# Native.MemCpyFunc Delegate
 

IL Code: Copies memory from one memory pointer to another using IL cpblk.

**Namespace:**&nbsp;<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public delegate void MemCpyFunc(
	IntPtr dest,
	IntPtr src,
	uint byteLen
)
```

**VB**<br />
``` VB
Public Delegate Sub MemCpyFunc ( 
	dest As IntPtr,
	src As IntPtr,
	byteLen As UInteger
)
```


#### Parameters
&nbsp;<dl><dt>dest</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The destination pointer.</dd><dt>src</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The source pointer.</dd><dt>byteLen</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">System.UInt32</a><br />The number of bytes to copy.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="N_DataTools_Memory_Internal">DataTools.Memory.Internal Namespace</a><br />