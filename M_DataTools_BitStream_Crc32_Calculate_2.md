# Crc32.Calculate Method (Stream, Int32, Boolean)
 

Calculate the CRC-32 of a Stream.

**Namespace:**&nbsp;<a href="N_DataTools_BitStream">DataTools.BitStream</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static uint Calculate(
	Stream stream,
	int bufflen = 1024,
	bool closeStream = true
)
```

**VB**<br />
``` VB
Public Shared Function Calculate ( 
	stream As Stream,
	Optional bufflen As Integer = 1024,
	Optional closeStream As Boolean = true
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br />The Stream to calculate.</dd><dt>bufflen (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specify the size, in bytes, of the read buffer to be used (default is 1k).</dd><dt>closeStream (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />\[Missing <param name="closeStream"/> documentation for "M:DataTools.BitStream.Crc32.Calculate(System.IO.Stream,System.Int32,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">UInt32</a><br />A 32-bit unsigned integer representing the calculated CRC.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_BitStream_Crc32">Crc32 Class</a><br /><a href="Overload_DataTools_BitStream_Crc32_Calculate">Calculate Overload</a><br /><a href="N_DataTools_BitStream">DataTools.BitStream Namespace</a><br />