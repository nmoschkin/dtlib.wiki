# TextTools.PrintFriendlySize Method 
 

Prints a number value as a friendly byte size in TiB, GiB, MiB, KiB or B.

**Namespace:**&nbsp;<a href="N_DataTools_Strings">DataTools.Strings</a><br />**Assembly:**&nbsp;DTCore (in DTCore.dll) Version: 3.1.2015.809 (3.1.2015.809)

## Syntax

**C#**<br />
``` C#
public static string PrintFriendlySize(
	ulong size,
	string format = null,
	TextTools.FriendlyKBType factor = TextTools.FriendlyKBType.Kilo1024,
	bool printKi = true
)
```

**VB**<br />
``` VB
Public Shared Function PrintFriendlySize ( 
	size As ULong,
	Optional format As String = Nothing,
	Optional factor As TextTools.FriendlyKBType = TextTools.FriendlyKBType.Kilo1024,
	Optional printKi As Boolean = true
) As String
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.uint64" target="_blank">System.UInt64</a><br />The size to format.</dd><dt>format (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />Optional numeric format for the resulting value.</dd><dt>factor (Optional)</dt><dd>Type: <a href="T_DataTools_Strings_TextTools_FriendlyKBType">DataTools.Strings.TextTools.FriendlyKBType</a><br />The 1K measuring unit.</dd><dt>printKi (Optional)</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">System.Boolean</a><br />\[Missing <param name="printKi"/> documentation for "M:DataTools.Strings.TextTools.PrintFriendlySize(System.UInt64,System.String,DataTools.Strings.TextTools.FriendlyKBType,System.Boolean)"\]</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a><br />

## Remarks


## See Also


#### Reference
<a href="T_DataTools_Strings_TextTools">TextTools Class</a><br /><a href="N_DataTools_Strings">DataTools.Strings Namespace</a><br />