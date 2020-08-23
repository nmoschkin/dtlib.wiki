# Utility.ReadStruct(*T*) Method (Stream, *T*)
 

Read a structure of type T from a stream

**Namespace:**&nbsp;<a href="N_DataTools_Interop_Native">DataTools.Interop.Native</a><br />**Assembly:**&nbsp;DTInterop (in DTInterop.dll) Version: 4.0.2015.905 (4.0.2015.905)

## Syntax

**C#**<br />
``` C#
public static bool ReadStruct<T>(
	Stream stream,
	ref T struct
)
where T : struct, new()

```

**VB**<br />
``` VB
Public Shared Function ReadStruct(Of T As {Structure, New}) ( 
	stream As Stream,
	ByRef struct As T
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br /><a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">Stream</a> object</dd><dt>struct</dt><dd>Type: *T*<br />The output struct of type T</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "M:DataTools.Interop.Native.Utility.ReadStruct``1(System.IO.Stream,``0@)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if successful

## See Also


#### Reference
<a href="T_DataTools_Interop_Native_Utility">Utility Class</a><br /><a href="Overload_DataTools_Interop_Native_Utility_ReadStruct">ReadStruct Overload</a><br /><a href="N_DataTools_Interop_Native">DataTools.Interop.Native Namespace</a><br />