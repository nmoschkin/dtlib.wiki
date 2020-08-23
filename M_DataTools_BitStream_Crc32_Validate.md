# Crc32.Validate Method (Byte[], UInt32)
 

Validates a byte array against an input CRC.

**Namespace:**&nbsp;<a href="N_DataTools_BitStream">DataTools.BitStream</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool Validate(
	byte[] data,
	uint inputCrc
)
```

**VB**<br />
``` VB
Public Shared Function Validate ( 
	data As Byte(),
	inputCrc As UInteger
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />The byte array to validate.</dd><dt>inputCrc</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint32" target="_blank">System.UInt32</a><br />The CRC value against which the validation should occur.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if the input CRC matches the calculated CRC of the data.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_BitStream_Crc32">Crc32 Class</a><br /><a href="Overload_DataTools_BitStream_Crc32_Validate">Validate Overload</a><br /><a href="N_DataTools_BitStream">DataTools.BitStream Namespace</a><br />