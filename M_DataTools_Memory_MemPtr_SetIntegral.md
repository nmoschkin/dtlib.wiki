# MemPtr.SetIntegral Method 
 

Set the buffer with the specified supported primitive object

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public bool SetIntegral(
	Object value,
	bool addPressure = false,
	Nullable<IntPtr> hHeap = null
)
```

**VB**<br />
``` VB
Public Function SetIntegral ( 
	value As Object,
	Optional addPressure As Boolean = false,
	Optional hHeap As Nullable(Of IntPtr) = Nothing
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />Object to copy to the buffer.</dd><dt>addPressure (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specify whether to tell the garbage collector.</dd><dt>hHeap (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.nullable-1" target="_blank">System.Nullable</a>(<a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">IntPtr</a>)<br />Specify an optional alternate heap.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_MemPtr">MemPtr Structure</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />