# SwapStream Constructor (Byte[], Boolean)
 

Create a new swap file and initialize it with the provided data.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public SwapStream(
	byte[] data,
	bool resetSeek = true
)
```

**VB**<br />
``` VB
Public Sub New ( 
	data As Byte(),
	Optional resetSeek As Boolean = true
)
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />Data to initialize the swap file with.</dd><dt>resetSeek (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />Specifies whether to seek to the beginning of the file after writing the initial data.</dd></dl>

## See Also


#### Reference
<a href="T_DataTools_Memory_SwapStream">SwapStream Class</a><br /><a href="Overload_DataTools_Memory_SwapStream__ctor">SwapStream Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />