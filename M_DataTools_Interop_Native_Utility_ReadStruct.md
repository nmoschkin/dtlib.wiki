# Utility.ReadStruct Method (Stream, Int32, Object)
 

Read a structure from a stream

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static bool ReadStruct(
	Stream stream,
	int offset,
	ref Object struct
)
```

**VB**<br />
``` VB
Public Shared Function ReadStruct ( 
	stream As Stream,
	offset As Integer,
	ByRef struct As Object
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a> object</dd><dt>offset</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Offset inside the stream to begin reading the struct.</dd><dt>struct</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.object" target="_blank">System.Object</a><br />The output struct.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful

## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Utility">Utility Class</a><br /><a href="Overload_DataTools_Interop_Native_Utility_ReadStruct">ReadStruct Overload</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />