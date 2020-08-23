# Crc32.Calculate Method (Byte[], Int32, Int32, UInt32)
 

Calculate the CRC-32 of an array of bytes.

**Namespace:**&nbsp;<a href="N_DataTools_BitStream">DataTools.BitStream</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static uint Calculate(
	byte[] data,
	int startIndex = 0,
	int length = -1,
	uint crc = 4294967295
)
```

**VB**<br />
``` VB
Public Shared Function Calculate ( 
	data As Byte(),
	Optional startIndex As Integer = 0,
	Optional length As Integer = -1,
	Optional crc As UInteger = 4294967295
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />Byte array containing the bytes to calculate.</dd><dt>startIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specifies the starting index to begin the calculation (default is 0).</dd><dt>length (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specify the length of the byte array to check (default is -1, or all bytes).</dd><dt>crc (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">System.UInt32</a><br />Input CRC value for ongoing calculations (default is FFFFFFFFh).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">UInt32</a><br />A 32-bit unsigned integer representing the calculated CRC.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_BitStream_Crc32">Crc32 Class</a><br /><a href="Overload_DataTools_BitStream_Crc32_Calculate">Calculate Overload</a><br /><a href="N_DataTools_BitStream">DataTools.BitStream Namespace</a><br />