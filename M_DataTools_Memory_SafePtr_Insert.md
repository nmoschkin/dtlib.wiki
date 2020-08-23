# SafePtr.Insert Method (Int64, Byte[], Boolean)
 

Inserts the specified bytes at the specified index.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public virtual void Insert(
	long index,
	byte[] value,
	bool addPressure = false
)
```

**VB**<br />
``` VB
Public Overridable Sub Insert ( 
	index As Long,
	value As Byte(),
	Optional addPressure As Boolean = false
)
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int64" target="_blank">System.Int64</a><br />Index at which to insert.</dd><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />Byte array to insert</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to notify the garbage collector.</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_SafePtr">SafePtr Class</a><br /><a href="Overload_DataTools_Memory_SafePtr_Insert">Insert Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />