# StringBlob.FromByteArray Method 
 

Converts a byte array into a string blob, with the optional size-descriptor size.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static StringBlob FromByteArray(
	byte[] operand,
	BlobOrdinalTypes sizeDesc = BlobOrdinalTypes.Integer
)
```

**VB**<br />
``` VB
Public Shared Function FromByteArray ( 
	operand As Byte(),
	Optional sizeDesc As BlobOrdinalTypes = BlobOrdinalTypes.Integer
) As StringBlob
```


#### Parameters
&nbsp;<dl><dt>operand</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />Byte array to copy.</dd><dt>sizeDesc (Optional)</dt><dd>Type: <a href="T_DataTools_Memory_BlobOrdinalTypes">DataTools.Memory.BlobOrdinalTypes</a><br />Size descriptor kind.</dd></dl>

#### Return Value
Type: <a href="T_DataTools_Memory_StringBlob">StringBlob</a><br />

## See Also


#### Reference
<a href="T_DataTools_Memory_StringBlob">StringBlob Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />