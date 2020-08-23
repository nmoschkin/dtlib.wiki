# SafePtr.ConsumeChar Method 
 

Consumes the buffer in both directions from specified character index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void ConsumeChar(
	long index,
	long amount,
	bool removePressure = false
)
```

**VB**<br />
``` VB
Public Overridable Sub ConsumeChar ( 
	index As Long,
	amount As Long,
	Optional removePressure As Boolean = false
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Index at which consuming begins.</dd><dt>amount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Amount of contraction, in both directions, so the total contraction will be amount * 1.</dd><dt>removePressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to notify the garbage collector.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />