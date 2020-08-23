# Utility.BytesToStruct Method 
 

Convert an array of bytes to a structure

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static bool BytesToStruct(
	byte[] input,
	ref Object output,
	int startingIndex = 0,
	int length = -1
)
```

**VB**<br />
``` VB
Public Shared Function BytesToStruct ( 
	input As Byte(),
	ByRef output As Object,
	Optional startingIndex As Integer = 0,
	Optional length As Integer = -1
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.byte" target="_blank">System.Byte</a>[]<br />An arrayou of bytes</dd><dt>output</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />A valid structure object (cannot be null)</dd><dt>startingIndex (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />the starting index in the array of bytes.</dd><dt>length (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Length in the array of bytes.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful

## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Utility">Utility Class</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />