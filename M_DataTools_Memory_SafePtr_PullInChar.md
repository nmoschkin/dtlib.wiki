# SafePtr.PullInChar Method 
 

Pulls the data in from the specified character index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual long PullInChar(
	long index,
	long amount,
	bool removePressure = false
)
```

**VB**<br />
``` VB
Public Overridable Function PullInChar ( 
	index As Long,
	amount As Long,
	Optional removePressure As Boolean = false
) As Long
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The index where contraction begins. The contraction starts at this position.</dd><dt>amount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Number of characters to pull in.</dd><dt>removePressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to notify the garbage collector.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">Int64</a>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />