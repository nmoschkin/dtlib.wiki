# Blob.SetStringArray Method (IntPtr, String[], Encoding)
 

Writes the specified string array to the specified byte index using the specified optional character encoding. A null termination character is appended to the string before the encoding conversion. This function attempts to ensure sufficient memory allocation.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public int SetStringArray(
	IntPtr byteIndex,
	string[] strings,
	Encoding enc
)
```

**VB**<br />
``` VB
Public Function SetStringArray ( 
	byteIndex As IntPtr,
	strings As String(),
	enc As Encoding
) As Integer
```


#### Parameters
&nbsp;<dl><dt>byteIndex</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />The byte index within the memory buffer to begin copying.</dd><dt>strings</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a>[]<br />The string array to set.</dd><dt>enc</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.text.encoding" target="_blank">System.Text.Encoding</a><br />Optional <a href="https://docs.microsoft.com/dotnet/api/system.text.encoding" target="_blank">Encoding</a> object (default is Windows Unicode = UTF16LE / wchar_t).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">Int32</a><br />The total number of bytes that were stored, including the null termination character or characters.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_Blob">Blob Class</a><br /><a href="Overload_DataTools_Memory_Blob_SetStringArray">SetStringArray Overload</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />