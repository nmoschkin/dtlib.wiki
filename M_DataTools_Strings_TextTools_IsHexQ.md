# TextTools.IsHexQ Method 
 

Determines of a number can be parsed in hexadecimal (quick version, does not accept &H or 0x, use IsHex() to parse those strings).

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static bool IsHexQ(
	string input,
	ref int value = 0
)
```

**VB**<br />
``` VB
Public Shared Function IsHexQ ( 
	input As String,
	Optional ByRef value As Integer = 0
) As Boolean
```


#### Parameters
&nbsp;<dl><dt>input</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Input string to scan.</dd><dt>value (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.int32" target="_blank">System.Int32</a><br />Optionally receives the value of the input string.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if the string can be parsed as a hexadecimal number.

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />