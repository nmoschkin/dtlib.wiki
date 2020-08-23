# MemPtr.ZeroMemory Method 
 

Set all bytes in the buffer to zero at the optional index with the optional length.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void ZeroMemory(
	long index = -1,
	long length = -1
)
```

**VB**<br />
``` VB
Public Sub ZeroMemory ( 
	Optional index As Long = -1,
	Optional length As Long = -1
)
```


#### Parameters
&nbsp;<dl><dt>index (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Start position of the buffer to zero, default is 0.</dd><dt>length (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Size of the buffer to zero. Default is to the end of the buffer.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />