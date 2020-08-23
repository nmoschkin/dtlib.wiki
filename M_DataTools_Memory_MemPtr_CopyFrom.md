# MemPtr.CopyFrom Method 
 

Copies memory from another memory pointer into this one. If this one is not yet allocated, it will automatically be allocated to the size specified.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void CopyFrom(
	IntPtr ptr,
	IntPtr size
)
```

**VB**<br />
``` VB
Public Sub CopyFrom ( 
	ptr As IntPtr,
	size As IntPtr
)
```


#### Parameters
&nbsp;<dl><dt>ptr</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The pointer from which to copy the memory.</dd><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The size of the buffer to copy.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />