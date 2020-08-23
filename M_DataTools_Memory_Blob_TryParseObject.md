# Blob.TryParseObject Method 
 

Attempts to parse a supported object represented by the string into the Blob.

**Namespace:**&nbsp;<a href="N_DataTools_Memory">DataTools.Memory</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool TryParseObject(
	string input,
	ref Blob blob
)
```

**VB**<br />
``` VB
Public Shared Function TryParseObject ( 
	input As String,
	ByRef blob As Blob
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to attempt to parse.</dd><dt>blob</dt><dd>Type: <a href="T_DataTools_Memory_Blob">DataTools.Memory.Blob</a><br />Resulting Blob structure or Nothing.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />A value of True for success, otherwise False.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Memory_Blob">Blob Class</a><br /><a href="N_DataTools_Memory">DataTools.Memory Namespace</a><br />