# Blob.SetString Method (IntPtr, String)
 

Sets the memory at the specified byte index to the specified string. A null termination character is appended to the string. This method only auto-allocates if the buffer pointer is null. If the buffer pointer is not null, it is up to the caller to make sure that sufficient memory has been allocated to execute this task.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public void SetString(
	IntPtr byteIndex,
	string value
)
```

**VB**<br />
``` VB
Public Sub SetString ( 
	byteIndex As IntPtr,
	value As String
)
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The byte index within the memory buffer to begin copying.</dd><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />\[Missing <param name="value"/> documentation for "M:DataTools.Memory.Blob.SetString(System.IntPtr,System.String)"\]</dd></dl>

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_Blob">Blob Class</a><br /><a href="Overload_DataTools_Memory_Blob_SetString">SetString Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />