# BlobConverter.BlobToStructure Method 
 

Attempts to recover a structure from a blob. If it is unsuccessful, it will return the bytes in the instance instead.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool BlobToStructure(
	Blob operand,
	ref Object instance,
	Type type = null,
	string COMObjectFullName = ""
)
```

**VB**<br />
``` VB
Public Shared Function BlobToStructure ( 
	operand As Blob,
	ByRef instance As Object,
	Optional type As Type = Nothing,
	Optional COMObjectFullName As String = ""
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>operand</dt><dd>Type: <a href="T_DataTools_Memory_Blob">DataTools.Memory.Blob</a><br />\[Missing <param name="operand"/> documentation for "M:DataTools.Memory.BlobConverter.BlobToStructure(DataTools.Memory.Blob,System.Object@,System.Type,System.String)"\]</dd><dt>instance</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />\[Missing <param name="instance"/> documentation for "M:DataTools.Memory.BlobConverter.BlobToStructure(DataTools.Memory.Blob,System.Object@,System.Type,System.String)"\]</dd><dt>type (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.type" target="_blank">System.Type</a><br />\[Missing <param name="type"/> documentation for "M:DataTools.Memory.BlobConverter.BlobToStructure(DataTools.Memory.Blob,System.Object@,System.Type,System.String)"\]</dd><dt>COMObjectFullName (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />\[Missing <param name="COMObjectFullName"/> documentation for "M:DataTools.Memory.BlobConverter.BlobToStructure(DataTools.Memory.Blob,System.Object@,System.Type,System.String)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_BlobConverter">BlobConverter Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />