# Crc32.Calculate Method (IntPtr, IntPtr, UInt32, Int32)
 

Calculate the CRC-32 of a memory pointer.

**Namespace:**&nbsp;<a href="N_DataTools_BitStream">DataTools.BitStream</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static uint Calculate(
	IntPtr data,
	IntPtr length,
	uint crc = 4294967295,
	int bufflen = 1024
)
```

**VB**<br />
``` VB
Public Shared Function Calculate ( 
	data As IntPtr,
	length As IntPtr,
	Optional crc As UInteger = 4294967295,
	Optional bufflen As Integer = 1024
) As UInteger
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Pointer containing the bytes to calculate.</dd><dt>length</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.intptr" target="_blank">System.IntPtr</a><br />Specify the length, in bytes, of the data to be checked.</dd><dt>crc (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">System.UInt32</a><br />Input CRC value for ongoing calculations (default is FFFFFFFFh).</dd><dt>bufflen (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Specify the size, in bytes, of the marshaling buffer to be used (default is 1k).</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">UInt32</a><br />A 32-bit unsigned integer representing the calculated CRC.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_BitStream_Crc32">Crc32 Class</a><br /><a href="Overload_DataTools_BitStream_Crc32_Calculate">Calculate Overload</a><br /><a href="N_DataTools_BitStream">DataTools.BitStream Namespace</a><br />