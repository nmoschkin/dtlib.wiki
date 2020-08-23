# SafePtr.SlideChar Method 
 

Slides a block of memory as Unicode characters toward the beginning or toward the end of the buffer.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void SlideChar(
	long index,
	long length,
	long offset
)
```

**VB**<br />
``` VB
Public Overridable Sub SlideChar ( 
	index As Long,
	length As Long,
	offset As Long
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The character index preceding the first character in the affected block.</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The length of the block, in characters.</dd><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The offset amount of the slide, in characters. If the amount is negative, the block slides to the left, if it is positive it slides to the right.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />