# SafePtr.PushOut Method 
 

Extend the buffer from the specified index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual long PushOut(
	long index,
	long amount,
	byte[] bytes = null,
	bool addPressure = false
)
```

**VB**<br />
``` VB
Public Overridable Function PushOut ( 
	index As Long,
	amount As Long,
	Optional bytes As Byte() = Nothing,
	Optional addPressure As Boolean = false
) As Long
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The index where expansion begins. The expansion starts at this position.</dd><dt>amount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Number of bytes to push out.</dd><dt>bytes (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />\[Missing <param name="bytes"/> documentation for "M:DataTools.Memory.SafePtr.PushOut(System.Int64,System.Int64,System.Byte[],System.Boolean)"\]</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to notify the garbage collector.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">Int64</a>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />