# SafePtr.PushOutChar Method 
 

Extend the buffer from the specified character index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual long PushOutChar(
	long index,
	long amount,
	char[] chars = null,
	bool addPressure = false
)
```

**VB**<br />
``` VB
Public Overridable Function PushOutChar ( 
	index As Long,
	amount As Long,
	Optional chars As Char() = Nothing,
	Optional addPressure As Boolean = false
) As Long
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />The index where expansion begins. The expansion starts at this position.</dd><dt>amount</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Number of characters to push out.</dd><dt>chars (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.char" target="_blank">System.Char</a>[]<br />\[Missing <param name="chars"/> documentation for "M:DataTools.Memory.SafePtr.PushOutChar(System.Int64,System.Int64,System.Char[],System.Boolean)"\]</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to notify the garbage collector.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">Int64</a>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />