# Crc32.Calculate Method (String, Int32)
 

Calculate the CRC-32 of a file.

**Namespace:**&nbsp;<a href="N_DataTools_BitStream">DataTools.BitStream</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static uint Calculate(
	string fileName,
	int bufflen = 1024
)
```

**VB**<br />
``` VB
Public Shared Function Calculate ( 
	fileName As String,
	Optional bufflen As Integer = 1024
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>fileName</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Filename of the file to calculate.</dd><dt>bufflen (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specify the size, in bytes, of the read buffer to be used (default is 1k).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">UInt32</a><br />A 32-bit unsigned integer representing the calculated CRC.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_BitStream_Crc32">Crc32 Class</a><br /><a href="Overload_DataTools_BitStream_Crc32_Calculate">Calculate Overload</a><br /><a href="N_DataTools_BitStream">DataTools.BitStream Namespace</a><br />