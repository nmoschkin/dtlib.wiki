# TextTools.IsHex Method 
 

Returns true if the value in a hexadecimal number. Accepts &H and 0x prefixes.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool IsHex(
	string hin,
	ref int value = 0
)
```

**VB**<br />
``` VB
Public Shared Function IsHex ( 
	hin As String,
	Optional ByRef value As Integer = 0
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>hin</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />String to scan</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Optionally receives the parsed value.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if the string can be parsed as hex.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />